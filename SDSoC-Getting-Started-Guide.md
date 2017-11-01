# SDSoC Getting Started Guide 

## Step 1: Download and Install the tool

Goals: At the end of this stage, you should have installed the SDx tool and optionally attended training session(s).

 ### * [Register](https://www.xilinx.com/registration/create-account.html) at Xilinx.com
 ### * [Download](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/sdx-development-environments.html) and Install SDx tools

Quick Links:
* [Vivado Design Suite Installation Overview](https://www.xilinx.com/video/hardware/vivado-design-suite-installation-overview.html)
* [Register](https://www.xilinx.com/training/courses/sdsoc.html)
 for a one day Embedded C/C++ SDSoC Development Environment and Methodology training
* [Register ](https://www.xilinx.com/training/courses/advanced-sdsoc-development-environment-methodology.html)for a two day Advanced SDSoC Development Environment and Methodology training
* [Register](https://www.doulos.com/content/training/xilinx_SDSoCAdopter.php)for a three day SDSoC Adopter Class (delivered by a Xilinx Authorized Training Partner)

***

## Step 2: Decide the initial development platform

Goals: At the end of this stage, you should have picked an initial development platform and be able to learn the tool's features by running an example design on the chosen platform.

### *  Here are three choices based the type of ARM processor, FPGA resources, External Memory and Performance. Chose one of these platforms or visit [this](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#boardskits) page for other alternatives.
| Board  | ARM Processors  | FPGA Resources| External Memory  | Peak GOPS @INT8 | 
|:---:|:-------:|-------|:-------:|:------:|
| [ZC702](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc702-g.html#hardware) <br> [$895](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc702-g.html#hardware))  | Dual ARM Cortex-A9 core processors  | System Logic Cells (K): 85 <br> Memory (Mb): 4.9 <br> DSP Slices: 220 | 1 GB DDR3 Component Memory  | 571  |   
| [ZC706](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html#hardware) <br> [$2495](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html#hardware) | Dual ARM Cortex-A9 core processors  |System Logic Cells (K): 350 <br> Memory (Mb): 19.1 <br> DSP Slices: 900    | 1GB DDR3 Component Memory (PS) <br> 1GB DDR3 SODIM Memory (PL)  |  2331  |   
| [ZCU102](https://www.xilinx.com/products/boards-and-kits/ek-u1-zcu102-g.html) <br> [$2495](https://www.xilinx.com/products/boards-and-kits/ek-u1-zcu102-g.html) | Quad-core ARM® Cortex-A53 <br> Dual-core Cortex-R5 real-time processors <br> Mali-400 MP2 graphics processing unit |System Logic Cells (K): 600 <br> Memory (Mb): 32.1 <br> DSP Slices: 2520  | 4GB DDR4 64-bit SODIMM w/ ECC (PS) <br> 512MB DDR4 component (PL)  |  7857   |   


Quick Links:
* [Two techniques to accelarate software applications in hardware](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html)
* [Reconfigurable Vision Systems with reVISION](https://www.xilinx.com/video/application/revision.html)


***

## Step 3: Get Up and Running

Goals: At the end of this step, you should be able to run a few example designs on the initial development platform
### * Launch SDx tool and follow instructions in [SDSoC Environment Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_2/ug1028-sdsoc-intro-tutorial.pdf) to open an example design to get up and running

Quick Links:
* [Download](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#libraries) additional examples
* [Deep Learning for Embedded Devices Early Access Lounge](https://www.xilinx.com/member/learning_embedded.html)
* [reVISION Getting Started](http://www.wiki.xilinx.com/reVISION+Getting+Started+Guide)
* [SDSoC Environment and reVISION Stacks Community Forum](https://forums.xilinx.com/t5/SDSoC-Environment-and-reVISION/bd-p/sdsoc)
* [Libraries](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#libraries) and [OpenCV Example Designs](https://github.com/Xilinx/xfopencv)

----



