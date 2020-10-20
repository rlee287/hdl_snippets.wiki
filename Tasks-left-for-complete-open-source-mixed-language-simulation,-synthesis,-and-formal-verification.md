# Language Feature Support (Yosys and GHDL)

Features that I would need:
* SV `bind` (mentioned below)

Features that others have mentioned wanting in tools:
* SV interfaces
* SVA (sequences?) (e.g. `|=>`) from JohnMoser
* VHDL unconstrained record support (FL4SHK, but others have also filed bug reports/feature requests)

# Mixed Language Simulation

## Pre-synthesis Simulation

This would require using some other interfacing technique, and I am not sure what that would look like.

## Post-synthesis Simulation

Yosys with the GHDL Yosys plugin can be used to read in the source files, and the final result can be exported with `write_verilog`. This produces a top module that can be used with a Verilog testbench and simulated with Icarus Verilog, or a C++ testbench simulated with Verilator. Using a VHDL testbench requires a `write_vhdl` command, which I am currently developing.

# Mixed Language Formal Verification

Interfaces between modules can be checked using SystemVerilog Assertions (SVA) or Property Specification Language (PSL), and the assertions module bound in a top-level testbench that is checked with SymbiYosys. Checking module internals is limited to SVA within Verilog/SV, and PSL within VHDL (either with VHDL-2008 or by passing `-fpsl` to GHDL to parse PSL directives in comments). It may be possible to use PSL with Verilog/SV, but I have not attempted to do so.

The major factor preventing the use of SVA to check VHDL modules is the lack of support for the `bind` keyword in Yosys. A secondary quality-of-life improvement would be the export of the `src` attribute from the GHDL Yosys plugin.

# Mixed Language Synthesis

This is already possible with Yosys and the GHDL Yosys plugin, and what remains is implementing the rest of VHDL in GHDL (mainly VHDL-2008 features and PSL), and hunting down bugs in the tooling.

# Other Ideas (gathered from the Digital Design HQ Discord)

This is a fairly unorganized set of points, but here goes:

 * "better cross-clock constraint support in nextpnr"
 * "replace [or augment?] ABC with something that can preserve net names"
 * Simulator that supports VHDL and SV, with debug tools
 * Better SV support in OSS Yosys
 * nmigen cxxsim but for Rust
 * Replacement for GTKWave

Points so far from awygle and Sayfrog

JohnMoser:

> maybe teach it to take two source files and tell you WHY one has more resource usage or worse timing than the other
> I'm having issues where simplifying things so the route through the source code logic is nice and clean causes timing to get worse, or reducing the number of inputs causes LUT usage to spike

Perhaps use that jokey FizzBuzz solution as a testcase for weird synthesis behavior?