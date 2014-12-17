# Background
LTO, also known as Interprocedural optimisation ([see this](http://en.wikipedia.org/wiki/Interprocedural_optimization)), is an optimisation compilers can do to produce far better code in many cases. SuperGameHerm may benefit enormously from this, as it can turn many memory space callbacks to simple jumps (causing a considerable speedup in the process).

# Results
The system used is an Inspiron 17" laptop from Dell. The scaling governor was set to performance. The CPU is a (rather underpowered) "Intel(R) Core(TM) i3-3227U CPU @ 1.90GHz". The OS was Kubuntu 14.10, with GCC 4.8.2. The CFLAGS used were `-O3 -DNDEBUG`, with `-flto` added to the linker and CFLAGS for LTO tests. Clang wouldn't cooperate so it was not tested (hence the title). Only ld.bfd was tested as CMake was not cooperating. Cooperation problems are hereby pinned on Kubuntu being developer-hostile.

Anecdotal reports say that ld.gold can give up to a 0.5x speed increase.

## Data
Each row represents a given frontend. The frontends were run ten times (with Pokémon Red) for 5 seconds, and timing data collected. The mean and standard deviation were calculated, and rounded off to 3 places. All results are in cycles per second.

| Backend | Without LTO                              | Without LTO (stddev)                   | With LTO (ld.bfd)                         | With LTO (ld.bfd) (stddev)             |
|:-------:|------------------------------------------|----------------------------------------|-------------------------------------------|----------------------------------------|
| SDL2    | 29516792.671<br>(7.037x GB, 3.519x GBC) | 459375.529<br>(0.110x GB, 0.055x GBC) | 51456844.450<br>(12.268x GB, 6.134x GBC) | 335568.548<br>(0.080x GB, 0.040x GBC) |
| caca    | 21173603.320<br>(5.048x GB, 2.524x GBC) | 104203.199<br>(0.025x GB, 0.012x GBC) | 29364498.048<br>(7.000x GB, 3.501x GBC)  | 119992.254<br>(0.029x GB, 0.014x GBC) |
| null    | 35838183.290<br>(8.544x GB, 4.272x GBC) | 123512.265<br>(0.029x GB, 0.015x GBC) | 68163002.369<br>(16.251x GB, 8.126x GBC) | 317073.635<br>(0.076x GB, 0.038x GBC) |

On average, a 2x speed increase is possible, a pretty decent speedup. More investigation is needed into enabling this and how it will perform on other OS'es, backends, and toolchains; as well as effects on stability.