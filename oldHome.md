# Welcome to the **elide** wiki!

This is a shared knowledge-base to put together references about modern and feature-rich development tools for embedded logic design. The main aim is to provide a standard open-source framework so that a user can set up a base collection of modules, and further configure them to eventually achieve a fully personalized environment.

Certainly, _embedded design_ is a very wide target, so let us specify: we are willing to learn about embedded software and reconfigurable logic engineering, focusing on the adoption of good design practices and getting a big picture of the EDA industry. Taking low-cost and preferredly free or [open source platforms](http://freedomdefined.org/OSHW) as a base, the main goal is to integrate tools in order to work with embedded processors, microcontrollers and reconfigurable devices, such as CPLDs and FPGAs. Since we agree with both Nicolas Bize when he claims that "_tools are only as sharp as you decide them to be_" \[[1]\], and with Reiner Hartenstein on the need of a "_paradigm switch_" \[[2]\] \[[3]\] \[[4]\], we try to provide a framework which is modular enough so that the user can use both familiar environments/workflows and state-of-the-art solutions that better map to the target application.

The following are some of the target platforms:

- Wiring \[[5]\], Arduino \[[6]\]\[[7]\], megaAVR \[[8]\],...
- PIC \[[9]\]
- Beaglebone \[[10]\], Raspberry Pi \[[11]\], CHIP \[[12]\]
- Mojo \[[13]\], LogiFPGA \[[14]\], Spartan6 \[[15]\], \[[16]\], \[[17]\],...
- Zynq \[[18]\] \[[19]\]
- icestick \[[20]\] \[[21]\], Kéfir \[[22]\], icoBOARD \[[23]\], NandlandGoBoard \[[24]\], IceZUM Alhambra \[[25]\], iCE40 \[[26]\], ...

Consequently, some of the languages in the scope are [ASM](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#asm), [C/C++](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#cc), [Processing](https://processing.org/)/[Arduino](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#arduino), and [VHDL](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#vhdl)/[Verilog](https://en.wikipedia.org/wiki/Verilog). Nevertheless, higher level languages are also considered in the framework, such as [Golang](https://golang.org/), [Haskell](https://www.haskell.org/), [Python](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#python), [Ruby](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#ruby) and [Java](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#java).

The mainstream workflows for all of the aforementioned resources and tools are quite different, sometimes opposite. Furthermore, multiple alternatives exist for each of them. Then, the  main goal is to try multiple freely available tools and summarize the most important features that we'd like the framework to cover. On top of that, if the available features/tools are free/libre \[[27]\], resources to help installing/configuring are given. Otherwise, references to commercial tools which provide them are linked.

# References

  1. [nicolasbize.com/blog/the-best-ide-in-the-world][1]
  2. [The von Neumann syndrome and the CS education dilemma][2]
  3. [The tunnel vision syndrome: Massively delaying progress][3]
  4. [fpl.uni-kl.de/staff/hartenstein/lot/Invent_something.htm][4]
  5. [wiring.org.co][5]
  6. [arduino.cc][6]
  7. [arduinohistory.github.io][7]
  8. [atmel.com/products/microcontrollers/avr/megaavr.aspx][8]
  9. [microchip.com/pagehandler/en-us/products/picmicrocontrollers][9]
  10. [beagleboard.org][10]
  11. [raspberrypi.org][11]
  12. [kickstarter: 1598272670/chip-the-worlds-first-9-computer][12]
  13. [kickstarter: 1106670630/mojo-digital-design-for-the-hobbyist][13]
  14. [kickstarter: 1575992013/logi-fpga-development-board-for-raspberry-pi-beagl][14]
  15. [xilinx.com/products/silicon-devices/fpga/spartan-6][15]
  16. [hackaday.io/project/38-arduino-compatible-fpga-shield][16]
  17. [freerangefactory.org/site/pmwiki.php/Main/Hardware][17]
  18. [fpgadeveloper.com/2014/03/comparison-of-zynq-boards][18]
  19. [xilinx.com/products/silicon-devices/soc/zynq-7000][19]
  20. [latticesemi.com/icestick][20]
  21. [latticesemi.com/Products/DevelopmentBoardsAndKits/iCE40HX8KBreakoutBoard][21]
  22. [fpgalibre.sourceforge.net/Kefir][22]
  23. [icoboard.org/about-icoboard][23]
  24. [nandland.com/goboard][24]
  25. [github.com/FPGAwars/icezum][25]
  26. [latticesemi.com/en/Products/FPGAandCPLD/iCE40][26]
  27. [en.wikipedia.org/wiki/Gratis_versus_libre][27]

[1]: http://www.nicolasbize.com/blog/the-best-ide-in-the-world/
[2]: http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:tOudhMTPpwUC
[3]: http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:kh2fBNsKQNwC
[4]: http://www.fpl.uni-kl.de/staff/hartenstein/lot/Invent_something.htm
[5]: http://wiring.org.co/
[6]: http://www.arduino.cc/
[7]: https://arduinohistory.github.io
[8]: http://www.atmel.com/products/microcontrollers/avr/megaavr.aspx
[9]: http://www.microchip.com/pagehandler/en-us/products/picmicrocontrollers
[10]: http://beagleboard.org/
[11]: https://www.raspberrypi.org/
[12]: https://www.kickstarter.com/projects/1598272670/chip-the-worlds-first-9-computer
[13]: https://www.kickstarter.com/projects/1106670630/mojo-digital-design-for-the-hobbyist/description
[14]: https://www.kickstarter.com/projects/1575992013/logi-fpga-development-board-for-raspberry-pi-beagl/description
[15]: http://www.xilinx.com/products/silicon-devices/fpga/spartan-6.html
[16]: https://hackaday.io/project/38-arduino-compatible-fpga-shield
[17]: http://www.freerangefactory.org/site/pmwiki.php/Main/Hardware
[18]: http://www.fpgadeveloper.com/2014/03/comparison-of-zynq-boards.html
[19]: http://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html
[20]: http://www.latticesemi.com/icestick
[21]: http://www.latticesemi.com/Products/DevelopmentBoardsAndKits/iCE40HX8KBreakoutBoard.aspx
[22]: http://fpgalibre.sourceforge.net/Kefir/
[23]: http://icoboard.org/about-icoboard.html
[24]: https://www.nandland.com/goboard/introduction.html
[25]: https://github.com/FPGAwars/icezum
[26]: http://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40.aspx
[27]: http://en.wikipedia.org/wiki/Gratis_versus_libre

---

# Distribution

- @elide
- @vhdl-base
    - [GHDL](https://github.com/tgingold/ghdl): VHDL 2008/93/87 simulator.
        - [ghdlsynth-beta](https://github.com/tgingold/ghdlsynth-beta)
    - [GtkWave](http://gtkwave.sourceforge.net/): GTK+ based wave viewer for Unix, Win32, and Mac OSX which reads LXT, LXT2, VZT, FST, and GHW files as well as standard Verilog VCD/EVCD files.
- @vhdl-ext
    - [VUnit](http://vunit.github.io/): open source unit testing framework for VHDL/SystemVerilog written in Python.
    - [OSVVM](http://osvvm.org/): Open Source VHDL Verification Methodology.
    - [GitHub:UVVM](https://github.com/UVVM): Universal VHDL Verification Methodology.
    - [GitHub:potentialventures/cocotb](https://github.com/potentialventures/cocotb): Coroutine Co-simulation Test Bench library for writing VHDL and Verilog testbenches in Python.
- @verilog
    - [iverilog](http://iverilog.icarus.com/): a Verilog simulation and synthesis tool that operates as a compiler, compiling source code written in Verilog (IEEE-1364) into some target format.
    - Project Icestorm
        - [icestorm](http://www.clifford.at/icestorm/): aims at reverse engineering and documenting the bitstream format of Lattice iCE40 FPGAs and providing simple tools for analyzing and creating bitstream files.
        - [arachne-pnr](https://github.com/cseed/arachne-pnr): open source Place and Route tool for FPGAs.
        - [yosys](http://www.clifford.at/yosys/): an open source framework for Verilog RTL synthesis.
    - Required by yosys:
        - [graphviz](http://www.graphviz.org/): open source graph (network) visualization project.
        - [pypi/xdot](https://pypi.python.org/pypi/xdot): interactive viewer for Graphviz dot files.
    - [mhdlsim](https://github.com/orsonmmz/mhdlsim): combine iverilog and ghdl.