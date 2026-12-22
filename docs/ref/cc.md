# Cross-signal analyses

These commands span several levels of cross-signal analysis: simple time-domain
similarity ([`CORREL`](cc.md#correl), [`XCORR`](cc.md#xcorr)), frequency-domain dependence ([`COH`](cc.md#coh), [`PSI`](cc.md#psi)),
Hilbert-phase synchrony and lag profiling ([`IPC`](cc.md#ipc)), wavelet-based coupling and
connectivity ([`CC`](cc.md#cc)), and more general nonlinear or directional models ([`MI`](cc.md#mi),
[`GP`](cc.md#gp)). In practice, the right choice depends on whether you want overall
similarity, spectral coupling, phase synchrony, time lag, or a more explicitly
directed model.

| Command | Type | Description |
| ----- | ----- | ----- |
| [`CORREL`](#correl) | Time-domain linear dependence | Pairwise channel correlation |
| [`XCORR`](#xcorr) | Time-domain lag / alignment | Cross-correlation |
| [`COH`](#coh) | Frequency-domain linear dependence | Pairwise channel coherence |
| [`PSI`](#psi) | Directed spectral connectivity | Phase slope index (PSI) connectivity metric |
| [`IPC`](#ipc) | Hilbert-phase synchrony / lag profile | Instantaneous phase coherence |
| [`CC`](#cc) | Wavelet coupling / connectivity | Coupling (dPAC) and connectivity (wPLI) |
| [`MI`](#mi) | Nonlinear dependence | Mutual information |
| [`GP`](#gp) | Directed autoregressive model | Granger prediction |

## COH

_Calculates pairwise spectral coherence across channels_

The [`COH`](cc.md#coh) function calculates the [magnitude-squared
coherence](https://en.wikipedia.org/wiki/Coherence_(signal_processing))
for pairs of signals with similar sampling rates.

<h3>Methods</h3>

Spectral coherence between channel pairs is estimated via Welch's overlapping-segment method. The cross-spectral density and the two auto-spectral densities are averaged across overlapping windowed segments, and magnitude-squared coherence is derived as the squared modulus of the cross-spectrum divided by the product of the two auto-spectra. In addition to the standard (real-valued) magnitude-squared coherence, the imaginary part of coherence (ICOH) and the lagged coherence (LCOH) are reported; the latter two metrics are insensitive to volume conduction of zero-lag common sources and are therefore preferred for assessing genuine neural synchrony. Outputs are summarized both within canonical frequency bands and, optionally, at individual frequency bins across the full spectrum.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
|`sig`|`sig=C3,C4` | An optional parameter, to specify which channels to calculate  pairwise coherence between |
|`sig1`|`sig1=C3,C3` | Instead of `sig`, specify all `sig1` by `sig2` channel pairs |
|`sig2`|`sig2=F3,F4` | As above |
|`sr` | `sr=125` | Optionally, set sample rates to `sr` if different for a particular channel (i.e. to ensure that all signals have similar sampling rates) |
|`spectrum` | `spectrum` | Output full cross-spectra coherence rather than just in frequency bands (delta, theta, etc) |
|`epoch` | `epoch` |  A flag to output coherence statistics for per epoch as well as the whole signal |
|`epoch-spectrum` | `epoch-spectrum` |  A flag to output full cross-spectra coherence statistics for each epoch/channel pair |
|`min` | `min=0.5` | Lower frequency for spectra (default: no lower limit) |
|`max` | `max=50` | Upper frequency for spectra (default 20) |
|`segment-sec` | `segment-sec=4` | Welch segment length in seconds (default 4) |
|`segment-inc` | `segment-inc=2` | Welch segment overlap in seconds (default 2; must be less than `segment-sec`) |
|`hann` | `hann` | Use a Hann taper (default: 50% Tukey) |

!!! warning
    If requesting the full `spectrum` and `epoch`-level analyses for a large number of channels, the output database may be __very large...__  In this case, you should use 
    [text-table](../luna/args.md#text-tables) mode output (with `-t`) for better performance when working with the output (as _destrat_ can be slow otherwise, for datasets with 
    very large numbers of strata).

Using `sig1` and `sig2` instead of `sig` can be more efficient, if you
are only interested in particular combinations of pairs.  For example,
to see the pairwise coherences between one channel and four others: 
```
 sig1=C3 sig2=F3,F4,O1,O2
```
This will only evaluate four pairs (whereas `sig=C3,F3,F4,O1,O2` would
evaluate 10 pairs, even if some pairwise comparisons are not of
interest).


<h3>Output</h3>


Coherence for power bands  (`B` x `CH1` x `CH2`)  

| Variable | Description |
| ----- | ---- | 
| [`COH`](cc.md#coh) | Magnitude-squared coherence | 
| `ICOH` | Imaginary coherence | 
| `LCOH` | Lagged coherence | 

Full cross-spectra coherence (option: `spectrum`, strata: `F` x `CH1` x `CH2`)  

| Variable | Description |
| ----- | ---- | 
| [`COH`](cc.md#coh) | Magnitude-squared coherence | 
| `ICOH` | Imaginary coherence | 
| `LCOH` | Lagged coherence | 
| `CSPEC` | Cross-spectrum magnitude (dB) | 
| `RCOH` | Real part of the coherency (`RCOH` + i `ICOH` is the complex coherency) | 
| `PHASE` | Cross-spectral phase, in radians (positive = `CH1` ahead) | 

Coherence for power bands, per epoch (option: `epoch`, strata: `E` x `B` x `CH1` x `CH2`)  

| Variable | Description |
| ----- | ---- | 
| [`COH`](cc.md#coh) | Magnitude-squared coherence | 
| `ICOH` | Imaginary coherence | 
| `LCOH` | Lagged coherence | 

Full cross-spectra, per epoch (option: `epoch` and `spectrum`, strata: `E` x `F` x `CH1` x `CH2`)  

| Variable | Description |
| ----- | ---- | 
| [`COH`](cc.md#coh) | Magnitude-squared coherence | 
| `ICOH` | Imaginary coherence | 
| `LCOH` | Lagged coherence | 
| `CSPEC` | Cross-spectrum magnitude (dB) | 
| `RCOH` | Real part of the coherency (`RCOH` + i `ICOH` is the complex coherency) | 
| `PHASE` | Cross-spectral phase, in radians (positive = `CH1` ahead) | 


!!! hint "Cross-spectral phase"
    If `CH2` is a copy of `CH1` delayed by &tau; seconds, `PHASE` = 2&pi;f&tau;: the slope of
    `PHASE` across frequency is the time lag (as summarized by [`PSI`](#psi)), and a
    non-zero intercept indicates a constant phase offset rather than a delay. To
    average across individuals, average the complex coherency (`RCOH` and `ICOH`)
    and then take its angle, rather than averaging `PHASE`. For slow series (e.g.
    1-Hz power series from `PSD add=`), set `segment-sec` (and a smaller
    `segment-inc`, the overlap) to match the frequency resolution needed, and use
    `epoch` so that segments do not span gaps in masked data.

<h3>Example</h3>


To estimate the cross-spectra (up to 20 Hz) between the two EEG channels during NREM2
sleep for the [tutorial](../tut/tut1.md) individual `nsrr02`:

```
luna s.lst nsrr02 -o out.db -s 'MASK ifnot=N2 & RE \
                                & COH spectrum max=20 sig=EEG,EEG(sec)'
```

Loading this into [_lunaR_](../ext/R/index.md), 

```r
library(luna)
k <- lp$proj()
k$import_db("out.db")
```
and extracting the relevant data frame:
```
d <- k$table("COH", c("CH1", "CH2", "F"))
```
and plotting:
```
plot( d$F, d$COH , type="l" , 
      xlab="Frequency (Hz)" , ylab="Coherence" , 
      ylim=c(0,1) , lwd=2, col="red")
```

![img](../img/coh.png){width="100%"}

Following other reports ([for example](https://www.ncbi.nlm.nih.gov/pubmed/9682192)), we see peaks
in EEG coherence especially for the low delta and sigma frequencies
during NREM sleep.  Naturally, the precise interpretation of coherence
analysis (like any sleep EEG analysis) depends on the exact choice of montages,
referencing and other technical and subject-level details, not to mention the 
potential for artifact (e.g. as illustrated [here](artifacts.md#suppress-ecg)).


## CORREL

_Calculates pairwise Pearson correlation between signals_

[`CORREL`](cc.md#correl) estimates pairwise correlation coefficients between signals,
either for the whole signal, or epoch-by-epoch.  When epoch-level
statistics are requested, Luna also reports the mean and median of all
per-epoch statistics for a given channel pair.

As of v0.27, Luna also provides functions to incorporate spatial channel distance (i.e.
for the EEG/MEG context) of channels, and to find disjoint sets of highly correlated channels.

<h3>Methods</h3>

Pairwise Pearson product-moment correlation coefficients are computed between all specified channel pairs, either over the entire recording or separately for each epoch. When spatial channel geometry is provided, inter-electrode Euclidean distances are used to contextualize the correlation values, and a greedy algorithm can be applied to identify disjoint subsets of strongly correlated channels for dimensionality reduction or channel selection purposes.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ---- | 
| `sig`    | `sig=C3,C4,F3,F4` | Optionally specify which signals to correlate (otherwise, do all) |
| `sig1`    | `sig=C3,C4` | Alternatively, only evaluate all `sig1` by `sig2` pairs |
| `sig2`    | `sig=F3,F4` | As above |
| `sr`     | `sr=128` | Resample channels to this sample rate, if they are not already at that rate |
| `epoch`   | `epoch` | Display per-epoch correlations, and estimate mean and median correlation across epochs | 

<h6>Epoch-level correlations</h6>

By default, the correlations from [`CORREL`](cc.md#correl) are based on the entire signal. 
To instead estimate channel-pair correlations based on
aggregating epoch-level correlations, use the `ch-epoch` option.  This is often likely
more robust to artifacts.  In particular, if you also use `ch-median`
then the final correlation is the median of epoch-level correlations
(otherwise, default = mean).  In general, when using the [`CORREL`](cc.md#correl) command, it is probably
advisable to always add `ch-epoch ch-median`.

| Parameter | Example | Description |
| --- | --- | --- |
|`ch-epoch` |  | Base overall correlations on aggregate summaries of epoch-level correlations |
|`ch-median` | | Use the median (instead of the mean) when applying `ch-epoch` |

<h6>Including EEG channel topographies</h6>

For high-density EEG/MEG studies, [`CORREL`](cc.md#correl) can produce some simple
metrics that flag pairs of channels that are more correlated than might
be expected given their topographical similarity.  This may be indicative
of artifact or bridging, etc.

To include spatial distances in correlations, it is first necessary to
have previously attached a set of channel locations via the
[`CLOCS`](spatial.md#clocs) command prior to running [`CORREL`](cc.md#correl).  An example map (for a
64-channel EEG) can be found
[here](http://zzz-luna.org/dist/luna/clocs/clocs64): e.g. 

```
  CLOCS clocs=clocs64
  CORREL sig=${eeg}
```
Channel locations are translated to a cosine similarity (-1 to +1, where +1 is
most similar) and are output as the `S` variables from the [`CORREL`](cc.md#correl) command:
``` 
   destrat out.db +CORREL -r CH1 CH2
```
This allows easy plotting of correlation against spatial proximity, e.g. to spot extreme outliers. 
(Note: assuming the same map has been used, `S` will obviously be the same for all individuals.)


[`CORREL`](cc.md#correl) also supports `ch-spatial-threshold` and `ch-spatial-weight`.


<h6>Disjoint sets of highly correlated channels</h6>

CORREL now prints disjoint sets of highly correlated channels (as
defined by the `ch-high` option), with `CHS` stratifier, if
the `ch-high` option is given.


<h3>Output</h3>

Whole-signal correlations for pairs of channels (strata: `CH1` x `CH2`) 
 
| Variable | Description | 
| ---- | ---- | 
| `R` | Pearson product moment correlation |
| `R_MEAN` | (If `epoch` is specified) the mean of epoch-level correlations |
| `R_MEDIAN` | (If `epoch` is specified) the median of epoch-level correlations |
| `S` | If channel locations attached for this pair, the cosine similarity (based only on map) |

Whole-signal correlations for pairs of channels (option: `epoch`, strata: `E` x `CH1` x `CH2`) 
 
| Variable | Description | 
| ---- | ---- | 
| `R` | Per-epoch Pearson product moment correlation |


Channel-level summaries (strata: `CH`)

| Variable | Description |
| ---- | ---- |
| `SUMM_MEAN` | Mean correlation with all other channels |
| `SUMM_N`    | Number of other channels this is correlated with |
| `SUMM_MIN`  | Minimum correlation for this channel |
| `SUMM_MAX`  | Maximum correlation for this channel |
| `SUMM_HIGH` | Number of correlations (i.e. channels) above `ch-high` |
| `SUMM_LOW`  | Number of correlations (i.e. channels) below `ch-low` |


Disjoint sets of highly correlated channels (option: `ch-high`, strata: _none_ )

| Variable | Description |
| ---- | ---- |
| `SUMM_HIGH_N` | Total number of disjoint sets in the data |
| `SUMM_HIGH_CHS` | Comma-delimited list of channels in this highly-correlated set |


Disjoint sets of highly correlated channels (option: `ch-high`, strata: `CHS`)

| Variable | Description |
| ---- | ---- |
| `N` | Number of channels in this disjoint set |
| `SET` | Channels in this disjoint set |



<h3>Example</h3>

Here we consider the epoch-by-epoch correlation between the two EOG
channels for [tutorial](../tut/tut1.md) subject `nsrr02`.  Using
[_lunaC_](../luna/args.md) to estimate and report correlations at
the epoch level:

```
luna s.lst nsrr02 -o out.db -s 'MASK if=W & RE \
                                & STAGE \
                                & CORREL epoch verbose sig=EOG(L),EOG(R)'
```
Note that the above command also reports the manually-assigned stage of each epoch (with the [`STAGE`](hypnograms.md#stage) 
command, which we can use later when plotting results:

Using [_lunaR_](../ext/R/index.md) to examine the output (in R):

```
library(luna)
```

We'll attach the output database just created:

```
k <- lp$proj()
k$import_db("out.db")
```

Examining the contents with `k$strata()`:
```
k$strata()
```
```text
Command    Strata
CORREL    CH1_CH2
CORREL    CH1_CH2_E
MASK    EMASK
RE    BL
STAGE    E
```			

First, extract the stage table so it can be joined to the correlations
by individual and epoch:

```
ss <- k$table("STAGE", "E")
```

Second, we'll extract the epoch-by-epoch correlations:

```
d <- k$table("CORREL", c("CH1", "CH2", "E"))
d <- merge(d, ss[, c("ID", "E", "STAGE")], by = c("ID", "E"))
```

Viewing data-frame `d`, note that the epochs (`E`) do not start at 1,
because we previously restricted this analysis to sleep epochs:

```
head(d)
```

```
      ID    CH1    CH2   E         R
1 nsrr02 EOG(L) EOG(R)  92 0.5052592
2 nsrr02 EOG(L) EOG(R)  93 0.7998685
3 nsrr02 EOG(L) EOG(R)  98 0.4698097
4 nsrr02 EOG(L) EOG(R)  99 0.3147986
5 nsrr02 EOG(L) EOG(R) 100 0.3153311
6 nsrr02 EOG(L) EOG(R) 101 0.6581321
```

Finally, we can plot these epochs: 

```
plot( d$E , d$R , col = lp$stgcol( d$STAGE ) , pch=20 , ylab="L-R EOG correlation", xlab="Epoch", ylim=c(-1,1) )
abline( h=0 , lty=2 )
```

![img](../img/correl.png){width="100%"}

For this particular individual, there seems to be a clear and
interesting pattern, in which we see that REM epochs (in red) are more
likely to show _negative_ correlations between the left and right EOG,
reflecting the deviations due to eye-movements during REM.


<h6>Disjoint sets of highly correlated channels</h6>

CORREL now prints disjoint sets of highly-correlated channels (as defined by the `ch-high` option):
channels, with `CHS` stratifier, e.g.

``` 
destrat out.db +CORREL -r CHS
```
```
ID     CHS     N       SET
ID01   1       2       Fp2,AF4
ID01   2       2       F3,F1
ID01   3       3       F2,FC2,FZ
ID01   4       6       C2,CP2,P2,P4,CPZ,PZ
ID01   5       2       CP4,CP6
ID01   6       2       P3,P1
ID01   7       2       P6,P8
ID01   8       4       PO4,O2,POz,OZ
```

i.e. here we have 8 groups (`CHS`), where `N` is the number of channels in
that group.
 

The baseline CORREL output will list the total number of channels with highly correlated partners: 
``` 
destrat out.db +CORREL
```

```
ID    SUMM_HIGH_CHS                     SUMM_HIGH_N
ID01  CPZ,P4                            2
ID02  NA                                0
ID03  NA                                0
ID04  CP2,CP6                           2
ID05  NA                                0
ID06  NA                                0
ID07  P3,TP7                            2
ID08  P1,P2,P7,P8                       4
ID09  CP2,O2,OZ,P4,POz                  5
ID10  NA                                0
ID11  AF4,C4,CP2,CP6,F2,F4,F6,FC2,FC4   9
ID11  P1,P7                             2
ID12  AF4,FC4,P4,TP8                    4
... etc ...
```

 
<h6>Spatial thresholding</h6>
 
Note that these statistics/sets are optionally influenced by
`ch-spatial-threshold`, which only includes channel pairs that are
_below_ a certain similarity (i.e. not neighbouring).  You can look at
the distribution of `S` from the output of `+CORREL -r CH1 CH2` (see
above).  Based on the above example map with 57 channels present in
the EDF, something like 0.8 excludes ~222 out of the ~1600 pairs,
i.e. on average, this will exclude the closest ~4 channels for each
channel (4 * 57 = 228).  Valid arguments are between -1 and +1.
 
With spatial thresholding, channel pairs with a spatial similarity above threshold
are excluded from all correlational analyses.   The column `SUMM_N` gives the number of
included channels after this step.

```
  CORREL  sig=${eeg} ch-epoch ch-spatial-threshold=0.8 ch-high=0.98 '
```

i.e.
```
luna s.lst -o out.db \
           -s 'CLOCS file=clocs64
	       REFERENCE sig=${eeg} ref=A1,A2
	       CORREL sig=${eeg} ch-epoch ch-spatial-threshold=0.8 ch-high=0.98 '
``` 
 

<h6>Spatial weighting</h6>
  
The argument `ch-spatial-weight` only impacts the `SUMM_MEAN`
output, which is the mean of the absolute value of correlations for a
channel, with all other channels. (Note, this used not to take the
absolute value, but I've changed this behavior just now, along w/ the
other changes to CORREL).
 
As above, `SUMM_MEAN` may be based on epoch-level stats (after taking
the mean/median of those) or on whole-recording signals.  In addition,
`SUMM_MEAN` is only based on below threshold channel pairs, if
`ch-spatial-threshold` has been set.  Setting `ch-spatial-weight` will
weight the correlation, multiplying each absolute correlation by a
weight factor determined by the cosine similarity between the channel
pairs, before summing for that channel.   The weight is set such that
more nearby channels have less weight -- i.e. if one is trying to pick 
up on more distal channel pairs that still have high correlations in the signals.
 
Luna defines the weight as:
``` 
  W = ( ( 1 - S ) / 2 )^X
```

i.e. we scale similarity `S` from ( -1 , +1 ) to ( 0 , 1 ) and then we
optionally take the `X`^th power, i.e. so that with higher `X` values
we put even less weight on nearby channel pairs.  The default is 2.
e.g. for a linear effect, use:
 
```
ch-spatial-weight=1 
``` 
 

## CC

_Calculates coupling and connectivity metrics_

The [`CC`](cc.md#cc) command uses complex Morlet wavelets to estimate cross-frequency coupling (currently
[dPAC](https://pubmed.ncbi.nlm.nih.gov/26231622/)) and, for
inter-channel connectivity, the weighted phase lag index
([wPLI](https://pubmed.ncbi.nlm.nih.gov/21276857/)). It implements a
time-shifting randomization to generate the null distributions of
these metrics.

!!! note
    Although [`CC`](cc.md#cc) currently only implements these two
    metrics, in future releases other coupling and connectivity metrics
    will be added within this framework (e.g. the coherence metrics
    currently performed using [`COH`](cc.md#coh)).

For one of more signals, phase-amplitude coupling is estimated by the
dPAC method, if the `pac` option is specified.  The phase and
amplitude of the signal is estimated using wavelets, with center
frequencies of `fc` and `fc2` for phase and amplitude components
respectively, where `fc` is expected to be of lower frequency than
`fc2`.  Multiple frequencies for either the phase (`fc`) or amplitude
(`fc2`) can be specified with a comma-delimited list, e.g. `fc=1,2,4`.
Alternatively, a grid of frequencies can be specified by using
`fc-range=1,20` instead of `fc`; here, it is also required to specify
`num`, e.g. `num=20`, which generates 20 `fc` values evenly spaced on
a log scale, between 1Hz and 20Hz. The `linear` option will force the grid
to be uniform on a linear, not log, scale instead. When considering phase-amplitude
coupling, only pairs where the phase frequency (`fc`) is lower than
the amplitude frequency (`fc2`) are retained for analysis.

As well as the wavelet center frequency, one can specify
the bandwidth of the wavelet, via the wavelet time-domain full width
at half maximum (FWHM), following [this
convention](https://www.biorxiv.org/content/10.1101/397182v1.full.pdf).
See the [`CWT-DESIGN`](power-spectra.md#cwt-design) command for more
details, i.e.  to better understand the implication of setting a
particular FWHM for the frequency domain properties of the wavelet.
In general, smaller FWHM values (in the time-domain) correspond to
broader FWHM in the frequency domain (i.e. a wider range of
frequencies above and below the center frequency will be captured).

!!! hint "Default FWHM values"
    If no FWHM values are specified, Luna will use a default value based
    on the frequency of the wavelet.  For this, we seed on the default
    values selected in the Cox & Fell manuscript described in [this
    vignette](../vignettes/rcox.md).  In that manuscript, they used
    wavelet center frequencies of 0.5 to 30 Hz, evenly spaced on a log
    space, and paired these with 35 FWHM values evenly-spaced on a log
    scale from 5 to 0.25.  For an arbitrary frequency, Luna will therefore
    use the following relation to generate a reasonable default value for the FWHM,
    which maintains equal frequency domain FWHM values on a log-scale:
    ```
    exp(-0.7316762 * ln(F) + 1.1022791 )
    ```

<h3>Methods</h3>

Phase-amplitude coupling is estimated using the debiased phase-amplitude coupling (dPAC) metric, which corrects for the bias inherent in standard PAC estimators. Instantaneous phase and amplitude are extracted at specified center frequencies using complex Morlet wavelets parameterized by their time-domain full width at half maximum (FWHM). For each phase–amplitude frequency pair, dPAC is computed from the correlation between amplitude and a complex exponential of the phase, with a bias correction applied to account for the autocorrelation of the amplitude signal. Statistical inference is performed by circularly time-shifting the amplitude time series within each epoch to generate an empirical null distribution. The observed metric is expressed as a z-score relative to this distribution, both per epoch and for the whole recording. For the whole recording, the observed statistic and each null replicate are formed from sums pooled over all epochs. Between-channel connectivity is assessed using the weighted phase lag index (wPLI), which quantifies the consistent asymmetry of the imaginary component of the cross-spectrum and is robust to volume conduction of zero-lag sources. Both within-channel PAC and between-channel wPLI can be evaluated at grids of frequencies specified on linear or logarithmic scales.

<h3>Parameters</h3>

Core parameters

| Parameter | Example | Description |
| ---- | ----- | ----- |
| `sig` | `sig=C3,C4` | Optionally specify channels (default is to include all) |
| `fc` | `fc=11,15` | Specify wavelet center frequency/frequencies (phase) |
| `fwhm` | `fwhm=1,1` | Wavelet FWHM value(s) (phase) |
| `fc2` | `fc2=11,15` | For PAC: as `fc` for amplitude |
| `fwhm2` | `fwhm2=1,1` | For PAC: as `fwhm` for amplitude |
| `nreps` | `nreps=1000` | Number of randomized, surrogate time series generated |
| `pac` | `pac` | Estimate within-channel phase-amplitude coupling metrics |
| `xch` | `xch` | Estimate between-channel connectivity metrics |

<!---
| `xpac` | `xpac` | Estimate between-channel phase-amplitude coupling metrics |
--->

Secondary parameters (primarily for specifying grids of frequency/FWHMs to test)

| Parameter | Example | Description |
| ---- | ----- | ----- |
| `fc-range` | `fc-range=1,20` | Specify range of center frequencies (requires `num`) (phase) |
| `fwhm-range` | `fwhm-range=5,0.25` | Specify range of FWHM values (requires `num`) (phase) |
| `num` | `num=20` | Number of intervals (evenly spaced on log scale) for `fc-range` or `fwhm-range` (phase) |
| `fc-range2` | `fc-range2=1,20` | For PAC: as `fc-range2` for amplitude |
| `fwhm-range2` | `fwhm-range2=5,0.25` | For PAC: as `fwhm-range2` for amplitude |
| `num2` | `num2=20` | For PAC: as `num` for amplitude |
| `length` | `length=10` | Wavelet duration (in seconds) |
| `linear` | `linear`| For ranges (e.g. `fc-range`) evenly space on a linear scale |
| `no-epoch-output` | `no-epoch-output` | Suppress all epoch-level output |

That is, `fc-range` and `num` would be used _instead of_ `fc`, etc.

<h3>Output</h3>

Whole-signal level metrics (strata: `CH1` x `CH2` x `F1` x `F2`)

| Variable | Description |
| ---- | ---- |
| `CFC` | 0/1 for whether this metric is a cross-frequency contrast (i.e. `F1` != `F2`) |
| `XCH` | 0/1 for whether this metric is a cross-channel contrast (i.e. `CH1` != `CH2` ) | 
| `dPAC` | Debiased phase-amplitude coupling metric, pooled over all epochs |
| `dPAC_Z` | Empirical Z-score for pooled `dPAC` versus the pooled time-shift null |
| `wPLI` | Weighted phase-lag index connectivity metric, pooled over all epochs |
| `wPLI_Z` | Empirical Z-score for pooled `wPLI` versus the pooled time-shift null |

!!! note "Whole-recording versus epoch-level statistics"
    The whole-recording values are not means of the epoch-level values.
    For each test, Luna accumulates the sums that define the statistic over all
    epochs, and computes the statistic once from those totals:
    `dPAC = |Σ (exp(iφ) − m_e) · A²| / N`, where `m_e` is the mean phase vector of
    epoch `e` and `N` is the total number of samples, and
    `wPLI = |Σ Im(Sxy)| / Σ |Im(Sxy)|`. Each null replicate applies a random
    circular shift within every epoch and is pooled in the same way. `dPAC_Z` and
    `wPLI_Z` compare the observed pooled statistic with these pooled null
    replicates, so they use all the data. In contrast, a mean of epoch-level
    Z-scores does not grow with recording length. Because of this, pooled
    whole-recording values can differ substantially from the average of the
    epoch-level rows. In particular, `wPLI` from short epochs is biased upward,
    and this bias largely disappears when pooled.

Epoch-level metrics (strata: `E` x `CH1` x `CH2` x `F1` x `F2`)

| Variable | Description |
| ---- | ---- |
| `dPAC` | Debiased phase-amplitude coupling metric |
| `dPAC_Z` | Empirical Z-score for `dPAC` based on time-shuffling |
| `wPLI` | Weighted phase-lag index connectivity metric |
| `wPLI_Z` | Empirical Z-score for `wPLI` based on time-shuffling |

<h3>Example</h3>

See this [vignette](../vignettes/rcox.md) for an application of both dPAC and wPLI metrics.

Here, using two EEG channels from the second individual in the [tutorial](../tut/tut1.md) dataset, we extract only N2 sleep and consider
wPLI between the two channels at a grid of 50 frequencies, linearly spaced between 1 and 25 Hz:
```
luna s.lst 2 -o out.db
             -s 'MASK ifnot=NREM2 & RE &
                 CC sig=EEG,EEG(sec) fc-range=1,25 num=50 nreps=200 linear xch'
```

Extracting the output as follows:

```
destrat out.db +CC -r F1 F2 CH1 CH2
```

We can plot the wPLI (left) and corresponding Z-score (the empirical value derived from randomization, right):

![img](../img/cc_wpli.png){width="100%"}

That is, we see significant connectivity between these two central channels in the spindle/sigma frequency band during N2 sleep.


!!! warning "Scaling the number of tests"
    Although this is designed to run reasonably efficiently, if you have lots of channels and/or lots of
    frequencies and want to look at cross-frequency coupling between all pairs, then run time can get slow (...very slow...)
    especially if you are using randomization to estimate Z scores (`nreps`) and/or have lots of individuals in the datasets.
    Therefore, try to focus these analyses and start small...


## PSI

_Calculates the phase slope index across channels_

Estimates the [phase slope
index](http://doc.ml.tu-berlin.de/causality/) between pairs of
channels, and provides a single-channel summary of net PSI (i.e.  net
sender versus recipient).

All channels must have the same sampling rate. At least two channels are
required. With fewer, [`PSI`](cc.md#psi) produces no output.

<h3>Methods</h3>

The phase slope index (PSI; Nolte et al., 2008) is a directed connectivity
measure based on how consistently the phase of the cross-spectrum changes
across a frequency band.

The data are split into non-overlapping blocks of `eplen` seconds (default 4 s).
Any samples left over at the end are not used. Within each block, the
cross-spectrum is estimated by Welch's method. Segments are `seglen` seconds long
(default `eplen`/2), Hann-windowed and 50% overlapping. For each channel pair
_i_, _j_ and each frequency band, raw PSI is

```
PSI_RAW(i,j) = Σ_f Im( conj(C_ij(f)) · C_ij(f+δf) )
```

where `C_ij` is the complex coherency and the sum runs over adjacent frequency
bins within the band. **A positive `PSI(CH1,CH2)` means that `CH1` leads, or is
the sender to, `CH2`.** A negative value means the reverse.

The reported `PSI` is `PSI_RAW` divided by its jackknife standard deviation
(`STD`), estimated by leaving out one `eplen` block at a time. This makes it a
Z-like statistic: values beyond about ±2 are conventionally taken as evidence of
directed flow.

The channel-level (net) PSI is computed the same way, from the row sum
`Σ_j PSI_RAW(i,j)`. A positive value means the channel is predominantly a sender
in that band. Because the jackknife SD is computed for the sum itself, the net
`PSI` is **not** the sum of the pairwise standardized `PSI` values.

<h3>Frequency bands</h3>

Specify the bands in one of three ways. Note that `w` means different things in
the first and third forms.

 - **`f` (and optionally `w`):** one or more centre frequencies, each giving a
   band from `f-w` to `f+w`. Here `w` is a **half-width** (default `w=3`), so
   `f=13.5 w=2.5` gives 11–16 Hz. Every `f-w` must be above 0 Hz.

 - **`f-lwr` and `f-upr` only:** explicit bands. Use single values for one band,
   or equal-length comma-delimited lists for several. For example,
   `f-lwr=1,4,8 f-upr=4,8,12` gives 1–4, 4–8 and 8–12 Hz.

 - **`f-lwr`, `f-upr`, `w` and `r`:** a sliding series of bands. Centre
   frequencies run from `f-lwr` to `f-upr` in steps of `r` Hz, and each band is
   `w` Hz **wide**, i.e. ±`w`/2 around its centre. Bands whose lower edge would
   be at or below 0 Hz are skipped.

If no band is given, a single band spanning all frequencies above DC up to the
Nyquist frequency is used.

Bands are mapped onto the discrete frequency bins of the `seglen` FFT. The `F`
stratum is the midpoint of the first and last bins actually used, and `F1`,
`F2` and `NF` report those bins. So with the default 2-second segments (0.5 Hz
bins), a requested band edge such as 0.75 Hz will be rounded to a neighbouring
bin.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
|`sig`|`sig=C3,C4,F3,F4` | Channels to analyse (required; all pairs) |
|`f` | `f=10,12,15` | One or more centre frequencies (Hz) |
|`w` | `w=2` | With `f`: band half-width (Hz; default 3). With `f-lwr`/`f-upr`/`r`: full band width (Hz) |
|`f-lwr`| `f-lwr=1,4,8` | Lower band edge(s), or the first centre frequency when `r` is given |
|`f-upr`| `f-upr=4,8,12` | Upper band edge(s), or the last centre frequency when `r` is given |
|`r` | `r=1` | Step between centre frequencies (Hz), used with `f-lwr`, `f-upr` and `w` |
|`epoch`| | Run PSI separately within each epoch and report epoch-level output |

Secondary parameters:

| Parameter | Example | Description |
| --- | --- | --- |
|`eplen` | `eplen=5` | Block length (seconds) for cross-spectra and the jackknife (default 4) |
|`seglen` | `seglen=2.5` | Welch segment length (seconds; default `eplen`/2), 50% overlap |
|`double-entry` | `double-entry=T` | Report pairwise PSI for both `CH1,CH2` and `CH2,CH1` (default: only once per pair, as listed in `sig`) |
|`verbose` | | Also report `PSI_RAW` and `STD`, plus `APSI`, `APSI_RAW` and `ASTD` at the channel level |
|`dynam` | | Summarise epoch-level PSI dynamics across the night (implies `epoch`; see [`EPDYN`](dynamics.md#epdyn)) |

<h3>Output</h3>

Analysis parameter output (strata: `F`; not produced with `epoch`)

| Variable | Description |
| ---- | ---- |
| `F1` | Lowest frequency bin in the band (Hz) |
| `F2` | Highest frequency bin in the band (Hz) |
| `NF` | Number of frequency bins in the band |

Channel-level output (strata: `F` x `CH`)

| Variable | Description |
| ---- | ---- |
| [`PSI`](cc.md#psi) | Net PSI for this channel (`PSI_RAW` / `STD`); positive means net sender |
| `PSI_RAW` | Raw net PSI (option: `verbose`) |
| `STD` | Jackknife SD of raw net PSI (option: `verbose`) |
| `APSI` | Standardized sum of absolute pairwise PSI, i.e. directed involvement regardless of direction (option: `verbose`) |
| `APSI_RAW` | Raw sum of absolute pairwise PSI (option: `verbose`) |
| `ASTD` | Jackknife SD of `APSI_RAW` (option: `verbose`) |

Channel-pair output (strata: `F` x `CH1` x `CH2`)

| Variable | Description |
| ---- | ---- |
| [`PSI`](cc.md#psi) | Standardized PSI; positive means `CH1` leads `CH2` |
| `PSI_RAW` | Raw PSI (option: `verbose`) |
| `STD` | Jackknife SD of raw PSI (option: `verbose`) |

With `epoch`, the channel-level and channel-pair tables are written per epoch
(strata: `E` x `F` x `CH` and `E` x `F` x `CH1` x `CH2`). Each epoch is analysed
independently, so it must contain at least two `eplen` blocks for the jackknife.
With the default `eplen=4`, 30-second epochs give seven blocks.

<h3>Example</h3>

Slow-oscillation band (0.5–1.5 Hz) PSI across four midline channels during N2:

```
luna s.lst -o out.db -s 'MASK ifnot=N2 & RE & PSI sig=FZ,CZ,PZ,OZ f=1 w=0.5'
destrat out.db +PSI -r F CH1 CH2
destrat out.db +PSI -r F CH
```

Here, positive `PSI` for (`FZ`,`CZ`), (`FZ`,`PZ`) and (`CZ`,`PZ`) would indicate
anterior-to-posterior flow in the slow-oscillation band, as expected for
travelling slow waves. Zero-lag measures such as [`XCORR`](cc.md#xcorr) or
[`COH`](cc.md#coh) cannot detect this.

See also the [walk-through](https://zzz-luna.org/luna-walkthrough/p5/conn) for another application of [`PSI`](cc.md#psi).

## XCORR

_Efficient cross-correlation analysis_

This command computes pairwise cross-correlation functions between signals using
the FFT, and estimates the lag (delay) between each pair of channels. All
channels must have the same sampling rate, and at least two are required.

[`XCORR`](cc.md#xcorr) always works epoch by epoch: one cross-correlation per
epoch, using the current epochs (30-second epochs by default). The `epoch`
option only controls whether per-epoch results are also written. The
whole-recording results summarise across epochs.

<h3>Methods</h3>

For each epoch and channel pair, the full linear cross-correlation function is
computed with the convolution theorem. The signals are zero-padded, transformed
by FFT, multiplied (one by the conjugate of the other) and inverse-transformed:

```
XC(k) = Σ_n CH2[n+k] · CH1[n]
```

This is the **raw sum of cross-products**. The signals are not mean-centred and
the result is not normalized, so `XCORR` values are not correlation
coefficients. They scale with signal amplitude (units µV²) and with epoch
length. Use them to compare lags within a pair, not to compare across pairs or
recordings.

The delay is the lag with the largest **absolute** cross-correlation, searched
over `c-w` to `c+w` seconds. Because it uses the absolute value, a strong
anti-correlation (for example, from opposite polarity) can also define the
delay.

**A positive delay means `CH1` leads `CH2`**, i.e. `CH2` matches `CH1` as it
was _k_ samples earlier. This is the same convention as [`PSI`](cc.md#psi),
where positive values mean `CH1` is the sender. Whole-recording rows are written
for both orderings of each pair, with opposite signs.

Two kinds of whole-recording delay are reported:

 - **`D_MN`/`D_MD` (and `S_MN`/`S_MD`):** the mean and median of the per-epoch
   delays. The median is usually the more robust of the two.
 - **`D` (and `S`):** the peak of the cross-correlation function averaged over
   epochs.

!!! hint "Set `w`"
    By default (`w=0`) there is no lag limit. Every possible lag within the
    epoch is searched (up to ±30 s for 30-second epochs), and `c` is ignored.
    Occasional distant peaks can then distort the per-epoch delays, especially
    `D_MN`. With `verbose`, every lag is written. In practice, set `w` to a
    physiologically plausible maximum lag, e.g. `w=0.1` for EEG channel pairs.

<h3>Parameters</h3>

| Parameter | Example | Description |
| --- | --- | --- |
| `sig` | `sig=C3,C4,F3,F4` | Channels to analyse (required; at least two) |
| `w` | `w=0.1` | Maximum lag (seconds) either side of `c` to search for the delay (default 0, meaning no limit) |
| `c` | `c=0.5` | Centre of the lag search window (seconds; default 0), i.e. search from `c-w` to `c+w`; positive means `CH1` leads. Ignored if `w=0` |
| `epoch` | | Also write per-epoch delays |
| `verbose` | | Also write the epoch-averaged cross-correlation function at each lag |

<h3>Output</h3>

Whole-recording pairwise delays (strata: `CH1` x `CH2`, both orderings):

| Variable | Description |
| --- | --- |
| `D_MN` | Mean of per-epoch delays (seconds; positive means `CH1` leads `CH2`) |
| `D_MD` | Median of per-epoch delays (seconds) |
| `S_MN` | Mean of per-epoch delays (samples) |
| `S_MD` | Median of per-epoch delays (samples) |
| `D` | Delay at the peak of the epoch-averaged cross-correlation (seconds) |
| `S` | Delay at the peak of the epoch-averaged cross-correlation (samples) |

Lag-wise cross-correlation function (option: `verbose`; strata: `CH1` x `CH2` x `D`, where `D` is the lag in samples):

| Variable | Description |
| --- | --- |
| `T` | Lag (seconds) |
| `XCORR` | Raw cross-correlation (sum of cross-products) at this lag, averaged over epochs |

Per-epoch delays (option: `epoch`; strata: `E` x `CH1` x `CH2`, one ordering per pair):

| Variable | Description |
| --- | --- |
| `D` | Delay for this epoch (seconds; positive means `CH1` leads `CH2`) |

<h3>Example</h3>

```
luna s.lst -o out.db -s 'MASK ifnot=N2 & RE & XCORR sig=FZ,CZ,PZ,OZ w=0.1'
destrat out.db +XCORR -r CH1 CH2
```

For channels sharing a common reference, delays are typically zero or one
sample. For directed lead–lag estimates within a frequency band, see
[`PSI`](cc.md#psi) or [`IPC`](cc.md#ipc) with `w`.

## MI

_Calculates pairwise mutual information metrics across channels_
 
[`MI`](cc.md#mi) estimates [mutual information](https://en.wikipedia.org/wiki/Mutual_information), a
measure of statistical dependence between two signals, using a simple
histogram-based estimator as described in _Analyzing Neural Time Series Data_
by Mike X Cohen. For each channel pair, Luna discretizes the sample values of
the two signals into bins, estimates the marginal entropies _H(X)_ and _H(Y)_
and the joint entropy _H(X,Y)_, and then reports the corresponding mutual
information statistic.

In addition to raw [`MI`](cc.md#mi), Luna reports two normalized pairwise variants:

- `TOTCORR` = _MI / min[ H(X), H(Y) ]_
- `DTOTCORR` = _MI / H(X,Y)_

These provide bounded, scale-adjusted summaries of dependence for a channel
pair. `JINF`, `INFA`, and `INFB` give the underlying joint and marginal
entropies used to derive these statistics.

Signals are first discretized into histogram bins. The number of bins is chosen
using one of three rules: Freedman-Diaconis (default), Scott, or Sturges, as
described in Cohen.

<h3>Methods</h3>

Mutual information between channel pairs is estimated using a histogram-based approach. Each signal is independently discretized into a fixed number of bins determined by one of three data-adaptive bin-number rules (Freedman-Diaconis, Scott, or Sturges). The marginal and joint probability distributions are estimated from the resulting histograms, and marginal entropies H(X), H(Y) and joint entropy H(X,Y) are computed from these distributions. Mutual information is then derived as MI = H(X) + H(Y) − H(X,Y). Normalized variants — total correlation (MI normalized by the minimum marginal entropy) and dual total correlation (MI normalized by joint entropy) — provide scale-adjusted effect sizes bounded in [0,1]. Statistical significance can be assessed by permutation: the time series of one channel is randomly shifted, and the distribution of MI under the null hypothesis of independence is estimated from the permutation replicates.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ----- | ----- | 
| `sig` | `sig=C3,C4,F3,F4` | Optionally specify channels (default is to include all) |
| `epoch` | `epoch` | Calculate and report MI and other measures per epoch |
| `scott` | `scott` | Use Scott's rule to determine bin number |
| `sturges` | `sturges` | Use Sturges' rule to determine bin number |
| `permute` | `permute=1000` | Estimate empirical significance via permutation, e.g. with 1000 null replicates |

!!! alert
    [`MI`](cc.md#mi) can be slow when run with `permute` and/or `epoch`, because the
    histogram-based MI estimation is repeated for each permutation and/or epoch.

<h3>Output</h3>

Output for the whole signal (strata: `CH1` x `CH2`)

| Variable | Description |
| ---- | ---- |
| [`MI`](cc.md#mi) | Mutual information |
| `TOTCORR` | Total correlation |
| `DTOTCORR` | Dual total correlation |
| `JINF` | Joint entropy |
| `INFA` | Marginal entropy of first signal |
| `INFB` | Marginal entropy of second signal |
| `NBINS` | Number of bins |

Output per-epoch, with `epoch` (option: `epoch`, strata: `E` x `CH1` x `CH2`)

| Variable | Description |
| ---- | ---- |
| [`MI`](cc.md#mi) | Mutual information |
| `TOTCORR` | Total correlation |
| `DTOTCORR` | Dual total correlation |
| `JINF` | Joint entropy |
| `INFA` | Marginal entropy of first signal |
| `INFB` | Marginal entropy of second signal |

Output for permutation test (option: `permute`)

| Variable | Description |
| ---- | ---- |
| `EMP`   | Empirical p-value for mutual information statistic |
| `Z`     | Z-statistic |


## GP

_Granger-style directed predictability analysis_

[`GP`](cc.md#gp) estimates asymmetric, autoregressive predictability between pairs of
signals. For each channel pair, Luna fits two univariate AR models and one
bivariate AR model, then compares prediction error variances to quantify
directional influence in the time domain:

```
Y2X = log( var(X | X past) / var(X | X past, Y past) )
X2Y = log( var(Y | Y past) / var(Y | Y past, X past) )
```

Positive values indicate that including the other channel improves prediction.
For a pair reported as `CH1` and `CH2`, `Y2X` means predictability from `CH2`
to `CH1`, and `X2Y` means predictability from `CH1` to `CH2`.

Internally, [`GP`](cc.md#gp) works epoch-by-epoch. Within each epoch, Luna splits the data
into non-overlapping windows of length `w`, detrends and rescales each window,
fits the AR models, writes epoch-level results, and then reports cross-epoch
means at the end. If a frequency grid is requested, Luna also decomposes the
directed influence over frequency using the fitted bivariate AR model.

The implementation is adapted from the BSMART toolbox `armorf.m` and
`pwcausal.m` routines in [Cui et al. 2008](https://pubmed.ncbi.nlm.nih.gov/18599267/),
with the multichannel AR fitting itself based on the recursive method of
[Morf et al. 1978](https://ieeexplore.ieee.org/document/1454870). The
frequency-resolved output is therefore a **spectral Granger profile** evaluated
at the requested frequency grid, not a separate band-averaged estimator. In
practice, `f=` and `f-log=` define a lower bound, upper bound, and number of
frequency points; Luna then reports `X2Y` and `Y2X` at each individual
frequency `F`, and the non-epoch output is the mean of those epoch-level
spectral estimates rather than a single model fit over the entire recording.

As with other Granger-style approaches, these outputs should be interpreted as
directed **predictability** under the fitted AR model, not as proof of direct
physiological causation.

<h3>Methods</h3>

Directed predictability between channel pairs is assessed using a Granger-style autoregressive (AR) framework. Within each epoch, the data are divided into short non-overlapping windows; each window is detrended and normalized before fitting univariate AR models for each channel separately and a bivariate AR model for the channel pair jointly. Directed influence from channel Y to channel X is quantified as the log ratio of the univariate prediction error variance (using X's own past alone) to the bivariate prediction error variance (using both X's and Y's pasts). Positive values indicate that including the other channel's history improves prediction. AR coefficients are estimated using the recursive Morf–Vieira method. When a frequency grid is requested, the fitted bivariate AR model is transformed to the spectral domain to yield a frequency-resolved Granger causality profile, evaluated at the requested grid points. Final outputs are averages of epoch-level estimates.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ----- | ----- |
| `sig` | `sig=C3,C4,F3,F4` | Required list of signals to analyse, all pairwise |
| `w` | `w=500` | Analysis window length in milliseconds within each epoch |
| `order` | `order=50` | Autoregressive model order in milliseconds |
| `bic` | `bic=20` | Maximum AR order searched by BIC, in samples |
| `bic-ms` | `bic-ms=100` | Maximum AR order searched by BIC, in milliseconds, rounded to the nearest sample. Use either `bic` or `bic-ms`. |
| `f` | `f=1,25,20` | Linear frequency grid as lower,upper,count |
| `f-log` | `f-log=1,25,20` | Log-spaced frequency grid as lower,upper,count |
| `reverse` | `reverse` | Fit the models to time-reversed data within each epoch (see below) |

!!! hint "Time-reversed GP"
    Instantaneous (zero-lag) mixing, such as volume conduction, a shared reference or
    series derived from the same spectrum, together with unequal noise levels, can make
    Granger-style measures show a spurious direction. With `reverse`, the data in each
    epoch are reversed in time before fitting. A genuine directed effect then swaps
    direction (`X2Y` and `Y2X` exchange roles), whereas an asymmetry produced by mixing or
    SNR does not (Haufe et al., 2013, _NeuroImage_). Run GP twice, with and without
    `reverse` (e.g. using [`TAG`](summaries.md#tag) to label the runs), and use the
    difference `(X2Y − Y2X) − (X2Y_rev − Y2X_rev)`: values with the same sign as
    `X2Y − Y2X` support a genuine effect, and values near zero suggest an artefact.

!!! note
    [`GP`](cc.md#gp) requires that all analysed channels have the same sampling rate.

!!! hint "Checking frequency-resolved output"
    The spectral values are a decomposition of the time-domain measure: averaged
    over a grid spanning 0 Hz to Nyquist, `X2Y` and `Y2X` should be close to the
    time-domain values. For slow derived series (e.g. 1-Hz power series from
    `PSD add=`), remember that `w` and `order` are in milliseconds: at 1 Hz,
    `w=256000 order=10000` means 256-sample windows and a 10-sample (10 s) model order.

!!! note
    `w` and `order` are specified in milliseconds but converted to whole sample
    counts internally using the current sampling rate.

!!! note "Checking model order with BIC"
    GP searches from order 1 through the specified maximum. The maximum must
    be shorter than the analysis window in samples. The search fits one
    additional bivariate model per candidate order, channel pair and epoch,
    so it is intended as a one-off check when choosing `order`. The `X2Y`
    and `Y2X` estimates always use the supplied `order`.

!!! warning
    [`GP`](cc.md#gp) assumes that each epoch can be partitioned into one or more complete
    windows of length `w`. Any partial remainder at the end of an epoch is not
    used. Also, Luna currently does not apply an explicit stationarity test.


<h3>Output</h3>

Epoch-level time-domain output (strata: `CH1 × CH2 × E`)

| Variable | Description |
| ---- | ---- |
| `Y2X` | Directed predictability from `CH2` to `CH1` |
| `X2Y` | Directed predictability from `CH1` to `CH2` |
| `BIC` | Minimum BIC score with `bic` or `bic-ms` |
| `BIC_ORDER` | Order attaining the minimum BIC, in samples |
| `BIC_ORDER_MS` | Order attaining the minimum BIC, in milliseconds |

Epoch-level frequency-resolved output with `f` or `f-log` (strata: `CH1 × CH2 × E × F`)

| Variable | Description |
| ---- | ---- |
| `Y2X` | Frequency-domain predictability from `CH2` to `CH1` at frequency `F` |
| `X2Y` | Frequency-domain predictability from `CH1` to `CH2` at frequency `F` |

Cross-epoch time-domain output (strata: `CH1 × CH2`)

| Variable | Description |
| ---- | ---- |
| `Y2X` | Mean epoch-level directed predictability from `CH2` to `CH1` |
| `X2Y` | Mean epoch-level directed predictability from `CH1` to `CH2` |
| `BIC_ORDER_MN` | Mean of the epoch-level BIC-selected orders, in samples |
| `BIC_ORDER_MD` | Median of the epoch-level BIC-selected orders, in samples |
| `BIC_ORDER_MS_MN` | Mean of the epoch-level BIC-selected orders, in milliseconds |
| `BIC_ORDER_MS_MD` | Median of the epoch-level BIC-selected orders, in milliseconds |

The BIC summaries are available with `bic` or `bic-ms` and use the epochs
included in the analysis.

Cross-epoch mean frequency-resolved output with `f` or `f-log` (strata: `CH1 × CH2 × F`)

| Variable | Description |
| ---- | ---- |
| `Y2X` | Mean epoch-level frequency-domain predictability from `CH2` to `CH1` |
| `X2Y` | Mean epoch-level frequency-domain predictability from `CH1` to `CH2` |

<h3>Example</h3>

Time-domain GP between four EEG channels, using 500 ms windows and a 50 ms AR order:

```bash
luna s.lst -o out.db -s 'GP sig=C3,C4,F3,F4 w=500 order=50'
```

Frequency-resolved GP on a linear 1-25 Hz grid:

```bash
luna s.lst -o out.db -s 'GP sig=C3,C4 w=500 order=50 f=1,25,20'
```

Inspect the mean directional estimates:

```bash
destrat out.db +GP -r CH1 CH2
```

Inspect the frequency-resolved results:

```bash
destrat out.db +GP -r CH1 CH2 F
```

---

## IPC

_Pairwise instantaneous phase coherence_

[`IPC`](cc.md#ipc) computes phase coupling between all pairs of channels from
Hilbert-based analytic signals. For each sample point it forms the instantaneous
phase difference Δφ between the two channels and summarises it across the recording
with several metrics: signed IPC, weighted IPC, phase-locking value, circular mean
phase offset, and the fraction of samples that are in-phase. With `w`, [`IPC`](cc.md#ipc) also
emits the same summaries over a lag window.

[`IPC`](cc.md#ipc) is intended for narrowband analytic signals, not raw broadband data. In
practice this means running [`HILBERT`](power-spectra.md#hilbert) first on the
channels of interest, typically with a band-pass specified via `f=` and with the
`phase` option set so that Luna creates both magnitude and phase channels.

[`IPC`](cc.md#ipc) does **not** take the Hilbert-derived phase channels directly. Instead, it
takes the original/base channel labels in `sig`, `sig1`, and `sig2`, and then
internally looks for matching Hilbert-derived channels by appending the fixed
suffixes `_ht_mag` and `_ht_ph`. For example, `IPC sig=C3,C4` expects to find
`C3_ht_mag`, `C3_ht_ph`, `C4_ht_mag`, and `C4_ht_ph`.

This means the [`HILBERT`](power-spectra.md#hilbert) output labels must match that convention exactly. In
particular, if `HILBERT tag=...` has been used to create labels such as
`C3_sigma_ht_mag` and `C3_sigma_ht_ph`, then `IPC sig=C3` will not find them.
To use [`IPC`](cc.md#ipc), the channels named in `sig` must be the base labels to which
`_ht_mag` and `_ht_ph` can be appended directly.

By default [`IPC`](cc.md#ipc) reports zero-lag synchrony only, which makes it suitable for
screening large multi-channel datasets quickly. If `w` is specified, Luna also
evaluates lagged phase synchrony over `-w` to `+w` seconds and writes those
results in a `D` stratum with lag in seconds reported as `T`.

<h3>Methods</h3>

Instantaneous phase coupling is computed from narrowband analytic signals obtained via the Hilbert transform. For each sample point, the instantaneous phase difference Δφ between a channel pair is formed from the pre-computed Hilbert phase channels, and a suite of synchrony metrics is derived from these differences across the recording: signed IPC (mean cosine of Δφ), amplitude-weighted IPC (weighted by the minimum of the two instantaneous amplitudes), phase-locking value (mean resultant length of the complex phase difference), and the proportion of samples with phase differences below a threshold. The circular mean phase offset characterizes the preferred phase relationship between channels. When a lag window is specified, the phase series of one channel is shifted across a range of time offsets, and the full set of synchrony metrics is re-evaluated at each lag, enabling characterization of the temporal profile of phase coupling.

IPC processes each retained contiguous data segment by default, without changing the caller's epoch definitions, masks, or epoch iteration state. Contig mode uses retained recording samples, independently of epoch masks; apply `RE` first to remove masked records if that is the intended scope. With `epoch`, IPC instead uses the existing unmasked epochs and writes per-epoch results. If no epochs are defined, it uses default epochs locally and leaves the caller unepoched. With no usable intervals, IPC writes no results and adds no channels. Targets with the same actual channel identity as the seed are excluded from every output, including seed-average channels.

**Summary weighting is unchanged:** each finite per-epoch (or per-contiguous-segment) statistic receives equal weight, regardless of duration or number of usable samples. `PHASE` is a circular mean of finite epoch mean phases. `N_TOT` and `N_USED` are sums over intervals; overlapping epochs can count a sample repeatedly. These summaries are not pooled sample statistics. In-phase means `abs(Δφ) < π/6` (strictly within ±30°), not merely a positive cosine.

All Hilbert magnitude and phase channels must share a finite positive sampling rate; fractional rates are retained. Amplitude and phase vectors must have matching lengths. Samples with a nonfinite phase or amplitude in either channel are excluded from usable counts, weighted sums, the gating quantile, and derived aggregates, including with `no-weights`. Numeric parameters must be finite and in their stated ranges.

By default the weight is `min(amplitude_seed, amplitude_target)`, and values below its 30th percentile are gated out. `q` changes that quantile; `th` supplies an absolute threshold and overrides `q`. `no-gate` disables gating but retains amplitude weighting. **`no-weights` disables both weighting and amplitude gating**, even if `q` or `th` is supplied; IPC logs the effective setting. The unweighted `IPC`, `PLV`, `PHASE`, and `P_INPHASE` remain available; `WIPC` summaries are missing in this mode, preserving existing behavior.

At integer sample lag `D`, each interval contributes only its available overlap of `max(0, N−|D|)` samples. Thus lag profiles use progressively shorter overlaps, rather than a common cropped support for all lags. Gates are recomputed on each shifted overlap, and `edge` trims both ends of that overlap before summary calculation. Lag summaries retain equal interval weighting. Positive `D` compares later seed samples with earlier target samples; `T=D/sampling_rate`.

<h3>Derived channels</h3>

`add-channels` writes a channel for each non-self seed–target pair containing `w(t) × cos(Δφ(t))`; this is an amplitude-weighted waveform, distinct from the normalized `WIPC` summary. `add-channels=seed` writes one channel per seed containing `Σ_target w(t) cos(Δφ(t)) / Σ_target w(t)`. With `no-weights`, these become pairwise cosines or their mean across valid non-self targets. A seed with no non-self targets adds no channel. `prefix` defaults to `IPC_`.

Values are placed at their original recording sample positions, rather than concatenating epoch slices:

- Uncovered samples (masked epochs, partial coverage, or gaps between analysis epochs) are filled with zero. Invalid pair values are omitted from seed aggregates and overlap averages; samples with no finite contribution are zero-filled. Zero is a storage fill value, not an indicator that a sample contributed to a summary.
- Gated pair samples and seed aggregates with zero total weight are zero. When epochs overlap, their finite waveform contributions are averaged at each sample; gated zeros participate in this average. This matters when quantile thresholds differ between epochs.
- `edge` affects summaries only; it does not trim the stored waveforms.
- For EDF+D, the buffer contains all retained samples in record order, retaining their original timepoints. No samples are synthesized for recording gaps. Contiguous segments are processed separately. With `add-channels`, an individual epoch spanning an EDF+D gap (for example, gap-spliced epochs) is rejected explicitly.

Derived labels must be available before computation; IPC rejects collisions instead of overwriting an existing channel.

<h3>Parameters</h3>

| Parameter | Example | Description |
|---|---|---|
| `sig` | `sig=C3,C4,F3,F4` | Channels to analyse (default: all channels) |
| `sig1` | `sig1=C3` | Alternatively, specify seed channels |
| `sig2` | `sig2=C4,F3,F4` | Non-seed channels to pair with `sig1` |
| `epoch` | | Use unmasked existing epochs (local default epochs if none) and emit per-epoch rows |
| `w` | `w=0.5` | Emit lag profiles over ±`w` seconds using progressively shorter overlaps; finite and nonnegative |
| `no-weights` | | Disable amplitude weighting and gating; `WIPC` summaries are missing |
| `no-gate` | | Disable amplitude gating while retaining weights |
| `q` | `q=0.30` | Gating quantile in `[0,1]`; default 0.30; effective only with weighting and gating |
| `th` | `th=0.5` | Nonnegative absolute gating threshold; overrides `q` |
| `edge` | `edge=1` | Nonnegative duration trimmed from both interval edges for summaries only |
| `add-channels` | `add-channels=seed` | Add pairwise weighted waveforms, or one normalized aggregate across non-self targets per seed |
| `prefix` | `prefix=IPC_` | Label prefix for new channels (default `IPC_`) |

<h3>Output</h3>

Output strata: `CH1 × CH2` for summaries; `CH1 × CH2 × E` for per-epoch rows with `epoch`. Summary and lag rows have no epoch level. Both channel levels are present on every row.

| Variable | Description |
|---|---|
| `N_TOT` | Total number of sample points examined for the channel pair |
| `N_USED` | Number of valid sample points contributing to the summaries after excluding unusable points |
| [`IPC`](cc.md#ipc) | Mean signed zero-lag coherence, i.e. the average of `cos(Δφ)` across samples; ranges from `+1` (consistently in-phase) to `-1` (consistently anti-phase), with values near `0` indicating no stable zero-lag alignment |
| `WIPC` | Weighted version of [`IPC`](cc.md#ipc) in which the per-sample weight is the minimum of the two instantaneous amplitudes; by default, very low-amplitude samples are also excluded before the summary is formed |
| `PLV` | Phase-locking value (amplitude-weighted unless `no-weights`), i.e. the magnitude of the weighted circular mean of `exp(iΔφ)`; ranges from `0` to `1` and reflects consistency of the phase difference irrespective of whether the preferred offset is `0`, `π`, or another fixed angle |
| `PHASE` | Circular mean phase difference (radians), indicating the preferred phase offset between the two channels |
| `P_INPHASE` | Fraction of used samples with `abs(Δφ) < π/6`, i.e. phase differences within 30 degrees of zero |

Lag-profile output with `w` (strata: `CH1 × CH2 × D`)

| Variable | Description |
|---|---|
| `T` | Lag in seconds corresponding to the integer sample lag `D` |
| `N_TOT` | Total number of sample points examined at this lag |
| `N_USED` | Number of usable sample points at this lag |
| [`IPC`](cc.md#ipc) | Mean signed phase coherence at this lag |
| `WIPC` | Weighted mean signed phase coherence at this lag |
| `PLV` | Phase-locking value at this lag |
| `PHASE` | Circular mean phase offset at this lag |
| `P_INPHASE` | Fraction of used samples within ±30 degrees of zero phase at this lag |

<h3>Example</h3>

```
% First create narrowband analytic signals and phase estimates
HILBERT sig=C3,C4,F3,F4 f=60,90 phase

% IPC is given the base channel labels; it will look for *_ht_mag and *_ht_ph
IPC sig=C3,C4,F3,F4

% Extract pairwise results
destrat out.db +IPC -r CH1 CH2

% Optional: use existing unmasked epochs, with a normalized channel per seed
EPOCH len=30
IPC sig1=C3,C4 sig2=C3,C4,F3,F4 epoch add-channels=seed

% Optional: lag-resolved phase synchrony profile over +/- 0.5 seconds
IPC sig=C3,C4 w=0.5
destrat out.db +IPC -r CH1 CH2 D
```

**Implementation correction:** earlier IPC paths could exhaust iteration after the first seed, access empty results, replace caller epoching in contig mode, or mislabel summary/lag rows. Derived channels could also concatenate epoch slices out of recording alignment and include self-targets. Corrected outputs can differ from earlier results; equal weighting of interval summaries and the strict ±30° in-phase definition are retained.
