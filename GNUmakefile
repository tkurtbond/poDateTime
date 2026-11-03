# GNUmakefile - poDateTime: the library and its tests (design 12.1-12.3).
#
# `make` builds the library podatetime under both size models in build/;
# `make check` builds each test program on the library under both and
# compares its output with test/<Test>.expected. `make vax` builds podatetime and vmsinstants
# for vax-dec-vms under both, as MACRO-32 for VMS to assemble, in
# build/vax/vax-dec-vms/<model>/, laid out as the kit's [.LIB.POC] is
# (design 12.2).
#
# `make install` installs podatetime under both models, with and without
# debug information, in $(POCLIBDIR), ~/.local/lib/poc by default (poc puts
# each in <triple>/<variant>/ there), where other repos' poc makefiles find
# it with -library-path. `make install-vax` adds the VAX's podatetime and
# vmsinstants there; it is separate because poc's VAX target is packaged on
# its own on some systems. `make uninstall` removes what they wrote.

POC ?= poc
PREFIX ?= $(HOME)/.local
POCLIBDIR ?= $(PREFIX)/lib/poc
BUILD := build

# An installed library on POC_LIBRARY_PATH would be taken in place of this
# checkout's source, or would stop the build if another poc wrote it.
unexport POC_LIBRARY_PATH

LIBMODS := TimePlatform Durations Instants Calendar TimeZones Clocks TimeStrings
MODELS := O2 OC
VARIANTS := $(MODELS) $(addsuffix -g,$(MODELS))
# a dependency only: poc compiles TimePlatform.c beside TimePlatform.Mod itself
SRCS := src/llvm/TimePlatform.Mod $(wildcard src/*.Mod)
C_SRCS := src/llvm/TimePlatform.c
TEST_SRCS := test/TimeTests.Mod test/llvm/ZoneFiles.Mod test/llvm/RealFormat.Mod $(wildcard test/data/*.Mod) $(shell find test/data/zoneinfo -type f)
TESTS := DurationsTest InstantsTest CalendarTest ClocksTest TimeStringsTest TimeZonesTest PatternsTest
IMPORTS := -import-path test -import-path test/llvm -import-path test/data
ZONEINFO := $(CURDIR)/test/data/zoneinfo

.PHONY: all check check-o2 check-oc vax install install-vax uninstall clean data zone-files \
  FORCE
.SECONDEXPANSION:

all: $(MODELS:%=$(BUILD)/%/stamp)

# $(call variant-flags,<variant>) gives poc's flags for a variant: O2-g gives
# -O2 -g.
variant-flags = -$(firstword $(subst -, ,$(1))) $(if $(filter %-g,$(1)),-g)

# what poc -version says, rewritten only when it changes, so that every
# stamp below depends on the compiler: a library records the poc that
# built it, and another poc refuses it
POC_STAMP := $(BUILD)/poc-version

$(POC_STAMP): FORCE
	@mkdir -p $(BUILD)
	@$(POC) -version > $@.new
	@if cmp -s $@.new $@; then rm -f $@.new; else mv $@.new $@; fi

$(BUILD)/%/stamp: $(SRCS) $(C_SRCS) $(POC_STAMP)
	mkdir -p $(BUILD)/$*
	$(POC) $(call variant-flags,$*) -output-dir $(BUILD)/$* -library podatetime $(SRCS)
	touch $@

# the VAX's: TimePlatform for VMS reads EXE$GL_ABSTIM_TICS, which SYS.STB
# defines (Q8), and VmsInstants is a library of its own, which needs VMSLIB
# (Q23)
VAX_SRCS := src/vax/TimePlatform.Mod $(wildcard src/*.Mod)

VAX_LIB := $(BUILD)/vax/vax-dec-vms

vax: $(VAX_LIB)/O2/vmsinstants.stamp $(VAX_LIB)/OC/vmsinstants.stamp
.SECONDARY: $(VAX_LIB)/O2/podatetime.stamp $(VAX_LIB)/OC/podatetime.stamp

$(VAX_LIB)/%/podatetime.stamp: $(VAX_SRCS) $(POC_STAMP)
	$(POC) -target vax-dec-vms -$* -output-dir $(BUILD)/vax -library podatetime \
	  -link 'SYS$$SYSTEM:SYS.STB/SELECTIVE_SEARCH' $(VAX_SRCS)
	touch $@

$(VAX_LIB)/%/vmsinstants.stamp: src/vax/VmsInstants.Mod $(VAX_LIB)/%/podatetime.stamp
	$(POC) -target vax-dec-vms -$* -output-dir $(BUILD)/vax -library-path $(BUILD)/vax \
	  -library vmsinstants src/vax/VmsInstants.Mod
	touch $@

check: check-o2 check-oc

check-o2: $(TESTS:%=$(BUILD)/O2/%.passed)
check-oc: $(TESTS:%=$(BUILD)/OC/%.passed)

# $* is <model>/<Test>. The test is built on the library, so it tests what
# make install installs.
$(BUILD)/%.passed: $(BUILD)/$$(dir $$*)stamp $(TEST_SRCS) test/$$(notdir $$*).Mod test/$$(notdir $$*).expected \
  $(POC_STAMP)
	mkdir -p $(BUILD)/$(dir $*)
	$(POC) -$(patsubst %/,%,$(dir $*)) -library-path $(BUILD)/$(dir $*) -output-dir $(BUILD)/$(dir $*) $(IMPORTS) \
	  -o $(BUILD)/$* test/$(notdir $*).Mod
	$(RUN_ENV) $(BUILD)/$* > $(BUILD)/$*.out
	diff -u test/$(notdir $*).expected $(BUILD)/$*.out
	touch $@

# Named reads the slim files, and the C library the fat America/New_York
$(BUILD)/O2/TimeZonesTest.passed $(BUILD)/OC/TimeZonesTest.passed: \
  RUN_ENV = TZ=$(ZONEINFO)/fat/America/New_York TZDIR=$(ZONEINFO)/slim

# the reference tables, which need Python; they are checked in, so that
# the tests do not
data:
	python3 -I tools/calendar-data.py > test/data/CalendarData.Mod
	python3 -I tools/instants-data.py > test/data/InstantsData.Mod
	python3 -I tools/strings-data.py > test/data/StringsData.Mod
	python3 -I tools/zones-data.py > test/data/ZonesData.Mod
	python3 -I tools/patterns-data.py > test/data/PatternsData.Mod
	python3 -I tools/zone-files-data.py > test/data/ZoneFilesData.Mod

# the TZif files the zone tables are made from, from the system's tzdata.zi
zone-files:
	python3 -I tools/zone-files.py

# poc -install-library copies only what a program needs: for LLVM the
# archive, the shared object, the manifest and each module's .sym and
# .owner; for the VAX the manifest, the build and setup procedures and each
# module's .mar, .sym and .owner. A library records the poc that built it,
# and another poc refuses it: install again after upgrading poc.
define newline


endef

install: $(VARIANTS:%=$(BUILD)/%/stamp)
	$(foreach v,$(VARIANTS),$(POC) $(call variant-flags,$(v)) -library-path $(BUILD)/$(v) \
	  -output-dir $(POCLIBDIR) -install-library podatetime$(newline))

install-vax: vax
	for m in $(MODELS); do \
	  $(POC) -target vax-dec-vms -$$m -library-path $(BUILD)/vax -output-dir $(POCLIBDIR) \
	    -install-library podatetime && \
	  $(POC) -target vax-dec-vms -$$m -library-path $(BUILD)/vax -output-dir $(POCLIBDIR) \
	    -install-library vmsinstants || exit 1; \
	done

# Remove what install and install-vax wrote, and only that: other
# libraries' files stay, and a directory goes only when nothing is left in
# it. The triple is poc's target.
INSTALLED_FILES := podatetime.library libpodatetime.a libpodatetime.so libpodatetime.so.0.0 \
  $(foreach x,$(LIBMODS),$(x).sym $(x).owner)
INSTALLED_VAX_FILES := podatetime.library podatetime_build.com podatetime_setup.com \
  vmsinstants.library vmsinstants_build.com vmsinstants_setup.com \
  $(foreach x,$(LIBMODS) VmsInstants,$(x).mar $(x).sym $(x).owner)

uninstall:
	@triple=$$($(POC) -version | sed -n 's/^target \([^ ]*\).*/\1/p'); \
	if [ -z "$$triple" ]; then echo "uninstall: cannot get the target from $(POC) -version" >&2; exit 1; fi; \
	for v in $(VARIANTS); do \
	  dir=$(POCLIBDIR)/$$triple/$$v; \
	  if [ -d "$$dir" ]; then \
	    echo "cd $$dir && rm -f $(INSTALLED_FILES)"; \
	    (cd "$$dir" && rm -f $(INSTALLED_FILES)) || exit 1; \
	    rmdir "$$dir" 2>/dev/null || :; \
	  fi; \
	done; \
	for m in $(MODELS); do \
	  dir=$(POCLIBDIR)/vax-dec-vms/$$m; \
	  if [ -d "$$dir" ]; then \
	    echo "cd $$dir && rm -f $(INSTALLED_VAX_FILES)"; \
	    (cd "$$dir" && rm -f $(INSTALLED_VAX_FILES)) || exit 1; \
	    rmdir "$$dir" 2>/dev/null || :; \
	  fi; \
	done; \
	rmdir $(POCLIBDIR)/$$triple $(POCLIBDIR)/vax-dec-vms 2>/dev/null || :; \
	rmdir $(POCLIBDIR) 2>/dev/null || :

clean:
	rm -rf $(BUILD)
