# Toolchain prefix, e.g.:  make CROSS_COMPILE=aarch64-linux-
# (Bootlin: aarch64-linux-, Debian/Ubuntu gcc-aarch64-linux-gnu: aarch64-linux-gnu-)
CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

CFLAGS  ?= -Wall -Wextra -O2
# -MMD -MP: generate .d files so objects are rebuilt when a header changes
DEPFLAGS = -MMD -MP

# Runtime search path: look for libmessage.so next to the executable.
# --enable-new-dtags emits DT_RUNPATH (overridable by LD_LIBRARY_PATH) instead of legacy DT_RPATH.
LDFLAGS += -Wl,--enable-new-dtags -Wl,-rpath,'$$ORIGIN'

LIB     := libmessage.so
APP     := hello
LIB_OBJ := message.o
APP_OBJ := main.o
DEPS    := $(LIB_OBJ:.o=.d) $(APP_OBJ:.o=.d)

.PHONY: all clean

all: $(APP) $(LIB)

# Shared library object: position-independent code
$(LIB_OBJ): message.c message.h
	$(CC) $(CFLAGS) $(DEPFLAGS) -fPIC -c $< -o $@

$(APP_OBJ): main.c message.h
	$(CC) $(CFLAGS) $(DEPFLAGS) -c $< -o $@

$(LIB): $(LIB_OBJ)
	$(CC) -shared $(LDFLAGS) -o $@ $^

# Link against libmessage.so by name (-lmessage), searched in the current dir
$(APP): $(APP_OBJ) $(LIB)
	$(CC) $(LDFLAGS) -o $@ $(APP_OBJ) -L. -lmessage

clean:
	rm -f $(APP) $(LIB) $(APP_OBJ) $(LIB_OBJ) $(DEPS)

-include $(DEPS)
