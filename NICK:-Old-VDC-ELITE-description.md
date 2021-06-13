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