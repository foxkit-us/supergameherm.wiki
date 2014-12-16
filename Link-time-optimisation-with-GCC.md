# Background
LTO, also known as Interprocedural optimisation ([see this](http://en.wikipedia.org/wiki/Interprocedural_optimization)), is an optimisation compilers can do to produce far better code in many cases. SuperGameHerm may benefit enormously from this, as it can turn many memory space callbacks to simple jumps (causing a considerable speedup in the process).

# Results
The system used is an Inspiron 17" laptop from Dell. The scaling governor was set to performance. The CPU is a (rather underpowered) "Intel(R) Core(TM) i3-3227U CPU @ 1.90GHz". The OS was Kubuntu 14.10, with GCC 4.8.2. The CFLAGS used were `-O3 -DNDEBUG`, with `-flto` added to the linker and CFLAGS for LTO tests. Clang wouldn't cooperate so it was not tested (hence the title). Only ld.bfd was tested as CMake was not cooperating. Cooperation problems are hereby pinned on Kubuntu being developer-hostile.

Anecdotal reports say that ld.gold can give up to a 0.5x speed increase.

Note that each one was run ten times (with Pokémon Red) for 5 seconds, the mean and standard deviation calculated, and rounded off. All results are in cycles per second.

| Frontend | Without LTO                          | With LTO (ld.bfd)                     |
|:--------:|--------------------------------------|---------------------------------------|
| SDL2     | 29516792.671 (7.037x GB, 3.519x GBC) | 51456844.450 (12.268x GB, 6.134x GBC) |
|          | stdev: 459375.529                    | stdev: 335568.548                     |
|          | (0.110x GB, 0.055x GBC)              | (0.080x GB, 0.040x GBC)               |
| caca     | 21173603.320 (5.048x GB, 2.524x GBC) | 29364498.048 (7.000x GB, 3.501x GBC)  |
|          | stdev: 104203.199                    | stdev: 119992.254                     |
|          | (0.025x GB, 0.012x GBC)              | (0.029x GB, 0.014x GBC)               |
| null     | 35838183.290 (8.544x GB, 4.272x GBC) | 68163002.369 (16.251x GB, 8.126x GBC) |
|          | stdev: 123512.265                    | stdev: 317073.635                     |
|          | (0.029x GB, 0.015x GBC)              | (0.076x GB, 0.038x GBC)               |
On average, a 2x speed increase is possible! Incredible.