The Apple IIgs has a 24-bit address space, which is conventionally broken down into 256 banks of 64kb.

# Banks $F0–$FF: ROM

The final 16 banks are set aside for up to one megabyte of ROM; the built-in ROMs for the IIgs were initially 128kb and later 256kb in size and in both cases they appear at the end of the ROM area.

ROM access is always 'fast' — access windows are five cycles of the 14Mhz clock.

# Banks $E0 and $E1: Mega II RAM

Banks $E0 and $E1 access RAM via the IIe-emulating Mega II chip. Bank $E0 contains main RAM and bank $E1 contains auxiliary RAM. These areas are not subject to any further paging or other rearrangement. The video buffer always natively lives in this area.

Both reads and writes are performed via the Mega II so are 'slow' — access windows are usually fourteen cycles of the 14Mhz clock though every 64th is stretched to sixteen cycles as per the original hardware to ensure that IIe-style video remains in phase with the colour subcarrier.

# Banks $00–$7f: Fast RAM

Banks $02–$7f contain regular system RAM and are not subject to paging or other rearrangement.

RAM access is 'fast' — windows are five cycles of the 14Mhz clock — but one window is lost after every XX to memory refresh.

# Primarily banks $01 and $02: Some ROM, Fast RAM and Shadowing

The first 128kb of fast RAM occupies banks $01 and $02. The IIgs supports two additional features in those banks:

* shadowing, in which banks $01 and $02 act as a write-through cache for parts of banks $E0 and $E1; which parts and how they're mapped varies but is designed to mimic the main/auxiliary selections available on a IIe; and
* mirroring the final part of ROM into the top of bank $00, also to mimic the memory map of a IIe.

As an additional caveat, the 65816's VPL (i.e. vector pull) signal may be used to select ROM rather than RAM.

Shadowing is permitted or inhibited in ranges using the shadow register at $c035; anywhere it is disabled by writing a 1 to the corresponding bit no shadowing occurs, otherwise:

* if bit 6 is clear, the region from $C000 onwards acts as a cache for the equivalent area on a IIe, subject to the proviso that vector pulls always go to ROM even if the IIe-esque softswitches have selected RAM;
* bit 5 inhibits text page 2 and auxiliary text page 2, i.e. the region $0800–$0DFF in both banks;
* bit 4 inhibits auxiliary high-res graphics pages 1 and 2; setting it to 1 overrides bits 0–3;
* bit 3 inhibits super high-resolution graphics, i.e. $2000–$BFFF;
* bit 2 inhibits page 2 high-resolution graphics, i.e. the region from $4000–$5FFF;
* bit 1 inhibits page 1 high-resolution graphics, i.e. the region from $2000–$3FFF; and
* bit 0 inhibits text page 1, i.e. $0400–$07FF.

The speed register at $c036 also has a bank shadowing control bit; if bit 4 is set to 1 then shadowing will apply in all banks. Otherwise it will apply in $01 and $02 only.