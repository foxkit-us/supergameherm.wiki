# Background
LTO, also known as Interprocedural optimisation ([see this](http://en.wikipedia.org/wiki/Interprocedural_optimization)), is an optimisation compilers can do to produce far better code in many cases. SuperGameHerm may benefit enormously from this, as it can turn many memory space callbacks to simple jumps (causing a considerable speedup in the process).

# Results
The system used is an Inspiron 17" laptop from Dell. The scaling governor was set to performance. The CPU is a (rather underpowered) "Intel(R) Core(TM) i3-3227U CPU @ 1.90GHz". The OS was Kubuntu 14.10, with GCC 4.8.2. The CFLAGS used were `-O3 -DNDEBUG`, with `-flto` added to the linker and CFLAGS for LTO tests. Clang wouldn't cooperate so it was not tested (hence the title). Only ld.bfd was tested as CMake was not cooperating. Cooperation problems are hereby pinned on Kubuntu being developer-hostile.

Anecdotal reports say that ld.gold can give up to a 0.5x speed increase.

Note that each one was run three times (with Pokémon Red), averaged, and rounded off. More advanced statistical analysis is needed (including stddev, etc.). All results are in cycles per second.

| Frontend | Without LTO                          | With LTO (ld.bfd)                     |
|:--------:|--------------------------------------|---------------------------------------|
| SDL2     | 29089769.925 (6.936x GB, 3.468x GBC) | 48238463.460 (11.501x GB, 5.750x GBC) |
| caca     | 20803288.683 (4.960x GB, 2.480x GBC) | 29571508.348 (7.050x GB, 3.525x GBC)  |
| null     | 35575082.127 (8.482x GB, 4.241x GBC) | 68070390.958 (16.229x GB, 8.115x GBC) |

On average, a 2x speed increase is possible! Incredible.