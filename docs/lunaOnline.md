# lunaOnline

[_lunaOnline_](https://zzz-luna.org/online/) is a zero-install version of
Luna that runs entirely inside a web browser. Open an EDF (plus
annotations, if you have them), browse the signals, and run Luna
commands. No software installation is needed.

!!! warning "For quick, one-off analyses"
    lunaOnline is designed for quick looks at single recordings:
    checking an EDF, viewing signals and annotations, staging a study
    with POPS, or running a few commands. For full, reproducible
    analyses, especially across many recordings, use the other Luna
    tools: [lunaC](luna/args.md), [lunapi](lunapi/index.md),
    [lunaR](ext/R/index.md) or [LunaScope](https://zzz-luna.org/lunascope/).

!!! info "Everything runs locally"
    All analysis happens __locally, in your browser, on your own
    computer__. Your EDFs and annotations are never uploaded or sent to
    a server, and nothing is stored once you close the page. The
    server only supplies the application itself, plus the optional
    resource files and example data described below.

!!! note "First run: wait for resources to finish downloading"
    The first time you open lunaOnline, it downloads some resource
    files (for example, the POPS staging models) and the example
    recording. If these haven't finished downloading, a command such as
    _Load example_ or _RUN-POPS_ may fail. Wait a moment, then try
    again.

## What is it?

lunaOnline uses the same core C/C++ Luna library as the other Luna
tools. Here the library is compiled to
[WebAssembly](https://webassembly.org/) (WASM) with
[Emscripten](https://emscripten.org/) and wrapped in a JavaScript/HTML
interface. Command parsing, EDF and annotation handling, and output
tables match the command-line version: commands and parameters work
the same way.

The page footer lists the component versions, for example
`Luna v1.9.0 · Emscripten 6.0.6 · LightGBM 4.6.0 · DuckDB-Wasm 1.32.0`.
LightGBM supports the POPS stager, and
[DuckDB-Wasm](https://duckdb.org/docs/api/wasm/overview) provides SQL
queries on result tables in the browser. The header shows how much
WASM memory is in use: the browser caps this at 4 GiB, which is
plenty for typical overnight PSGs.

## Overview of the interface

The page has a single column of panels. Below, the example recording
has been loaded:

![img](img/lunaOnline/overview.png)

From top to bottom:

 - __Recording__: pick an _EDF recording_, optionally one or more
   _Annotations_ files (`.annot`, `.xml`, `.eannot`, etc.) and any
   _Model files_ (mounted under `/models` inside the app), then click
   _Open recording_. _Load example_ opens a scored tutorial PSG
   instead. _Reset recording_ reopens the original files, discarding
   any changes from commands you have run. _Special variables_ sets
   any of Luna's [special variables](luna/args.md#special-variables)
   (one `key=value` per line): the same options you would put on the
   _lunaC_ command line, such as `skip-annots=T` or `sig=EEG,EMG`.
   They take effect when a recording is opened or reset. A status line summarizes the open
   recording: duration, start time, number of channels and
   annotations, and whether sleep stages are present.

 - __Signal viewer__: a whole-night hypnogram (or a plain timeline if
   there is no staging), plus scrolling signal traces. Under
   _Channels_ you pick which signals to show and adjust each one's
   scale. _Annotation classes_ controls which annotations are drawn,
   and _Annotation display_ draws them as an _Overlay_ on the traces
   or as separate _Tracks_. Move around with _Previous_/_Next_, by
   typing an epoch number, with the elapsed-time slider, or by
   clicking the hypnogram. Use the _Window_ setting (1 s to 10 min)
   or zoom to change how much is shown. With the traces selected, the
   arrow keys pan (←/→) and zoom (↑/↓). _Annotations in view_ lists
   every annotation in the current window, with its metadata.

 - __Luna command console__: a free-text box for any Luna commands,
   with _Run_/_Cancel_, a _Command history_ list, and _Copy command_.
   The quick-action buttons below it fill in and run common commands:
   _Recording summary_, _HYPNO_, _PSD_ (whole recording or just the
   visible interval, optionally by stage), _Spectrogram_ (for one
   chosen channel) and _RUN-POPS_ (automated staging, with
   _Staging channels_, _Posterior resolution_ and _CODA_ options).

 - __Results__: every output table from the latest (or any earlier)
   run. Choose the _Run_ and _Table_, filter rows, page through long
   tables, then _Copy page_ to the clipboard or _Download TSV_.
   Some commands also draw plots here (for example, a PSD).

 - __DuckDB query__: load the current result tables into an in-browser
   DuckDB database and query them with SQL.

 - __Luna log__: the full Luna console output for every command run in
   the session.

The header links jump to the console, open the simpler
__CLI & DuckDB__ page (a plain script-and-results interface with no
signal viewer), or open the online [command reference](ref/index.md).
The _Dark theme_ toggle switches the color scheme; it was turned on
for all the screenshots on this page.

## A brief walkthrough

### Load the example

Click __Load example__. This opens `learn-nsrr02`, the scored PSG from
the [tutorial](tut/tut1.md) (taken from the
[NSRR](https://sleepdata.org/)), together with its staging and
respiratory/arousal annotations:

![img](img/lunaOnline/example.png)

The status line reports 14 channels, 1452 annotations and that stages
are available. The hypnogram at the top of the signal viewer shows the
manual staging.

### Viewing signals and annotations

Below, we've selected SaO2, EMG, EOG, EEG and the respiratory channels
under _Channels_, set a 60-second window, and moved to epoch 783 (the
EMG scale is reduced to 0.25×). Each annotation (an arousal, a
hypopnea and an SpO2 desaturation) is shaded over the traces and
listed, with its metadata, under _Annotations in view_. The vertical
marker on the hypnogram shows the current position:

![img](img/lunaOnline/viewer.png)

### Running commands

The quick-action buttons enter a command in the console and run it.
For example, __HYPNO__ runs `HYPNO epoch`. Each output table can then
be selected in _Results_, here the stage-specific `SS` table from
[`HYPNO`](ref/hypnograms.md#hypno):

![img](img/lunaOnline/hypno.png)

__Spectrogram__ runs a per-epoch `PSD` on the selected channel (`EEG`
here) and draws a whole-night spectrogram under the hypnogram:

![img](img/lunaOnline/spectrogram.png)

It also plots the average power spectrum in _Results_:

![img](img/lunaOnline/psd.png)

The buttons are only shortcuts, though: __you can type any Luna
command into the console box__, using the same syntax as a
[Luna script](luna/args.md#command-files), and click _Run_. For example,
Hjorth parameters for three channels:

```
SIGSTATS sig=EEG,EOG_L,EMG
```

![img](img/lunaOnline/console.png)

The _Command history_ list keeps everything you have run in the
session. To reuse a command elsewhere (e.g. in a _lunaC_ script), use
_Copy command_.

### Automated staging with POPS

__RUN-POPS__ runs the [POPS](ref/pops.md) stager with the pre-trained
`s2a` model, which takes a single EEG channel. By default, it also
applies [CODA](ref/pops.md) (uncheck _CODA_ to turn this off).

Choose which EEG channel(s) to stage from under _Staging channels_. If
you pick more than one, POPS stages each channel separately and
combines the solutions, taking the most confident prediction for each
epoch. This usually gives better staging than a single channel. Here
we expand _Staging channels_ and tick `EEG_sec` as well as `EEG` (the
count in the heading changes to 2):

![img](img/lunaOnline/pops-select.png)

The button then enters and runs:

```
MASK clear
RUN-POPS sig="EEG_sec,EEG" lib=s2a path=/models resolution=30 coda
```

When it finishes, a __hypnodensity__ plot (per-epoch posterior stage
probabilities) appears below the hypnogram:

![img](img/lunaOnline/hypnodensity.png)

The hypnodensity stops about 8 hours into the recording because the
end of this EDF has a lot of artifact, which is also visible in the
spectrogram above. POPS also adds its predicted stages to the
recording as annotations, which you can show in the signal viewer.
Because staging already exists here, the predictions are named `pN1`,
`pN2`, `pN3`, `pR` and `pW` so they don't clash with the manual
stages.

Because this recording already has manual staging, POPS compares its
predictions with the manual stages. The main `RUN_POPS` table reports
agreement statistics, including overall accuracy (`ACC` = 0.88) and
Cohen's kappa (`K` = 0.83 for five classes; `K3` = 0.89 for the
three-class W/NREM/REM version):

![img](img/lunaOnline/pops-run.png)

The `RUN_POPS / SS` table gives per-stage durations (observed `OBS`
versus predicted `PR1`/`PRF`) and per-stage precision, recall and F1:

![img](img/lunaOnline/pops-ss.png)

### Staging a recording without manual staging

More often, you will want to stage an EDF that has no staging yet. To
mimic this with the example data, open _Special variables_, enter

```
skip-annots=T
```

and click __Reset recording__. The recording reopens without loading
any annotations: the status line now reads _0 annotations · No
stages_, and the hypnogram becomes a plain timeline:

![img](img/lunaOnline/skip-annots.png)

(`skip-annots` is one of Luna's [special
variables](luna/args.md#special-variables). Any of them can be entered
here, one `key=value` per line, just as you would add them to a
_lunaC_ command line, e.g. `luna s.lst skip-annots=T -s HYPNO`. They
are applied whenever a recording is opened or reset.)

Now click __RUN-POPS__ again (the two staging channels stay selected).
With no manual staging, POPS stages the recording. Because there is no existing staging, the predicted
stages are added as ordinary stage annotations (`N1`, `N2`, `N3`, `R`
and `W`, with no `p` prefix), and the hypnogram is drawn from them.

Agreement statistics need manual staging, so the `RUN_POPS` table now
has only summary values such as mean confidence and predicted sleep
and REM latencies. The epoch-level table, `RUN_POPS / E`, has one row
per epoch, with the predicted stage (`PRED`), its confidence, the
posterior probability of each stage (`PP_N1` ... `PP_W`), and clock
times:

![img](img/lunaOnline/pops-e.png)

To keep these results:

 - __Copy page__ copies the rows on the current page (up to 100) to
   the clipboard as tab-separated text, ready to paste into a
   spreadsheet

 - __Download TSV__ saves the __whole__ table at full numeric precision
   (here `RUN_POPS_E.tsv`, with one row for each of the 1,195 epochs)

### Querying results with DuckDB

To work with the results further, expand __DuckDB query__ and click
_Load result tables_. Each output table from the current run becomes
a DuckDB table (here `RUN_POPS`, `RUN_POPS_CH`, `RUN_POPS_E` and
`RUN_POPS_SS`),
which you can query with ordinary SQL. For example, minutes of each
predicted stage and mean POPS confidence:

```sql
SELECT PRED, COUNT(*)/2.0 AS MINS, ROUND(AVG(CONF),3) AS MEAN_CONF
FROM "RUN_POPS_E" GROUP BY PRED ORDER BY MINS DESC
```

![img](img/lunaOnline/duckdb.png)

The `NULL` row is the last 23 epochs (11.5 minutes) at the end of the
recording, which POPS trimmed and left unstaged.

_Download preview CSV_ saves the query result.

### The Luna log

Finally, the __Luna log__ at the bottom of the page records the full
Luna console output for every command run in the session: the command
text, followed by Luna's usual messages. Below, the log shows POPS
combining the solutions across the two EEG channels, and reporting
that no valid manually staged epochs were found (as expected after
`skip-annots=T`). The log is the first place to look
if a command fails or gives unexpected results.

![img](img/lunaOnline/log.png)
