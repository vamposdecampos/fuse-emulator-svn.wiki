The ITCI "CoBra" (Computer Brasov).

# Background
The CoBra is a Sinclair Spectrum clone, with several additions.
[TODO: elaborate]

See also: http://www.homecomputer.de/pages/easteurope_ro.html#cobra


# FUSE requirements
* memory paging during RFSH using bit 7 of the R register
* i8255 (might get away without a full implementation) 
* Z80-CTC
 * with vectored interrupts
 * with level-triggerred interrupts
 * with option to disable and/or tweak ordinary frame interrupts
* uPD FDC
 * interrupt output
 * support for Terminal Count input (controlled via Z80 CTC, based on interrupt count)
 * write command with SK bit set (0x25)
* "CP/M 80-column" display mode (extra pixels painted over the border area)
* extra row of keys using bit 5 of input port (CTRL, NO SCR, LF, ESC, F1, F2, F3, F4)
* snapshots