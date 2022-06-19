Welcome to the wiki!

# Requirements:

## Shall have:
- [x] RP2040 with dedicated Flash (>= 2MB): 4 MB selected
- [x] ICE40UP5K FPGA with dedicated flash (>= 2MB): 4MB selected
- [x] Micro USB connector or USBC: Micro USB
- [x] FPGA programming from the RP2040
- [x] TBD additional lines from the RP2040 to the FPGA for misc data transfer: using 8 wires for this.
- [x] RP2040 can program FPGA flash (Flash boot) as well as FPGA directly (SRAM mode)
- [ ] RP2040 exposes Flash as a flash drive for drag-drop programming of the FPGA
- [x] Reset button to the RP2040
- [x] Dedicated pushbutton for RP2040 and FPGA
- [x] Dedicated LED for RP2040 (3 color?), 3 color LED for FPGA
- [x] Clean 12MHz clock: RP2040 supplies a clock to the FPGA using GPIO_0

## Should have:
- [x] All FPGA pins brought out to headers: Done
- [x] All RP2040 pins brought out to headers: Most pins are brought out.
- [x] As many pins on PMOD ports as possible: We have 3 dual-PMOD (FPGA) and 1 dual PMOD (PICO)

## May have
???