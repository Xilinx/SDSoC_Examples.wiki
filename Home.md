# SDSoC Getting Started

## Step 1: Download and Install the tool

Goals: At the end of this stage, you should have installed the SDx tool and optionally attended training session(s).

### * [Register ](https://www.xilinx.com/registration/create-account.html)at Xilinx.com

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

Here are three choices based the type of ARM processor, FPGA resources, External Memory, IO interfaces, Performance, Accessories for reVISION and Price. Chose one of these platforms or visit [this](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#boardskits) page for other alternatives.

| Board| ARM Processors|FPGA Resources |  External Memory |  IO Interfaces | Peak GOPS @INT8 |  reVISION Accessories    |
------------------------------------------------------------------------------------------------------------------------
| ### * [ZC702](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc702-g.html#hardware)  | * Dual ARM Cortex-A9 core processors  | * System Logic Cells (K): 85
* Memory (Mb): 4.9
* DSP Slices: 220| • DDR3 Component Memory 1GB
•16MB Quad SPI Flash
•1KB IIC EEPROM
 | •Gigabit Ethernet GMII, RGMII and SGMII
•USB OTG 1 (PS) - Host USB
•1 CAN with Wake on CAN (PS)
•USB UART (PS)
•HDMI Video Out
•XADC Header
 |  571  | [FMC-HDMI-CAM FMC module](https://www.avnet.com/shop/us/p/kits-and-tools/development-kits/avnet-engineering-services/aes-fmc-hdmi-cam-g-3074457345628965509/) ($250) provides
•HDMI In
•HDMI Out
•Optional camera modules:•[ON Semiconductor PYTHON-1300-COLOR Camera ](https://www.avnet.com/shop/us/p/kits-and-tools/development-kits/avnet-engineering-services/aes-cam-on-p1300c-g-3074457345628965500/)($499)  |
| ### * [ZC706](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html#hardware)  | * Dual ARM Cortex-A9 core processors | * System Logic Cells (K): 350
* Memory (Mb): 19.1
* DSP Slices: 900  |  * DDR3 Component Memory 1GB (PS)
* DDR3 SODIM Memory 1GB (PL)
* 2X16MB Quad SPI Flash
* 1KB IIC EEPROM | •PCIe Gen2x4
* SFP+ and SMA Pairs
* GigE RGMII Ethernet (PS)
* USB OTG 1 (PS) - Host USB
* 1 CAN with Wake on CAN (PS)
* USB UART (PS)
* HDMI Video  | 2331  | [FMC-HDMI-CAM FMC module](https://www.avnet.com/shop/us/p/kits-and-tools/development-kits/avnet-engineering-services/aes-fmc-hdmi-cam-g-3074457345628965509/) ($250) provides
•HDMI In
•HDMI Out
•Optional camera modules:•[ON Semiconductor PYTHON-1300-COLOR Camera ](https://www.avnet.com/shop/us/p/kits-and-tools/development-kits/avnet-engineering-services/aes-cam-on-p1300c-g-3074457345628965500/)($499)  |
| ### * [ZCU102](https://www.xilinx.com/products/boards-and-kits/ek-u1-zcu102-g.html)| * Quad-core ARM® Cortex-A53
* Dual-core Cortex-R5 real-time processors
* Mali-400 MP2 graphics processing unit    | * System Logic Cells (K): 600
* Memory (Mb): 32.1
* DSP Slices: 2520 | •PS 4GB DDR4 64-bit SODIMM w/ ECC
•PL 512MB DDR4 component memory at 1200MHz
•8KB IIC EEPROM
•Dual 64MB Quad SPI flash
•SD card slot |•HDMI video input and output
•VESA DisplayPort
•USB2/3 (MIO ULPI and 1 GTR) | 7851  | [Sony IMX274 MIPI Interface 4K camera module ](http://shop.leopardimaging.com/product.sc?productId=267&categoryId=32)$(299) 

[ZED Stereo Camera USB3 interface ](https://zedstore.stereolabs.com/products/zed)($499)
  |

Quick Links:
* [Two techniques to accelarate software applications in hardware](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html)
* [Reconfigurable Vision Systems with reVISION](https://www.xilinx.com/video/application/revision.html)


***

## Step 3: Get Up and Running

Goals: At the end of this step, you should be able to run a few example designs on the initial development platform
* ### Launch SDx tool and follow instructions in SDSoC Environment Tutorial to open an example design to get up and running

Quick Links:
* [Download](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#libraries) additional examples
* [Deep Learning for Embedded Devices Early Access Lounge](https://www.xilinx.com/member/learning_embedded.html)
* [reVISION Getting Started](http://www.wiki.xilinx.com/reVISION+Getting+Started+Guide)
* [SDSoC Environment and reVISION Stacks Community Forum](https://forums.xilinx.com/t5/SDSoC-Environment-and-reVISION/bd-p/sdsoc)
* [Libraries](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html#libraries) and [OpenCV Example Designs](https://github.com/Xilinx/xfopencv)

***
