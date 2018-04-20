# RTL

## Available tools

### Meant for HDL

- Free/Open source:
    - [Signs](http://signs.sourceforge.net/) supports VHDL [BSD]
    - [VisualHDL](http://visualhdl.sysprogs.org/) supports [THDL++](http://visualhdl.sysprogs.org/thdlpp/) [SVN LGPL]
    - Based on [Eclipse](https://eclipse.org)
        - [ngDesign](https://www.synflow.com/download) supports [Cx](http://cx-lang.org/) | [GitHub](https://github.com/synflow/ngDesign) [EPL & BSD]
        - [Simplifide](https://marketplace.eclipse.org/content/simplifide) [EPL]
    - [logisim-evolution](https://github.com/reds-heig/logisim-evolution)
      - [Digital](https://github.com/hneemann/Digital)
- Closed source:
    - Based on [Eclipse](https://eclipse.org)
        - [Sigasi Premium Doc](http://www.sigasi.com/sigasi-premium-doc) supports VHDL
    - [RTLvision](http://www.concept.de/RTLvision.html) supports VHDL, Verilog and SystemVerilog
    - [HDL Designer](http://s3.mentor.com/public_documents/datasheet/products/fpga/hdl_design/hdl_designer_series/hds_datasheet.pdf) supports VHDL, Verilog and SystemVerilog
    - [Active-HDL Block Diagram Editor](https://www.aldec.com/en/support/resources/multimedia/presentations/1487)
    - [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm)
    - [ISE Schematic Design](http://www.xilinx.com/itp/xilinx10/isehelp/ise_c_schematic_overview.htm)
    - [Simulink](http://mathworks.com/products/simulink/) and [System Generator](http://mathworks.com/solutions/fpga-design/simulink-with-xilinx-system-generator-for-dsp.html)
    - [Labview](http://www.ni.com/fpga/)
    - [DVT Eclipse IDE](http://www.dvteclipse.com/)
- Adacemia
    - [VHDLVisualizer](http://www2.fiit.stuba.sk/~macko/VHDLVisualizer/)

### Not meant for HDL

- Free/Open source:
    - [draw.io](https://www.draw.io) supports JavaScript | [GitHub:jgraph/mxgraph](https://jgraph.github.io/mxgraph/)
    - [Fritzing](http://fritzing.org/) supports C [[GitHub:fritzing](https://github.com/fritzing) GPL & CC-by-sa]
    - [Dia Diagram Editor](http://dia-installer.de/) | GPL
    - [Pencil](http://pencil.evolus.vn/) supports JavaScript, XUL and SVG | GPL
- Closed source:
    - [yFiles](http://www.yworks.com/en/products_yfiles_practicalinfo_gallery.html) | [Closed](http://www.yworks.com/en/products_yfiles_commercialinfo_prices.html)

- [Diagramming software list at Wikipedia](http://en.wikipedia.org/wiki/Diagramming_software)

### Videogames

- [Shenzhen I/O](http://www.zachtronics.com/shenzhen-io/)
- [TIS-100](http://www.zachtronics.com/tis-100/)

### Discrete digital part circuit simulators available online:

- [logic-lab](http://www.neuroproductions.be/logic-lab/) supports Flash
- [PartSim](http://www.partsim.com/)
- [CircuitLab](https://www.circuitlab.com/)
- [DoCircuits](http://www.docircuits.com)
- [DC/AC Virtual Lab](https://www.dcaclab.com/)

***

## Desired features

<p align="center">
<a href="https://raw.githubusercontent.com/FreeJaus/elide/master/block/img/elide_blocksketch.png"><img src="https://raw.githubusercontent.com/FreeJaus/elide/master/block/img/elide_blocksketch.png" width="400"/></a>
</p>

- Orthogonal layout (optional).
- Visual settings configuration templates (optional): main colors, rounded edges, splines, label fonts (size, decoration, etc.)...
- Built-in parts:
    - Libraries as in [HDL Designer](https://www.youtube.com/watch?v=H9ktcisPaDo).
    - AND, OR, NOT, XOR, NAND, NOR, XNOR
    - FF: rising, falling, (not) en, (not) rst,  (not) D, (not) Q
    - Incrementer/decrementer
    - Mux
    - Constant (implicit/explicit)
    - Comparators: eq, geq, neq
    - Resize, shift left, shift right
    - Adder, multiplier... Full specification of how the arithmetic operations are performed: casting of word-lengths, truncation/rounding mode, etc. A good reference is the [Fixed-Point Designer](http://es.mathworks.com/products/fixed-point-designer/) in MATLAB, or the [FPHDL](http://www.eda.org/fphdl/) library.
    - Bit-level split (range) and merge (concatenate)
    - RAM/ROM
    - Glue, a virtual module to represent the complex descriptions which are not directly parsed.
- Declaration and graphication of entities/blocks even without declared architecture.
- Highlighting of the code when a signal or block is selected, if the source has been previously opened.
- Bus signal type, which groups a set of actually defined ports.
- Collapse and expande nodes, buses and modules as in VisualHDL and [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
- Make/modify connections between modules/components graphically with (optional) valid connection checking as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
- Move boxes and wires graphically (multipoint paths).
- Select the location of pins as in [Active-HDL Block Diagram Editor](https://www.aldec.com/en/support/resources/multimedia/presentations/1487).
- Automatic arrangement as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
- Create a level of hierarchy (module/component/entity) with a selected group of blocks as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
- Multiple libreries for enhanced reusability.
- Adding notes and explanatory graphical elements (as a different tool subset, to aid in the documentation). 
- Compact/verbose realizations (conversion from graph to HDL).
- Configurable mouse controls and shortcuts.
- Scaling of modules, selective zoom. Besides the general zoom, increase the size of the selected component.
- Export to PNG, PDF, SVG...
- Shortcut to clean unconnected wires.
- Animate simulations (smart blocks) as in [logic-lab](http://www.neuroproductions.be/logic-lab/).
- Option and shortkey to disable the automatic tracking code/graph/hierarchy, to improve performance.
- Multiple windows of the graph, with different zoom and positions as in [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
- 3D view.
- Highlight a path, given a wire in it as in [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
- Configurable grid (optional).

***

- [Sigasi Premium Doc: Generate Block Diagrams](http://www.sigasi.com/sigasi-premium-doc) shows in a video:
    - Diagrams get updated as you write (structural level, not the architectures).
    - If a module or wire is selected, the corresponding code is highlighted.
    - No further integration between the diagram view and the code.