# Spectral and other time/frequency analyses

_Methods for spectral and other time/frequency analyses, including power spectral density estimation_

This page covers a broad collection of spectral and time-frequency methods. [`PSD`](power-spectra.md#psd) (Welch's method) and [`MTM`](power-spectra.md#mtm) (multi-taper) are the primary tools for power spectral density estimation. [`FFT`](power-spectra.md#fft) provides a basic discrete Fourier transform; [`IRASA`](power-spectra.md#irasa) separates aperiodic (1/_f_) from oscillatory spectral components. [`HILBERT`](power-spectra.md#hilbert) and [`CWT`](power-spectra.md#cwt) yield instantaneous amplitude and phase via the Hilbert transform and continuous wavelet transform, respectively. [`EMD`](power-spectra.md#emd) applies empirical mode decomposition; [`DFA`](power-spectra.md#dfa) measures long-range temporal correlations; and [`MSE`](power-spectra.md#mse) and [`LZW`](power-spectra.md#lzw) quantify signal complexity/entropy. [`1FNORM`](power-spectra.md#1fnorm) and [`TV`](power-spectra.md#tv) are signal preprocessing steps; [`PCOUPL`](power-spectra.md#pcoupl) provides generic phase coupling; [`ACF`](power-spectra.md#acf) computes the autocorrelation function.

|Command |Description | 
|---|---|
| [`PSD`](#psd)         | Welch's method for power spectral density estimation |
| [`MTM`](#mtm)         | Multi-taper method for power spectral density estimation |
| [`FFT`](#fft)         | Basic discrete Fourier transform of a signal |
| [`IRASA`](#irasa)     | Irregular-resampling auto-spectral analysis |
| [`DFA`](#dfa)         | Detrended fluctuation analysis |
| [`HILBERT`](#hilbert) | Hilbert transform |
| [`CWT`](#cwt)         | Continuous wavelet transform |
| [`CWT-DESIGN`](#cwt-design) | Complex Morlet wavelet properties |
| [`PCOUPL`](#pcoupl) | Generic phase coupling | 
| [`EMD`](#emd)        | Empirical mode decomposition |
| [`MSE`](#mse)         | Multi-scale entropy statistics | 
| [`LZW`](#lzw)         | LZW compression (information content) index |
| [`1FNORM`](#1fnorm)         | Remove the _1/f_ trend from a signal | 
| [`TV`](#tv)                 | Total variation denoiser |
| [`ACF`](#acf) | Autocorrelation function |

## PSD

_Estimates a signal's power spectral density (PSD)_

This command uses [Welch's
method](https://en.wikipedia.org/wiki/Welch%27s_method) to estimate
power spectra and band power for one or more signals.  As well as
estimates for the entire signal (possibly following
[masking](masks.md), etc), this command optionally provides
epoch-level estimates.

Internally, this command operates on an epoch-by-epoch basis:
e.g. taking 30 seconds of signal, and using Welch's method of
overlapping windows (by default, 4-second windows with 2-second
overlap) to estimate the power spectra via FFT.  By default, intervals
are windowed using a 50% tapered Tukey window, although [Hann and
Hamming](https://en.wikipedia.org/wiki/Window_function#Hann_and_Hamming_windows)
windows can also be specified.  If epoch-level output is requested,
e.g. with the `epoch` option, then these spectra are also written to
the output database.  The _overall_ estimate of the PSD is the average
of the epoch-level estimates.

<h3>Methods</h3>

Power spectral density is estimated using Welch's overlapping-segment averaging method. The signal is divided into fixed-length, overlapping windows; each window is tapered with a 50% Tukey (cosine-bell) window by default, though Hann or Hamming windows may be substituted. The discrete Fourier transform is applied to each windowed segment, and the resulting periodogram estimates are averaged across segments to yield a single power spectrum per epoch. The overall PSD estimate is the mean of epoch-level spectra, providing a stable, low-variance estimate of the power spectral density. Band-limited power is obtained by integrating the PSD over canonical frequency bands (slow, delta, theta, alpha, sigma, beta, gamma). Relative band power is expressed as the fraction of total power within the analysed frequency range.

Epoch-level outlier rejection may optionally be applied by excluding epochs whose band power deviates by more than a user-specified number of standard deviations from the cross-epoch mean or median before computing the overall summary statistics. Spectral slope is estimated as the log–log linear regression of power on frequency within a user-specified frequency range; after an initial fit, frequency bins with residuals exceeding a robust threshold are removed and the model is refit. Spectral peakedness — a diagnostic for non-physiological spectral spikes — is quantified using two complementary metrics: the excess kurtosis and a spike-summation index, both derived from the difference between the detrended and smoothed (median-filtered) log-scaled spectrum.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ---- |
| `spectrum` | `spectrum` | Estimate power spectra as well as band power |
| `max`     | `max=30` | Upper frequency range to report for spectra (default is 20 Hz) |
| `epoch` | `epoch` | Output epoch-level band power estimates |
| `epoch-spectrum` | `epoch-spectrum` | Output epoch-level power spectra |
| `dB` | `dB` | Give power in dB units |
| `peaks` | `peaks` | Reports statistics on extreme peaks (spikes) ( see section below for more options/details ) | 
| `slope` | `30,45` | Estimate spectral slope ( see section below for more options/details ) | 
| `th` | 3 | Remove epochs that are +/- 3 SD units outliers before calculating mean/median/SD over epochs |
| `median` | | Compute median (not mean) over epochs |
| `sd` | | Report standard deviation for epoch-to-epoch variability in power |

In addition to the primary parameters above, there are a number of
other, more detailed parameters (that can probably be ignored by most
users), as described in this table:

| Parameter | Example | Description |
| ---- | ---- | ---- |
| `segment-sec`     | `segment-sec=8` | Set window size for Welch's method (default is 4 seconds) |
| `segment-overlap` | `segment-overlap=4` | Set window overlap for Welch's method (default is 2 seconds) |
| `center`     | `center` | First mean-center each epoch (or `centre`) |
| `no-average` | `no-average` | Do not average adjacent points in the power spectra |
| `tukey50`    | `tukey50` | Apply Tukey 50% window (default) |
| `hann`       | `hann` | Apply a Hann window function |
| `hamming`    | `hamming` | Apply a Hamming window function |
| `no-window`  | `no-window` | Do not apply any window function |
| `segment-median` | | Use median (not mean) over Welch segments (to get epoch estimates) |
| `segment-sd` | | Report inter-segment standard deviation as well as mean (or median) per epoch |


<h6>Simple ultradian/power dynamics statistics</h6>

| Parameter | Example | Description |
| ---- | ---- | ---- |
| `dynamics` | | Report inter-segment standard deviation as well as mean (or median) per epoch |



!!! warn 
    If the [`EPOCH`](epochs.md#epoch) size is set to a small value (i.e. under 4
    seconds) you will need to adjust the parameters of Welch's method
    accordingly.

<h6>Cache options</h6>

| Parameter | Example | Description |
| --- | --- | --- |
| `cache-metrics` | `cache-metrics=c1`  | Cache [`PSD`](power-spectra.md#psd) by `F` and `CH` (e.g. for [`PSC`](psc.md#psc)) |


<h3>Band definitions</h3>

Luna uses the following band definitions: 

- `SLOW` (0.5 to 1 Hz)
- `DELTA` (1-4 Hz)
- `THETA` (4-8 Hz)
- `ALPHA` (8-12 Hz)
- `SIGMA` (12-15 Hz)
- `BETA` (15-30 Hz) 
- `GAMMA` (30+ Hz).  

Band intervals include the lower bound but exclude the upper bound
(_lower_ &le; _f_ &lt; _upper_), so adjacent bands do not overlap: e.g. a
bin at exactly 4 Hz contributes to `THETA` but not `DELTA`.  Band power
is the sum of PSD values over all bins meeting this criterion,
multiplied by the bin width.

!!! hint
    These can be modified by setting [special variables](../luna/args.md#spectral-power-bands) either via the
    command-line or in a [parameter file](../luna/args.md#parameter-files).


In addition, `SLOW_SIGMA` and `FAST_SIGMA` are defined as 12-13.5 Hz
and 13.5-15 Hz respectively.  

<h3>Outputs</h3>


Channel-level information (strata: `CH`)

| Variable | Description |
| ---- |----- | 
| `NE` | Number of epochs included | 


Spectral band power (strata: `B` x `CH`)

| Variable | Description |
| ---- |----- | 
| [`PSD`](power-spectra.md#psd) | Absolute spectral power |
| `RELPSD` | Relative spectral power |

Spectral power by frequency bin (option: `spectrum`, strata: `F` x `CH`)

| Variable | Description |
| ---- |----- | 
| [`PSD`](power-spectra.md#psd) | Absolute spectral power |
| `PSD_SD` | Standard deviation (within epoch) of absolute spectral power |
| `PSD_CV` | (if `dB` and `sd` specified: coefficient of variation assuming log-normal data, CV=sqrt(exp(s^2)-1) where s^2 is the natural log-scaled variance | 

Epoch-level spectral band power (option: `epoch`, strata: `E` x `B` x `CH`)

| Variable | Description |
| ---- |----- | 
| [`PSD`](power-spectra.md#psd) | Absolute spectral power |
| `RELPSD` | Relative spectral power |

Epoch-level spectral power by frequency bin (option: `epoch-spectrum`, strata: `E` x `F` x `CH`)

| Variable | Description |
| ---- |----- |
| [`PSD`](power-spectra.md#psd) | Absolute spectral power |

EEG spectral slowing indices (option: `slowing`, strata: `CH`)

The `slowing` option computes five band-ratio indices of EEG slowing. Each index is
reported as three variants: mean of per-epoch ratios (`SOF`, `DAR`, etc.), ratio of
mean band power across epochs (`SOF_T`, `DAR_T`, etc.), and median of per-epoch
ratios (`SOF_MD`, `DAR_MD`, etc.). Setting `ratio1` adds 1 to the denominator of
per-epoch ratios to avoid division-by-zero on sparse power bands.

| Variable | Formula | Description |
|---|---|---|
| `SOF` | slow / (slow + delta) | Slow oscillation fraction — slow-wave content relative to low-frequency total |
| `DAR` | delta / alpha | Delta/alpha ratio — see [Loddo et al. (2021)](https://pubmed.ncbi.nlm.nih.gov/26251106/) |
| `TAR` | theta / alpha | Theta/alpha ratio — see [Mikulan et al. (2022)](https://www.nature.com/articles/s41598-022-21951-5) |
| `TBR` | theta / beta | Theta/beta ratio |
| `GSI` | (delta + theta) / (alpha + beta) | Global slowing index — see [Sopic et al. (2021)](https://link.springer.com/article/10.1007/s11517-020-02280-z) |

Each variable also has `_T` (ratio of band-power means) and `_MD` (median of epoch ratios) variants.
Per-epoch values are emitted under `E × CH` strata when `epoch` is also specified.


<h3>Example</h3>

Here we calculate band power and the PSD for
[tutorial](../tut/tut1.md) individual `nsrr01`, for all N2 and all N3
sleep separately.  Note, here we run Luna twice but put all output in
the same `out.db` database, by using `-a` to append for the second
command, rather than `-o`.  We also add a [`TAG`](summaries.md#tag) command to
disambiguate the output:

```
luna s.lst 2 sig=EEG -o out.db -s 'EPOCH & MASK ifnot=NREM2 & RE & TAG SS/N2 & PSD spectrum'
luna s.lst 2 sig=EEG -a out.db -s 'EPOCH & MASK ifnot=NREM3 & RE & TAG SS/N3 & PSD spectrum'
```
Here we see that all output for [`PSD`](power-spectra.md#psd) has an additional `SS` (sleep stage) stratifier:
```
destrat out.db
```
```
--------------------------------------------------------------------------------
distinct strata group(s):
  commands      : factors           : levels        : variables 
----------------:-------------------:---------------:---------------------------
  [EPOCH]       : .                 : 1 level(s)    : DUR INC NE
                :                   :               : 
  [RE]          : .                 : 1 level(s)    : DUR1 DUR2 NR1 NR2
                :                   :               : 
  [MASK]        : EPOCH_MASK        : 2 level(s)    : N_MASK_SET N_MASK_UNSET N_MATCHES
                :                   :               : N_RETAINED N_TOTAL N_UNCHANGED
                :                   :               :
                :                   :               : 
  [PSD]         : CH SS             : 2 level(s)    : NE
                :                   :               : 
  [PSD]         : F CH SS           : 82 level(s)   : PSD
                :                   :               : 
  [PSD]         : B CH SS           : 20 level(s)   : PSD RELPSD
                :                   :               : 
----------------:-------------------:---------------:---------------------------
```

The number of epochs of N2 and N3 sleep respectively:
```
destrat out.db +PSD -r CH SS
```
```
ID        CH     SS    NE
nsrr02	  EEG	 N2    399
nsrr02	  EEG	 N3    185
```

Here we tabulate relative power for N2 and N3 sleep:
```
destrat out.db +PSD -r CH B -c SS -v RELPSD -p 2 
```
```
ID       B           CH     RELPSD.SS.N2  RELPSD.SS.N3
nsrr02   SLOW        EEG    0.18          0.21
nsrr02   DELTA       EEG    0.50          0.61
nsrr02   THETA       EEG    0.15          0.10
nsrr02   ALPHA       EEG    0.07          0.03
nsrr02   SIGMA       EEG    0.04          0.02
nsrr02   SLOW_SIGMA  EEG    0.02          0.01
nsrr02   FAST_SIGMA  EEG    0.01          0.01
nsrr02   BETA        EEG    0.02          0.01
nsrr02   GAMMA       EEG    0.00          0.00
nsrr02   TOTAL       EEG    1.00          1.00
```

As expected, the relative power of delta sleep is higher in N3 (61%)
compared to N2 (50%) for this individual.

To look at per-epoch estimates of band power for all N2 and N3 sleep:

```
luna s.lst 2 sig=EEG -o out2.db -s 'MASK if=W & RE & PSD epoch'
```

For a change, here we'll use [_lunaR_](../ext/R/index.md) to directly load
`out2.db` into the [R statistical package](https://www.r-project.org).
If you have R and [lunaR](../ext/R/index.md) installed, then at the R prompt:

```
library(luna)
```
```
k <- lp$proj()
k$import_db("out2.db")
```
To summarize the contents:
```
k$strata()
```
```text
Command    Strata
MASK    EMASK
PSD    CH
PSD    B_CH
PSD    CH_F
PSD    B_CH_E
PSD    CH_E_F
RE    BL
```
We can directly extract a data frame of epoch by band by channel information:
```
d <- k$table("PSD", "B_CH_E")
```
From this, we can further select on delta power:
```
delta <- d[ d$B == "DELTA" , ] 
```
Plotting these data, we see a moderate decrease in relative delta power across the night:
```
plot( delta$E ,delta$RELPSD , pch=20 , col="blue", ylab="Relative delta power" , xlab="Epoch" )
```
![img](../img/delta.png){width="100%"}

The correlation coefficient between epoch number and relative delta
power is _r_ = -0.36 and highly significant:

```
cor.test( delta$E ,delta$RELPSD  ) 
```
```
    Pearson's product-moment correlation

data:  delta$E and delta$RELPSD
t = -10.304, df = 713, p-value < 2.2e-16
alternative hypothesis: true correlation is not equal to 0
95 percent confidence interval:
 -0.4221768 -0.2944507
sample estimates:
       cor 
-0.3599995 
```

### Peaks/spikes

Here we review two options that perform post-processing of power
spectra derived from [`PSD`](power-spectra.md#psd): `peaks` and `slope`.

The `peaks` option gives diagnostics that indicate likely sharp
_peaks_ in the power spectra, e.g. as caused by line noise rather than
genuine physiological oscillatory activity, which tends to produce
smoother "bumps", even though those are often called peaks in the
literature (e.g. alpha or sigma).

| Option | Example | Description |
| ---- | ---- | ---- |
| `peaks` | | Perform peaks analysis |
| `epoch-peaks` | | Perform peaks analysis epoch-by-epoch |
| `peaks-window` | `7` | Size of median filter used by `peaks` (default: 11 sample points) |
| `peaks-frq` | `30,45` | Set lower and upper bounds for the peaks analysis (default: whole spectrum) |
| `peaks-verbose` | | Give verbose output from `peaks` (show smoothed spectra, etc) |



Here we take some real N2 EEG signals, and estimate the power spectra via the Welch method:

```
luna s.lst -o out.db
           -s ' MASK ifnot=N2 & RE & uV sig=C3
                PSD  sig=C3 max=50 spectrum dB '
```

We'll also look at the same signal, but with some artifact spiked in, using the [`SIMUL`](simul.md#simul) command
to introduce artificial spectral peaks (spikes) at these frequencies (i.e. as might reflect contamination from non-physiological
sources), at 5 Hz intervals from 15 Hz up to 45 Hz:

```
luna s.lst -o out2.db
           -s ' MASK ifnot=N2 & RE & uV sig=C3
                SIMUL frq=15,20,25,30,35,40,45 psd=500,500,500,500,500,500,500 add sig=C3
                PSD  sig=C3 max=50 spectrum dB'
```
Note that the `add` option for [`SIMUL`](simul.md#simul) adds the simulated signal onto the existing (real) `C3` signal.

Plotting the resulting power spectra from both runs, we can clearly see the super-imposed artifact resulting in a more _spiky_ or _peaked_ spectrum:

![img](../img/peaks0.png){width="100%"}




We can use the `peaks` option to provide one simple way of quantifying the extent of _peakedness_, by adding `peaks` to the [`PSD`](power-spectra.md#psd) command.
By default, this would use the full spectrum to derive peak statistics: for this particular metric, it can be a good idea to avoid the lower frequencies that often contain
true bumps/peaks, e.g. resulting from oscillatory activity at those frequencies, and so we'll use the `peaks-frq` option instead to explicitly set the frequency range
used for the assessment of peaks: in this case 20 to 50 Hz.   We'll also add the `peaks-verbose` option to get additional output to make the plots below.  The [`PSD`](power-spectra.md#psd) command
now reads as follows:

```
  PSD sig=C3 max=50 spectrum dB peaks-frq=20,50 peaks-verbose '
```
Extracting the relevant channel-specific metrics, the peaks algorithm results in two metrics: `KURT` and `SPK`: for the original data:

```
destrat out.db +PSD -r CH | behead
```
```
     CH   C3                  
   KURT   0.317643047723098   
    SPK   0.747317003553891   
```

And for the data with spikes introduced, we see these metrics are much higher:



```
     CH   C3                  
   KURT   24.053679807259     
    SPK   5.39341010843361    
```

Both measures are based on the following heuristic:

  - take the log-scaled power spectrum (between the frequencies specified by `peaks-frq`) and scale it between 0.0 and 1.0

  - detrend this spectrum (DT: detrended spectrum) and then apply a smoothing median filter (with `peaks-window` sample points) to give a smoothed spectrum (SM)

  - calculate the difference (DF) between DT and SM

  - estimate the kurtosis of DF (which is the `KURT` metric) and the `SPK` (spikiness) as the sum of absolute values of the derivative of DF (`sum( abs(diff(DF))`) 

The kurtosis estimate is normalized to have an expected value of 0 for
normal distributions (i.e. subtract 3.0); larger positive values
indicate greater spikiness in the spectrum.  Likewise, greater values
of `SPK` reflect higher spikiness.  The two metrics differ a
little, in that the latter is more sensitive to having many but
smaller peaks (i.e. summing over all differences), whereas the `KURT`
metric is more sensitive to a single, strong outlier.  These metrics
do not have directly interpreted scales (e.g. they may depend on
sample rate, etc) but are designed to provide rankings across multiple
studies, to identify outliers, with respect to the extent of spectral spikes.

Adding the `peaks-verbose` option gives additional output (stratified by both `CH` and `F`) that directly give the `DT`, `SM` and `DF` spectra
as described above:   plotting these for the first instance: (black = DT, blue = SM):

![img](../img/peaks1.png){width="100%"}

Whereas, for the second instance (with the spikes introduced), we see greater values for `DF` (note the different x-axis for the rightmost plot, versus above):

![img](../img/peaks2.png){width="100%"}


If this approach is including true _bumps_ as outliers/spikes here,
you can try reducing `peaks-window` from the default of 11 (the number
of bins in the spectrum over which to do median smoothing), which
basically requires peaks to be sharper by doing less smoothing.





### Spectral slopes

Given a power spectrum (or multiple epoch-wise power spectra) for an
individual/channel, we can estimate the _spectral slope_ as the
log-log linear regression of power on frequency.  For an example of
using Luna to estimate the spectral slope, see
[Kozhemiako et al (2021)](https://www.biorxiv.org/content/10.1101/2021.11.08.467763v1).

This is achieved by adding `slope` to the [`PSD`](power-spectra.md#psd) command, and giving
the frequency interval over which the slope should be estimated.  See
the references in the abovementioned pre-print to see other
applications of the spectral slope to sleep data, and justification
for looking at particular frequency ranges (i.e. in the above work,
30-45 Hz).

The other options are as follows:

| Option | Example | Description |
| ---- | ---- |	---- |	
| `slope` | `30,45` | Estimate spectral slope in this frequency range |
| `slope-th` | `2` | Threshold to remove points when estimating slope (default: 3)  | 
| `slope-th2` | `2` | Threshold to remove epochs when summarizing slopes over all epochs (default: 3) |
| `epoch-slope` | | Display epoch-by-epoch slope estimates |

Luna fits the linear model of log power regressed on log frequency.
After fitting an initial model, it identifies any points (frequency
bins) that have residual values greater or less than the `slope-th`
threshold.  This helps to avoid spikes in the power spectrum having
undue leverage on the overall slope estimate.  You can also use the
[`peaks`](#peaksspikes) metrics above to flag studies that might have
issues with respect to spikes.  After removing any outlier points,
Luna refits the model: the estimated slope is `SPEC_SLOPE`, and the
number of data points used to estimate it is in `SPEC_SLOPE_N`.  If
looking at a 30-45 Hz (inclusive) slope with a spectral resolution of
0.25 Hz, this gives an expected 61 points; the number may be lower is
points were removed for being outliers.

!!! info "Avoiding periodic activity that will bias spectral slope estimates" 
    This simple implementation for estimating the spectral slope is not suitable for
    frequency ranges where one expects strong oscillatory activity, e.g. the sigma band
    during sleep, if it is to be interpreted as an index of the aperiodic component of the power spectrum.
    The frequency range 30-45 Hz tends to be free of such activity and also avoids frequencies with
    common line noise (50/60 Hz) artifacts.   As such, it is not recommended that this be used as a general
    method (unless other procedures have first been applied to remove oscillatory components from the signal).
        
Assuming multiple epochs are present in the data, Luna will also
estimate the slope epoch-by-epoch.  The mean, median and the SD of these
epoch-by-epoch slopes are given in `SPEC_SLOPE_MN`, `SPEC_SLOPE_MD`
and `SPEC_SLOPE_SD` respectively.  When combining these epoch-wise
slopes, Luna will first remove epochs that have slope estimates that
are outliers as defined by the `slope-th2` (default = 3 SD).

Spectral slope outputs: (strata: `CH`)

| Value | Description |
| ---- | ---- |
| `SPEC_SLOPE` | Spectral slope of the average power spectrum |
| `SPEC_SLOPE_N` | Number of data points in the final model |
| `SPEC_SLOPE_MN` | Mean slope (over all epochs) |
| `SPEC_SLOPE_MD` | Median slope (over all epochs) |
| `SPEC_SLOPE_SD` | Slope SD (over all epochs) |



## MTM

_Applies the multitaper method for spectral density estimation_

This provides an alternative to [`PSD`](#psd) for spectral density estimation,
that can be more efficient in some scenarios (albeit slower): the
multitaper method as described
[here](https://en.wikipedia.org/wiki/Multitaper).  

The time half bandwidth product parameter (`nw`) provides a way to
balance the variance and resolution of the PSD: higher values reduce
both the variance and the frequency resolution, meaning smoother but
potentially blunted and biased power spectra.  The optimal choice of
`nw` will depend on the properties of the data and the research
question at hand. [This manuscript](https://www.ncbi.nlm.nih.gov/pubmed/27927806) 
provides a nice review of the use of multitaper spectral analysis in the sleep
domain, along with considerations for specifying the time half
bandwidth product (`nw`) and the number of tapers (`t`). (By default,
[`MTM`](power-spectra.md#mtm) will use `2nw-1` tapers.)

As per the [`PSD`](power-spectra.md#psd) command, the [`MTM`](power-spectra.md#mtm) command uses a concept of
_segments_ as well as (optionally) _epochs_.  That is, the fundamental
unit of spectral analysis is always a _segment_ (e.g. which may be
different durations, say 4 seconds), but whether or not metrics are
summarized and output at the per-epoch (e.g. 30-second interval) level
depends on how [`MTM`](power-spectra.md#mtm) is run. Segments may often be much smaller
than a typical epoch (e.g. 1 second) and one may wish to have highly
overlapping segments in a sliding-window style of analysis.

Running without `epoch`, the data is treated as a continuous signal and split into segments:

```
   whole recording -----------------------------|   overall stats                                                                      
   |seg1|seg2|seg3|seg4|seg5|seg6|seg7|seg8|seg9|   segment-level stats (SEG)                 
```

Running with `epoch`, each epoch is split into segments; at least one epoch must fit in each segment: 
```
   whole recording -----------------------------|   overall stats                                                                      
   | epoch1 ------| epoch2-------| epoch3 ------|   epoch-level stats (E)                                                                  
   |seg1|seg2|seg3|seg1|seg2|seg3|seg1|seg2|seg3|   segment-level stats (SEG)                                                                 
```

Analyses can be performed epoch-wise, but without verbose epoch-level
output being emitted: in this case, one just uses the `epoch` flag.
To get epoch-level outputs, use `epoch-output`; to get full spectra
(i.e. stratified by `F`) output, also add `epoch-spectra`.  Parallel
options exist to control the level of segment-wise outputs
(`segment-output` and `segment-strata`). Note that, depending on the
dataset and other parameters, the outputs from `segment-strata` (or
`epoch-strata`) could be __very large__: using text-table outputs is
advisable in this scenario.

As well as core spectral power metrics (either summed by frequency
band, or per bin), this command calculates a number of other values
based on the spectral analysis:

 - ratios between different band powers

 - so-called _spectral skew, kurtosis and CV_ (coefficient of
   variation) based on the distribution of segments (within each
   epoch)

<h3>Methods</h3>

Power spectral density is estimated using the multitaper method (MTM). Each analysis segment is simultaneously tapered by a set of orthogonal Slepian (discrete prolate spheroidal) sequences, and the resulting eigenspectra are averaged with adaptive weighting to yield a single spectral estimate per segment. The time–half-bandwidth product _nw_ controls the fundamental tradeoff between spectral resolution and variance reduction: larger values produce smoother but spectrally broader estimates, while smaller values preserve sharper spectral features at the cost of greater variability. By default, 2_nw_ − 1 tapers are applied. Segments may be defined either on a whole-recording basis or within each epoch, and both segment-level and epoch-level summaries are produced. Band-limited power and inter-band power ratios are derived from the resulting spectra. Epoch-level distributional statistics — spectral skewness, kurtosis, and coefficient of variation across segments — are also computed. Spectral slopes are estimated by log–log linear regression of power on frequency over a user-specified band, with robust outlier removal prior to the final fit.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ----- | ------ | ------ |
| `sig`   | `C3,C4` | Which signals to analyse |
| `epoch` |         | Report epoch-level results |
| `nw`    | `4` | Time half bandwidth product (default 3, typically: 2, 5/2, 3, 7/2, or 4) | 
| `t`     | `7` | Number of tapers (default 2*`nw`-1, i.e. 5) |
| `segment-sec` | 30 | Segment size (default 30 seconds) |
| `segment-inc` | 30 | Segment increment/step (default 30 seconds) |
| `min`   | `0.5` | Minimum frequency for power spectra (default is 0 Hz) |
| `max`   | `25` | Maximum frequency for power spectra (default is 20Hz) |
| `dB`    |   | Report power in dB units |

Output control

| Parameter | Description |
| ----- | ------ |
| `epoch-output` | Run in epoch mode and output epoch-wise statistics (except the full spectra) |
| `epoch-strata` | If running in epoch mode, output full per-epoch power spectra |
| `segment-output` | Output per-segment statistics (except the full spectra) |
| `segment-spectra` | Output per-segment full power spectra | 
| `dump-tapers` | Report the taper coefficients in the output |
| `add` | Add new channels with MTM power values, in format `mtm_CH_F` |

Misc analysis parameters

| Parameter | Example | Description |
| ----- | ------ | ------ |
| `speckurt` |  | Report epoch-level kurtosis per band |
| `speckurt3` |  | Use unadjusted kurtosis values, i.e. N(0,3) has expected kurtosis of 3.0, not 0 |
| `ratio` | `DELTA/ALPHA,DELTA/BETA` | Output band power ratios, e.g. delta/alpha and delta/beta |
| `ratio1` | | Compute raw power ratios as _a/(1+b)_ |
| `slowing` | | Compute EEG spectral slowing indices (SOF, DAR, TAR, TBR, GSI); see below |
| `mean-center` | | Mean center segments prior to analysis |


Spectral slope parameters

| Parameter | Example | Description |
| ----- | ------ | ------ |
| `slope` | | Output the spectral slope |
| `epoch-slope` | | Output the spectral slope per epoch (or `slope-epoch`) |
| `slope-th` | 4 | SD threshold at which to remove individual power estimates (default: 3 ) |
| `slope-th2` | 4 | SD threshold at which to remove epochs (default: 3 ) |



<h3>Output</h3>


Whole-signal power spectra (strata: `CH` x `F`)

| Variable | Description |
| ----- | ----- | 
| [`MTM`](power-spectra.md#mtm) | Absolute spectral power via the multitaper method |
| `MTM_MD` | With `epoch`, median power over epochs |
| `MTM_SD` | With `epoch`, SD of power over epochs |

Whole-signal band power (strata: `CH` x `B`)

| Variable | Description |
| ----- | ----- | 
| [`MTM`](power-spectra.md#mtm) | Absolute spectral band power via the multitaper method |
| `MTM_MD` | With `epoch`, median power	over epochs |
| `MTM_SD` | With `epoch`, SD of power over epochs |
| `REL` | Relative spectral band power via the multitaper method (denom = total power) |
| `REL_MD` | With `epoch`, median relative  power over epochs |
| `REL_SD` | With `epoch`, SD of relative power over epochs |

Ratios of band power (option: `ratio`; strata: `CH` x `B1` x `B1`)

| Variable | Description |
| ----- | ----- |
| `RATIO` | Ratio (or mean ratio over epochs, if `epoch`) |
| `RATIO_MD` | With `epoch`, median ratio over epochs |
| `RATIO_SD` | With `epoch`, SD of ratios over epochs |

Epoch-level power spectra (option: `epoch`, strata: `E` x `CH` x `F`)

| Variable | Description |
| ----- | ----- | 
| [`MTM`](power-spectra.md#mtm) | Spectral power via the multitaper method |

Epoch-level band power (option: `epoch`, strata: `E` x `CH` x `B`)

| Variable | Description |
| ----- | ----- | 
| [`MTM`](power-spectra.md#mtm) | Spectral power via the multitaper method |
| `REL` | Relative spectral power via the multitaper method |

Epoch-wise segment-level band power (option: `epoch`, `segment-output`; strata: `CH` x `E` x `SEG` x `B`)

| Variable | Description |
| ----- | ----- |
| [`MTM`](power-spectra.md#mtm) | Spectral power via the multitaper method |
| `REL` | Relative spectral power via the multitaper method |

Segment-level output (option: `segment-output`; strata: `CH` x `SEG`)

| Variable | Description |
| ----- | ----- |
| `START` | Start of segment (seconds) |
| `STOP` | End of segment (seconds) | 
| `DISC` | Flag (0/1) indicating if a segment spans a discontinuity | 

Epoch-wise segment-level output (option: `epoch`, `segment-output`; strata: `CH` x `E` x `SEG`)

| Variable | Description |
| ----- | ----- |
| `START` | Start of segment (seconds) |
| `STOP` | End of segment (seconds) | 
| `DISC` | Flag (0/1) indicating if a segment spans a discontinuity |

Epoch-level ratios of band power (options: `ratio`, `epoch-output`; strata: `CH` x `B1` x `B1`)

| Variable | Description |
| ----- | ----- |
| `RATIO` | Ratio (or mean ratio over epochs, if `epoch`) |
| `RATIO_MD` | With `epoch`, median ratio over epochs |
| `RATIO_SD` | With `epoch`, SD of ratios over epochs |

_Alternate statistics (spectral skew, kurtosis and CV)_

Band-wise statistics (option: `speckurt`; strata: `CH` x `B`)

| Variable | Description |
| ----- | ----- |
| `SPECCV` | CV of spectral band power | 
| `SPECSKEW` | Skewness of spectral band power |
| `SPECKURT` | Kurtosis of spectral band power |

The above three metrics are also defined:

 - per epoch per channel (strata: `E` x `CH` x `B`)
 - averaged over channels per epoch (strata: `E` x `B`)
 - when using `speckurt3`
 
_Adding channels_

If the `add` option is specified, multiple new channels will be added
with the computed power values (same sample rate as the original
signal, with values averaged over any overlapping windows).  If adding
channels, it is typically a good idea to reduce the number of
frequency bins considered (with `min` and `max`) as one channel is
added per bin/channel.

<h3>Example</h3>

To compare results for the N2 power spectra up to 20 Hz, from [`PSD`](power-spectra.md#psd) and [`MTM`](power-spectra.md#mtm)
for the three tutorial individuals:

```
luna s.lst -o out.db -s ' MASK ifnot=N2 & RE
			& PSD sig=EEG dB spectrum max=20
			& MTM sig=EEG dB tw=15 max=20'
```

This gives some output describing the properties of the MT analysis in the console:
```
 CMD #4: MTM
   options: dB=T max=20 sig=EEG tw=15
  assuming all channels have the same sample rate of 125Hz:
    time half-bandwidth (nw) = 15
    number of tapers         = 29
    spectral resolution      = 1Hz
    segment duration         = 30s
    segment step             = 30s
    FFT size                 = 4096
    number of segments       = 375
    adjustment               = none
  processed channel(s): EEG
```

Using `library(luna)` in R to view the resulting output:
```
k <- lp$proj()
k$import_db("out.db")
```

```
mtm <- k$table("MTM", c("CH", "F"))
psd <- k$table("PSD", c("CH", "F"))

```

```
par(mfcol=c(1,3))
yr <- range( c( mtm$MTM , psd$PSD ) )
for (i in unique( mtm$ID ) ) { 
plot( mtm$F[mtm$ID==i] ,  mtm$MTM[mtm$ID==i] , type="l" , col="purple" , lwd=2 , xlab="Frequency (Hz)" , ylab="Power (dB)" , ylim=yr ) 
lines( psd$F[psd$ID==i] , psd$PSD[psd$ID==i] , type="l" , col="orange" , lwd=2 ) 
legend(12,20,c("MTM","PSD"),fill=c("purple","orange"))
}
```


![img](../img/mtm1.png){width="100%"}


As expected, in this particular scenario and with long signals, both
methods produce similar results.

------

As a second example, here is a whole-night MT spectrogram, performed within lunaR:

```
library(luna)
proj <- lp$proj()
proj$sample_list("s.lst")
inst <- proj$inst(1)
k <- inst$proc( "MTM sig=EEG tw=15 max=30 epoch dB" )
```

Examining the output:

```
k$strata()
```
```text
Command    Strata
MTM    CH_F
MTM    CH_F_SEG
```

And plotting a heatmap:

```
d <- k$table("MTM", "CH_F_SEG")
z <- with(d, tapply(MTM, list(SEG, F), mean))
image(as.numeric(rownames(z)), as.numeric(colnames(z)), z,
      col = grDevices::hcl.colors(100, "Viridis"),
      xlab = "Segment", ylab = "Frequency (Hz)")
```

![img](../img/mtm3.png){width="100%"}

------

As a third example: here is an application of MTM on a smaller
segment of data (a single epoch), which shows sleep spindles in the
MTM spectrogram (plotting the results in the range of 8 to 20 Hz), generated by the commands:

```
MTM segment-sec=2.5 segment-inc=0.02 epoch nw=5 max=30 dB
```

Note the use of a small (2.5 seconds) segment size, which is shifted
only 0.02 seconds at a time, and so gives a considerable smoothing of
estimates in the time domain (which may or may not be desirable,
depending on the goal of the analysis.)

![img](../img/mtm2.png){width="100%"}


## FFT

_Applies the basic discrete Fourier transform to a signal_

In contrast to Welch ([`PSD`](#psd)) or multi-taper ([`MTM`](#mtm))
approaches, the [`FFT`](power-spectra.md#fft) performs the same function (for a single, real,
1-dimensional signal) as the `fft()` function in R or Matlab, i.e.
the DFT with no windowing or tapering, and which will have as many
points as there are samples.  As such, this is intended for use with
simple/short signals, where one wants this exact quantity, e.g. if
validating a computation, as we did [here](simul.md#simul).  For real
data (especially long, whole night recordings), [`PSD`](power-spectra.md#psd) and [`MTM`](power-spectra.md#mtm) will
provide better estimates of the power spectrum.

!!! info
    Practically, for very long signals, [`FFT`](power-spectra.md#fft) will return a very large/dense spectrum, which
    might make the `destrat` output mechanism struggle;  if you really want this, run with the `-t` command-line option
    to produce [text table outputs](../luna/args.md#text-tables).

<h3>Methods</h3>

The discrete Fourier transform (DFT) is applied to the signal via the fast Fourier transform (FFT) algorithm, without windowing or spectral averaging. This yields a complex-valued spectrum whose length equals the number of samples; the squared magnitude of the FFT coefficients provides the raw periodogram. Because no segment-averaging or tapering is applied, the frequency resolution is determined solely by the signal duration, and the variance of each spectral estimate is not reduced relative to a single periodogram. This approach is appropriate for short, controlled signals where an exact, unmodified DFT is required.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ----- |
| `sig` | `C3,C4` | Which signal(s) to analyse |
| `verbose` | | Output additional variables (see below) |

<h3>Output</h3>

Whole-signal power spectra (strata: `CH` x `F`)

| Variable | Description |
| ----- | ----- |
| [`PSD`](power-spectra.md#psd) | Raw power spectral density |
| `DB` | 10log10(PSD) |

Optional output (option: `verbose`, strata: `CH` x `F`)

| Variable | Description |
| ----- | ----- |
| `RE` | Real part of the DFT |
| `IM` | Imaginary part of the DFT |
| `UNNORM_AMP` | Unnormalized amplitude |
| `NORM_AMP` | Normalized amplitude |

<h3>Examples</h3>

This command is a wrapper around the same FFT/DFT analysis performed by the `fft` command line function:

```
luna -d fft 100 < data.txt
```

See [this vignette](../vignettes/rcox.md#spectral-analyses) for a description of the outputs, and an example of usage (i.e. here, the
only difference is that [`FFT`](power-spectra.md#fft) command operates on EDF channels, whereas the example above is based on reading a text file.)


## IRASA

_Implements the Irregular-Resampling Auto-Spectral Analysis method_

Implements the IRASA method as described
[here](https://pubmed.ncbi.nlm.nih.gov/26318848/), which seeks to
partition power spectra into periodic (oscillatory) and aperiodic
(fractal) components.

<h3>Methods</h3>

The irregular-resampling auto-spectral analysis (IRASA) method is applied to decompose the power spectrum into its aperiodic (fractal) and periodic (oscillatory) components (Wen & Liu, 2016). For a set of non-integer resampling factors _h_ distributed around 1.0, the signal is independently upsampled and downsampled by each factor pair _(h, 1/h)_; the geometric mean of the resulting pair of power spectra is computed, yielding a spectrum from which periodic components (which are shifted by the resampling) are suppressed. The median across all resampling factors is taken as the aperiodic component, and the periodic component is obtained as the difference between the original spectrum and this aperiodic estimate. Spectral slope is estimated by fitting a log–log linear regression of the aperiodic power spectrum on frequency, with robust outlier removal, providing an estimate of the fractal exponent that is uncontaminated by narrowband oscillatory activity. IRASA spectra are computed on a segment-by-segment basis using Welch's method, with the median taken across segments within each epoch to reduce sensitivity to outliers.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ----- |
| `sig` | `C3,C4` | Which signal(s) to analyse |
| `h-min` | 1.05 | Minimum resampling factor (default 1.05) |
| `h-max` | 1.95 | Maximum resampling factor (default 1.95) |
| `h-cnt` | 19 | Number of steps between `h-min` and `h-max` (default 19, i.e. 0.05 increments) ||
| `dB` | | Report aperiodic and positive periodic-residual power in dB, plus periodic excess relative to the aperiodic component |
| `epoch` | | Report epoch-level statistics | 
| `lwr` | 1  | Minimum frequency to include in the output (default 1 Hz) |
| `upr` | 30 | Maximum frequency to include in the output (default 30 Hz) |
| `band` | `yes` | Report complete standard band-power summaries within `lwr`/`upr`; use `band=no` to disable |

_Secondary parameters_

| Parameter | Example | Description |
| ---- | ---- | ----- |
| `segment-mean` | | Use the mean (rather than median) across segments, within epoch |
| `epoch-mean`   | | Use the mean (rather than median) across epochs | 
| `fast` | | Use a faster (but less accurate) linear resampling method |
| `threads` | 1 | Compute the up/down-sampled spectra for different `h` in parallel, on this many threads (results are identical) |
| `segment-sec` | 5 | Set the Welch segment size (default 4 seconds) |
| `segment-overlap` | 2.5 | Set the Welch segment overlap/increment (default 2 seconds) ||
| `no-window` | | No windowing for Welch method |
| `hann` | | Use a Hann window for Welch method |
| `hamming` | | Use a Hamming window for Welch method |
| `tukey50` | | Use a Tukey window for Welch method |

The standard bands are SLOW (0.5--1 Hz), DELTA (1--4 Hz), THETA
(4--8 Hz), ALPHA (8--12 Hz), SIGMA (12--15 Hz), SLOW_SIGMA (10--13
Hz), FAST_SIGMA (13--15 Hz), BETA (15--30 Hz), GAMMA (30--50 Hz), and
TOTAL (0.5--50 Hz).  They can be overridden for an individual command
with `slow=`, `delta=`, `theta=`, `alpha=`, `sigma=`, `slow-sigma=`,
`fast-sigma=`, `beta=`, `gamma=`, and `total=` respectively.


<h3>Output</h3>

Whole-signal power spectra (strata: `CH` x `F`)

| Variable | Description |
| ----- | ----- |
| `LOGF` | Log-scaled frequency `F` (if `dB` specified) |
| `APER` | Aperiodic component of the power spectrum (dB when `dB` is specified) |
| `PER` | Signed periodic residual, `PSD - APER` (linear output only) |
| `PER_DB` | `10log10(PSD - APER)` (with `dB`; emitted only when the residual is positive) |
| `PER_EXCESS_DB` | Periodic excess relative to the aperiodic component, `10log10(PSD / APER)` (with `dB`) |

`PER` is a signed linear PSD residual, and so it can be negative at
individual frequencies.  It must be summed or integrated in linear
power units.  `PER_EXCESS_DB` is instead a dB ratio/contrast and is
not a periodic PSD; it must not be integrated to obtain band power.

Whole-signal slope statistics (strata: `CH`)

| Variable | Description |
| ----- | ----- |
|`SPEC_SLOPE`     | Spectral slope (based on aperiodic component) |
|`SPEC_INTERCEPT` | Spectral intercept (based on aperiodic component) |
|`SPEC_RSQ`       | R-sq for above fit  | 
|`SPEC_SLOPE_N`   | Number of non-outlier data points in slope estimate |

Optional epoch-level output (option: `epoch`, strata: `E` x `CH` x `F`)

| Variable | Description |
| ----- | ----- |
| `LOGF` | Log-scaled frequency `F` ( if `dB` specified) |
| `APER` | Aperiodic component of the power spectrum (dB when `dB` is specified) |
| `PER` | Signed periodic residual, `PSD - APER` (linear output only) |
| `PER_DB` | `10log10(PSD - APER)` (with `dB`; emitted only when the residual is positive) |
| `PER_EXCESS_DB` | Periodic excess relative to the aperiodic component, `10log10(PSD / APER)` (with `dB`) |

Epoch-level slope statistics (option: `epoch`, strata: `E` x `CH`)

| Variable | Description |
| ----- | ----- |
|`SPEC_SLOPE`     | Epoch spectral slope (based on aperiodic component) |
|`SPEC_INTERCEPT` | Epoch spectral intercept (based on aperiodic component) |
|`SPEC_RSQ`       | Epoch R-sq for above fit  |
|`SPEC_SLOPE_N`   | Epoch number of non-outlier data points in slope estimate |

Whole-signal IRASA band power (strata: `CH` x `B`)

| Variable | Description |
| ----- | ----- |
| `PSD` | Original PSD band power |
| `APER` | Aperiodic component band power |
| `PER` | Signed periodic-residual band power, formed by integrating `PSD - APER` in linear power units |
| `PER_DB` | Periodic-residual band power in dB (with `dB`; emitted only when positive) |
| `PER_EXCESS_DB` | Band-level periodic excess, `10log10(PSD_band / APER_band)` (with `dB`) |

With `epoch`, the same variables are reported at strata `CH` x `B` x
`E`.  Band summaries use the same definitions and integration helper as
[`PSD`](#psd).  To prevent partial-band summaries, IRASA reports only
bands that lie entirely within the requested `lwr`--`upr` range.  For
example, with the default 1--30 Hz range, DELTA through BETA are
available, whereas SLOW, GAMMA, and TOTAL are not.


<h3>Examples</h3>

We use Luna's [`SIMUL`](simul.md#simul) command to generate random time series
data, specifying a `1/f^alpha` slope with `alpha` set to 2, as well as a periodic
component centered at 15 Hz.  We generate 3000 seconds of data, with a sample
rate of 256 Hz:
```
luna . -o out.db --nr=3000 --rs=1 \
       -s ' SIMUL alpha=2 intercept=1 frq=15 psd=10 w=0.1 sig=S1 sr=256
            PSD sig=S1 spectrum max=30 slope=1,30 dB
            IRASA sig=S1 dB h-max=4'
```
As shown above, we then analyse the simulated channel `S1` using first [`PSD`](#psd) (Welch method)
and then [`IRASA`](power-spectra.md#irasa).  For [`PSD`](power-spectra.md#psd), we have to explicitly request that the spectral slope be estimated (`slope=1,30`)
which indicates a log-log regression of power on frequency (after removing outlier points).  We expect this
estimate of slope to be biased by the oscillatory peak at 15 Hz.  In contrast, IRASA will generate
two spectra, the aperiodic and periodic components, and estimate the slope (using the same approach as [`PSD`](power-spectra.md#psd))
only on the aperiodic component.

To compare like-with-like, we use a range of 1 to 30 Hz in both cases
(this is the default for [`IRASA`](power-spectra.md#irasa)). We set the resampling factor _h_ to
have a maximum value of 4, which implies an evaluated range of 1/4 =
0.25 Hz to 30 * 4 = 120 Hz.

```
  specified frequency range is 1 - 30 Hz
  full evaluated frequency range given h_max = 4 is 0.25 - 120 Hz
```

Extracting the estimated slopes from both methods: Welch estimates are a little biased (-1.9 instead of -2, i.e. minus _alpha_)
and has a modest model fit (R-sq ~50%):
```
destrat out.db +PSD -r CH  | behead
```
```
                 SPEC_RSQ   0.50951
               SPEC_SLOPE   -1.91503
```
In contrast, the IRASA estimate is closer to -2 and basically has a near perfect model fit:
```
destrat out.db +IRASA -r CH  | behead
```
```
                 SPEC_RSQ   0.99874   
               SPEC_SLOPE   -2.03858
```

We can visualize the three resulting power spectra as follows, in R:

```
k <- lp$proj()
k$import_db("out.db")
par(mfcol=c(1,3))
d <- k$table("PSD", "CH_F")
plot( d$F, d$PSD, type="l", lwd=3, col="blue", xlab="Frequency (Hz)", ylab="log(Power)", main="Welch" ) 
i <- k$table("IRASA", "CH_F")
plot( i$F, i$APER, type="l", lwd=3, col="orange", xlab="Frequency (Hz)", ylab="log(Power)", main = "IRASA, aperiodic" )
plot( i$F, i$PER_EXCESS_DB, type="l", lwd=3, col="purple", xlab="Frequency (Hz)", ylab="dB relative to APER", main="IRASA, periodic excess" )
```

![img](../img/irasa.png)


As nicely illustrated by [Gerster et al. (2021)](https://pubmed.ncbi.nlm.nih.gov/35389160/), IRASA
is not infallible - for instance, if there are very broad oscillatory peaks and the maximum resampling
factor is not sufficiently high, it can fail to properly separate out aperiodic and periodic components
(see their Figure 6).  We can recapitulate this property by increasing the peak width (`w` in [`SIMUL`](simul.md#simul))
and reducing the resampling factor (`h-max` in [`IRASA`](power-spectra.md#irasa)):


```
luna . -o out.db --nr=3000 --rs=1 \
       -s ' SIMUL alpha=2 intercept=1 frq=15 psd=10 w=1 sig=S1 sr=256
            PSD sig=S1 spectrum max=30 slope=1,30 dB
            IRASA sig=S1 dB h-max=2'
```

![img](../img/irasa2.png)

This is of course an extreme example (i.e. with a very large
amplitude, broad oscillatory peak), but nonetheless shows one failure
mode of IRASA.  In practice, examining the shape of the aperiodic
spectrum (i.e. which should be approximately straight on a log-log or
semi-log plot) will indicate if resulting slope estimates are likely biased
by oscillatory activity.


## HILBERT

_Applies filter-Hilbert transform to a signal, to estimate envelope and instantaneous phase_

This function can be used to generate the envelope of a (band-pass
filtered) signal.

<h3>Methods</h3>

Instantaneous amplitude (envelope) and instantaneous phase are estimated using the filter–Hilbert method. The signal is first bandpass-filtered to the frequency range of interest using a linear-phase finite impulse response (FIR) filter designed with a Kaiser window, attenuating out-of-band content while preserving phase relationships within the passband. The Hilbert transform is then applied to the filtered signal, yielding a complex analytic signal whose modulus gives the instantaneous amplitude (envelope) and whose argument gives the instantaneous phase. Both quantities are written as new signal channels for downstream analysis. This approach is preferred over direct Hilbert transformation of the broadband signal because pre-filtering restricts the analytic signal to a physiologically meaningful frequency band.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ----- | 
| `sig` | `sig=EEG` | Which signal(s) to apply the filter-Hilbert to |
| `f` | `f=0.5,4` | Lower and upper transition frequencies |
| `ripple` | `ripple=0.02` | Ripple (0-1) |
| `tw` | `tw=0.5` | Transition width (in Hz) |
| `tag` | `tag=v1` | Additional tag to be added to the new signal |
| `phase` | `phase` | Generate a second new signal with instantaneous phase |

<h3>Outputs</h3>

No formal output, other than one or two new signals in the _in-memory_
representation of the EDF. By default, the derived channels use `_ht_mag`
for instantaneous magnitude (envelope) and, if `phase` is specified, `_ht_ph`
for instantaneous phase. For example, `HILBERT sig=EEG f=11,15 phase`
typically creates `EEG_ht_mag` and `EEG_ht_ph`.

If `tag=` is specified, the tag is inserted before the suffixes, e.g.
`HILBERT sig=EEG f=11,15 tag=sigma phase` creates `EEG_sigma_ht_mag` and
`EEG_sigma_ht_ph`.

Commands such as [`IPC`](cc.md#ipc) assume the fixed `_ht_mag` and `_ht_ph`
suffixes are appended directly to the channel labels supplied to [`IPC`](cc.md#ipc). As a
result, `HILBERT tag=...` output is not directly compatible with [`IPC`](cc.md#ipc) unless
the channels passed to [`IPC`](cc.md#ipc) already include that inserted tag in their base
label.

<h3>Example</h3>

Using the [R package `luna`](../ext/R/index.md), open `nsrr02` and
retain the EEG channel before applying the filter-Hilbert method:

```r
library(luna)
proj <- lp$proj()
proj$sample_list("s.lst")
inst <- proj$inst("nsrr02")
inst$eval("SIGNALS keep=EEG")
```

We then apply the filter-Hilbert method, which will generate two new
channels, `EEG_ht_mag` and `EEG_ht_ph`:

```
inst$eval( "HILBERT sig=EEG f=11,15 ripple=0.02 tw=0.5 phase" )
```

For illustration, we'll also generate a copy of the original signal:

```
inst$eval( "COPY sig=EEG tag=_SIGMA" )
```

and then apply a bandpass filter to it, in the same sigma range as above:

```
inst$eval( "FILTER sig=EEG_SIGMA bandpass=11,15 ripple=0.02 tw=0.5" )
```

!!! note
    Unlike [`HILBERT`](power-spectra.md#hilbert), [`FILTER`](fir-filters.md#filter) modifies the source channel,
    which is why we [`COPY`](manipulations.md#copy)-ed the original channel first.

We now have four signals in the _in-memory_ representation of the
EDF:

```
inst$chs()$Channels
```
```
[1] "EEG"        "EEG_ht_mag" "EEG_ht_ph"  "EEG_SIGMA" 
```

To view some of the results, use `inst$slice()` to extract signals
for a particular epoch.  For better visualization, here we'll select
smaller (15 second) epochs:

```
inst$epoch("len=15")
```

We can then pull all four signals for given (set of) epoch(s), say number 480:

```
d <- inst$slice(inst$e2i(480), inst$chs()$Channels, time = TRUE)
```
Using R's plotting functions:  
```
par(mfcol=c(3,1),mar=c(0,4,0,0),xaxt='n',yaxt='n')
plot( d$T , d$EEG , ylab = "Raw" , type="l" ,axes=F)
plot( d$T , d$EEG_SIGMA , ylab = "Filtered" , type="l" , axes=F)
lines( d$T , d$EEG_ht_mag , col="red" , lwd=2 )
plot( d$T , d$EEG_ht_ph , ylab = "Phase" , type="l" , axes=F)
```

![img](../img/hilbert.png){width="100%"}


## CWT

_Applies a continuous wavelet transform by convolution with a complex Morlet wavelet_

The CWT is the basis of the [`SPINDLE`](spindles-so.md#spindles)
command.  This command allows you to generate new signals in the EDF
that correspond to the underlying CWT, e.g. for plotting, or getting
insight into the performance of [`SPINDLES`](spindles-so.md#spindles) under different
circumstances.

<h3>Methods</h3>

The continuous wavelet transform (CWT) is computed by convolving the signal with a complex Morlet wavelet centered at the specified frequency. The Morlet wavelet is a sinusoidal carrier modulated by a Gaussian envelope; its bandwidth, specified as the number of cycles, determines the time–frequency resolution tradeoff: more cycles provide better frequency resolution but poorer temporal resolution. The convolution is implemented in the frequency domain for efficiency. The resulting complex-valued time series carries instantaneous amplitude (the modulus) and instantaneous phase (the argument) at the center frequency, and these are written as new signal channels. This representation is the basis for the wavelet-based spindle detection procedure.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ----- | 
| `sig` | `sig=EEG` | Which signal(s) to apply the CWT to |
| `fc`     | `fc=15` | Wavelet center frequency |
| `cycles` | `cycles=12` | Bandwidth of the wavelet, specified in terms of the number of cycles |
| `tag`    | `tag=v1` | Additional tag to be added to the new signal |
| `phase`  | `phase` | Generate a second new signal with wavelet's phase |

<h3>Outputs</h3>

No formal output, other than one (or two) new signals appended to the
_in-memory_ representation of the EDF.



## CWT-DESIGN

_Display the properties of a complex Morlet wavelet transform_

This command does not operate on EDFs _per se_; rather, it produces
analytic output on the properties of a continuous wavelet transform
(CWT) given the design parameters.

Wavelet bandwidth can be specified in one of two ways: by giving the
number of cycles (`cycles` option) _OR_ by specifying the time-domain
full width at half maximum (FWHM) value (in seconds).  See [this
manuscript](https://www.biorxiv.org/content/10.1101/397182v1.full.pdf)
for a discussion of the advantages of this latter specification.

In both cases, the `CWT-DESIGN` will estimate the implied FWHM in the frequency domain,
i.e. the tightness of the wavelet around the specified central frequency (`fc`). 

<h3>Methods</h3>

This utility computes the theoretical time–frequency properties of a complex Morlet wavelet given its design parameters. Wavelet bandwidth is specified either as the number of cycles (which determines the temporal extent of the Gaussian envelope relative to the carrier frequency) or as the time-domain full width at half maximum (FWHM) of the Gaussian envelope. From these parameters, the implied frequency-domain FWHM and the upper and lower half-maximum frequency bounds are derived analytically, characterizing the frequency selectivity of the wavelet. This is a design diagnostic intended to guide the selection of wavelet parameters before applying the transform to data.

<h3>Parameters</h3>

| Parameter | Example | Description | 
| ---- | ------ | ---- |  
| `fs` | `fs=200`  | Sample rate |
| `fc` | `fc=15` | Center frequency | 
| `fwhm` | `fwhm=1` | Time-domain FWHM (use instead of `cycles`) |
| `cycles` | `cycles=7` | Number of cycles in wavelet (use instead of `fwhm`) |

<h3>Outputs</h3>

Time/frequency domain FWHM (strata: `PARAM`)

| Variable | Description |
| ----- | ----- |
| `FWHM` | Specified time-domain full width at half max (if `fwhm` option given) (secs) |
| `FWHM_F` | Estimated frequency-domain FWHM (Hz) |
| `FWHM_LWR` | Estimated lower half-max frequency bound (Hz) |
| `FWHM_UPR` | Estimated upper half-max frequency bound (Hz) |

Frequency response for wavelet (strata: `PARAM` x `F`)

| Variable | Description |
| ----- | ----- | 
| `MAG` | Magnitude of response (arbitrary units) |

Wavelet coefficients (strata: `PARAM` x `SEC`)

| Variable | Description |
| ----- | ----- | 
| `REAL` | Real part of wavelet |
| `IMAG` | Imaginary part of wavelet |


<h3>Example</h3>

To display the properties of a wavelet with center frequency of 15 hz
and 12 cycles, applied to a signal with sample rate of 200 Hz.

```
luna s.lst 1 -o out.db -s 'CWT-DESIGN fc=15 cycles=12 fs=200'
```

!!! Note
    The default value of `cycles` for the [`SPINDLES`](spindles-so.md#spindles) command is 7 cycles.


Equivalently, without an EDF/sample list, you can use the `--cwt`
parameter and pipe the parameters (`fc`, `cycles` and `fs`).  Here we
use it for both 11 Hz and 15 Hz wavelets. Also, note  the use of
`-a` instead of `-o` for the second command, so that the output of the
second command _appends_ (rather than _overwrites_) the existing
`out.db`:

```
echo "fc=11 cycles=12 fs=200" | luna --cwt -o out.db 
echo "fc=15 cycles=12 fs=200" | luna --cwt -a out.db 
```

Using [_lunaR_](../ext/R/index.md) to view the output:

```
k <- lp$proj()
k$import_db("out.db")
```
We see two strata:
```
k$strata()
```
```text
Command    Strata
CWT_DESIGN    PARAM
CWT_DESIGN    F_PARAM
CWT_DESIGN    PARAM_SEC
```
Extracting the strata defined by `PARAM` (a description of the input parameters) and `F` (frequency):
```
d <- k$table("CWT_DESIGN", c("PARAM", "F"))
```
We can then plot the amplitude response (arbitrary units, scaled to 1.0) for the two wavelets:
```
plot( d$F[ d$PARAM == "11_12_200" ]  , d$MAG[ d$PARAM == "11_12_200" ] , 
 xlim=c(0,20) , type="l" , lwd=2 , col="blue" , 
 xlab="Frequency (Hz)" , ylab="Amplitude" , ylim=c(0,1) ) 

lines( d$F[ d$PARAM == "15_12_200" ]  , d$MAG[ d$PARAM == "15_12_200" ] , 
 lwd=2 , col="red" )

legend( 2 , 0.9 , c("11 Hz","15 Hz") , fill = c("blue","red") )
```

![img](../img/cwt-design.png){width="100%"}

Looking at the estimated frequency domain FWHM values, we see these correspond to the _y=0.5_ (i.e. 50%)
values for each wavelet, at lower and upper values respectively.

```
k$table("CWT_DESIGN", "PARAM")
```
```
ID      PARAM    FWHM_F  FWHM_LWR  FWHM_UPR
.   11_12_200  2.197802   9.89011  12.08791
.   15_12_200  3.003003  13.51351  16.51652
```

## PCOUPL

_Generic phase/event coupling analysis_

This command implements the same functions used by
[`SPINDLES`](spindles-so.md#spindles) when evaluating spindle/SO phase
coupling and overlap.  Here, the functionality has been extracted out of the
context of the [`SPINDLES`](spindles-so.md#spindles) command, to make it generically useful.  That is, given a set of [annotations](annotations.md)
and one or more signals, this will:

 - apply the filter-Hilbert method to determine instantaneous phase of the signal

 - given a defined _anchor_ for annotation events (e.g. start, middle or end) it assesses whether or not the events occur randomly
   with respect to the phase of the signal, using randomization to generate surrogate time series

For the purpose of calculating overlap statistics, phase bins are fixed in 18 20-degree bins.

<h3>Methods</h3>

Phase coupling between discrete events and a continuous oscillatory signal is assessed using the filter–Hilbert method. The signal is bandpass-filtered to the frequency range of the target oscillation using a Kaiser-windowed FIR filter, and the Hilbert transform is applied to extract instantaneous phase. The phase at each event's anchor point (start, midpoint, or end of the annotated interval) is extracted and the mean resultant vector length is computed as the coupling magnitude — a measure bounded between 0 (uniform phase distribution) and 1 (perfect phase locking). The mean phase angle is calculated from the complex mean of the unit-length phase vectors. Statistical significance is evaluated by a permutation procedure in which event times are randomly shuffled within epochs (or across the whole recording), generating a null distribution of coupling magnitudes; an empirical p-value is derived by comparing the observed magnitude to this distribution, and an asymptotic p-value based on the Rayleigh test is also reported. Phase-binned event counts are tabulated in 20-degree bins and compared against permutation-derived expected counts to assess the significance of preferential phase alignment in each bin.

<h3>Parameters</h3>

| Option | Example | Description |
| ---- | ---- | --- |
| `sig` | `C3` | One or more signals (for determining phase) |
| `events` | `arousal` | One or more annotation classes |
| `lwr` | 3 | Lower frequency for filter-Hilbert |
| `upr` | 8 | Upper frequency for filter-Hilbert |
| `anchor` | `start` | Anchor for events (`start`, `middle`/`mid` or `stop`/`end`) |
| `nreps` | 1000 | Number of permutations |

Secondary parameters

| Option | Example | Description |
| ---- | ---- | --- |
| `tw` | 0.5 | Transition width for Kaiser window FIR |
| `ripple` | 0.01 | Ripple parameter for Kaiser window FIR |
| `perm-whole-trace` | | Permute signals across whole recording (not within epoch) |
| `fixed-epoch-dur` | 20 | If using _generic_ epochs, set a fixed epoch size for permutation |

Note: cannot run within-epoch permutation with generic epochs: add `fixed-epoch-dur` or `perm-whole-trace`

<h3>Outputs</h3>

Phase coupling statistics (strata: `ANNOT` x `CH`)

| Variable | Description |
| ----- | ----- |
| `ANGLE` | Mean phase angle (degrees) |
| `MAG` | Coupling magnitude (observed statistic) |
| `MAG_Z` | Permutation-based Z-score for coupling magnitude |
| `MAG_NULL` | Mean coupling statistic under the null |
| `MAG_EMP` | Empirical p-value |
| `PV` | Asymptotic p-value |
| `SIGPV_NULL` | Proportion of asymptotic p<0.05 under the null |
| `N` | Number of events |

Phase-bin overlap statistics (strata: `ANNOT` x `CH` x `PHASE`)

| Variable | Description |
| ----- | ----- |
| [`OVERLAP`](intervals.md#overlap) | Observed count of event anchors per signal phase bin |
| `OVERLAP_EXP` | Expected count based on permutations |
| `OVERLAP_EMP` | Empirical p-value based on permutations |
| `OVERLAP_Z` | Z-score based on permutations |


<h3>Example</h3>

Here we use [`SPINDLES`](spindles-so.md#spindles) to assess spindle/SO coupling:

```
luna s.lst 2 -o out.db \
  -s ' MASK ifnot=N2 & RE
       SPINDLES sig=EEG annot=SP nreps=1000 so mag=2
       WRITE-ANNOTS annot=SP file=sp.annot '
```

Looking at some of the relevant outputs: here we see a mean phase angle of 260 degrees (i.e. rising slope of the SO, just
before the peak at 270 degrees), and an indication that there is significantly non-random coupling (i.e. high Z score, etc):

```
destrat out.db +SPINDLES -r F CH -v COUPL_ALL_MAG COUPL_ALL_MAG_Z COUPL_ALL_PV COUPL_ALL_ANGLE N | behead
```
```
    COUPL_ALL_ANGLE   260.205
      COUPL_ALL_MAG   0.24571
    COUPL_ALL_MAG_Z   5.94923
       COUPL_ALL_PV   1.82e-14
                  N   524                 
```

(Note the `COUPL_ALL` statistics are based on _all_ spindles, not just
those that overlap a detected SO; we focus on this, as this will be
more comparable with the application of [`PCOUPL`](power-spectra.md#pcoupl) below.)

Now, imagine instead that we'd used another method to determine
spindles, outside of Luna.  Or, indeed, that "spindles" here may
instead reflect _any_ type of event, e.g. arousals, apnea, etc (and
instead of the EEG, the `sig` here could be _any_ type of rhythmic
signal, e.g. airflow, etc).  Here we can use [`PCOUPL`](power-spectra.md#pcoupl) to
(_approximately_ - see below) recapitulate the internals of [`SPINDLES`](spindles-so.md#spindles) (again, noting
that [`PCOUPL`](power-spectra.md#pcoupl) can be used generically).  We attach the previous spindle calls with `annot-file`,
and then specify these with `events`:

```
luna s.lst -o out.db \
     annot-file=sp.annot \
   -s ' MASK ifnot=N2 & RE
        PCOUPL sig=EEG lwr=0.5 upr=4 nreps=1000 events=SP anchor=mid '
```

Here we use the mid-point of the spindle (`anchor=mid`) to assign phases to events. The console log
tells us that (as above) the 524 spindle events have been mapped to a non-masked (i.e. N2) portion of
the recording:

```
 CMD #3: PCOUPL
   options: anchor=mid events=SP lwr=0.5 nreps=1000 ripple=0.01 sig=EEG tw=0.5 upr=4
  using epoch duration of 30s for within-epoch shuffling
  processing EEG
  done filter-Hilbert...
   - processing SP
  mapped 524 of 524 events
```

Looking at the primary outputs we see (broadly) similar results as above:
```
destrat out.db +PCOUPL -r ANNOT CH | behead
```
```
        ANNOT   SP                  
           CH   EEG                 
        ANGLE   277.451    
          MAG   0.1665
      MAG_EMP   0.0159
     MAG_NULL   0.0495
        MAG_Z   3.8659
            N   524                 
           PV   4.8e-07
   SIGPV_NULL   0.162
```

That is, both asymptotic (`PV`) and empirical (`MAG_EMP`) p-values are significant, and the mean angle is near 270 degrees.

Why aren't these _identical_ to the above (given that [`SPINDLES`](spindles-so.md#spindles) also uses
a filter-Hilbert band of 0.5 - 4 Hz by default)?  This primarily
relates to the _anchor_ used.  Internally, [`SPINDLES`](spindles-so.md#spindles) actually uses the
point of maximal wavelet coefficient as the "anchor".  In this (more
generic) function, there may not be an equivalent, and so [`PCOUPL`](power-spectra.md#pcoupl)
will use either the start, mid-point or end (i.e. based only on the start/stop times of the spindle).
This slightly changes the mean angle and also reduces the magnitude of phase coupling a
small amount.  So, for spindle/SO analysis it would still be
preferable to use [`SPINDLES`](spindles-so.md#spindles), but for other types of (more generic)
phase-coupling analysis, [`PCOUPL`](power-spectra.md#pcoupl) would be appropriate.

Finally, we can also pull out the count of events per 20-degree bin of the slow phase (excluding some columns
from the output for clarity):
```
destrat out.db +PCOUPL -r ANNOT CH PHASE
```
```
PHASE   OVERLAP OVERLAP_EXP OVERLAP_EMP   OVERLAP_Z
10      20      28.537      0.95304      -1.5539
30      28      28.7        0.57742      -0.1249
50      16      28.432      0.99800      -2.2381
70      25      27.921      0.75124      -0.5687
90      22      27.395      0.86013      -1.0074
110     20      27.798      0.93706      -1.3992
130     21      27.981      0.94005      -1.3821
150     25      28.403      0.76323      -0.6399
170     29      29.087      0.52047      -0.0157
190     32      29.782      0.35164       0.4230
210     29      30.542      0.62137      -0.2728
230     24      30.152      0.88111      -1.0892
250     39      30.688      0.08191       1.5959
270     37      30.257      0.12987       1.2361
290     47      29.859      0.00099       3.2154
310     46      29.721      0.00599       2.9167
330     33      29.42       0.26473       0.6731
350     31      29.325      0.39560       0.3096
```

That is, for bins 290 (280-300) and 310 (300-320) we see more events
([`OVERLAP`](intervals.md#overlap)) than we'd expect by chance (`OVERLAP_EXP`), leading to positive
Z scores and significant (1-sided) empirical p-values.


## EMD

_Empirical mode decomposition_

Empirical mode decomposition, or the Hilbert-Huang transform
(described
[here](https://en.wikipedia.org/wiki/Hilbert%E2%80%93Huang_transform)). Currently,
EMD is applied to the entire duration of the recording (i.e. it does
not work epoch-wise).

<h3>Methods</h3>

Empirical mode decomposition (EMD) decomposes the signal into a set of intrinsic mode functions (IMFs) using the standard sifting algorithm. At each sifting iteration, the local maxima and minima of the residual signal are identified and interpolated with cubic splines to form upper and lower envelopes; the mean envelope is subtracted from the signal. This process repeats until the resulting component satisfies the IMF criteria (the number of extrema and zero crossings differing by at most one, and the mean envelope being approximately zero). Each extracted IMF is removed from the signal before sifting the next component, proceeding from highest to lowest frequency. The final residual (after extracting all specified IMFs) captures the slowly varying trend of the signal. Because EMD is a fully data-driven decomposition that makes no assumptions about spectral stationarity or linearity, it is particularly suited to nonlinear and non-stationary physiological signals, though boundary effects and mode mixing can affect the resulting components.

<h3>Parameters</h3>

| Option | Example | Description |
| ---- | ---- | --- |
| `sig` | `C3` | Specify the channels to which EMD will be applied |
| `tag` | [`EMD`](power-spectra.md#emd) | Change the default `_IMF_N` tag, e.g. `C3_IMF_1` to `C3_EMD_1` | 
| `sift` | 20 | Maximum number of sifting iterations (default: 20) | 
| `imf` | 10 | Number of intrinsic mode functions to extract (default: 10) |

<h3>Outputs</h3>

There is no formal output from the EMD command, other than generating new channels
that are added to the in-memory EDF.  That is, the intrinsic mode functions (up to `imf` of them) are 
written to the EDF as new channels (with the same sample
rate as the original signal) and given suffixes `_IMF_1`, `_IMF_2`,
etc.  The residual component is given the suffix `_IMF_0`.


<h3>Example</h3>

Here we use the [`SIMUL`](simul.md#simul) command to generate 5
minutes of a simple, stationary signal, that comprises three
independent sine-waves, at 2, 7 and 15 Hz, with power of 1, 1 and 2
units, respectively.

```
luna . --nr=300 --rs=1 -o out.db \
       -s ' SIMUL frq=2,7,15 psd=1,1,2 sig=S1 sr=100
            EMD sig=S1 imf=3
            FFT
            MATRIX file=s1.txt'
```

The [`EMD`](power-spectra.md#emd) command by default requires the channel(s) (`sig`) to be
specified.  In this example, because we know there are only three
components, we set `imf` to 3 (the default is to return 10
components). Note that the first three components will be identical
whether or not `imf` is specified, as this option only impacts what
is output (and the residual component).

The [`FFT`](power-spectra.md#fft) command performs a
DFT, for the original signal `S1` but also the new
signals attached by [`EMD`](power-spectra.md#emd): namely, `S1_IMF_1`, `S1_IMF_2` and
`S1_IMF_3`.  Finally, the [`MATRIX`](outputs.md#matrix) command dumps the raw signals to a
file `s1.txt` (for plotting).

After running the above, we can first look at the raw signals (in `s1.txt`), for the original simulated signal `S1` (here
showing just two seconds of the recording):

![img](../img/emd1.png){width="100%"}

and likewise for the three components extracted by [`EMD`](power-spectra.md#emd):

![img](../img/emd2.png){width="100%"}

It does indeed look as though [`EMD`](power-spectra.md#emd) has extracted three sine waves,
with the first being the fastest (as expected given the sifting/EMD
algorithm) and also of greater amplitude (as expected given the
simulation).

We can look at the spectral properties of the original signal and the EMD-derived components.  As expected, the original signal
has power at exactly 2, 7 and 15 Hz (in a ratio of 1:1:2):

![img](../img/emd4.png){width="100%"}

Performing the FFT separately on each component, we see that EMD has in this instance successfully isolated the three simulated components:

![img](../img/emd3.png){width="100%"}


!!! note
    In practice, although EMD can be more appropriate for working
    with nonlinear and nonstationary signals compared to other
    time/frequency decomposition methods, there can still be issues,
    e.g. arising from boundary effects or highly variably signals, as
    discussed
    [here](https://www.nature.com/articles/s41598-020-72193-2).
    Simply put, like most things, EMD is not guaranteed to magically
    work as expected every time...





## MSE

_Calculates per-epoch multi-scale entropy statistics_


This function estimates multi-scale entropy (MSE) as described in the
approach of [Costa et al](https://physionet.org/physiotools/mse/tutorial/), which is based
on the concept of [sample entropy](https://en.wikipedia.org/wiki/Sample_entropy).

In short, there are two steps: first, the time series is
coarse-grained, dependent on scale parameter `s` (typically varied
between 1 and 20); second, sample entropy is calculated for each
coarse-grained time series, dependent on parameters `m` and `r`.
Parameters `m` and `r` define the pattern length and the similarity
criterion respectively, with default values of 2 and 0.15
respectively. Smaller values of (multi-scale) entropy indicate more
self-similarity and less noise in a signal.

<h3>Methods</h3>

Signal complexity is quantified using multi-scale entropy (MSE), as described by Costa et al. At each of a range of temporal scales, the signal is first coarse-grained by averaging non-overlapping windows of length equal to the scale factor, yielding a shorter time series. Sample entropy is then estimated for each coarse-grained series: for a given embedding dimension _m_ and tolerance _r_ (expressed as a fraction of the signal's standard deviation), sample entropy measures the conditional probability that two sequences of _m_ consecutive samples that match within tolerance _r_ also match at the next sample, with lower values indicating greater self-similarity. Across scales, the profile of sample entropy values provides a multi-resolution characterization of signal regularity: signals that maintain high entropy across coarse scales are considered more complex than those that show entropy declining at longer time scales. Standard parameter values of _m_ = 2 and _r_ = 0.15 are used unless otherwise specified.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ----- | ----- | 
| `m` | `m=3` | Embedding dimension (default 2) |
| `r` | `r=0.2` | Matching tolerance in standard deviation units (default 0.15) |
| `s` | `s=1,15,2` | Consider scales 1 to 15, in steps of 2 (default 1 to 10 in steps of 1) | 
| `verbose` | `verbose` | Emit epoch-level MSE statistics |


<h3>Outputs</h3>

MSE per channel and scale (strata: `CH` x [`SCALE`](manipulations.md#scale))

| Variable | Description |
| ----- | ------ |
| [`MSE`](power-spectra.md#mse) | Multi-scale entropy |

Epoch-level MSE per channel and scale (option: `verbose`, strata: `E` x `CH` x [`SCALE`](manipulations.md#scale))

| Variable | Description |
| ----- | ------ |
| [`MSE`](power-spectra.md#mse) | Multi-scale entropy |



## LZW

_Calculate per-epoch LZW compression index_

Lempel–Ziv–Welch (LZW) is a commonly used data compression algorithm,
which can be applied to coarse-grained sleep signals to provide a
quantitative metric (the ratio of the size of the compressed signal
versus the original signal) of the amount of non-redundant information
in a signal.

<h3>Methods</h3>

Signal information content is estimated using the Lempel–Ziv–Welch (LZW) compression ratio. The continuous signal is first coarse-grained by smoothing with a sliding window and then discretized into a finite number of amplitude bins. The LZW algorithm is applied to the resulting symbol sequence, and the compression ratio — defined as the length of the compressed representation divided by the length of the original symbol sequence — serves as the complexity index. Signals with greater regularity and predictability are compressed more efficiently and therefore yield lower LZW values, whereas highly irregular signals approach a compression ratio of 1. This measure provides a computationally inexpensive, model-free index of signal complexity that is sensitive to the temporal structure of the symbol sequence rather than solely to its amplitude distribution.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ----- | ----- | 
| `nsmooth` | `nsmooth=2` | Coarse-graining parameter (similar to scale `s` in [`MSE`](power-spectra.md#mse)) |
| `nbins` | `nbins=5` | Matching tolerance in standard deviation units (default 10) |
| `epoch` | `epoch` | Emit epoch-level LZW statistics |

<h3>Outputs</h3>

LZW per channel (strata: `CH`)

| Variable | Description |
| ----- | ------ |
| [`LZW`](power-spectra.md#lzw) | Compression index |

Epoch-level LZW per channel and scale (option: `epoch`, strata: `E` x `CH`)

| Variable | Description |
| ----- | ------ |
| [`LZW`](power-spectra.md#lzw) | Compression index |


## 1FNORM

_Applies a differentiator filter to remove 1/f trends in signals_

Many biological signals such as the EEG have an approximately _1/f_
frequency distribution, meaning that slower frequencies tend to have
exponentially greater power than faster frequencies.  It may sometimes
be useful to normalize signals in such a way that removes this
trend (e.g. in visualization, or detecting peaks against a background
of a roughly flat baseline). The [`1FNORM`](power-spectra.md#1fnorm) command is an implementation
of [this method](https://www.ncbi.nlm.nih.gov/pubmed/18070337) to
normalize power spectra, by passing the signal through a
differentiator prior to spectral analysis.

<h3>Methods</h3>

The 1/_f_ spectral trend is removed from the signal by applying a first-difference differentiator filter. In the frequency domain, differentiation multiplies each spectral component by its frequency, effectively imposing a +20 dB/decade spectral tilt that counteracts the characteristic 1/_f_ roll-off of broadband biological signals such as the EEG. After this transformation, the modified signal exhibits a flatter baseline spectrum, against which narrowband oscillatory components appear as more prominent peaks. This preprocessing step facilitates visual inspection of the power spectrum and can improve the sensitivity of peak-detection procedures in frequency ranges where the original 1/_f_ background would otherwise dominate.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ---- | 
| `sig` | `sig=C3,C4` | Optional parameter to specify which channels to normalize (otherwise, all channels are normalized) |

<h3>Outputs</h3>

No output _per se_, other than modifying the _in-memory_ representation of the specified channels.

<h3>Example</h3>

Using the [tutorial](../tut/tut1.md) dataset and [_lunaC_](../luna/args.md) to run the analysis:

```
luna s.lst sig=EEG -o out.db 
  -s 'MASK ifnot=NREM2 
      RE 
      TAG NORM/no 
      PSD spectrum 
      1FNORM 
      TAG NORM/yes 
      PSD spectrum '
```

Using [_lunaR_](../ext/R/index.md) to visualize the normalized and raw power spectra (in R):

```
k <- lp$proj()
k$import_db("out.db")
```

Looking at the contents of `out.db`, we are interested in the results
of [`PSD`](power-spectra.md#psd) stratified by `F` (for power spectra), `CH` and `NORM` (the
[`TAG`](summaries.md#tag) that tracks in the output whether we have
applied the normalization or not):

``` 
k$strata()
```
```text
Command    Strata
MASK    EMASK
MASK    EMASK_NORM
PSD    CH_NORM
PSD    B_CH_NORM
PSD    CH_F_NORM
RE    BL
RE    NORM
```

Extracting these variables and values:
```
d <- k$table("PSD", c("CH", "F", "NORM"))

head(d)
```
```
      ID  CH F NORM       PSD
1 nsrr01 EEG 0   no  5.143138
2 nsrr02 EEG 0   no 15.236110
3 nsrr03 EEG 0   no 36.675012
4 nsrr01 EEG 0  yes 17.649644
5 nsrr02 EEG 0  yes 30.562531
6 nsrr03 EEG 0  yes 52.218946
```
Pulling out the pre-normalized spectra:
```
pre <- d[ d$NORM == "no" , ] 
```
and then post normalization:
```
post <- d[ d$NORM == "yes" , ] 
```

Tracking the IDs of the three tutorial individuals, to plot them separately:

```
ids <- unique( d$ID ) 
```

We can then use R basic plotting commands to generate spectra for the
three individuals (columns) corresponding to the raw, unnormalized
spectra showing a 1/_f_ trend (top row), the log-scaled spectra, which
show more of a linear trend (middle row), and the normalized spectra
(bottom row).  Whereas we would not expect these spectra to be
completely flat (e.g. certainly, if bandpass filters have already been
applied to the data), which the range of ~5 to 20 Hz the _baselines_
are relatively flat, and arguably the _"peaks"_ (for `nsrr02` around
13 Hz) are visibly clearer.


```
par( mfrow=c(3,3) , yaxt='n' , mar=c(4,4,1,1) ) 

for (i in ids) {
plot( pre$F[ pre$ID == i ] , pre$PSD[ pre$ID == i ] , 
 type="l" , lwd=2 , col="cornflowerblue" , ylab="Raw" , xlab=i )  }

for (i in ids) {
plot( pre$F[ pre$ID == i ] , 10*log10( pre$PSD[ pre$ID == i ] ), 
 type="l" , lwd=2 , col="goldenrod" , ylab="Log" , xlab=i)  } 

for (i in ids) {
plot( post$F[ post$ID == i ] , post$PSD[ post$ID == i ] , 
 type="l" , lwd=2 , col="olivedrab" , ylab="1/f-norm" , xlab=i)  }
```

![img](../img/1fnorm.png){width="100%"}


## TV

_Applies a fast algorithm for 1D total variation denoising_

The [`TV`](power-spectra.md#tv) is a wrapper around the algorithm described
[here](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.372.3867).
In [_lunaC_](../luna/args.md) it operates on EDF channels, modifying
the _in-memory_ representation of the signal.  

In R, run `TV` through an instance's `eval()` method. For a derived
series such as epoch-level power, create a temporary signal from the
numeric vector, as shown below.

<h3>Methods</h3>

Signal denoising is performed using the total variation (TV) minimization algorithm (Condat, 2013). The method seeks a piecewise-constant approximation to the input signal by minimizing the sum of squared deviations from the original signal subject to a penalty on the total variation — the sum of absolute differences between adjacent samples. The regularization parameter λ controls the tradeoff between fidelity to the original signal and smoothness of the output: larger values produce a more heavily smoothed, step-like result, while smaller values allow finer-scale variation to be preserved. This approach is well suited to extracting slowly varying trends from signals that contain abrupt transitions, such as envelopes of neural oscillations or overnight trajectories of spectral power.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ---- | 
| `sig` | `sig=EEG` | Optional specification of signals (otherwise applied to all signals) |
| `lambda` | `lambda=10` | Smoothing parameter (0 to infinity) |  

Higher values of `lambda` put more weight on minimizing variation.
Choose a value appropriate to the numerical scale and variability of
the series and the aim of the analysis.

<h3>Outputs</h3>

No output other than modifying the _in-memory_ representation of the signal.

<h3>Example</h3>

Plot delta power across sleep epochs for `nsrr02` from the
[tutorial](../tut/tut1.md), then apply TV denoising to that power series:

```r
library(luna)
proj <- lp$proj()
proj$sample_list("s.lst")
inst <- proj$inst("nsrr02")
k <- inst$proc("EPOCH len=30 & MASK if=W & RE & PSD sig=EEG epoch dB")
d <- k$table("PSD", c("B", "CH", "E"))
d <- d[d$B == "DELTA", ]
stages <- inst$stages()
d <- merge(d, stages[, c("ID", "E", "STAGE")], by = c("ID", "E"))
d <- d[order(d$E), ]

# One temporary sample per epoch: smooth the derived power values.
trend <- proj$empty_inst("delta-trend", nr = nrow(d), rs = 1)
trend$insert_signal("DELTA", d$PSD, sr = 1)
trend$eval("TV sig=DELTA lambda=10")
d$FIT <- trend$data("DELTA")$DELTA
plot(d$E, d$PSD, col = lp$stgcol(d$STAGE), pch = 20,
     xlab = "Sleep epoch", ylab = "Delta power (dB)")
lines(d$E, d$FIT, lwd = 3, col = "orange")
```

This smooths the sequence of retained epochs; excluded epochs remain
absent from the fitted series. The original EEG is unchanged.

![Delta power with a TV-denoised trend](../img/tv.png){width="100%"}


## ACF

_Compute the autocorrelation function for a signal_

<h3>Methods</h3>

The autocorrelation function (ACF) is computed for each signal as the normalized cross-correlation of the signal with itself at a series of time lags. At each lag _k_, the ACF value is the Pearson correlation between the signal and its version shifted by _k_ samples, providing a measure of the linear temporal dependence structure of the signal. ACF values near 1 at short lags reflect strong short-term persistence (e.g., smoothly varying physiological signals), whereas periodic peaks at longer lags indicate rhythmic structure (e.g., regular artifact or oscillatory activity). Rapid decay toward zero indicates a signal whose past values are weakly predictive of future values.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ---- | ---- |
| `sig` | `sig=EEG` | Optional specification of signals (otherwise applied to all signals) |
| `lag` | `lag=200` | Maximum lag (in sample units) |

<h3>Output</h3>

ACF per channel (strata: `CH` x `LAG`)

| Variable | Description |
| ----- | ------ |
| `SEC` | Lag in seconds |
| [`ACF`](power-spectra.md#acf) | Autocorrelation |


<h3>Example</h3>

To estimate the ACF for an example EEG, ECG and EMG channel, for up to 3 seconds lag
(here assuming all channels are sampled at 100 Hz, and so a `lag` of 300):

```
luna s.lst 1 -o out.db -s 'ACF sig=EEG,ECG,EMG lag=300'
```
We can extract the output from the [`ACF`](power-spectra.md#acf) function, conditional on `CH` and `LAG` strata
(here putting different channels in different columns (`-c CH`) and different lags in different
rows (`-r LAG`):

```
destrat out.db +ACF -c CH -r LAG > o.txt
```
Plotting these ACF (e.g. from `o.txt`, `SEC.CH_EEG` on the _x_-axis, and `ACF.CH_EEG` on the _y_-axis), we see
strong, regular autocorrelations, with peaks at periodically recurring intervals (top row of plots below).
These would be indicative of artifact in EEG, ECG or EMG channels: indeed, in this particular case (which
is the first [tutorial](../tut/tut1.md) EDF), there is considerable artifact at the end of the recording (i.e.
with spectral peaks at 25 Hz and 12.5 Hz, reflecting harmonics of electrical noise artifacts). 


![img](../img/acf-example.png){width="100%"}

If we repeat the analysis just looking at sleep (N2) epochs (i.e. just
a quick way to chop off the particularly noisy part of the recording),
we see quite different ACF signatures, which are more characteristic
of typical EEG, ECG and EMG respectively.

```
luna s.lst 1 -o out.db -s 'MASK ifnot=NREM2 & RE & ACF sig=EEG,ECG,EMG lag=300'
```
The output from this second run are plotted in the lower panel of the above figure.


## DFA

_Implements detrended fluctuation analysis (DFA)_

[`DFA`](power-spectra.md#dfa) runs a Fourier-domain detrended fluctuation analysis following
the implementation of [Nolte et al.
(2019)](https://pubmed.ncbi.nlm.nih.gov/31004085/). Rather than
returning only a single exponent, it evaluates the fluctuation
function over a grid of time scales and reports the local slope at
each scale.

The command can be applied to the whole trace or epoch by epoch. It
can also first apply a narrowband filter plus Hilbert transform, and
then run DFA either on the filtered waveform or on its amplitude
envelope. This makes it useful for both broadband and band-limited
scaling analyses.

<h3>Methods</h3>

Long-range temporal correlations are quantified using detrended fluctuation analysis (DFA), following the Fourier-domain implementation of Nolte et al. (2019). The signal is segmented into non-overlapping windows spanning a logarithmically spaced grid of time scales. Within each window, a local polynomial trend is estimated and removed, and the root-mean-square residual — the fluctuation function — is computed. The scaling exponent α is estimated as the slope of the log–log regression of the fluctuation function against window size over a user-specified range of time scales; α ≈ 0.5 indicates uncorrelated noise, α > 0.5 indicates persistent long-range correlations, and α < 0.5 indicates anti-persistent behaviour. Rather than returning a single global exponent, the local slope at each scale is also reported, allowing detection of scale-dependent changes in temporal correlation structure. Optionally, prior to DFA the signal can be bandpass-filtered and the Hilbert envelope extracted, restricting the scaling analysis to amplitude fluctuations within a specific frequency band.

<h3>Parameters</h3>

| Parameter | Example | Description |
| ---- | ----- | ----- |
| `sig` | `C3,C4` | Signals to analyze |
| `n` | `100` | Number of analysis windows/scales |
| `min` | `0.1` | Minimum window size, in seconds |
| `m` | `2` | Log-scale span exponent for the window grid |
| `epoch` | `epoch` | Run DFA separately for each epoch |
| `alpha-lwr` | `0.5` | Lower time scale, in seconds, for the summary alpha fit |
| `alpha-upr` | `10` | Upper time scale, in seconds, for the summary alpha fit |

_Secondary parameters_

| Parameter | Example | Description |
| ---- | ----- | ----- |
| `f-lwr` | `0.5` | Lower frequency for optional narrowband filtering |
| `f-upr` | `4` | Upper frequency for optional narrowband filtering |
| `ripple` | `0.01` | FIR ripple for narrowband filtering |
| `tw` | `1` | FIR transition width for narrowband filtering |
| `envelope` | `envelope=F` | If `F`, use the filtered signal rather than the Hilbert envelope |

<h3>Outputs</h3>

Whole-trace DFA results by time scale (strata: `CH` x `SEC`)

| Variable | Description |
| ----- | ----- |
| `FLUCT` | Fluctuation magnitude at this time scale |
| `SLOPE` | Local DFA slope at this time scale |

Whole-trace summary DFA fit (strata: `CH`)

| Variable | Description |
| ----- | ----- |
| `ALPHA` | Summary log-log slope of fluctuation versus scale |
| `R2` | R-squared of the summary log-log fit |

Epoch-level DFA results by time scale (option: `epoch`, strata: `E` x `CH` x `SEC`)

| Variable | Description |
| ----- | ----- |
| `FLUCT` | Fluctuation magnitude at this time scale |
| `SLOPE` | Local DFA slope at this time scale |

Epoch-level summary DFA fit (option: `epoch`, strata: `E` x `CH`)

| Variable | Description |
| ----- | ----- |
| `ALPHA` | Summary log-log slope of fluctuation versus scale |
| `R2` | R-squared of the summary log-log fit |


<!----
d <- read.table("o.txt",header=T)
d2 <- read.table("o2.txt",header=T)

png(file="~/luna-doc/docs/img/acf-example.png" , res=100 , width=800, height=600) 
par(mfrow=c(2,3))
plot( d$SEC.CH_EEG , d$ACF.CH_EEG , type="l" , ylab="ACF (EEG), all epochs" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 ) 
plot( d$SEC.CH_ECG , d$ACF.CH_ECG , type="l" , ylab="ACF (ECG), all epochs" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 ) 
plot( d$SEC.CH_EMG , d$ACF.CH_EMG , type="l" , ylab="ACF (EMG), all epochs" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 )



plot( d2$SEC.CH_EEG , d2$ACF.CH_EEG , type="l" , ylab="ACF (EEG), N2 epochs only" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 ) 
plot( d2$SEC.CH_ECG , d2$ACF.CH_ECG , type="l" , ylab="ACF (ECG), N2 epochs only" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 ) 
plot( d2$SEC.CH_EMG , d2$ACF.CH_EMG , type="l" , ylab="ACF (EMG), N2 epochs only" , xlab="Seconds" , ylim=c(-1,1) ) 
abline( h = 0 , lty=2 )
dev.off()

--->
