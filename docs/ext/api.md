# Luna C++ API

_Using Luna from your own C++ programs_

Luna can be built as a library and called directly from C++. This gives
you the same command language as the command-line tool, with results
returned as in-memory tables and signals as numeric matrices.

This page is for developers who are comfortable compiling C++ code. For most other
uses, the [Python](../lunapi/index.md) or [R](R/index.md) interfaces are
easier to install and work with. The Python package is built on the same
C++ classes described here.

The interface has two main classes:

| Class | Role |
|---|---|
| `lunapi_t` | The Luna engine: global options, sample lists and creating instances. There is only one per program. |
| `lunapi_inst_t` | One recording: an EDF and its annotations. Used through the shared pointer type `lunapi_inst_ptr`. |

Both are available from a single header:

```cpp
#include "lunapi/lunapi.h"
```

!!! alpha "Alpha"
    The C++ interface is still in development, and may change between releases.
    The header also makes many of Luna's internal classes visible; we recommend
    using only `lunapi_t` and `lunapi_inst_t`.


## Requirements

You need:

- a C++17 compiler, `make` and `git`

- the Luna source folder, which contains the headers and, once built, the
  library `libluna.a`

No other libraries or headers are required. The ones that Luna uses, including
Eigen, SQLite, zlib, libsamplerate and an FFT library, are included in the Luna
source, and are found from the single include path `-I/path/to/luna-base`.

`make install` only installs the Luna programs, not the headers or library.
Keep the source folder, and point your compiler to it.


## Building the library

```
git clone https://github.com/remnrem/luna-base.git
cd luna-base
make -j4 LGBM=0 DUCKDB=0 libluna.a
```

This creates `libluna.a` in the `luna-base` folder, without any optional
features.

### Optional features

These features need other libraries. Each one is switched on when building
Luna, and must then also be added when linking your program:

| Feature | When building Luna | When linking your program |
|---|---|---|
| [LightGBM](https://lightgbm.readthedocs.io), for [`POPS`](../ref/pops.md) and other prediction models | `LGBM=1 LGBM_PATH=/path/to/lightgbm` | `-L/path/to/lightgbm/lib -l_lightgbm` |
| [FFTW3](http://www.fftw.org), in place of the included FFT library | `FFT_BACKEND=fftw3 FFTW=/path/to/fftw` | `-L/path/to/fftw/lib -lfftw3` |

You do not need the LightGBM or FFTW3 headers, or any extra compiler flags, to
compile your own program. With Homebrew on Apple silicon, both paths are
`/opt/homebrew`.


## A first program

This program attaches an EDF and an annotation file, estimates the power
spectrum during N2 sleep, and prints band power for one channel. Save it as
`example.cpp`:

```cpp
#include "lunapi/lunapi.h"

#include <iostream>
#include <stdexcept>
#include <type_traits>

// print one results table, tab-delimited
void print_table( const rtable_return_t & table )
{
  const auto & [ cols , data ] = table;

  for ( const auto & col : cols ) std::cout << col << "\t";
  std::cout << "\n";

  const size_t nrows = data.empty() ? 0 : data[0].size();

  for ( size_t r = 0 ; r < nrows ; r++ )
    {
      for ( size_t c = 0 ; c < cols.size() ; c++ )
        std::visit( []( const auto & x ) {
          if constexpr ( std::is_same_v<std::decay_t<decltype(x)>, std::monostate> )
            std::cout << "NA\t";
          else
            std::cout << x << "\t";
        } , data[c][r] );
      std::cout << "\n";
    }
}

int main( int argc , char ** argv )
{
  if ( argc != 3 )
    {
      std::cerr << "usage: example <edf> <annotations>\n";
      return 1;
    }

  // start Luna, and turn off console logging
  lunapi_t * luna = lunapi_t::inaugurate();
  luna->silence( true );

  try
    {
      // attach an EDF and an annotation file, with ID 'id001'
      lunapi_inst_ptr p = luna->inst( "id001" , argv[1] , argv[2] );

      // run some Luna commands
      p->eval( "MASK ifnot=N2 & RE & PSD sig=EEG spectrum max=30" );

      // list the results tables
      for ( const auto & [ cmd , strata ] : p->strata() )
        std::cout << cmd << " : " << strata << "\n";
      std::cout << "\n";

      // print band power by channel
      print_table( p->results( "PSD" , "B_CH" ) );
    }
  catch ( const std::exception & e )
    {
      std::cerr << "Luna error: " << e.what() << "\n";
      return 1;
    }

  lunapi_t::retire();

  return 0;
}
```

Save this `Makefile` in the same folder, setting `LUNA` to your `luna-base`
folder:

```make
LUNA     ?= $(HOME)/src/luna-base

CXXFLAGS += -O2 -std=c++17 -I$(LUNA)
LDLIBS   += $(LUNA)/libluna.a -pthread

example: example.cpp
	$(CXX) $(CXXFLAGS) -o $@ $< $(LDLIBS)
```

If you built Luna with optional features, add their libraries after
`libluna.a`. If a shared library is in a non-standard location, you may also
need `-Wl,-rpath,/path/to/lib` so that it can be found when the program runs.

Then build it, and run it with one of the [tutorial](../tut/tut1.md) recordings:

```
make
./example edfs/learn-nsrr01.edf edfs/learn-nsrr01-profusion.xml
```

```
MASK : EMASK
PSD : B_CH
PSD : CH
PSD : CH_F
RE : BL

ID	B	CH	PSD	RELPSD
id001	ALPHA	EEG	5.81177	0.0570481
id001	BETA	EEG	4.44162	0.0435987
id001	DELTA	EEG	52.6412	0.516724
id001	FAST_SIGMA	EEG	1.40626	0.0138038
id001	GAMMA	EEG	0.528059	0.0051834
id001	SIGMA	EEG	2.27902	0.0223708
id001	SLOW	EEG	22.4599	0.220465
id001	SLOW_SIGMA	EEG	3.38838	0.0332602
id001	THETA	EEG	13.7134	0.13461
id001	TOTAL	EEG	101.875	1
```


## Attaching data

All instances are created by the engine:

```cpp
lunapi_t * luna = lunapi_t::inaugurate();

// EDF only
lunapi_inst_ptr p1 = luna->inst( "id001" , "file.edf" );

// EDF and annotations
lunapi_inst_ptr p2 = luna->inst( "id001" , "file.edf" , "file.annot" );
```

To see what has been attached:

```cpp
p->channels();      // channel labels
p->annots();        // annotation classes
p->has_staging();   // is sleep staging present?
```

You can also start from an empty recording, and add your own signals and
annotations. This creates 600 one-second records, with a 10 Hz sine wave
sampled at 100 Hz:

```cpp
const int nr = 600 , rs = 1 , sr = 100;

std::vector<double> x( nr * rs * sr );
for ( size_t i = 0 ; i < x.size() ; i++ )
  x[i] = 20 * std::sin( 2 * M_PI * 10 * i / (double)sr );

lunapi_inst_ptr p = luna->inst( "sim1" , nr , rs , "01.01.85" , "22.00.00" );

p->insert_signal( "EEG" , x , sr );

// start and stop times, in seconds
p->insert_annotation( "N2" , { { 0 , 300 } , { 300 , 600 } } );
```

Signals should span the whole recording, i.e. have `nr * rs * sr` samples.


## Running commands

`eval()` takes any [Luna commands](../ref/index.md), separated by `&` or new lines:

```cpp
p->eval( "EPOCH & PSD sig=EEG spectrum" );
```

Use `cmdfile()` to run commands from a file:

```cpp
p->eval( lunapi_t::cmdfile( "commands.txt" ) );
```

Set [variables](../luna/args.md) with `var()`:

```cpp
luna->var( "s" , "EEG" );
p->eval( "STATS sig=${s}" );
```

Changes to the recording carry over from one `eval()` to the next: for
example, epochs removed by `MASK` and `RE` stay removed. To go back to the
original files, use:

```cpp
p->refresh();
```


## Working with results

Each `eval()` replaces the previous results for that instance. Results are
grouped by command and strata, as in [Luna's other
outputs](../luna/destrat.md). Strata names join the factors with an underscore,
e.g. `CH_F` for channel by frequency. Tables without any factors are named `BL`.

```cpp
// list all tables, as command/strata pairs
for ( const auto & [ cmd , strata ] : p->strata() )
  std::cout << cmd << " : " << strata << "\n";

// get one table
auto [ cols , data ] = p->results( "PSD" , "CH_F" );
```

Here, `cols` holds the column names, and `data` holds the values by column
and then row, i.e. `data[col][row]`. Each value is a `std::variant` that can be text, a
number, true/false or missing (`std::monostate`). The `print_table()` function in the
[example above](#a-first-program) shows how to handle all of these.


## Extracting signals

`data()` returns the whole recording as an Eigen matrix, with one row per
sample:

```cpp
// channels, annotations, and whether to include time
auto [ cols , X ] = p->data( { "EEG" } , { "N2" } , true );
```

Columns are ordered as time (`T`, in seconds), then annotations, then signals,
so use `cols` to find the column you need. Annotation columns are 1 when the
annotation is present and 0 otherwise. All channels requested together must have
the same sample rate.

To extract only part of a recording, use epochs (numbered from 1) or times in seconds:

```cpp
// the first three epochs, as one matrix
auto [ cols1 , X1 ] = p->slice( p->epochs2intervals( { 1 , 2 , 3 } ) ,
                                { "EEG" } , {} , false );

// two 30-second intervals, as a vector of two matrices
auto [ cols2 , X2 ] = p->slices( p->seconds2intervals( { { 0 , 30 } , { 300 , 330 } } ) ,
                                 { "EEG" } , {} , false );
```

To get annotations as a list of events:

```cpp
for ( const auto & [ label , start , stop ] : p->fetch_annots( { "N2" , "R" } ) )
  std::cout << label << "\t" << start << "\t" << stop << "\n";
```


## Multiple recordings

The engine can load a [sample list](../luna/args.md#sample-lists), and run commands for every
recording in it. The combined results include an `ID` column:

```cpp
luna->read_sample_list( "s.lst" );

rtables_return_t all = luna->eval( "HEADERS & STATS sig=EEG" );

print_table( all[ "STATS" ][ "CH" ] );
```

Or work through the recordings one at a time (numbered from 0):

```cpp
for ( int i = 0 ; i < luna->nobs() ; i++ )
  if ( auto p = luna->inst( i ) )
    (*p)->eval( "STATS sig=EEG" );
```


## Errors and threads

- Luna errors, such as a missing file or an unknown command, are thrown as
  `std::runtime_error`. After an error, create a new instance rather than
  continuing with the old one.

- Luna uses shared global state, so do not call it from more than one thread
  at a time. To process recordings in parallel, use separate processes.


## License

Luna is released under the [GNU General Public
License](https://github.com/remnrem/luna-base/blob/master/LICENSE.txt) (version 3 or
later). Please check its terms if you plan to distribute a program that includes Luna.
