![](https://raw.githubusercontent.com/FPGAwars/iceSRegs/main/wiki/Logo/iceSReg-collection-github.png)

# Contents

* [Introduction](#introduction)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Downloads](#quick-download)  
* [Shift Registers](#shift-registers)  
  * [Shift Right registers SR](#shift-right-registers-sr)  
    * [System Shift right registers](#system-shift-right-registers-sys-sr)  


# Introduction

In this collection you will find **Shift Registers**. Use these blocks in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/)

![](https://github.com/FPGAwars/iceSRegs/blob/main/wiki/images/intro-01.png)  

# Installation in Icestudio  

Find **information about collections** and **how to install** them on this link: [Installing the iceK collection in Icestudio](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio). It was written for the iceK collection as an example. Use the repo of the iceFF collection instead

### Quick Download:

* Download the **ZIP file** from the latest release (TODO)
* ...or get the ZIP file with the **latest changes** from the main branch: iceRegs.zip (TODO)

# Shift Registers

The Shift Registers behave like normal registers: They **store** N-bits of information during a **period of time**. The data stored (N bits) can be shifted one bit to the right or to the left. There are many flavours:

* **Shift to the right**, **Shift to the left** and **Shift to the left/right** (l/r input)
* **System Shift Registers** and **standard shift registers** (shift input)
* With or without **load** input. These register can load a value and shift it to the left or to the right
* with or without **reset input**. The reset input stores the default/init value

# Shift Right registers (SR)

The **SR register** shifts its value one bit to the **right**. All the flavours have an arrow pointing to the right at the top. In this figure the 8 flavours for the **2-bits Shift Right register** are shown:

![](https://github.com/FPGAwars/iceSRegs/blob/main/wiki/images/SR-01.png)  

## System Shift Right Registers (Sys-SR)

The **system shift right register** (Sys-SR) shifts its N-bits value one bit to the **right** on **every clock cycle**. Therefore, this component is all the time Shifting to the right, at the system clock frecuency (very fast)

![](https://github.com/FPGAwars/iceSRegs/blob/main/wiki/images/Sys-SR-01.png)

The Most significant bit (MSb) is read from the **si** (serial input) signal and the Least significant bit (lsb) is output to the **so** pin. The top blue arrow indicates the direction of the shift: to the right

TODO


-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
