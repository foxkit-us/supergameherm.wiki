Building on MSVC should "Just Work" if you can meet some requirements and follow the text (it isn't hard, really!) - and then you can play your games on your favourite Windows PC.

## Requirements / assumptions
* Microsoft Visual C++ 6.0 or higher (we cannot support 5.0, sorry)
* CMake.  Note, the code will build on VC++ 6 on platforms that don't support CMake (Win9x, NT 4) but CMake is required to make the project files.  If you are masochistic - heaven help you - you can try and make it yourself by adding all the .c files, but you'll have to handwrite a config.h (not worth it, just run cmake on win2k and copy the project files like I do!)

## Build options
* Do *not* use /Zp1, it causes 'divide by zero' errors
* If you're using VC++ 6, it doesn't support the cast in print_cycles, you have to change the math to signed.  We won't do this in trunk, the arcane VC++ 6 compiler does not need support in trunk, it's not that hard anyway.