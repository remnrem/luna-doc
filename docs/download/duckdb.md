# DuckDB support

From version 1.9, Luna writes its results databases (`luna -o`) in
[DuckDB](https://duckdb.org) format by default, and the matching
`destrat` reads them. Older SQLite results databases can still be read,
and SQLite output is still available with `--sqlite`.

!!! hint "Do I need this page?"
    Only if you compile `luna-base` from source. The pre-compiled
    [binaries](exec.md), the [lunapi](../lunapi/index.md) Python
    wheels and therefore [lunaR](lunar.md) already include DuckDB:
    there is nothing extra to install.

When compiling from source, DuckDB is an optional dependency, much like
[LightGBM](source.md#lightgbm). Luna links a _static_ DuckDB library,
so the resulting `luna` and `destrat` executables do not need DuckDB
installed at run time. There are two ways to obtain that library (a
"DuckDB SDK"):

| Route | What it does | Time | Needs |
|---|---|---|---|
| __Download__ (`scripts/download_duckdb.py`) | fetches DuckDB's official pre-built static libraries | ~1 minute | Python 3, `curl`, a C/C++ compiler |
| __Build from source__ (`scripts/ci/build_duckdb.py`) | compiles DuckDB itself, as Luna's own release builds do | 10--30 minutes | as above, plus `git`, `cmake` (and optionally `ninja`) |

Both produce the same DuckDB version (2.0.1, pinned to an exact upstream
commit), with the same built-in extensions (core functions, JSON and
Parquet). Most people should use the download.

## Option 1) Download (recommended)

From the `luna-base` folder:

```
python3 scripts/download_duckdb.py
make -j4
```

The script downloads DuckDB's official static libraries for your
platform, verifies them against pinned SHA-256 checksums, and assembles
them into a `duckdb-sdk/` folder in the _current directory_. It then
compiles and runs a small test program (a JSON query and a Parquet
round trip) before declaring the SDK ready. Nothing is installed under
your home directory or in system folders. The downloaded archives are
cached in `.duckdb-downloads/`, so running the script again does not
download them again.

When a `duckdb-sdk/` folder is present, `make` finds it and enables
DuckDB automatically: no extra arguments are needed. (You may still need
`FFTW=...` and other options, as described on the
[source](source.md) page.)

Supported platforms are macOS (Intel and Apple Silicon), Linux (x86-64
and ARM64, glibc or musl) and Windows x86-64 under MSYS2 UCRT64.

Options:

- `--prefix DIR` puts the SDK somewhere other than `./duckdb-sdk`; you
  then point `make` to it with `DUCKDB_PATH` (see below)
- `--cache-dir DIR` keeps the downloaded archives elsewhere

## Option 2) Build DuckDB from source

The build script compiles DuckDB from its source code, configured the
same way as for Luna's own releases and the lunapi wheels. You might
prefer this when:

- the official pre-built library will not link or run on your system,
  e.g. an older Linux distribution whose C/C++ runtime is too old for
  DuckDB's pre-built binaries
- you want a build identical to Luna's released binaries: for example,
  the source build uses the system memory allocator (it leaves out
  [jemalloc](https://duckdb.org/docs/current/internals/jemalloc)),
  whereas DuckDB's pre-built Linux libraries include it
- you want full control over the compiler and flags used

The script needs three locations:

| Argument | Meaning |
|---|---|
| `--source` | where to clone the DuckDB source (or an existing DuckDB 2.0.1 checkout) |
| `--build-dir` | where CMake builds it (several GB) |
| `--prefix` | where the finished SDK is placed |

For example, from the `luna-base` folder:

```
python3 scripts/ci/build_duckdb.py \
  --source ../duckdb-src \
  --build-dir ../duckdb-build \
  --prefix duckdb-sdk-src \
  --jobs 4

make -j4 DUCKDB=1 DUCKDB_PATH=$PWD/duckdb-sdk-src
```

Notes:

- if `--source` does not exist, the script clones DuckDB v2.0.1 into it,
  and refuses to build if the checkout is not the exact pinned commit
- keep `--source` and `--build-dir` outside the `luna-base` folder (as
  above, with `../`): they are large and are only needed during the build
- give `--prefix` a name other than `duckdb-sdk`, so that it does not mix
  with a downloaded SDK; as `make` only picks up `./duckdb-sdk`
  automatically, pass the source-built SDK with `DUCKDB_PATH`
- `--jobs` sets the number of parallel compile jobs (default 2); compiling
  DuckDB needs memory, so allow roughly 1--2 GB per job
- `--generator Ninja` uses Ninja instead of Make, which is faster if it
  is installed

## Compiling Luna with DuckDB

| `make` arguments | Result |
|---|---|
| none, with `./duckdb-sdk` present | DuckDB enabled, using `./duckdb-sdk` |
| `DUCKDB=1 DUCKDB_PATH=/path/to/sdk` | DuckDB enabled, using that SDK |
| `DUCKDB=0` | DuckDB disabled even if an SDK is present: `luna -o` writes SQLite |
| none, and no SDK | DuckDB disabled: `luna -o` writes SQLite, and `destrat` is the SQLite-only reader |

Whenever an SDK is found, `destrat` reads both formats, and the build
also makes `destrat-sqlite`, the previous SQLite-only reader.

To check that DuckDB was enabled, look for `-DHAS_DUCKDB` on the compile
line for `main.cpp` in the `make` output. Then try a small run:

```
./luna s.lst 1 -o out.db -s DESC
./destrat out.db
```

If you change between these modes (e.g. add an SDK after building
without one), `make` rebuilds the affected files automatically.

## Output options

In a DuckDB-enabled build:

| Option | Writes |
|---|---|
| `-o out.db` | a new DuckDB database |
| `-o out.db --sqlite` | a new SQLite database (the pre-1.9 format) |
| `-a out.db` | appends to an existing database, in that database's own format (a new file is DuckDB, or SQLite with `--sqlite`) |

`-o`, `-a`, `-d` and `-t` cannot be combined: give one output mode per run.
`destrat` detects the format of a database from the file itself, whatever
its extension. By convention, both formats use `.db`.

## HPC and other systems with a memory limit

On Linux, some hosts limit how much _virtual_ memory (address space) a
process may reserve, which you can see with `ulimit -v`. This is common
on HPC login nodes. Starting DuckDB on such a host could fail with:

```
Out of Memory Error: Allocation failure
```

even though plenty of physical memory is free. The cause is the system
memory allocator, which reserves address space for each thread. Luna
1.9 detects such a limit and adjusts for it, so `luna`, `destrat`, lunapi
and the download script's test should all work there.

If you still see the error, e.g. with another program that uses DuckDB,
set `MALLOC_ARENA_MAX` before starting it:

```
export MALLOC_ARENA_MAX=8
```

Alternatively, run the job on a compute node, which usually has no
such limit (and is generally where analyses should be run anyway).

## CPU and system requirements

Luna's own code and the source-built DuckDB use no special CPU
instruction sets (no AVX or similar), so they run on older x86-64 and
ARM64 processors. The pre-built Linux binaries and lunapi wheels need
glibc 2.28 or newer (e.g. RHEL/Rocky/Alma 8+, Debian 10+, Ubuntu 20.04+).
On older systems, compile Luna yourself, using the source-built DuckDB
(option 2) if the downloaded one does not work.
