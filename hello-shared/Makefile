export PATH := $(PWD)/../../aarch64--glibc--stable-2026.08-1/bin:$(PATH)

# Toolchain prefix (override with: make CROSS_COMPILE=<prefix>)
CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc
# Compiler flags for warnings and extra checks
CFLAGS := -Wall -Wextra -MMD -MP
# Linker flags for shared library and runtime path
LDFLAGS := -L. -Wl,-rpath,'$$ORIGIN'

.PHONY: all compile clean

all: libmessage.so hello fileOutputs
compile: all

libmessage.so: message.o
	$(CC) -shared -o $@ $^

hello: main.o libmessage.so
	$(CC) -o $@ main.o $(LDFLAGS) -lmessage

main.o: main.c message.h
	$(CC) $(CFLAGS) -c -o $@ $<

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c -o $@ $<

# Create file output for the compiled binaries and shared library
fileOutputs: hello libmessage.so
	file hello > helloFileOutput.txt
	file libmessage.so > libmessageFileOutput.txt

clean:
	rm -f hello libmessage.so *.o *.d *.txt

-include *.d