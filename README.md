# fft-nv

The discrete Fourier transform turns a sequence of samples into the
amplitudes of the frequencies that make it up. The fast Fourier
transform, or FFT, is an algorithm that computes it in `n log n` steps
instead of `n²`. This package brings it to novo-lang, with the window
functions and spectrum arithmetic that go with it. Its references are
the Rust crate [rustfft](https://docs.rs/rustfft) and
[`scipy.fft`](https://docs.scipy.org/doc/scipy/reference/fft.html). Its
two-dimensional transforms read matrices from
[ndarray-nv](https://novo-lang.org/packages/ndarray-nv).

## What the transform answers

A transform of `n` samples answers `n` **bins**. Bin `k` holds a complex
number whose size is how much of frequency `k` the signal contains and
whose angle is that frequency's phase. Frequency `k` is `k` cycles
across the whole buffer, so with a sample rate the bins become hertz.

A **complex number** is held here as two floats side by side, the real
part then the imaginary part. A buffer of `n` complex numbers is
therefore a list of `2n` floats, called an **interleaved** buffer.

The **inverse transform** turns bins back into samples. Forward followed
by inverse is the original signal, up to a factor of `n` that somebody
has to divide out. Which of the two directions carries that factor is a
**normalisation** convention, and three different ones are in common
use, so this package names all four and defaults to none.

A **real** input, which is what a microphone or an accelerometer gives,
has a spectrum whose second half is the mirror image of its first. The
real transform therefore answers `n/2 + 1` bins and not `n`. The extra
one is the **Nyquist bin**, at half the sample rate.

A **window function** tapers a buffer towards zero at both ends. Without
one, the join between the end of the buffer and the beginning of the
next is a sharp step, and a sharp step spreads energy across every bin.
A window removes some of the signal's energy, so a measurement made
through one is divided by a **gain** to put it back. There are two
gains: a **coherent** gain for a pure tone and a **noise** gain for
broadband noise.

A **plan** is the trigonometry a transform of one particular length
needs: the roots of unity, and the permutation that puts the input in
the order the algorithm reads it. It depends on the length alone and not
on the data, so it is built once and used for every buffer of that
length. A spectrogram of a ten-minute recording runs one plan across
thousands of windows.

Three algorithms cover every length, and a plan reports which one it
chose.

| Length | Algorithm | Cost |
| --- | --- | --- |
| a power of two | radix-2 | the cheapest case |
| composite | mixed-radix over the factors | close to radix-2 |
| prime | Bluestein's chirp-z | a convolution of a larger, power-of-two length |

## Install

```
novo pkg add fft-nv
```

## Example

```novo
use std.list
use fftplan
use fftwin
use fftreal
use fftspec

fn main() [io]
    // Eight samples, standing in for one window of a recording.
    let samples = [0.0, 0.7, 1.0, 0.7, 0.0, -0.7, -1.0, -0.7]

    // The plan holds the roots of unity for this length. Build it once
    // and run it against every window of the recording.
    match fftplan.of_len(8)
        Err(e) => println(e.message())
        Ok(p) =>
            // The window tapers the ends, so the seam between one buffer
            // and the next does not smear energy across every bin.
            // `true` asks for periodic sampling rather than symmetric.
            match fftwin.apply(FftHann, samples, true)
                Err(e) => println(e.message())
                Ok(windowed) =>
                    // A real input has a mirrored spectrum, so this answers
                    // five bins for eight samples and not eight.
                    match fftreal.forward(p, windowed, FftNormNone)
                        Err(e) => println(e.message())
                        Ok(half) =>
                            // One magnitude per bin.
                            match fftspec.magnitude(half)
                                Err(e)    => println(e.message())
                                Ok(mags)  => println("${list.len(mags)} bins, and bin_count says ${fftreal.bin_count(8)}")
```

Build and test with `novo pkg build` and `novo test`. The tests are the
specification the implementation was written against, and they pass.

## What the package contains

| Module | Contents |
| --- | --- |
| `fftplan` | The plan, the four normalisation conventions, the three algorithms, and the length arithmetic: is this a power of two, what is the next one, what are the factors. |
| `fftcx` | The one-dimensional complex transforms over an interleaved buffer, the direct radix-2 forms, the conversions between separate and interleaved parts, the spectrum product and the conjugate. |
| `fftreal` | The real-input transform and its inverse, the bin count, the frequency axis for it, and the conversions between a half spectrum and a full one. |
| `fftspec` | What a caller does with a spectrum: magnitude, squared magnitude, phase, power with a window gain divided out, decibels, the two shifts, the frequency axis, and the peak. |
| `fftwin` | Five window functions, their coefficients, applying one to a buffer, and the two gain corrections. |
| `fft2d` | The two-dimensional transforms over an ndarray-nv matrix, along both axes or along one, with the magnitude, the two shifts and the shape helpers. |
| `fftfix` | Fixed-length 64-point and 256-point transforms over a value type with inline arrays, which build for a microcontroller. |
| `fftfault` | Every reason a transform refuses, as one enum with eleven variants. |

## How to choose an entry point

**Build a plan with `fftplan.of_len`, then use `fftcx` for complex input
and `fftreal` for real input.** A real input through `fftcx` costs twice
the work and answers a spectrum whose second half you already knew.

**Use `fftplan.algorithm` before you fix a window size.** A length of
1024 gets radix-2. A length of 1021 is prime and gets Bluestein, which
runs a 2048-point convolution underneath. `fftplan.inner_len` says how
big that convolution is.

**Use `fft2d` for an image or any matrix.** It takes an ndarray-nv array
of shape rows by columns by 2, transforms every row and then every
column, and needs one plan per axis.

**Use `fftfix` on a microcontroller.** See "Running on a
microcontroller".

**The one-dimensional transforms take an interleaved list and the
two-dimensional ones take a shaped array.** A complex sequence is a
sequence, and reading it through a shape and a stride would put an
indirection inside the only loop that matters. A two-dimensional
transform, by contrast, is rows and then columns, so the extents are the
operation rather than a convention. The two layouts hold the same bytes:
`ndfloat.to_list` of a rows-by-columns-by-2 array is the interleaved
buffer.

## The rules a user needs

1. **Every transform takes a normalisation and none is the default.**
   `FftNormNone` scales neither direction, which is FFTW's convention.
   `FftNormBackward` scales the inverse by one over `n`, which is what
   NumPy and scipy do. `FftNormForward` scales the forward direction.
   `FftNormOrtho` gives each direction one over the square root of `n`.
   A filter wants no scaling in the middle and one division at the end,
   which is why the choice is an argument and not part of the plan.
2. **A real transform answers `n/2 + 1` bins, not `n/2`.** A 1024-point
   real transform gives 513 bins. `fftreal.bin_count` is that number. Bin
   0 and the Nyquist bin are real.
3. **Every window call takes `periodic` and none is the default.**
   scipy's `get_window` samples a window periodically and its
   `signal.windows.hann` samples it symmetrically, and the two differ.
   Spectral analysis wants the periodic form. Filter design wants the
   symmetric one.
4. **Divide a windowed measurement by the right gain.** Use
   `fftwin.coherent_gain` when you are measuring the amplitude of a
   tone, and `fftwin.noise_gain` when you are measuring the power of
   broadband noise. `fftspec.power` takes the gain as an argument for
   this reason.
5. **`fftshift` and `ifftshift` are different functions.** They rotate a
   spectrum so that frequency zero is in the middle, and back. For an
   odd bin count the two rotations differ by one place, so using one for
   both does not round-trip.
6. **`fftspec.fftfreq` lists the positive frequencies first and then the
   negative ones**, which is the order the transform answers in, and
   what NumPy documents. `fftreal.rfftfreq` is the axis for a half
   spectrum.
7. **A two-dimensional transform does rows and then columns.** The two
   orders agree in exact arithmetic and differ in the last bits in
   floating point, so the order is fixed here rather than left to an
   implementation.
8. **Nothing is transformed in place.** Every function takes a buffer
   and answers a new one. When the caller does not keep the old binding,
   as in `buf = fftcx.forward(p, buf, FftNormNone)!`, the old buffer is
   uniquely referenced and the new value is written into its memory. A
   caller who does keep the old binding gets a copy, which is what
   keeping both costs.
9. **An interleaved buffer has an even number of floats.** An odd count
   is `FftOddInterleave`.
10. **Convolution is three calls.** Transform both inputs, multiply the
    spectra with `fftcx.mul_spectra`, and transform back. There is no
    `convolve`, because it would have to choose the padding and the edge
    behaviour for you.

## Running on a microcontroller

novo-lang lets a package state which of its modules can run on a device
with no heap allocator, and the compiler checks that claim on every
build. Here the claim covers `fftfix` alone.

`fftfix` holds a buffer in a value type with an inline array, at one of
two fixed lengths: `FftC64` for 64 points and `FftC256` for 256. The
length is part of the type, so nothing is checked per call and nothing
is allocated from start to end.

```bash
novo build --target=nrf52-qemu tests/embedded_probe.nv
```

That command builds a Cortex-M4 executable today, and the probe is a
condition-monitoring node: an accelerometer read at a kilohertz, a
64-point buffer filled one sample at a time, one forward transform, and
a look at which bin holds the energy. A failing bearing rings at a
frequency a threshold can watch for.

The build is a measurement, not a claim: `novo: built
embedded_probe.elf`, 185,128 B of flash, 4,304 B of `.data + .bss`, and
`arena, provable 0 B` over a program that transformed two windows on the
stack. The memory report carries both buffers and both twiddle tables as
inline storage — `FftC64 1024 B inline · FftC256 4096 B inline · FftTw64
512 B inline · FftTw256 2048 B inline` — which is the whole of what this
path spends on trigonometry.

The probe also runs, and under QEMU it says one thing: the sense pattern
it fills the buffer with has its energy in bin 16, and the console line
reports whether the transform put it there. The build is the part the
compiler checks — every one of these functions is accepted for a
device, with no list literal, no string concatenation and no unbounded
loop — and the run is the part that catches a twiddle or bit-reversal
mistake on the target. The bin number is not printed, because formatting
it would build a string and building one is exactly what this path may
not do.

**The device half is `fftfix`, and the other seven modules are checked
out of the image rather than left to link.** They speak lists, strings
and ndarray-nv arrays, which a target with no allocator cannot have, and
every one of their functions carries `@tier(app)` — 83 of them — so a
device build of the whole package checks them at their own tier and
prunes them instead of refusing the build. None of the errors a
whole-package build reports is attributable to this package. That build
is blocked further in, by the dependency: `novo build
--target=nrf52-qemu tests/embedded_probe.nv` resolves this package's
`src/` modules and not ndarray-nv, and prints the toolchain's warning
saying so, while the route that does resolve it — the probe copied to
`src/` — exits 1 with 146 type errors inside ndarray-nv 0.1.4's
`ndfloat.nv`.
The probe itself names `fftfix` and nothing else, and `fftfix` names no
type from any other module here — which is what makes the claim above
this package's rather than its dependency's.

`fftfix` differs from the host modules in two ways, and both are on
purpose.

| | `fftcx`, on a host | `fftfix`, on a device |
| --- | --- | --- |
| Buffer | an interleaved list, any length | `FftC64` or `FftC256`, a value type with inline arrays |
| Length | the plan's, checked on every call | the type's, so nothing is checked |
| Normalisation | an argument on every call | none: forward is unscaled and the inverse carries the factor |
| Windows | `fftwin` builds a coefficient list | none; a device compiles its own table |

A threshold that compares bin powers does not care about a constant
factor, and a scale argument would be a branch inside the only loop on
that path. The device round trip is still the identity.

There are two widths rather than a family because the length of a value
type's inline array is part of its type and cannot be a parameter. Each
width costs a full set of functions. Sixty-four points is the fast loop
and 256 is what a vibration monitor wants.

## What is not included

- **A planner with a cache.** The plan is a value the caller holds, so
  the caller's own binding is the cache.
- **The discrete cosine and sine transforms, and the Hartley
  transform.** Each is a real relative of the discrete Fourier transform
  with its own four variants and its own normalisation table.
- **Named convolution and correlation functions.** See rule 10.
- **The short-time Fourier transform, and the spectrogram.** They are a
  windowing policy, an overlap and a matrix of results, which sits above
  everything here.
- **Filter design.** The windows here are for spectral analysis. Filter
  design, frequency response and zero-phase filtering are a different
  subject.
- **Single precision.** novo-lang's `Float` is a double, and a second
  path at single precision would be a second implementation.
- **A device build of anything but `fftfix`.** See "Running on a
  microcontroller".

## Related packages

- [ndarray-nv](https://novo-lang.org/packages/ndarray-nv) is the matrix
  the two-dimensional transforms read. `fftfix` uses none of it, which
  is what lets the device probe reach that module alone.
- [stats-nv](https://novo-lang.org/packages/stats-nv) summarises the
  samples that go in and the powers that come out.
- [plot-nv](https://novo-lang.org/packages/plot-nv) draws a spectrum.
- [image-nv](https://novo-lang.org/packages/image-nv) holds the images
  that `fft2d` filters in the frequency domain.

## Tests

```bash
novo test tests                       # both suites: 34 tests + 27 tests
novo build --target=nrf52-qemu tests/embedded_probe.nv
```

**The direction is a claim, and it is scipy's.** The forward transform
here is `X[k] = sum over n of x[n]*e^(-2*pi*i*n*k/N)`, the convention
`numpy.fft.fft` and `scipy.fft.fft` use, and the inverse is the same sum
with the sign flipped. The whole of that claim lives in the twiddle
table, and every plan carries the same one: `twiddles[i]` is
`W_n^i = e^(-2*pi*i/n)`, the **forward** root. A table built from the
conjugate instead would still transform and inverse-transform to the
identity, still satisfy Parseval, and still agree with itself on every
length — it would answer `X[N-k]` where the reference answers `X[k]`,
which is a spectrum mirrored. So the direction is pinned by assertions
whose answers come from **outside** this package, never by a round trip.

A transform of arbitrary data has no closed form, so a suite that
recorded `numpy.fft.fft(x)` for a random `x` would be asserting this
implementation against a transcription. The assertions are of four
kinds, and the comment above each says which it is:

1. **Exact cases**, where the answer is arithmetic rather than
   approximation: a length-2 transform, a constant to a single bin at
   zero frequency, an impulse to a flat spectrum, a cosine at exactly
   one bin's frequency to two bins, and a square wave to
   `2 -+ (2 + 2*sqrt(2))i` — the sign of that imaginary part is the
   direction, spelled as a number.
2. **Published numbers**, computed outside this package and written as
   literals: numpy's `fft` and `rfft` for the small buffers whose full
   spectra are in the file, numpy's `i0` for the Kaiser window (a
   different Bessel implementation than `fftwin.bessel_i0`), the shift
   theorem `e^(-2*pi*i*k/N)` for the fixed-width device transform, and
   the frequency axes that `numpy.fft.fftfreq` and `rfftfreq` print.
   These are the assertions that catch a transform wrong by a sign, a
   constant or a conjugate.
3. **Identities**, which hold for any input and are therefore
   self-consistency and not proof: forward then inverse is the original,
   Parseval's theorem relates the energy in the samples to the energy in
   the bins, the real transform agrees with the complex one over the
   first half, `fftshift` and `ifftshift` invert each other, and the
   three algorithms agree at a length all of them accept.
4. **A second oracle inside the file.** `naive_dft` is a double loop
   written straight from the formula, with no plan, no table and no
   bit-reversal, and the tests compare the fast paths against it at
   lengths where a transcription would be cheap. It shares no code with
   the implementation, so it is evidence — but it hardcodes the same
   `e^(-2*pi*i*n*k/N)` the implementation claims, so it is neither
   independent arithmetic nor able to see the direction, and it is not
   the first kind.

**A length that is not a power of two is a design decision, and both
answers are tested.** `of_len` factors the length and picks Cooley-Tukey
mixed radix when the factors are small, and Bluestein's chirp-z
convolution when they are not, over the next power of two at least
`2n - 1`. The suite pins the decision itself (1002 is
`FftMixedRadix([2, 3, 167])` and 1042 is `FftBluestein(4096)`, with
`inner_len`), and it runs the arithmetic: cosines and square waves at 6,
9 and 12 through mixed radix, and a constant, an impulse and a cosine at
7 and at 1021 — prime, and 1021 through a 2048-point convolution —
through Bluestein. All three algorithms are also made to transform the
same buffer to the same numbers.

**Tolerance.** Comparisons are absolute: `|expected - actual| < 1e-12`
wherever the inputs are small integers or halves, which is three orders
of magnitude above the double-precision noise floor at these lengths —
because an algorithm mistake is wrong by `O(1)` and not by `1e-11`. Two
places say they are looser: the 1021-point sums, where a thousand
roundings accumulate to about `1e-13`, and the comparisons against
`naive_dft`, which is a different summation order and therefore a
different rounding.

`tests/embedded_probe.nv` is the device claim written as a program. The
command above builds a Cortex-M4 executable today, and under QEMU it
runs the pipeline and reports the peak bin on the console.

`tests/fft_edge_tests.nv` is the second suite, and it exists because a
coverage run said the first one never called `mixed_run` or
`bluestein_run` at all: every length in it was a power of two. Beyond
the two algorithms above it holds the guards — every `FftFault` arm and
the refusal each one answers — the algorithm decisions, the real
transform's radix-2 half table, the two-dimensional scale and shift, the
fixed-width device transform, and the round trip through a width no fast
algorithm covers.

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
