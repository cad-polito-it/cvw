# Course configuration (bin/run_cvw.py configs); -march follows its extensions.
CONFIG ?= syn_polito_rv32e
MARCH := $(shell python3 ../bin/run_cvw.py march --config $(CONFIG))
ifeq ($(strip $(MARCH)),)
$(error Unknown or unsupported configuration $(CONFIG))
endif
# RISC-V GCC with the rv32i/ilp32 multilib. Override with CROSS_COMPILE=<prefix>.
# Otherwise bin/run_cvw.py toolchain: the first installed course toolchain, then PATH.
CROSS_COMPILE ?= $(shell python3 ../bin/run_cvw.py toolchain)
MAIN ?= main.S
PROGRAM = sbst
SOURCES = crt0.S vectors.S sbst_boot.S $(MAIN)
CFLAGS = -march=$(MARCH) -mabi=ilp32 -mcmodel=medany -msmall-data-limit=0 \
	-O0 -g -ffreestanding -fno-builtin -fno-pic -fno-stack-protector
LDFLAGS = -nostdlib -nostartfiles -static -Wl,--build-id=none -Wl,--no-relax \
	-Wl,-Map=$(PROGRAM).map -T link.ld

.PHONY: all clean FORCE
all: $(PROGRAM).hex $(PROGRAM).objdump $(PROGRAM).sections $(PROGRAM).symbols
	python3 ../bin/run_cvw.py stamp --main "$(MAIN)" --config $(CONFIG)

# Always relink this tiny program so switching MAIN or toolchain cannot reuse
# an ELF built with different options. No libc or toolchain startup is linked.
$(PROGRAM).elf: $(SOURCES) link.ld Makefile FORCE
	$(CROSS_COMPILE)gcc $(CFLAGS) $(LDFLAGS) $(SOURCES) -o $@

# The testbench indexes a byte array from zero. Only the memory image is
# rebased; ELF symbols, map and disassembly retain real CPU addresses.
$(PROGRAM).hex: $(PROGRAM).elf
	$(CROSS_COMPILE)objcopy -O verilog --verilog-data-width=1 \
		--change-addresses=-0x80000000 \
		-j .init -j .vectors -j .text -j .rodata -j .TEST_RODATA \
		-j .tohost -j .TEST_DATA -j .data $< $@

$(PROGRAM).objdump: $(PROGRAM).elf
	$(CROSS_COMPILE)objdump -d -S $< > $@

$(PROGRAM).sections: $(PROGRAM).elf
	$(CROSS_COMPILE)readelf -W -S $< > $@

$(PROGRAM).symbols: $(PROGRAM).elf
	$(CROSS_COMPILE)readelf -W -s $< > $@

clean:
	rm -f $(PROGRAM).elf $(PROGRAM).hex $(PROGRAM).map $(PROGRAM).objdump \
		$(PROGRAM).sections $(PROGRAM).symbols $(PROGRAM).build.json
