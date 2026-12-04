# Variable to set the compiler
CC := gcc
# Compiler flags for warnings and extra checks
CFLAGS := -Wall -Wextra
# Linker flags for shared library and runtime path
LDFLAGS := -L. -Wl,-rpath,'$$ORIGIN'

.PHONY: all compile clean

all: libmessage.so hello
compile: all

libmessage.so: message.c
	$(CC) $(CFLAGS) -shared -fPIC -o libmessage.so message.c

hello: main.c libmessage.so
	$(CC) $(CFLAGS) -o hello main.c $(LDFLAGS) -lmessage

clean:
	rm -f hello libmessage.so