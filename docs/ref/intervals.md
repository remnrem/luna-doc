# Interval-based analyses

This page covers commands for event-locked and interval-based analyses. [`OVERLAP`](intervals.md#overlap) and `--overlap` evaluate the statistical enrichment of one set of annotations relative to another using randomization to generate empirical null distributions. [`MEANS`](intervals.md#means) computes signal averages stratified by annotation class. [`PEAKS`](intervals.md#peaks) and `Z-PEAKS` detect and cache local signal peaks for use by downstream commands. [`TLOCK`](intervals.md#tlock) performs time-locked signal averaging around cached peaks or annotation events — the standard approach for characterizing spindle, SO or other event morphology. [`S2C`](intervals.md#s2c) segments an oscillatory signal into individual cycle annotations. [`WAVEFORMS`](intervals.md#waveforms) dumps annotation-defined signal segments to binary `.lwf` shard files for downstream analysis; [`--waveforms`](intervals.md#-waveforms) summarises a folder of previously dumped shards.

| Command | Description |
| ----- | ----- | 
| [`OVERLAP`](#overlap) | Annotation overlap/enrichment (single-sample) |
| [`--overlap`](#-overlap) | Annotation overlap/enrichment (multi-sample) |
| [`MEANS`](#means) | Signal means by annotation |
| [`PEAKS`](#peaks) | Detect and cache signal peaks |
| [`Z-PEAKS`](#z-peaks) | Detect and cache signal peaks, alternative method | 
| [`TLOCK`](#tlock) | Time-locked (e.g. peak-locked) signal averaging |
| [`S2C`](#s2c) | Signal-to-cycle: segment oscillatory activity into cycle annotations |
| [`WAVEFORMS`](#waveforms) <span class="dev-tag dev-tag--alpha">Alpha</span> | Dump annotation-defined waveforms to binary `.lwf` shards |
| [`--waveforms`](#-waveforms) <span class="dev-tag dev-tag--alpha">Alpha</span> | Summarise a folder of dumped `.lwf` shards |

## OVERLAP

_Randomisation framework to evaluate overlap/proximity between two or
more sets of (multi-channel) annotations_

This command calculates a series of simple overlap/proximity metrics
for interval-based [annotations](annotations.md), either in a single
individual or (if using the [`--overlap`](#-overlap) command) multiple
individuals. One or more annotation classes must be set as _seeds_;
during randomisation, seeds are shuffled to generate empirical null
distributions for evaluated metrics.  Shuffling all events together
largely preserves the inter-event time distribution (one exception is that annotations will "wrap"
around if shuffled past the end of the analysed region (i.e. they will
appear near the start of the analysis region).

<h3>Methods</h3>

Annotation co-occurrence and proximity are assessed within a permutation framework. Observed overlap and distance metrics are computed between seed and query annotation classes using the original event timings. Seeds are then repeatedly shuffled — by applying a random temporal offset to each seed event relative to its background interval — to generate an empirical null distribution of each metric under the assumption of independence. Shuffling preserves the inter-event spacing and is constrained to occur within defined background regions (e.g., NREM sleep epochs). Statistical significance is reported as a one-sided empirical p-value (proportion of permutations exceeding the observed value) and a z-score relative to the permutation mean and standard deviation. Proximity metrics quantify the mean signed and absolute distance from each seed event to the nearest query event within a specified time window, with optional modification of overlap definition to use annotation midpoints or fixed flanking margins.

_Background intervals and shuffling_

By default, the analysis region spans from 0 seconds (EDF start) to the end of the
last annotation.  Alternatively, a set of _background_ annotations can
be specified explicitly (the `bg` and `xbg` options) such that only annotations
that fall within a background interval (e.g. all QC+ NREM epochs) are
included.  Shuffling then occurs
only _within_ each contiguous background region.  Note that both test and
background annotations are _flattened_ prior to analysis, i.e.  merging
overlapping and contiguous annotations of the same class into a single interval/segment.

By default, seeds are shuffled by a
random offset between 0 and the length of the bounding background
segment.  Alternatively, one can further constrain shuffling (via
`max-shuffle`), by requiring the offsets to be no larger than _X_
seconds (e.g. 30).  This might be useful when analysing long,
continuous intervals (e.g. hours): here, the rate of different events
may vary over time which could result in spurious "coupling" being detected, even in
the absence of any true above-chance local overlap.  One
caveat is that any events wrapped around (i.e. shuffled past the end of the background) may
necessarily end up further away (in time) than `max-shuffle`.

This is a toy example of a valid shuffle for one seed class containing
three events for a given channel/background region:

```
          background:  |-------------------|            
                       |                   |
            original:  | 111  222      33  | 
                       |                   |
            shuffled:  |---------->111  222|      33    
                       |                   |               
 annotation #3 wraps:  |      33   111  222|                   
                       |                   |
                       |-------------------|
```

In contrast, this shuffle would not be allowed:


```
          background:  |-------------------|            
                       |                   |
            original:  | 111  222      33  | 
                       |                   |
            shuffled:  |----------->111  22|2      33
                       |                   |
 illegal, splits #2:   |2  33       111  22|
                       |                   |
                       |-------------------|
```

_Channel-specific annotations_

By default, within the same channel seeds of the same class are
shuffled together, whereas seeds
assigned to different channels are shuffled independently.  Shuffling
can be modified such that some or all seed classes/channels are shuffled
together (via the `align` option).  When shuffling, the same
constraint that no event can span a background boundary will still
hold.  Alternatively, one can collapse all events of the same
annotation class across channels, either for all (`pool-channels`)
or some (`pool-channels=A,B`) annotations, i.e. effectively ignoring channel.

If a channel is specified, new annotation classes will be created for this analysis, e.g.
for seed class `A` and channels `C3` and `C4`, this will lead to `A_C3` and `A_C4`.

If you wish to only test for overlap for events occurring within the same channel, add
the `within-channel` option.


!!! info "Annotations and channels"
    Not all annotations need be associated with a channel, either in general or with
    the [`OVERLAP`](intervals.md#overlap) command in particular. An annotation is associated with a channel if
    a channel label appears in the third column of a full-format `.annot` file. If
    this is a period (`.`), then no channel is associated.

_Unsuitable inputs_

[`OVERLAP`](intervals.md#overlap) keeps randomising until it finds a valid shuffle.  However,
if more than a certain number of unsuccessful attempts are made, Luna
will give a warning.  This typically means that the data are not
suitable for this method.  For example, if a single seed event
completely spans the background interval, it will not be possible to
shuffle it.


_Seed metrics_

[`OVERLAP`](intervals.md#overlap) assesses the _pile-up_ among seeds, by enumerating the
observed and expected counts of all combinations of overlapping
annotations. It also tracks the number of overlapping events
irrespective of their particular labels/channels. Depending on
context, not all of these metrics will necessarily be of interest:
i.e.  it will depend on what the annotations mean.

_Defining annotation overlap_

By default, "overlap" is defined as _any_ overlap between two
annotations.  This can be modified with the `midpoint` and/or `f`
options, which reduce each annotation to a central (0-duration)
mid-point and add a fixed _flanking_ interval to expand each
annotation, respectively.  That is, to enforce that all annotations had
the same duration, one would combine `midpoint` and `f`.

_Non-seed annotations_

_Non-seed_ annotations (specified via the `other` option) are neither shuffled nor included in seed _pile-up_ analyses (which appears under the `SEEDS` strata in the outputs,
see below).

Rather, various metrics of _seed-other_ overlap and proximity
are estimated:

 - overlap and proximity metrics for specific _seed-other pairs_ (this appears under the `SEED OTHER` strata)

 - counts of particular _combinations_ of
   overlapping _other_ annotations (`SEED OTHERS` strata).  For example, if the _seed_ class
   include sleep spindles (`SP`) and two _other_ classes were
   specified: slow oscillations ([`SO`](spindles-so.md#so)) and hippocampal ripples
   (`RIP`), then this command would tabulate up to four classes of
   spindle:
   ```
    SP not overlapped by SO or RIP
    SP overlapped by a SO only
    SP overlapped by a RIP only
    SP overlapped by both a SO and a RIP
   ```

 - the number of seeds that are overlapped by at least one _other_ event (`SEED` strata).  Note that
   this mirrors the "not overlapped by any other annotation" entry of the above `SEED OTHERS` strata; it
   is included here for convenience and presents the output in a different manner.


_Proximity to nearest neighbours_

In addition to overlap, [`OVERLAP`](intervals.md#overlap) reports metrics to evaluate whether
events are, on average, _closer to the nearest other class of event_
than expected by chance, either in absolute terms (`D1`) or "signed"
(e.g. if the _seed_ tends to occur _before_ some _other_ annotation,
rather than just _near_, which might instead imply seeds are equally
likely to occur _after_).  By default, annotations that actually
overlap directly are still included in these proximity/distance
metrics, just with a distance of 0 (this behaviour can be changed by
the option `dist-excludes-overlapping`).  By default, only pairs that
occur within 10 seconds of each other are included in these analyses
(can be changed by the `w` option).


Signed proximity uses **other minus seed**: positive `D2_OBS`/`D2_SEC`
means the other event follows the seed; negative means it precedes the
seed. `D2_OBS` averages -1/+1 by default; with `d2-quant` it averages
signed distances in seconds. `D2_LEAD` is the fraction of eligible,
non-overlapping matches with the other event before the seed; `D2_LAG`
is the fraction with it after the seed. Positive `OFFSET` windows likewise
follow the seed.

**Compatibility (19 November 2026):** earlier builds used the opposite
D2 sign and interchanged these lead/lag fractions. `D2_OBS`, `D2_SEC`,
`D2_EXP` and `D2_Z` reverse sign; the two-sided `D2_P`, absolute-distance
D1 statistics and offset-window counts are unchanged for the same permutations.


_Statistics_

This command outputs one-sided empirical P-values (for greater than
expected overlap) but also the observed metric scaled as a Z score
based on the mean and variance of the empirical null distribution; i.e.
here large negative values reflect metrics that are _lower than
expected chance_.  Note that, unless the null hypothesis is true,
these Z scores will reflect the _number_ of events as well as the
extent of (non-random) overlap/coupling.  The number of replicates is set by `nreps` (defaults to 100).

_Generation of new annotations_

Finally, as well as evaluating overlap metrics by randomisation, the
[`OVERLAP`](intervals.md#overlap) command can be used in a different mode, to generate new
versions of seed annotations, based on whether they overlap
(`matched`) _other_ annotations or not (`unmatched`, i.e. which only
outputs seed events that are _not_ overlapped). 


<h3>Parameters</h3>

_Key options_

| Option | Example | Description |
| ---- | ---- | ---- |
| `seed` | `SP` | Seed annotation classes (required) |
| `other` | `SO,ART` | Other annotations |
| `nreps`| 1000 | Number of randomisations |

`seed` and `other` parameters can take annotation labels with wildcards at the end: e.g. `seed=sp*,so` matches `sp_11`, `sp_15`, etc

_Constraining shuffling_

| Option | Example | Description |
| ---- | ---- | ---- |
| `bg` | `N2,N3` | Background intervals to include |
| `xbg` | `?` | Intervals to exclude from the `bg`-specified background |
| `max-shuffle` | `30` | Use a constrained shuffle (maximum of 30-seconds) |
| `align` | `A1,A2|R1|Z1,Z2` | Align (i.e. shuffle together) sets of annotations |
| `fixed`|
| `shuffle-others` | | Also shuffle `other` as well as `seed` annotations |
| `edges` | `1` | Do not allow shuffles within N seconds of background borders |

_Metrics_

| Option | Example | Description |
| ---- | ---- | ---- |
| `pileup` | | Do seed pileup analysis (default true) |
| `within-channel` | | Only analyse annotations with the same channel specified |
| `w` | `5` | Window for nearest-neighbour analysis (default 10 sec) |
| `dist-excludes-overlapping` | | Exclude overlaps from nearest neighbour/distance analyses |
| `ordered` | | Do not ignore order of seed-seed pile-up |

_Event definitions_

| Option | Example | Description |
| ---- | ---- | ---- |
| `f` | `0.5`, `A1:0,A2:1,A3:0` | Specifying the flanking region for all/some annotations |
| `midpoint` | `midpoint=A` | Collapse all or some annotations to their midpoint |
| `pool-channels` | `A,B` | Pool annotations across channels for these annotations (or all annotations, if no args) |
| `chs-inc` | `Cz,Fz` | Only analyse these channels for all/some annotations |
| `chs-exc` | | Exclude these channels for all/some annotations | 
| `flt` |  `wgt,10,.` | Annotation meta-data filters | 

_Generation of new annotations_

| Option | Example | Description |
| ---- | ---- | ---- |
| `matched`   | `M1` | Make new annotations with `_M1` suffix, for matched seeds |
| `unmatched` | `M0` | Make new annotations with `_M0` suffix, for unmatched seeds |
| `m-count` | `2` | Requires _M_ or more overlaps to count as a match for `matched`/`unmatched` |


<h3>Output</h3>

Seed-seed pile-up (strata: `SEEDS`)

| Variable | Description |
| --- | --- |
| `OBS` | Number of seed-seed pile-ups of this type observed |
| `EXP` | Expected number of such combinations, under chance overlap |
| `P` | Empirical p-value for above-chance overlap |
| `Z` | Observed pile-up metrics as Z scores

Pairwise seed-other overlap/proximity (strata: `SEED` x `OTHER`)

| Variable | Description |
| --- | --- |
| `D1_OBS` | Observed absolute proximity metric |
| `D1_EXP` | Expected absolute proximity metric |
| `D1_P` | Empirical p-value for absolute proximity metric |
| `D1_Z` | Z score for absolute proximity metric |
| `D2_OBS` | Observed signed proximity metric; positive = other follows seed |
| `D2_SEC` | Mean signed distance in seconds (default -1/+1 mode); positive = other follows seed |
| `D2_LEAD` | Fraction of eligible non-overlapping matches with other before seed |
| `D2_LAG` | Fraction of eligible non-overlapping matches with other after seed |
| `D2_EXP` | Expected signed proximity metric, using the same sign convention |
| `D2_P` | Empirical p-value for signed proximity metric (two-sided) |
| `D2_Z` | Z score for signed proximity metric |
| `D_N` | Number of seeds in the distance metrics |
| `D_N_EXP` | Expected number of seeds in the distance metrics |
| `N_OBS` | Observed number of overlaps |
| `N_EXP` | Expected number of overlaps |
| `N_P` | Empirical p-value for overlap |
| `N_Z` | Z score overlap metric | 


Seed - other combinations (strata: `SEED` x `OTHERS`)

| Variable | Description |
| --- | --- |
| `N_OBS` | Observed number of seeds with this combination of _other_ annotations |
| `N_EXP` | Expected number of seeds with this combination |
| `N_Z` | Z score for enrichment of this combination |

Seed - _any other_ overlap (strata: `SEED`)

| Variable | Description |
| --- | --- |
| `PROP` | Proportion of seeds with _at least one other_ annotation overlapping |
| `PROP_EXP` | Expected proportion under the null |
| `PROP_P` | Empirical p-value for excess overlap |
| `PROP_Z` | Z score for overlap of at least one other annotation |




<h3>Example</h3>


Note, the [`OVERLAP`](intervals.md#overlap) command does not look at, or require, any signal data present in the EDF.
As such, it can be run based on annotation (`.annot`) files alone - either via the [`--overlap`](#-overlap)
command described below (but for a single sample), or by specifying an empty sample list (`.`) to make
Luna generate a dummy/empty EDF in memory, as described [here](../luna/args.md#empty-edfs):

```
luna . --nr=10000 --rs=1 annot-file=test.annot -o out.db \
       -s OVERLAP seed=A other=C bg=B nreps=1000
```

The implied duration (i.e. 10,000 times 1 second = 10,000 seconds in
the above example) should be sufficiently large to contain all
annotations specified; with `bg`, this implicitly defines the _background_.


<h4>Other notes</h4>

Recent changes in v0.99:

 - the OVERLAP command now has contrasts, event-perm, offsets
   options. Now one should add seed-seed=T to get seed-seed pairs;
   adding seed-seed pileup is now turned off by default, unless
   pileup=T is added

 - the OVERLAP command now accepts rp=<annot>|<tag>,... to get
   rp_tag=xxx from meta data for that annotation, in which case it
   will set a 0-duration time-point at that position


## --overlap

_Multi-sample wrapper for [`OVERLAP`](intervals.md#overlap)_

This command reads in multiple annotation files, saves a single combined
annotation file, creates a dummy EDF in memory, then reads in the combined annotations
and performs an enrichment analysis, as described [above](#overlap).

All annotation files must be in `.annot` format; they can be reduced
and must contain a `duration_sec` special value.

<h3>Methods</h3>

Annotation files from multiple recordings are pooled into a single combined annotation set, which is then attached to a synthetic in-memory EDF spanning the total duration required. The enrichment analysis described for the single-sample command is then applied to this merged dataset. A background annotation demarcating the total observable time is required, as it defines the reference interval against which seed and query co-occurrence is evaluated. Results reflect population-level co-occurrence patterns across all contributing recordings.

<h3>Parameters</h3>

| Option | Example | Description |
| ---- | ---- | ---- |
| `bg` | `B` | A background annotation is _required_ in the multi-sample case |
| `a-list` | `list.txt` | Text file with IDs and annotation files |
| `merged` | `m` | Root name for temporary combined annotation file, e.g. `m.annot` |

All other parameters are as described [above](#overlap) for the [`OVERLAP`](intervals.md#overlap) command.


## MEANS

_Calculates signal means conditional on annotations_

Reports the means of signals during certain annotations, and
optionally the mean values in the flanking regions just before and
just after those annotations.

This command requires the signals to have similar sampling rates.

<h3>Methods</h3>

For each annotation class, all sample points falling within annotated intervals are identified and their mean amplitude is computed. When a flanking window is requested, the same mean is additionally computed over the equal-duration interval immediately preceding and following each annotation event. All signal samples are used directly without further normalization; if per-instance stratification is requested, means are computed separately for each individual annotation instance rather than pooled across the class.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
|`sig`|`sig=C3,C4` | Optional, one or more signals |
|`annot`| `annot=N2,N3` | One or more annotation classes |
|`w`| `w=5` | Flanking window (seconds) to consider before and after each annotation |
|`by-instance` | | Report means stratified by annotation class _and_ instance IDs |


!!! info
    Note that the flanking regions are not checked for what annotation they contain: i.e. if there are
    contiguous annotations of the same class, then the flanking regions will contain the same annotation. 
    ```
    class instance start stop
     A     i1       10    20
     A     i2       20    30  <- 'flanking' regions for this are also 'A' 
     A     i3       30    40
     A     i4       40    50
     B     i1       50    60  <- flanking regions for this B are non-B
     A     i5       60    70
    ```

<h3>Output</h3>

Means by channel and annotation (strata: `CH` x `ANNOT`)

| Variable | Description |
| ----- | ---- | 
| `M` | Mean of signal for this annotation class |
| `L` | Mean of all left-flanking regions (if `w>0`) |
| `R` | Mean of all right-flanking regions (if `w>0`) |

Means by channel and annotation class/instance (option: `by-instance`, strata: `CH` x `ANNOT` x `INST`)

| Variable | Description |
| ----- | ---- | 
| `M` | Mean of signal for this annotation class |
| `L` | Mean of all left-flanking regions |
| `R` | Mean of all right-flanking regions |


<h3>Example</h3>

This command will typically be performed for a channel in which the mean value is interpretable, i.e. not raw EEG channels.

For example, using [`MEANS`](intervals.md#means) to get the mean 15-Hz wavelet power per sleep stage:

```
luna s.lst -o out -s 'CWT sig=C3 fc=15 cycles=7 & MEANS sig=C3_cwt_mag annot=N1,N2,N3,R,W'
```


## PEAKS

_Find peaks in signals_

The command identifies peaks (local minima and maxima) in signals, and caches those sample-points for use in
subsequent commands, primarily [`TLOCK`](#tlock).

<h3>Methods</h3>

Local maxima are identified as sample points whose amplitude exceeds that of both neighboring samples. Optionally, local minima are detected by the same criterion applied to the negated signal. Candidate peaks may be restricted to a top percentile by amplitude, retaining only those above the specified quantile threshold within the recording. Regions of signal clipping — defined as runs of three or more consecutive equal-valued samples — are excluded from peak detection. Accepted peak positions are stored in a named cache for use by subsequent time-locked averaging commands.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
|`sig`|`sig=C3,C4` | Optional, one or more signals |
|`cache`| `cache=p1` | Name of cache |
|`epoch`| | Perform by epoch |
|`min` | | Find minima as well as maxima |
|`min-only` | | Only find minima |
|`clipped` | `clipped=3` | Do not count clipped regions as peaks, defined as 3 or more equal values |
|`percentile` | `percentile=10` | Only take top P percentile of peaks |

<h3>Output</h3>

No output; this command only stores peaks in a subject-specific cache object internally (i.e. they are available for this individual
in subsequent Luna commands).

<h3>Example</h3>

See the example with [`TLOCK`](#tlock) below.


## Z-PEAKS

_Z-score method to find signal peaks_

This command provides an implementation and minor extension of a
simple peak finding heuristic previously described
[here](https://stackoverflow.com/questions/22583391/peak-signal-detection-in-realtime-timeseries-data/22640362#22640362).
(Ref: Brakel, J.P.G. van (2014). "Robust peak detection algorithm using z-scores).").

This method calculates a running mean and SD over a signal, and
defines peaks as regions above (or below) a set number of SD units.
This allows some control over the types of peaks detected, through
several reasonably intuitive parameters:

 - _lag_ (window size) : higher values mean more smoothing, which impacts the
 sensitivity to long-term shifts in the mean of a signal; for
 stationary time series, you should use a higher _lag_; to capture
 time-varying trends, use a lower _lag_

 - _influence_ : the extent to which detected peaks influence the
  baseline (0 = no influence, 1 = complete influence).  For stationary
  series, use low/zero _influence_ values; using higher numbers will
  better capture abrupt changes in the baseline of time-series

 - _threshold_ : the number of SD units above the moving average.
  This can be set based on the expected rate: e.g. approximately,
  assuming normality, a value of 3.5 SD units corresponds to a rate of
  ~0.00047, or 1 in 2,128 (i.e. in R `pnorm(3.5,lower.tail=F)*2`)

Luna also allows for imposing some absolute min/max amplitude and
duration thresholds on detected peaks, for both a "core" peak region,
and for flanking regions.  Also, it allows detected peaks to be saved
as [annotations](annotations.md).

<h3>Methods</h3>

`Z-PEAKS` applies the smoothed z-score algorithm of Brakel (2014) to detect peaks in a signal. A running mean and standard deviation are maintained over a sliding window of `w` seconds. At each sample point, the signal value is expressed in units of the current window's standard deviation relative to its mean; if this z-score magnitude exceeds the `th` threshold, the sample is flagged as belonging to a peak region. The `influence` parameter controls how much a detected peak modifies the adaptive baseline: a value of 0 excludes peak samples from updating the running mean and SD entirely, while a value of 1 incorporates peak samples fully, allowing the baseline to track abrupt level shifts. A global interquartile-range-based robust SD is substituted whenever the local window SD falls below a numerical epsilon. Contiguous flagged regions may be required to meet minimum duration thresholds (`sec` for the core peak region, `sec2` for an optional flanking region at a lower threshold `th2`), and any region whose z-score exceeds an upper ceiling (`max`) is discarded. Within each accepted peak region, the sample with the highest absolute amplitude is identified as the peak apex and may be stored in a named cache for use by [`TLOCK`](intervals.md#tlock), or written as an annotation.

<h3>Parameters</h3>

_Main parameters_

| Parameter | Example | Description |
| --- | --- | --- |
| `sig` | `H1,H2` | Signals to process (if absent, do all) |
| `w` | 2 | Window (seconds) — i.e. the _lag_ parameter above |
| `influence` | 0.1 | Influence parameter between 0 and 1 (default 0.01) |
| `th` | 3.5 | Threshold parameter (in SD units) | 

_Secondary parameters_

| Parameter | Example | Description |
| --- | --- | --- |
| `max` | 2 | Maximum peak threshold (SD units), i.e. ignore very large peaks if >0 |
| `sec` | 0 | Minimum peak duration (seconds) |
| `th2` | 2 | Flanking region threshold (SD units) |
| `sec2` | 2 | Flanking region duration (seconds) |
| `negatives` | | Ignore negative peaks |

_Creating annotations based on detected peaks_

| Parameter | Example | Description |
| --- | --- | --- |
| `annot` | `peaks` | Save an internal annotation channel called e.g. `peaks` |
| `add-flanking` | 1 | Add e.g. 1 second to each peak when creating the new annotation |


<h3>Outputs</h3>

No formal output, other than some notes to the console. The primary output of this command is to create an [annotation](annotations.md)
based on detected peaks currently.


<h3>Example</h3>

Detect positive-going peaks in `EEG` using a 5-second lag window and a z-score
threshold of 3.5, writing results as an annotation class `zpks`:

```
luna s.lst -s 'Z-PEAKS sig=EEG w=5 th=3.5 annot=zpks'
```

Use a secondary threshold to also capture the flanking regions around each peak,
and cache the sample-point indices for use with [`TLOCK`](#tlock):

```
luna s.lst -o out.db -s 'Z-PEAKS sig=EEG w=5 th=3.5 sec=0.1 th2=2 sec2=0.05 max=10 annot=zpks cache=c1
                          & TLOCK cache=c1 sig=EEG w=2'
```

## TLOCK

_Time-locked signal averaging_

Given a set of points in a _cache_ (e.g. as constructed by the
[`PEAKS` command](#peaks) or similar, calculate signal means that are
synced to those points, plus/minus a fixed number of seconds.

<h3>Methods</h3>

[`TLOCK`](intervals.md#tlock) constructs a time-locked signal average by extracting fixed-width windows of a signal centred on a set of reference time-points held in a named cache (e.g. peak apices stored by [`PEAKS`](intervals.md#peaks), `Z-PEAKS`, or [`SPINDLES`](spindles-so.md#spindles)). All specified signals must share the same sampling rate. For each cached sample-point index, a symmetric window of ±`w` seconds is defined; windows extending beyond recording boundaries or spanning a discontinuity are excluded. The retained windows are assembled into a matrix and the element-wise mean (and median) across windows is computed at each time offset, yielding the average event-locked waveform. An optional normalisation step (`np`) divides the mean trace by the average value computed over the leading and trailing `np` fraction of the window, providing a baseline-relative representation. If `tolog` is set, signal values are log-transformed before averaging. If `phase` is specified, values are interpreted as circular angles in radians and binned into the requested number of phase bins rather than producing a linear average.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
|`sig`|`sig=C3,C4` | Optional, one or more signals |
|`cache`|`cache=p1` | Cache name to use, e.g. generated by [`PEAKS`](intervals.md#peaks) or similar |
|`w` | `w=1.5` | Window size (seconds) |
|`tolog`| | Take the log of the signal |
|`phase` | `phase=20` | Assume signal is a phase (circular) and use this many bins to summarize |
|`verbose` | | Show the entire matrix (all points) rather than just averaging |
|`np` | `np=0.2` | Normalization points, e.g. 20% of start/end of window |
|`same-channel` | | Constrain output to cases where the `sig` channel equals the source channel (`CH == sCH`) |


<h3>Output</h3>


By channel (strata: `CH` plus any cache factors)

| Variable | Description |
| ----- | ---- |
| `N` | Number of intervals used in averaging |
| `N_ALL` | Total number of intervals |

(`N` may be less than `N_ALL` if windows are requested at discontinuities, i.e. so the window can't be placed.)

Channel values by time-point (strata: `CH` x `SEC` plus any cache factors)

| Variable | Description |
| ----- | ---- |
| `M` | Signal mean at this time-point |


Channel values by interval and time-point (option: `verbose`, strata: `CH` x `N` x `SEC` plus any cache factors)

| Variable | Description |
| ----- | ---- |
| `V` | Signal value at this time-point |


<h3>Example</h3>

Here we detect N2 spindles, using the `cache-peaks` option to save the spindle _peak_ (largest central negative peak) under a cache called `p1`.  We
then use those defined positions in [`TLOCK`](intervals.md#tlock) (i.e. via the `cache=p1` option) and request an average window of +/- 0.5 seconds, to plot the raw EEG signals:

```
luna s.lst -o out.db -s 'MASK ifnot=N2 & RE &
                         SPINDLES sig=EEG fc=15 cache-peaks=p1 &
                         TLOCK cache=p1 sig=EEG w=0.5 ' 
```

```
  detecting spindles around F_C 15Hz for EEG
  wavelet with 7 cycles
  smoothing window = 0.1s
  detection thresholds (core, flank, max)  = 4.5, 2x
  core duration threshold (core, min, max) = 0.3, 0.5, 3s
  basic mean-based multiplicative threshold rule
  merged nearby intervals: from 450 to 425 unique events
  filtering at 13 to 17, ripple=0.02 tw=4
  QC'ed spindle list from 425 to 400
  estimated spindle frequency is 12.9894
  estimated spindle density is 2.00501
 ..................................................................
 CMD #4: TLOCK
   options: cache=p1 sig=EEG w=0.5
  included 400 of 400 intervals for strata 1 CH=EEG;F=15; for channel EEG
```


Looking at the [`TLOCK`](intervals.md#tlock) output in `out.db`:

```
  [TLOCK]       : CH sCH sF         : 1 level(s)    : N N_ALL
                :                   :               : 
  [TLOCK]       : SEC CH sCH sF     : 125 level(s)  : M
```

We see two extra strata: `sCH` and `sF` modify the `CH` and `CH` x
`SEC` strata.  These represent the _seed_ strata (thus the `s` prefix)
and reflect the different conditions under which [`SPINDLES`](spindles-so.md#spindles) gives
output.  In this particular case, `sCH` is simply `EEG` (as is `CH`),
and `sF` is 15 (i.e. from `fc=15`).  Here, the seed factors refer to
which set(s) of points were generated by [`SPINDLES`](spindles-so.md#spindles) and are being used
from the cache; in contrast, `CH` represent which signal we are
currently averaging.  These need not be the same (as below).

We can force them to be the same by adding the [`TLOCK`](intervals.md#tlock) option
`same-channel`. i.e. if we had 64 channels of EEG, then [`SPINDLES`](spindles-so.md#spindles)
would save 64 levels of `sCH` for each frequency; we would not
necessarily want all 64 x 64 = 4096 combinations of `CH` and `sCH` to
be output (e.g. including the time-locked average of `F3` synchronized
to spindles detected at `O2`, etc).  Thus `same-channel` would, in
this instance, only report the 64 averages, i.e. for spindles detected
_in that same channel_.

The first set of outputs simply tell us how many intervals were found:
```
destrat out.db +TLOCK -r CH sCH sF
```
```
ID      CH   sCH   sF     N   N_ALL
id01   EEG   EEG   15   400     400
```
This reports 400, matching the number of spindles detected for this channel (see log output above).

To see the actual signal average, here we'll directly extract the table using _lunaR_:
```
k <- lp$proj()
k$import_db("out.db")
d <- k$table("TLOCK", "CH_SEC_sCH_sF")
plot( d$SEC , d$M , type="l" ) 
abline(h=0) 
```

![img](../img/tlock1.png)

i.e. here we see the characteristic spindle waveform.


In the second example, we'll create a second set of channels to plot
against the 400 spindle peaks.  Note, these can be completely
arbitrary other channels, but in this instance we'll generate wavelet
coefficients (via [`CWT`](power-spectra.md#cwt)) for wavelets with central frequency values of
1 Hz to 20 Hz in 1 Hz increments.  Then we'll ask [`TLOCK`](intervals.md#tlock) to plot the time-locked
average of each wavelet coefficient, but all time-locked to the fast spindle peaks.
i.e. as a proof-of-principle, we'd expect to see sigma-frequency wavelets increase in
power in this interval. 

```
luna s.lst -o out.db -s 'MASK ifnot=N2 & RE &
                         CWT sig=EEG fc-inc=1,20,1 cycles=7 &
                         SPINDLES sig=EEG fc=15 cache-peaks=p1 &
                         TLOCK cache=p1 sig=[EEG_cwt_mag_][1:20] w=0.5 ' 
```

To plot all signatures in R:

```
k <- lp$proj()
k$import_db("out.db")
d <- k$table("TLOCK", "CH_SEC_sCH_sF")
p20 <- grDevices::hcl.colors(20, "Viridis")
plot( d$SEC , d$M , type="n" , xlab = "Time (sec)" , ylab = "CWT coef" )
for (f in 1:20 ) {
 ch <- paste( "EEG_cwt_mag" , f , sep="_" )
 lines( d$SEC[ d$CH == ch ] , d$M[ d$CH == ch ] , lwd=2 , col = p20[f] ) 
}
abline(v=0)
# adhoc legend
for (f in 1:20 ) {
 lines( c(-0.35,-0.3) , c(100+f*6,100+f*6) , lwd=2, col=p20[f] )
 text( -0.4 , 100+f*6 , f , cex=0.7 ) 
}
```

![img](../img/tlock2.png)

---

## S2C

_Segment oscillatory activity into cycle annotations and compute cycle-locked summaries_

[`S2C`](intervals.md#s2c) (Signal-to-Cycle) detects oscillatory cycles in a filtered signal by tracking
positive-to-negative zero-crossings. Each detected cycle spans a full positive and
negative half-wave; cycles are filtered by duration and magnitude and written back
as interval annotations. Optional outputs include per-cycle morphological metrics,
cross-channel summaries, cycle-locked waveforms, and phase/time density grids.

[`S2C`](intervals.md#s2c) is conceptually similar to [`SPINDLES`](spindles-so.md#spindles) and
[`SO`](spindles-so.md#so) but is generalisable to any oscillatory signal and
frequency range.

<h3>Methods</h3>

[`S2C`](intervals.md#s2c) segments an oscillatory signal into individual cycles by tracking zero-crossings of a (typically band-pass filtered) seed signal. By default, cycle boundaries are defined at positive-to-negative zero-crossings; each cycle therefore spans one complete negative half-wave followed by one positive half-wave. Sub-sample crossing times are obtained by linear interpolation between adjacent samples. Within each putative cycle, the positive and negative peak apices are located by searching for the global maximum and minimum in the respective half-waves. Morphological metrics — half-wave durations, peak amplitudes measured from the zero baseline, peak-to-peak amplitude, half-wave slopes (amplitude change per unit time), and peak sharpness — are computed for each cycle. Duration and amplitude filters are applied to retain only cycles meeting specified thresholds. Accepted cycles are written back to the EDF as interval annotations, with optional separate positive and negative half-wave annotations, zero-duration peak-point annotations, and twelve uniformly spaced phase-bin annotations generated by piecewise-linear time-warping of the cycle onto a canonical phase grid. Cross-channel outputs are computed by warping each secondary signal onto the same 12-bin phase grid for each detected cycle, yielding mean phase-aligned waveforms and circular statistics.

Fractional sampling rates, including below 1 Hz (for example, one sample every 2 or 30 seconds), are supported. Cycle detection and time-domain window validation use the actual sampling rate when checking for recording gaps. `t-min` and `t-max` apply to the interpolated boundaries reported as `T0_S` and `T1_S`, including equality at the limits.

The existing automatic half-wave limits are retained: supplying a total `t-min` or `t-max` also sets the corresponding minimum or maximum for **each** half-wave to half that value, unless overridden explicitly or disabled with `no-halfwave-t`. Consequently, an asymmetric cycle can pass the total-duration limit and still fail a half-wave limit. This correction does not change that selection policy.

With `time-domain`, a peak-centred window must be complete: its full width must fit within the recording's sampled support and must not span a recording gap. Windows extending before the start are rejected, rather than clipped to zero. The same eligibility applies to `TD_USED_PCT`, window metrics, mean grids, bootstrap intervals, and time/amplitude density grids. `SEC` labels retain enough precision to distinguish submillisecond bins; `time-window=0.004 time-bin=0.0001` produces 41 distinct coordinates from −0.002 to +0.002 seconds.

**Corrected output compatibility:** per-cycle metrics use the documented `SEED × CYCLE` strata (earlier versions wrote `SEED × N`). Cycle numbering remains zero-based. Crossing-based duration selection, complete-window counts, and fractional-rate results can differ from earlier outputs because of these fixes.

<h3>Parameters</h3>

<h4>Core inputs</h4>

| Parameter | Example | Description |
|---|---|---|
| `sig` | `sig=C3,C4` | Signal(s) to analyse (and, by default, to segment) |
| `seed` | `seed=C3` | Seed signal(s) used for cycle detection; defaults to `sig` |
| `all-by-all` | | Currently redundant: multi-channel output already includes every seed–signal combination; behavior is unchanged |
| `waves` | `waves=SW` | Base label for written cycle annotations (default `waves`) |
| `half-waves` | `half-waves=NREM` | Write positive/negative half-wave annotations; exact boolean tokens enable/disable, otherwise the complete value is the base label |
| `peak-points` | `peak-points=PK` | Write zero-duration peak-point annotations for positive and negative peaks |
| `waves-bins` | | Write 12 phase-bin annotations (B01–B12) warped from the cycle |
| `waves-bins-class` | | With `waves-bins`, write one class per bin (e.g. `bins_B01` … `bins_B12`) rather than a single class with instance IDs `B01`–`B12` |
| `rise-fall` | `rise-fall=ISO` | Write `RISE` (trough-to-peak) and `FALL` (peak-to-trough) annotations; boolean or base label, as for `half-waves` |

For `half-waves`, only complete, case-insensitive tokens `0`, `1`, `N`, `NO`, `F`, `FALSE`, `Y`, `YES`, `T`, and `TRUE` are treated as booleans. A bare option or true token uses the wave base label; false disables half-wave annotations. Longer names keep their spelling: `half-waves=NREM` creates `NREM_POS` and `NREM_NEG`, and names starting with T/Y are preserved as well.

Phase bins are warped from four points per cycle: the cycle start (`0`), the first peak (`1/4`), the second peak (`3/4`) and the cycle end (`1`). With the default positive-to-negative segmentation, the first peak is the trough, so `B01`–`B03` run from the zero-crossing down to the trough, `B04`–`B09` rise from trough to peak, and `B10`–`B12` fall from the peak back to the next zero-crossing. `rise-fall` uses the same trough and peak, so `RISE` spans exactly `B04`–`B09` and `FALL` spans `B01`–`B03` plus `B10`–`B12`. Because each cycle boundary falls in the middle of one of the two segments (`FALL` by default; `RISE` with `pos2neg=F`), that segment is written as two adjacent pieces per cycle, one at each end of the cycle; apply `MAKE-ANNOTS flatten` if you need them joined. Cycles lacking either peak are skipped. With `waves-bins-class`, the per-bin classes use `.` as the instance ID (or the seed label, with `add-channel-inst-label`).

<h4>Cycle duration filters</h4>

| Parameter | Default | Description |
|---|---|---|
| `t-min` | `2.0` | Minimum total cycle duration (seconds) |
| `t-max` | `20.0` | Maximum total cycle duration (seconds) |
| `t-min-neg` | `1.0` | Minimum negative half-wave duration (seconds) |
| `t-max-neg` | `10.0` | Maximum negative half-wave duration (seconds) |
| `t-min-pos` | `1.0` | Minimum positive half-wave duration (seconds) |
| `t-max-pos` | `10.0` | Maximum positive half-wave duration (seconds) |
| `no-halfwave-t` | | Disable automatic half-wave duration defaults |

<h4>Magnitude filters</h4>

| Parameter | Default | Description |
|---|---|---|
| `mag-percentile` | `0.8` | Retain cycles above this within-recording magnitude percentile (0–1) |
| `mag-z` | `0.5` | Retain cycles above this within-recording magnitude z-score |

<h4>Output control</h4>

| Parameter | Default | Description |
|---|---|---|
| `emit-seed` | | Emit seed-level summary statistics (SEED stratum) |
| `emit-per-cycle` | | Emit per-cycle metrics (SEED × CYCLE stratum) |
| `emit-sig` | | Emit cross-channel seed-by-signal summaries (SEED × SIG stratum) |
| `emit-ph-grid` | | Emit 360° phase-bin mean waveform (SEED × SIG × PH) |
| `emit-ph-amp` | | Emit phase × amplitude density matrix |
| `emit-td-grid` | | Emit time-domain waveform grid (SEED × SIG × SEC) |
| `emit-td-summary` | | Emit time-domain window summary metrics (TD_*) |
| `emit-asym` | | Emit positive/negative half-wave asymmetry metrics |
| `emit-mad` | | Emit MAD in addition to mean and median for continuous outputs |
| `emit-se` | | Emit bootstrap SE and CI for mean grids |
| `amp-bins` | `10` | Number of amplitude bins for density matrices |
| `time-window` | `100` | Time-domain window half-width in seconds |
| `time-bin` | `1` | Time-bin size in seconds |
| `time-lock` | `pos` | Time-lock anchor: `pos` (positive peak) or `neg` |
| `bootstrap` | | Enable bootstrap SE/CI for mean grids |
| `bootstrap-n` | `1000` | Number of bootstrap resamples |
| `bootstrap-ci` | `0.95` | Bootstrap CI level |

<h3>Output</h3>

<h4>SEED — seed-level summary</h4>

Output strata: `SEED` (with `emit-seed`)

| Variable | Description |
|---|---|
| `N_PRE` | Cycles detected before magnitude filtering |
| `N_POST` | Cycles retained after magnitude filtering |
| `DUR_POS` | Mean positive half-wave duration (seconds) |
| `DUR_NEG` | Mean negative half-wave duration (seconds) |
| `DUR` | Mean total cycle duration (seconds) |
| `DUR_ZC_NEG` | Mean zero-crossing → negative peak duration |
| `DUR_NEG_ZC` | Mean negative peak → zero-crossing duration |
| `DUR_ZC_POS` | Mean zero-crossing → positive peak duration |
| `DUR_POS_ZC` | Mean positive peak → zero-crossing duration |
| `AMP_POS` | Mean positive-peak amplitude (from baseline) |
| `AMP_NEG` | Mean absolute negative-peak amplitude |
| `AMP_P2P` | Mean peak-to-peak amplitude |
| `SLOPE_POS` / `SLOPE_NEG` | Mean absolute half-wave slopes |
| `SHARP_POS` / `SHARP_NEG` | Mean peak sharpness |
| `DUR_RATIO` | Mean pos/neg half-wave duration ratio [`emit-asym`] |
| `AMP_ASYM` / `SLOPE_ASYM` / `SHARP_ASYM` | Half-wave asymmetry metrics [`emit-asym`] |

All continuous variables also have `_MD` (median) variants; add `emit-mad` for `_MAD`.

<h4>SEED × BIN — cycle-locked seed waveform (12 bins)</h4>

| Variable | Description |
|---|---|
| `MEAN` | Mean seed value in each phase bin (B01–B12) |

<h4>SEED × CYCLE — per-cycle metrics</h4>

Output strata: `SEED × CYCLE` (with `emit-per-cycle`). Includes all morphological
metrics (durations, amplitudes, slopes, sharpness) per cycle, plus `T0_S`/`T1_S`
(start/stop times in seconds).

<h4>SEED × SIG — cross-channel summary</h4>

Output strata: `SEED × SIG` (with `emit-sig`)

| Variable | Description |
|---|---|
| `D` | Mean waveform peak-to-peak amplitude |
| `TAU_MAX_DEG` | Phase (degrees) of mean waveform peak |
| `SINFIT_OVER_P2P` | Sinusoidal fit amplitude / peak-to-peak amplitude |
| `CIRC_MEAN_DEG` | Circular mean phase of per-cycle peaks |
| `R` | Resultant vector length of per-cycle peak phases |
| `CC_LAG` | Cross-correlation lag (seconds) |
| `CC_R` | Cross-correlation at lag |
| `DT` | Mean lag to nearest local extremum (seconds) |

<h3>Example</h3>

Detect slow oscillations in EEG, annotate cycles and compute cross-channel coupling
to spindle-band power:

```
% Filter to 0.5-4 Hz slow oscillation band
FILTER sig=EEG bandpass=0.5,4

% Segment into cycles, emit summaries
S2C sig=EEG,spindle_power seed=EEG
 ...   waves=SO half-waves peak-points=SO_PEAK
 ...   emit-seed emit-sig
 ...   t-min=0.8 t-max=2.5
 ...   emit-ph-grid emit-td-grid
```

Extract seed-level results and per-channel coupling:
```
destrat out.db +S2C -r SEED
destrat out.db +S2C -r SEED SIG

% With emit-per-cycle
destrat out.db +S2C -r SEED CYCLE -v T0_S T1_S
```

---

## WAVEFORMS

_Dump annotation-defined waveforms to binary `.lwf` shards_

!!! alpha "Alpha"
    This command is at an early stage of development and is not yet ready for
    general use. Its options and output are likely to change, and its
    documentation may be incomplete.

## --waveforms

_Summarise a folder of dumped `.lwf` shards_

!!! alpha "Alpha"
    This command is at an early stage of development and is not yet ready for
    general use. Its options and output are likely to change, and its
    documentation may be incomplete.

See also [`WAVEFORMS`](#waveforms) above.
