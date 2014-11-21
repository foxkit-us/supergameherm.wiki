Building on MSVC is pretty straightforward, but a little "fun":

## Requirements / assumptions
* Microsoft Visual C++ 6.0 or higher (we cannot support 5.0, sorry)
* stdbool.h (just "copy con stdbool.h" to vc\include\ if you like)
* stdint.h

<code>

    #pragma once
    typedef signed char int8_t;
    typedef signed short int16_t;
    typedef signed int int32_t;
    typedef signed __int64 int64_t;
    
    typedef unsigned char uint8_t;
    typedef unsigned short uint16_t;
    typedef unsigned int uint32_t;
    typedef unsigned __int64 uint64_t;
</code>

* add `#define restrict` at the top of sgherm.h
    * do note you can do `#define restrict __restrict` on VC++ 2010 and it will work correctly.
* use '/TP' (Force C++ mode) _EVERYWHERE_, we use C99 things that require "C++ emulation" unfortunately

## Build options
* Do *not* use /Zp1, it causes 'divide by zero' errors
* Use /Oa to simulate 'restrict' on MSVC before 2010
* Use /Og (Global optimisation) and /Gr (__fastcall by default) to improve performance dramatically
    * do note, however, that /Gr will require you to declare the print.h methods __cdecl due to varargs.

## Future
* maybe someday I'll commit a .vcproj that works
* perhaps some #ifdefs in a 'platform.h' (do not put it everywhere.)