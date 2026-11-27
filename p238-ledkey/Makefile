KDIR ?= /lib/modules/$(shell uname -r)/build

.PHONY: all
all:
	@test -n "$(MODULE_DIR)" || { echo 'Set MODULE_DIR to the directory containing the final driver and Kbuild.' >&2; exit 2; }
	$(MAKE) -C "$(KDIR)" M="$(abspath $(MODULE_DIR))" modules
