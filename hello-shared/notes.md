## Toolchain used: 
I used the Bootlin toolchain aarch64-linux-gcc downloaded from https://toolchains.bootlin.com/

## Build command:

The command you need to run in `/hello-shared` is: `make`

It will build the project and generate the `hello` and `libmessage.so` deliverables. 

Using `make clean` will deleted all the produced files so you can run make again. 

## File hello output command
It's generated and saved in `helloFileOutput.txt` when you run `make` . 

```
file hello
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
```

## File libmessage.so output command
It's generated and saved in `libmessageFileOutput.txt` when you run `make`. 

```
file libmessage.so 
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

## Runtime loader choice

**How the runtime loader finds libmessage.so:**

The executable `hello` was linked with the flag `-Wl,-rpath,'$$ORIGIN'` in the `LDFLAGS`, which embeds a runtime search path in the ELF header. This tells the dynamic linker to search for shared libraries in the same directory as the executable (`$ORIGIN`).

You can verify this with:
```
aarch64-linux-readelf -d hello | grep RPATH
```

This approach is **portable**: when you copy both `hello` and `libmessage.so` to another ARM64 Linux machine (or into any directory), they will find each other automatically without requiring:
- Absolute paths in the binary
- Environment variables like `LD_LIBRARY_PATH`
- System installation in `/usr/lib` or `/lib`

## List of dynamic dependencies for hello
```
aarch64-linux-readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

## How to Build This Project

### Prerequisites
You need the AArch64 cross-compilation toolchain installed. This project uses tools with the prefix `aarch64-linux-`.

The toolchain is available from: https://toolchains.bootlin.com/

### Option 1: Toolchain Already on System PATH 
If you have already installed the toolchain and it's available globally:

```bash
export CROSS_COMPILE=aarch64-linux-

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

Verify the toolchain is available:
```bash
which aarch64-linux-gcc
```

### Option 2: Toolchain in a Specific Location

If the toolchain is located in a known path relative to this project (as in the course structure):

```bash
export CROSS_COMPILE=aarch64-linux-
# Update this path based on where YOUR toolchain is located
export PATH="$PWD/../../aarch64--glibc--stable-2026.08-1/bin:$PATH"

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

**Important:** Replace `../../aarch64--glibc--stable-2026.08-1/bin` with the actual path where 
your Bootlin toolchain is located.


## Questions answered: 
1. **Which compiler option produces position-independent code?**
   -fPIC (Position Independent Code)

2. **Why does successfully compiling on your Linux PC not imply that the 
   resulting program can run on that PC?**
   Because it's cross-compiled for ARM64 architecture, not x86_64.

3. **Which NEEDED entry in hello records the dependency on your library?**
   Check it running aarch64-linux-readelf -d hello | grep NEEDED. 
   libmessage.so and libc.so.6

4. **Where is print_message undefined and where is it defined?**
   It is undefined in hello (main.o). It is defined in libmessage.so (message.o)
   The dynamic linker resolves this at runtime.

5. **Which library supplies the C output routine?**
   libc.so.6 (glibc). It provides printf and other C standard library functions used by message.c

6. **How will the runtime dynamic loader find libmessage.so?**
   Through the $ORIGIN-based RPATH embedded in the executable.
   You can check it viewing RPATH output from: aarch64-linux-readelf -d hello | grep RPATH