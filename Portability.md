# Introduction

Porting SuperGameHerm is designed to be a simple and pain-free process. SuperGameHerm uses standard C11 throughout, which is unfortunately not supported everywhere yet. GCC versions greater than or equal to 4.5 and clang versions greater than or equal to 3.1 have no trouble coping. Some portability shims are in place for MSVC, also.

## Steps involved

If your platform uses GCC or clang, odds are very good that all you have to do is create a relevant frontend for your platform. If it's a Unix-like platform, one of the existing platforms may already work for you, obviating the need to port anything

## Compilers only supporting C99

Unfortunately, due to the dearth of C11 compilers, we are unable to use many nifty C11 features, such as generics. Worse, many standard library functions added aren't implemented yet, so we can't use those either. This is pretty lame, but there's not much that can be done. In the meantime, the only C11 features we use are those which can be either emulated in C99, stubbed out, or are supported via extensions.

Right now the two major extensions we use in the absence of C11 support are anonymous structs and unions (a very common extension) and _Noreturn (which can be stubbed out). We may or may not use C11 threads in the future, but if we do, we will bundle a library implementing the interface on most contemporary platforms.

## Compilers only supporting C89

You're shit out of luck here. Tell your vendor to upgrade their compiler to a half-modern standard. If they refuse, get a compiler whose vendors aren't completely brain-damaged. You will have to do way more than just add shims for bool and stdint. You'll probably have to change C99 style comments as well.

## Compilers only supporting K&R C

There's a dance you can do for this:

* Turn around on the floor
* Go fuck yourself

# Porting to a new compiler

If your compiler supports the relevant standards, this should be a relatively painless process. It simply involves porting a couple macros and adding the necessary glue to CMake.

## Compiler-specific include

Go to `include/platform/compiler` and make a new header for your compiler. A great place to start would be `unknown.h`. Define the macros for your compiler or equivalent.

## Cmake glue
Edit `cmake/Modules/cflags.cmake` and add your compiler to `set_cflags`, adding whatever glue is necessary to support your compiler.

# Porting to a new frontend

This one is slightly more involved than the compiler bits. It is recommended you consult an existing frontend such as the libcaca and SDL2 frontends for details on how to do this. All your frontend work should be in `src/frontends/<frontend name>`, and all includes for the frontend should be in `include/frontends/<frontend name>`. Try to ensure clean separation of frontend components in all new code.

You may also have to add your platform to `cmake/Modules/platform.cmake` and ensure it is detected. Make sure you add find modules to detect any external libraries you require! Failure to use a proper find module for external libraries will likely result in your port being **rejected**.

# Porting to a new OS

If you have to port to a new OS (that isn't POSIX), you might have to not only port to a new compiler and frontend, but you may also have to port portions of SuperGameHerm's code to it. While we do have some "standard library" shims in place that should work everywhere, they're far from optimal.

A good port to a new OS will include their own implementations for various things, such as getting file sizes and memory mapping. See `src/util.c` and `src/mmap.c` for things you should port. Note that ports that rely on the "standards-compliant" glue are likely to be rejected, unless the OS in question do not implement API's for the given functionality.

On the CMake style of things, see `cmake/Modules/platform.cmake`.

# Submission

Just give us the port in a pull request, where it will be reviewed, critiqued if necessary, and merged. Make sure your changes don't affect other platforms.