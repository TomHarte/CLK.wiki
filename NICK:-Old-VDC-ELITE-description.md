_This is transcribed from a PDF with the file name as per the title_

THIS IS OLD INFORMATION BUT MAY BE OF USE.

## Introduction

The VDC (ELITE) chip is designed as the video display generator in a paged memory Z80 personal computer. The full addressing range of the computer is 4 megabytes and the top 64K is allocated to the video display (although in a minimal system it may also be used for programs and variables).

A typical system is as follows:


             A0–A13         ┌─────────────┐          D0–D7
      ┌─────────────<───────┤     Z80     ├──────<─>─────────────┐
      │          A14', A15' │             │                      │
      │        ┌─────<──────┤             │                      │
      │        │            └─────────────┘                      │
      │        │                                                 │
      │        │           ┌───────────────┐         D0–D7       │
      │        └───────>───┤ Memory paging ├──<──────────────────┤
      │           A0–A1    │ (4 8─bit reg) │                     │
      ├────────────────>───┤               │                     │
      │          A14–A21   │               │                     │
      ├────────────────<───┤               │                     │
      │                    └───────────────┘                     │
      │                                                          │
      │                    ┌───────────────┐                     │
      │          A0–A15    │     ROM       │         D0–D7       │
      ├────────────────>───┤               ├──────>──────────────┤
      │                    └───────────────┘                     │
      │                                                          │
      │                                                          │
      │                    ┌───────────────┐                     │
      │          A0–A7     │  Sound & IO   │         D0–D7       │
      ├────────────────>───┤               ├────<─>──────────────┤
      │                    └───────────────┘                     │
      │                                                          │
      │          A0–A21    ┌───────────────┐         D0–D7       │
      ├──────────────<─>───┤ Expansion Bus ├────<─>──────────────┤
      │                    └───────────────┘                     │
      │                                                          │
      │  A0–A15                                                  │
    ┌─┴───────┐                                           ┌──────┴─┐
    │ Buffers │                                           │ Buffer │
    └─┬───────┘                                           └──────┬─┘
      │  UA0–UA15                                       UD0–UD7  │
      │                                                          │
      │         ┌─────┐    ┌───────────────┐                     │
      ├─────────┤ Mux ├────┤   Video DRAM  ├───<─>───────────────┤
      │         └─────┘    └───────────────┘                     │
      │                                                          │
      │        UA0–UA15    ┌───────────────┐       UD0–UD7       │
      └──────────────<─>───┤      VDC      ├────<─>──────────────┘
                           │               │
     External video ────>──┤               ├───────>──────── 8─bit colour
                           └───────────────┘

The VDC generates a complex video display from information placed in the Video DRAM by the processor. The Z80 must load a 16-bit pointer to "line parameters" in the VDC.

Whenever the Z80 needs to access the video RAM or the VDC its clock is stretched until a "slot" is available. Note that the video display and the Z80 normally run asynchronously.

Video dynamic RAM is automatically refreshed.

In contrast to the majority of video display devices which allow the user various modes for the whole display the VDC allows many different modes in the same display frame:

* Mixed mode displays
* User definable characters from fonts of 64, 128, and 256
* 8-bit colour output (256 colours)
* 2, 4, 16, and 256 colours per line chosen from 256
* Maximum resolution (using interlace) 672 * 512
* Cell based graphics, bitmaps and characters
* Characters any height from 1 to 256 scanlines
* Choice of 256 border colours
* User defined screen width and height
* External colour input (unlimited sprites or TV camera)
* Efficient use of RAM (can work with < 1K of RAM)
* 4 colour 84 column text mode (uses pixel mode)
* Special uses of bits to increase colour options
* Phaselocked PAL

## Block Diagram

* 66 of 68 pins are used leaving 2 for TEST
* this diagram is intended as a guide to chip layout
* this pinout (or similar) seems to make internal routing easier
* presumably it is best to put GND and VCC on opposite sides
* refer to DPCH/VDC/4 for details

                   P  P  P  P  P  P  P  P  V  T  E  E  E  E  E  G  V  T
                   C  C  C  C  C  C  C  C  C  E  X  C  C  C  C  N  C  E
                   0  1  2  3  4  5  6  7  1  S  T  0  1  2  3  D  C  S
                                              T  C                    T
                   │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │
            ┌──────┼──┼──┼──┼──┼──┼──┼──┼──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──────┐
            │      └──┴──┴──┴──┴──┴──┴──┘                                    │
            │                                                                │
      UA0 ──┼─┐  ┌───────────────────┐  ┌───────────────┐  ┌──────────┐      ├── 4.433M
      UA1 ──┼─┤  │                   │  │ Shift regs    │  │ Priority │      ├── 7805
      UA2 ──┼─┤  │ Palette registers │  │ & colour mode │  │          │      ├── /BLNK
      UA3 ──┼─┤  └───────────────────┘  └───────────────┘  └──────────┘      ├── H/2
      UA4 ──┼─┤  ────────────────────────┬─────────────────────────────      ├── /BURST
      UA5 ──┼─┤  ┌──────────────────┐    │   ┌───────────────────────┐       ├── /HSYNC
      UA6 ──┼─┼──│ Char address gen │    │   │ Line data #1 & #2 etc │       ├── /VSYNC
      UA7 ──┼─┤  ├──────────────────┤    │   ├───────────────────────┴──┐    ├── /VIRQ
      UA8 ──┼─┼──│ Line data ptr #2 │    │   │ Column counter & margins │    ├── /WR
      UA9 ──┼─┤  ├──────────────────┤    │   └──────────────────────────┘    ├── /VW
      UA10 ─┼─┼──│ Line data ptr #1 │    │   ┌──────────────────────┐        ├── /VCAS
      UA11 ─┼─┤  ├──────────────────┤    │   │ 14m Ring & pixel CLK │        ├── /VRAS
      UA12 ─┼─┼──│ Refresh addr gen │    │   └──────────────────────┘        ├── /VMUX
      UA13 ─┼─┤  ├──────────────────┤    │   ┌───────────────────┐           ├── 14M
      UA14 ─┼─┼──│ Line farm ptr    │    │   │ Z80 clock stretch │           ├── /VRAM
      UA15 ─┼─┘  └──────────────────┘    │   └───────────────────┘           │
            │      ┌──┬──┬──┬──┬──┬──┬──┬┘                                   │
            │      │  │  │  │  │  │  │  │                                    │
            └──────┼──┼──┼──┼──┼──┼──┼──┼──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──────┘
                   │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │
                   U  U  U  U  U  U  U  U  /  8  D  /  /  /  /  /  P  /
                   D  D  D  D  D  D  D  D  R  M  8  M  M  R  I  P  H  A
                   0  1  2  3  4  5  6  7  E     M  1  R  F  O  H  I  C
                                           S           E  S  R  I     C
                                           E           Q  H  Q
                                           T

In the above diagram the internal bus (A-BUS), internal data bus (D-BUS) and physical colour bus (PC-BUS) are shown.

## Pinout

           ┌──────────┴──────────┐
      ──>──┤ 14M     VCC     PHI ├──>──
      ──>──┤ D8M            /PHI ├──>──
      ──>──┤ 8M            /VRAS ├──>──
      ──>──┤ /RESET        /VMUX ├──>──
      ──>──┤ /VRAM         /VCAS ├──>──
      ──>──┤ /VID            /VW ├──>──
      ──>──┤ /RFSH       /ACCESS ├──>──
      ──>──┤ /M1                 │
      ──>──┤ /MREQ               │
      ──>──┤ /IOREQ              │
      ──>──┤ /WR           /VIRQ ├──>──
           │                     │
      ─<─>─┤ UA0            UA8  ├──>──
      ─<─>─┤ UA1            UA9  ├──>──
      ─<─>─┤ UA2            UA10 ├──>──
      ─<─>─┤ UA3            UA11 ├──>──
      ─<─>─┤ UA4            UA12 ├──>──
      ─<─>─┤ UA5            UA13 ├──>──
      ─<─>─┤ UA6            UA14 ├──>──
      ─<─>─┤ UA7            UA15 ├──>──
           │                     │
      ─<─>─┤ UD0             PC0 ├──>──
      ─<─>─┤ UD1             PC1 ├──>──
      ─<─>─┤ UD2             PC2 ├──>──
      ─<─>─┤ UD3             PC3 ├──>──
      ─<─>─┤ UD4             PC4 ├──>──
      ─<─>─┤ UD5             PC5 ├──>──
      ─<─>─┤ UD6             PC6 ├──>──
      ─<─>─┤ UD7             PC7 ├──>──
           │                     │
      ──>──┤ /EXTC           VC1 ├──>──
      ──>──┤ EC0           /BLNK ├──>──
      ──>──┤ EC1             H/2 ├──>──
      ──>──┤ EC2          /BURST ├──>──
      ──>──┤ ED3          /HSYNC ├──>──
           │              /VSYNC ├──>──
      ──>──┤ 4.433M       7805Hz ├──>──
           │         GND         │
           └──────────┬──────────┘

* 2 pins spare for TEST
* 7805Hz might be released if more test pins are required

## Signal Description

| | |
|-|-|
|14M|Input. 14.3Mhz master video clock.|
|8M|Input. 8Mhz (or 12Mhz) master processor clock.|
|D8M|Input. Delayed 8Mhz (or 12Mhz).|
|/RESET|Input. Reset input from sound chip (phased to /M1).|
|/VRAM|Input. Active low if Z80 requesting access to video RAM.|
|/VIO| Input. Active low if Z80 requesting to write to VDC registers (Address 0H80–0H8F gated with /IORQ).|
|/RFSH|Input. Active low if Z80 refreshing memory.|
|/M1|Input. Active low if Z80 opcode fetch.|
|/MREQ|Input. Active low if Z80 accessing memory.|
|/IORQ|Input. Active low if Z80 accessing IO.|
|/WR|Input. Active low if Z80 writing to RAM or IO.|
|/VRAS|LSTTL output. Active low RAS strobe to video memory.|
|/VMUX|LSTTL output. MUX strobe to video RAM multiplexers.|
|/VCAS|LSTTL output. Active low CAS strobe to video memory.|
|/VW|LSTTL output. Active low write strobe of video memory.|
|/VACCESS|LSTTL output. Active low if Z80 accessing video RAM or video registers. Used to control external buffers.|
|PHI|FAST LSTTL output. Z80 clock.|
|/PHI|FAST LSTTL output. Inverted Z80 clock.|
|/VIRQ|LSTTL output. Active low if video interrupt requested.|
|UA0–UA7|LSTTL drive tri-state input/output. Low address bus. (8 lines)|
|UA8–UA15|LSTTL drive tri-state output. High address bus. (8 lines)|
|UD0–UD7|LSTTL drive tri-state input/output. Data bus. (8 lines)|
|/EXTC|Input. Active low to request external colour input.|
|EC0–EC3|Input. Active high. External colour input. (4 lines)|
|PC0–PC7|LSTTL output. 8-bit colour output. (8 lines)|
|/HSYNC|LSTTL output. Active low horizontal sync.|
|/VSYNC|LSTTL output. Active low vertical sync.|
|/BURST|LSTTL output. Active low colour burst strobe.|
|/VC1|LSTTL output. General purpose output. (Used for colour kill.)|
|/BLNK|LSTTL output. Active low for video blanking.|
|H/2|LSTTL output. Used by PAL modulator.|
|VCC|Power input at 5V.|
|GND|Ground connection.|
|4.433M|LSTTL output. Divided by 4*72*2 to give 7805Hz.|
|7805|LSTTL output. ???|

## External Timing

Timings related to 14M clock.

                  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐
      14M          └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─
                   ┌─────────────────────────────────────────────────────────────
      /RESET      ─┘

      T states from reset (mod 16)
                  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─
                   └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘
                  0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15   0

Ideal dynamic RAM timing signals with no Z80 access.

      UA0–UA15    XXXX<--  stable  -->XXXX<--  stable  -->XXXXXXXXXXXXXXXXXXXXXXXX
      UD0–UD7     XXXXXXXXXXXXXXXXXX<IN>XXXXXXXXXXXXXXXX<IN>XXXXXXXXXXXXXXXXXXXXXX

                  ───────┐           ┌───────┐           ┌─────────────────────
      /VRAS              └───────────┘       └───────────┘
                  ─────────┐           ┌───────┐           ┌───────────────────
      /VMUX                └───────────┘       └───────────┘
                  ───────────┐       ┌───────────┐       ┌─────────────────────
      /VCAS                  └───────┘           └───────┘
                  ─────────────────────────────────────────────────────────────
      /ACCESS
                  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─
                   └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘
                  0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15   0

_Transcribers note: my reading of the above is that it is intended to show:_
_* /VRAS going active on the leading edges of cycles 2 and 7, inactive on the leading edges of cycles 5 and 10;_
_* /VMUX going active and inactive half a cycle after /VRAS;_
_* /VCAS going active a cycle laster than /VRAS but inactive simultaneously with it;_
_* UAx being stable from the leading edge of cycle 1 until the leading edge of cycle 5, and again from the leading edge of cycle 6 until the leading edge of cycle 10;_
_* UDx being sampled around the leading edge of cycle 5 and the leading edge of cycle 10; and_
_* /ACCESS is inactive for the entire period._

Ideal dynamic RAM timing signals with Z80 access for video write.

      UA0–UA15    XXXX<--  stable  -->XXXX<--  stable  -->X<- supplied by Z80 ->XXX
      UD0–UD7     XXXXXXXXXXXXXXXXXX<IN>XXXXXXXXXXXXXXXX<IN>X<-supplied by Z80->XXX

                  ───────┐           ┌───────┐           ┌───────┐               ┌─
      /VRAS              └───────────┘       └───────────┘       └───────────────┘  
                  ─────────┐           ┌───────┐           ┌───────┐
      /VMUX                └───────────┘       └───────────┘       └───────────────
                  ───────────┐       ┌───────────┐       ┌───────────┐           ┌─
      /VCAS                  └───────┘           └───────┘           └───────────┘
                  ───────────────────────────────────────┐                       ┌─
      /VW                                                └───────────────────────┘
                  ───────────────────────────────────────┐                       ┌─
      /ACCESS                                            └───────────────────────┘
                  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─
                   └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘
                  0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15   0

_Transcribers note: i.e. activity is the same as before up until the leading edge of cycle 10, but now:_
_* /VRAS, /VMUX and /VCAS signal an extra video address from the leading edge of cycle 12;_
_* /VW now signals a write from the leading edge of cycle 10 until the end of the 16-cycle window;_
_* /ACCESS signals for the same period as /VW; and_
_* UAx and UDx are passed through from/to the Z80._

Physical colour output.

      Pixel data stable
      (2c mode)   <──><──><──><──><──><──><──><──><──><──><──><──><──><──><──><──>
      (4c mode)   <──────><──────><──────><──────><──────><──────><──────><──────>
      (16c mode)  <──────────────><──────────────><──────────────><──────────────>
      (256c mode) <──────────────────────────────><──────────────────────────────>
                  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─
                   └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘
                  0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15   0

16 t-states make up a memory cycle — an M-cycle. There are 57 M-cycles (or 912 t-states) in a scanline.

            ┌┬┬┬┬┬┬┬──────────────────────────────────────────────────┬┬┐
            01234567                                               54 ┘││
                                                                   55 ─┘│
                                                                   56 ──┘
            <──────>         <────── display data ────────────>        <─>
            line params                                           refresh address

            <───────────────────────── a scanline ──────────────────────>
               ┌─────────────────────────────────────────────────────────
     /HSYNC ───┘
            ─────┐   ┌───────────────────────────────────────────────────
     /BURST      └───┘

            (can start and stop on any M-cycle) i.e.:
            ───────────────────────────┐                       ┌─────────
     /VSYNC                            └───────────────────────┘
            ┐   
     /VIRQ  └────────────────────────────────────────────────────────────

Allowable departure from ideal spec (in nS):
|Name|Transition|Min delay|Max delay|Remarks|
|--|--|--|--|--|
|/VRAS|+- -+|10 10|30 30||
|/VMUX|+- -+|10 10|30 30||
|/VCAS|+- -+|10 10|30 30||
|/VW|+- -+|10 10|30 30||
|/ACCESS|+- -+|10 10|30 30||
|VRES|-+|-70|70|Apply feedback to FF|
|RC0–RC7|-+ +-|10 10|40 40|Want consistency here|
|I.HVID (???)|+- -+|-70 -70|70 70|Apply feedback to FF|
|EC0–EC3|-+ +-|-70 70|70 70|Apply feedback to FF|
|/EXTC|-+ +-|-70 70|70 70|Apply feedback to FF|
|/HSYNC|-+ +-|0 0|400 400||
|/BURST|-+ +-|0 0|400 400||
|/VSYNC|-+ +-|0 0|400 400||
|/VIRQ|+- -+|0 0|400 400||

Other timings are highly conditional on previous inputs and do not lend themselves to expression in the above format. Generally they involve asynchronous signals which are associated with flipflops with feedback. It does not matter which clock transition the changes are clocked in on... only that no indeterminate states are generated i.e.: use feedback.

## Device Operation

There are two master clock inputs. The 14M signal determines the timing of the video display and the 8M signal the clock of the Z80. The two clocks run asynchronously.

The 14M signal is not exactly 14Mhz. It is the pixel dot rate in the highest resolution display modes and allows for a horizontal resolution of 672 pixels. The line period is obtained by dividing the master clock by 912. (A line period consists of 57 memory cycles of 16 master clock periods.)

The 8M signal may be 12Mhz in some machines. It is twice the clock rate of the Z80 and is used to toggle a flip flop which generates the Z80 phi signal. i.e.: 8Mhz for a 4Mhz Z80A and 12Mhz for a 6Mhz Z80B. Clock stretch is achieved by inhibiting this toggle action.

For an NTSC (American) display the master clock is chosen to be four times the colour subcarrier i.e.: 14.318Mhz (3.58Mhz *4) which gives a line period of 63.7µs.

A PAL (UK and German) display has a line period of 64µs which would suggest a master clock of 14.25Mhz. In fact unless this was phaselocked to the 4.433Mhz colour subcarrier a modulated display would show shifting "combing" which greatly degrades display appearance.

There are two possibilities:
1. The 4.433Mhz is divided by 568 to form a 7805Hz square wave which is used with H/2 to phaselock the master video clock to 14.2375Mhz. This gives a line period of 64.03µs (???).
2. A 0.89Mhz output is provided which can be used to kick a 4.433Mhz PAL crystel at 1/5th its frequency. In this case the 14M clock is 14.183Mhz and the line period is 63.23µs which would give 280ns chrominance resolution error in a PAL-D receiver.

The SECAM (French) display will probably use a 14.25Mhz master clock though it may prove rather cheaper to use 14.101Mhz.

In the following description timings relate to the NTSC machine with a Z80A processor running at 4Mhz.

The VGC controls Z80 accesses of the SLOW or VIDEO address and data buses. Access of video memory occurs in cycles of 16 master clock periods. There are 57 such cycles in a video scanline and each cycle lasts for 16 master video clock periods. In a memory cycle there are three distinct memory processes. The first two 'slots' are used by the VDC to read data in the video RAM while the last slot may be requested by the Z80 to read from or write to the video RAM (/VRAM) or to write to the VDC registers (/VIO).

     14.318Mhz ┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐┌┐
               ┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└┘└
               <───5────><───5────><────6─────>
                 /VDC1     /VDC2      /Z80
               <──349nS─><──349nS─><───419nS──>

               <────────── 11173nS  ──────────>
                        memory cycle

In one memory cycle the VDC reads 2 bytes of data from the video RAM and simultaneously clocks out 16, 8, 4, or 2 pixels of previously loaded data to the video display (the number of pixels depends on the display mode).

The Z80 running speed is slowed when it tries to access the video RAM or VDC as it has to wait until a slot is available. In practice the slowing should be about 60% when accessing the video RAM.

It can be assumed that the VIDEO address bus is stable some 50nS after the start of a slot and that the data is read at the end of the slot. Precise hold times for data read are undefined as yet but should be of the order of 20nS.

The hardware generates a /HSYNC pulse of 4.47µS duration every 63.7µs. A colour burst strobe /BURST of 4.47µs (for PAL) is generated 2.23µs after the rising edge of /HSYNC output. /BURST is inhibited in the VSYNC video mode. Note that the /VSYNC output is controlled by the data stored in RAM (see below).

The 16 VDC slots after the beginning of the /HSYNC pulse are used by the VDC to load up 16 registers in the VDC from the LINE PARAMETER table. The last 6 VDC slots in a scanline are used by the VDC to refresh the video RAM. The other VDC slots may be used by the VDC to access display data in RAM.