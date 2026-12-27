> [!abstract]
> Sampling a signal too slowly does not merely lose detail. It replaces one frequency with another, and nothing in the samples reveals the swap. This note derives where a tone lands after sampling, tabulates several cases, and shows why the filter has to come before the converter rather than after it.

# Introduction

A digital recorder never sees a continuous waveform. It sees a list of numbers taken at regular intervals, and it must assume something about what happened in between. When the signal varies slowly compared with the sampling rate, the assumption is safe. When it does not, the recorder reports a frequency that was never present.

The limit was described by Nyquist for telegraphy [^1] and given its familiar form by Shannon [^2]. A signal containing no frequency at or above $B$ hertz is completely determined by samples taken at a rate of $2B$ per second. Half the sampling rate is therefore called the ==Nyquist frequency==, and everything in this note follows from what happens to tones above it.

Readers who only need the practical rule can skip to [[#Choosing a filter]]. The derivation is short, though, and it explains why no amount of later processing can undo the damage.

# Where a tone lands

Consider a cosine of frequency $f$ sampled every $1/f_s$ seconds. Adding any whole multiple of $f_s$ to the frequency changes the phase at each sample by a whole number of turns, so the sample values are identical. The set of indistinguishable frequencies folds down to a single apparent one:

$$
f_a = \left| f - f_s \cdot \operatorname{round}\!\left( \frac{f}{f_s} \right) \right|
$$

The result always lies between zero and $f_s/2$. Fig. 1 shows the case of a 9 Hz tone sampled ten times per second. The samples fit a 1 Hz cosine exactly, and a reconstruction would draw the slower curve with complete confidence.

> [!figure] Fig. 1. A 9 Hz cosine sampled at 10 Hz. Every sample also lies on a 1 Hz cosine, so the two signals cannot be told apart.
> ![[aliasing.svg]]

## Worked cases

Table 1 applies the formula to a converter running at 1000 samples per second. Tones below 500 Hz are reported correctly. Above it they fold back, and a tone at exactly the sampling rate appears as a constant.

> [!table] Table 1. Apparent frequency at a sampling rate of 1000 Hz
> | Input (Hz) | Ratio | Nearest multiple | Apparent (Hz) |
> | ---------: | ----: | ---------------: | ------------: |
> |        200 |  0.20 |                0 |           200 |
> |        499 |  0.50 |                0 |           499 |
> |        600 |  0.60 |                1 |           400 |
> |        900 |  0.90 |                1 |           100 |
> |       1000 |  1.00 |                1 |             0 |
> |       1300 |  1.30 |                1 |           300 |
> |       2100 |  2.10 |                2 |           100 |

Two of the rows give the same answer from different inputs. That is the whole difficulty: the mapping loses information, so it has no inverse.

## Computing the alias

The formula translates directly into code. Python's `round` sends ties to the nearest even number, which does not matter here because both choices give the same distance.

```python
def alias(frequency, sample_rate):
    """Return the apparent frequency after sampling."""
    nearest = round(frequency / sample_rate)
    return abs(frequency - nearest * sample_rate)


for tone in (200, 600, 900, 2100):
    print(tone, "Hz appears as", alias(tone, 1000), "Hz")
```

# Choosing a filter

Since aliases cannot be removed afterwards, the unwanted frequencies must be removed before sampling. An analogue low-pass filter does this job. No real filter cuts off sharply, so practical systems leave a guard band between the highest frequency of interest and the Nyquist frequency.

1. Decide the highest frequency that matters, $B$.
2. Choose a sampling rate comfortably above $2B$.
3. Specify the filter so that it passes $B$ and blocks everything above $f_s - B$.

> [!warning] Filter first
> A digital filter placed after the converter cannot tell an alias from a genuine tone at the same frequency. It will remove both or neither.

### Oversampling

Raising the sampling rate widens the guard band and lets the analogue filter be simpler. A digital filter then removes the excess, and the data rate can be reduced without folding anything back.

#### A note on images

The same arithmetic applies to pictures. Fine stripes photographed on a coarse sensor produce broad false bands, usually called *moiré patterns*.

- [x] Derive the folding formula
- [x] Check the table by running the code
- [ ] Measure a real converter

> The samples are consistent with infinitely many signals. Reconstruction picks the slowest one.

Related: [[Reconstruction filters]], [the sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem), #signals

[^1]: H. Nyquist, “Certain topics in telegraph transmission theory,” *Transactions of the American Institute of Electrical Engineers*, vol. 47, no. 2, pp. 617–644, 1928.
[^2]: C. E. Shannon, “Communication in the presence of noise,” *Proceedings of the Institute of Radio Engineers*, vol. 37, no. 1, pp. 10–21, 1949.
