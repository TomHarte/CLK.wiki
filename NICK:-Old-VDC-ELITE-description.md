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
