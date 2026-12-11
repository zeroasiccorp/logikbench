# Summary

**Source:** [rtl/](rtl/)

A single core of the Vortex RISC-V GPGPU (`VX_core`), configured as RV32IMF
with 4 warps and 4 threads (Vortex's default config; no graphics, tensor, or
vector extensions, FPU_TYPE=STD). The top module `vortex_core_wrap` is a thin
plain-port wrapper around `VX_core`.

# Source

- author: Vortex team (Georgia Tech)
- repo: https://github.com/vortexgpgpu/vortex
- tag: v3.0
- commit: e6fcb7d2cf45c8eea6076ff382d210c88b0eddf6

# License

Apache-2.0 (see `LICENSE`).

# Verilog Generation

Vortex's RTL is SystemVerilog (packages, parameterized interfaces, hierarchical
`$bits`) written for an `sv2v` -> yosys flow; it does not elaborate directly
through slang. The single flattened `rtl/vortex.v` was generated as follows.

1. Clone and configure (default config, RV32):

```
git clone -b v3.0 https://github.com/vortexgpgpu/vortex.git
cd vortex
./configure --xlen=32          # generates hw/VX_config.vh etc.
```

2. `VX_core` exposes SystemVerilog interface ports, which cannot be a synthesis
   top (sv2v/slang cannot resolve the interface parameters without an
   instantiating parent). A thin wrapper, `vortex_core_wrap`, declares the
   interfaces active in the default config, connects them to `VX_core`, and
   brings every interface signal out to a plain top-level port (the memory
   buses field by field, as `Vortex.sv` does), so no core input is left
   undriven:

```systemverilog
`include "VX_define.vh"
module vortex_core_wrap import VX_gpu_pkg::*; (
    input  wire                          clk,
    input  wire                          reset,

    input  wire                          dcr_req_valid,
    input  dcr_req_t                     dcr_req_data,
    output wire                          dcr_rsp_valid,
    output dcr_rsp_t                     dcr_rsp_data,

    output wire                          dcache_req_valid  [DCACHE_NUM_REQS],
    output wire                          dcache_req_rw     [DCACHE_NUM_REQS],
    output wire [DCACHE_ADDR_WIDTH-1:0]  dcache_req_addr   [DCACHE_NUM_REQS],
    output wire [DCACHE_WORD_SIZE*8-1:0] dcache_req_data   [DCACHE_NUM_REQS],
    output wire [DCACHE_WORD_SIZE-1:0]   dcache_req_byteen [DCACHE_NUM_REQS],
    output wire [MEM_ATTR_WIDTH-1:0]     dcache_req_attr   [DCACHE_NUM_REQS],
    output wire [DCACHE_TAG_WIDTH-1:0]   dcache_req_tag    [DCACHE_NUM_REQS],
    input  wire                          dcache_req_ready  [DCACHE_NUM_REQS],
    input  wire                          dcache_rsp_valid  [DCACHE_NUM_REQS],
    input  wire [DCACHE_WORD_SIZE*8-1:0] dcache_rsp_data   [DCACHE_NUM_REQS],
    input  wire [DCACHE_TAG_WIDTH-1:0]   dcache_rsp_tag    [DCACHE_NUM_REQS],
    output wire                          dcache_rsp_ready  [DCACHE_NUM_REQS],

    output wire                          icache_req_valid,
    output wire                          icache_req_rw,
    output wire [ICACHE_ADDR_WIDTH-1:0]  icache_req_addr,
    output wire [ICACHE_WORD_SIZE*8-1:0] icache_req_data,
    output wire [ICACHE_WORD_SIZE-1:0]   icache_req_byteen,
    output wire [MEM_ATTR_WIDTH-1:0]     icache_req_attr,
    output wire [ICACHE_TAG_WIDTH-1:0]   icache_req_tag,
    input  wire                          icache_req_ready,
    input  wire                          icache_rsp_valid,
    input  wire [ICACHE_WORD_SIZE*8-1:0] icache_rsp_data,
    input  wire [ICACHE_TAG_WIDTH-1:0]   icache_rsp_tag,
    output wire                          icache_rsp_ready,

    input  wire                          kmu_valid,
    input  kmu_req_t                     kmu_data,
    output wire                          kmu_ready,

    output wire                          gbar_req_valid,
    output gbar_req_t                    gbar_req_data,
    input  wire                          gbar_req_ready,
    input  wire                          gbar_rsp_valid,
    input  gbar_rsp_t                    gbar_rsp_data,
    output wire                          gbar_rsp_ready,

    output wire                          busy
);
    VX_dcr_bus_if  dcr_bus_if();
    VX_mem_bus_if #(.DATA_SIZE(DCACHE_WORD_SIZE), .TAG_WIDTH(DCACHE_TAG_WIDTH))
                   dcache_bus_if[DCACHE_NUM_REQS]();
    VX_mem_bus_if #(.DATA_SIZE(ICACHE_WORD_SIZE), .TAG_WIDTH(ICACHE_TAG_WIDTH))
                   icache_bus_if();
    VX_kmu_bus_if  kmu_bus_if();
    VX_gbar_bus_if gbar_bus_if();

    assign dcr_bus_if.req_valid = dcr_req_valid;
    assign dcr_bus_if.req_data  = dcr_req_data;
    assign dcr_rsp_valid = dcr_bus_if.rsp_valid;
    assign dcr_rsp_data  = dcr_bus_if.rsp_data;

    for (genvar i = 0; i < DCACHE_NUM_REQS; ++i) begin : g_dcache
        assign dcache_req_valid[i]  = dcache_bus_if[i].req_valid;
        assign dcache_req_rw[i]     = dcache_bus_if[i].req_data.rw;
        assign dcache_req_addr[i]   = dcache_bus_if[i].req_data.addr;
        assign dcache_req_data[i]   = dcache_bus_if[i].req_data.data;
        assign dcache_req_byteen[i] = dcache_bus_if[i].req_data.byteen;
        assign dcache_req_attr[i]   = dcache_bus_if[i].req_data.attr;
        assign dcache_req_tag[i]    = dcache_bus_if[i].req_data.tag;
        assign dcache_bus_if[i].req_ready     = dcache_req_ready[i];
        assign dcache_bus_if[i].rsp_valid     = dcache_rsp_valid[i];
        assign dcache_bus_if[i].rsp_data.data = dcache_rsp_data[i];
        assign dcache_bus_if[i].rsp_data.tag  = dcache_rsp_tag[i];
        assign dcache_rsp_ready[i] = dcache_bus_if[i].rsp_ready;
    end

    assign icache_req_valid  = icache_bus_if.req_valid;
    assign icache_req_rw     = icache_bus_if.req_data.rw;
    assign icache_req_addr   = icache_bus_if.req_data.addr;
    assign icache_req_data   = icache_bus_if.req_data.data;
    assign icache_req_byteen = icache_bus_if.req_data.byteen;
    assign icache_req_attr   = icache_bus_if.req_data.attr;
    assign icache_req_tag    = icache_bus_if.req_data.tag;
    assign icache_bus_if.req_ready     = icache_req_ready;
    assign icache_bus_if.rsp_valid     = icache_rsp_valid;
    assign icache_bus_if.rsp_data.data = icache_rsp_data;
    assign icache_bus_if.rsp_data.tag  = icache_rsp_tag;
    assign icache_rsp_ready = icache_bus_if.rsp_ready;

    assign kmu_bus_if.valid = kmu_valid;
    assign kmu_bus_if.data  = kmu_data;
    assign kmu_ready = kmu_bus_if.ready;

    assign gbar_req_valid = gbar_bus_if.req_valid;
    assign gbar_req_data  = gbar_bus_if.req_data;
    assign gbar_bus_if.req_ready = gbar_req_ready;
    assign gbar_bus_if.rsp_valid = gbar_rsp_valid;
    assign gbar_bus_if.rsp_data  = gbar_rsp_data;
    assign gbar_rsp_ready = gbar_bus_if.rsp_ready;

    VX_core core (.clk, .reset, .dcr_bus_if, .dcache_bus_if, .icache_bus_if,
                  .kmu_bus_if, .gbar_bus_if, .busy);
endmodule
```

3. Flatten the `VX_core` hierarchy (RTL reachable from `VX_core`: the `core`,
   `cache`, `mem`, `libs`, `interfaces`, `fpu` directories plus `VX_gpu_pkg` /
   `VX_trace_pkg`) together with the wrapper using `sv2v`, which resolves the
   interfaces and packages into plain Verilog:

```
sv2v -I include -D SYNTHESIS --top=vortex_core_wrap \
     <VX_gpu_pkg.sv VX_trace_pkg.sv vortex_core_wrap.sv core/*.sv cache/*.sv \
      mem/*.sv libs/*.sv interfaces/*.sv fpu/*.sv> \
     -w rtl/vortex.v
```

The XLEN seed (`VX_CFG_XLEN=32`, `VX_CFG_XLEN_32`) is normally a configure-time
`-D`; for reproducibility it is also baked into the bundled `VX_config.vh`
before flattening.

# Modifications

After `sv2v` flattening, three call sites in `rtl/vortex.v` were inlined to
satisfy slang. `sv2v` emits Vortex's package helper functions
(`wid_to_isw`, `wid_to_wis`, `wis_to_wid`) inside generate blocks; slang
forbids calling a generate-block-local function in a constant expression. Each
of the three constant-context calls was replaced by the function body that
`sv2v` had already specialized for this config (no behavior change):

- `wid_to_isw(i)` -> `0`
- `wid_to_wis(i)` -> `i >> VX_CFG... ISSUE_ISW_BITS`
- `wis_to_wid(w, issue_id)` used as an index -> `w` (the function returns its
  first argument as the unsigned warp id)
