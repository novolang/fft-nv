# Changelog

Every published version, newest first. This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.1.1 — 2026-11-29

### Changed

- Internal: the bit reversal of the radix-2 permutation and of the fixed-point kernels calls `bits.reverse`, and the number of stages of a power-of-two length is `bits.bit_len(n) - 1`, in place of the private `bitrev` of `fftplan` and `fftfix` and the private `ilog2`. No public signature and no answer changed; the device probe image is 112 bytes smaller.

This release requires novo 0.26.3 or later.

## 0.1.0 — 2026-10-11

The **implementation**. Every body under `src/` lands, and
`tests/fft_edge_tests.nv` joins `tests/fft_tests.nv` as the second suite
over the lengths and the refusals the first one never reaches.
`stability` moves to `experimental`. No signature, effect row, type or
module name changed — the interface release's declarations are the
specification — and the only edit to the oracle suite is its header,
where the sentences the bodies made false are replaced by what the suite
now asserts and by where its vectors come from.

### Added

- Every body in `fftplan` — `of_len` and the three algorithms it
  chooses between (`FftRadix2`, `FftMixedRadix`, `FftBluestein`), the
  accessors (`len`, `float_len`, `algorithm`, `inner_len`) that make the
  choice inspectable, `is_power_of_two`, `next_power_of_two`, `factors`
  and the four-way `scale`.
- Every body in `fftcx` — `forward`, `inverse`, the two direct radix-2
  forms, the interleave conversions (`interleave`, `real_parts`,
  `imag_parts`), `of_real`, `mul_spectra` and `conjugate`.
- Every body in `fftreal` — `bin_count` (`n/2 + 1`, Nyquist included),
  `forward`, `inverse`, `rfftfreq` and the two half-spectrum
  conversions, the transform built on one half-length complex plan.
- Every body in `fftwin` — the five windows and their coefficients,
  `apply`, `name`, and both gain corrections, coherent and noise.
- Every body in `fftspec` — `magnitude`, `magnitude_squared`, `phase`,
  `power` with a window gain divided out, `to_db`, the two shifts,
  `fftfreq`, `peak_bin` and `peak_frequency`.
- Every body in `fft2d` — the 2-D transform whole and per axis,
  `magnitude`, the shifts, `complex_shape`, `of_real` and `real_part`.
- Every body in `fftfix` — both fixed widths end to end: the zero
  constructors, the setters, the accessors, forward, inverse, power and
  the peak bin, over `@value` structs whose arrays are inline and whose
  forward is unscaled with the factor in the inverse.
- Every body in `fftfault` — the eleven messages, each naming the
  numbers it is about, and `is_shape_fault`.
- `tests/fft_edge_tests.nv` — 27 cases over what the oracle cannot
  reach: the two algorithms its power-of-two lengths never call (cosines
  and square waves at 6, 9 and 12 through mixed radix; a constant, an
  impulse and a cosine at 7 and at the prime 1021 through Bluestein),
  the plan decisions themselves, all three algorithms made to agree at
  one length, the real transform's radix-2 half table, the 2-D scale and
  the odd-extent shift pair, the fixed-width device transform, and every
  `FftFault` arm with the refusal it answers.
- **The device claim is built AND run.** `novo build
  --target=nrf52-qemu tests/embedded_probe.nv` exits 0 and writes a
  Cortex-M4 ELF — `novo: built embedded_probe.elf`, 185,128 B of flash,
  `arena, provable 0 B`, the two twiddle tables and both buffers inline
  (`FftC64 1024 B inline · FftC256 4096 B inline · FftTw64 512 B
  inline · FftTw256 2048 B inline`). The probe is a
  condition-monitoring node that fills a 64-point window one ADC
  reading at a time and asks which bin holds the energy.

### Changed

- `novo.toml` — version `0.0.3` → `0.1.0`, `stability` `draft` →
  `experimental`, the `Interface only — every body is a todo()` tail and
  the interface-release comment dropped, and the `novo` floor set to
  `>= 0.20.2`.
- `README.md` — the `NOT IMPLEMENTED` block and the implementation-status
  table deleted; the paragraph that said `novo test` fails on purpose
  replaced; the microcontroller section's "the probe builds; it does not
  run" replaced by what the run reports; and `## Tests` rewritten around
  the direction claim, the four kinds of assertion, the lengths that are
  not powers of two, and the tolerance.
- `src/fftplan.nv`, `fftcx.nv`, `fftreal.nv`, `fftwin.nv`, `fftspec.nv`,
  `fft2d.nv`, `fftfault.nv` — **83 functions annotated `@tier(app)`**
  (22, 13, 9, 7, 15, 15 and 2), which is every function in the seven
  host modules, public and private. A device build loads every module of
  the package and fail-closed-checks an unannotated function at the
  build's tier, so the annotations are what let the whole package be
  assembled for a target with the host half pruned rather than refused.
  `fftfix` keeps none: it is device code.
- `tests/fft_tests.nv` — header only. The 34 cases and their assertions
  are untouched and were green before and after every body landed.
- Every file under `src/` and `tests/fft_edge_tests.nv` put through
  `novo fmt`, which found 9 of the package's 11 sources non-canonical
  and rewrote them (redundant parentheses dropped, two `if`/`else`
  expressions multi-lined). It is a text change only: a second pass
  leaves all eleven files byte-identical (md5sum before and after —
  `novo fmt` names every file it is given, whether or not it writes),
  both suites still pass 34/34 and 27/27 with no leak, and the publish
  gate still counts every instrumented line (781 after the reformat,
  767 before it).

### Known

- **The direction is a claim, and this release is where the package
  states which one it makes.** The forward transform is
  `X[k] = sum x[n]*e^(-2*pi*i*n*k/N)`, the convention `scipy.fft` and
  `numpy.fft` use, and every plan's `twiddles[i]` is `W_n^i =
  e^(-2*pi*i/n)`. A table built from the conjugate would still
  round-trip, still satisfy Parseval and still agree with itself at
  every length — it would answer `X[N-k]` where the reference answers
  `X[k]` — so the direction is pinned only by literals computed outside
  this package: the closed-form spectra, numpy's `fft`/`rfft` at the
  small lengths, numpy's `i0` for Kaiser, and the shift theorem for the
  fixed-width path. The suite's header says which assertion is which,
  and `naive_dft` inside the edge suite is called a second opinion and
  not an independent one, because it writes the same formula down.
- **One workaround is recorded at its site.** `fftfix`'s two twiddle
  tables are `@value` structs carrying `[Float; 64]` and `[Float; 256]`
  inline arrays, and not module `const` tables, because a run-time index
  into a `const [Float; N]` is refused at the embedded tier as a list
  literal; the comment above them names
  `bugs/embedded-devex/a-runtime-index-into-a-const-float-table-is-refused-at-the-embedded-tier`.
  A `const` table of INTEGER literals is not affected and indexes fine,
  so the two are not symmetric and the shape is worth stating: it can be
  reverted when that filing closes.
- **The whole-package device build is blocked in the dependency, not
  here.** The route that resolves the package's dependencies is a
  `src/` file (`cp tests/embedded_probe.nv src/zz_probe_tmp.nv; novo
  build --target=nrf52-qemu src/zz_probe_tmp.nv`), and it exits 1 with
  146 type errors, all of them in ndarray-nv 0.1.4's `src/ndfloat.nv`,
  0 attributable to this package's eight modules; the same dependency
  becomes 445 E4000 tier errors once its siblings are in scope, and it
  is not device-clean either way. Filed as
  `bugs/embedded-devex/a-device-build-drops-a-dependency-sibling-module-a-reached-module-names-without-a-use`.
  The README's measured link is therefore the `tests/` one, which
  resolves `src/` and not the dependency and prints the toolchain's own
  warning saying so.
- **Nothing is excused.** The publish gate counts 100% of 781
  instrumented lines under `src/` over 2 suites, so there is no
  `cov: skip` marker anywhere in the package and no unreached line to
  argue about. The count is the formatted one: `novo fmt` splitting two
  `if`/`else` expressions across lines moved it from 767 to 781, which
  is why it is measured after the format rather than before.

This release requires novo 0.23.0 or later.

## 0.0.4 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- ndarray-nv: `^0.0.1` to `^0.1.4`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**, before anyone implements it.  Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`.  Adding this
package works and calling it panics.

- Eight modules.  `fftplan` is the plan and the normalisation
  conventions; `fftcx` is the complex transform; `fftreal` is the
  real-input transform and its half spectrum; `fftwin` is the windows;
  `fftspec` is what a notebook does with a spectrum afterwards; `fft2d`
  is two dimensions over ndarray-nv; `fftfix` is the fixed-width
  transform a device uses; `fftfault` is every refusal.
- **`FftPlan` is the load-bearing interface** — a value built once per
  length and run against as many buffers as a stream has.  rustfft
  hands out a boxed trait object from a caching planner; here the plan
  is a value the caller holds, so their own binding is the cache and
  they can see its lifetime.  The algorithm choice is inspectable
  (`algorithm`, `inner_len`), so a caller picking a window size can see
  that 1024 is radix-2 and 1021 carries a 2048-point convolution before
  they build a pipeline around it.
- **Normalisation is an argument, not a plan field**, and there is no
  default: numpy scales the inverse, FFTW scales neither, a unitary
  transform splits it, and all four conventions are named in `FftNorm`.
  The same plan serves both directions, and a filter wants no scaling
  in the middle.
- **The 1-D transforms take an interleaved `[Float]` and the 2-D ones
  take an `NdFloat`**, and the README argues why that is one rule
  applied twice: a 1-D transform has no shape and would pay for
  `NdFloat`'s strides on every read, while a 2-D transform IS rows then
  columns and the shape is the operation.  The two layouts are the same
  bytes — `to_list` of an `[r, c, 2]` array is the interleaved buffer.
- **"In place" is value in, value out.**  A `core` package has no
  `[mutate]`, so `buf = fftcx.forward(p, buf, norm)!` with no other
  binding live is the Perceus reuse, which is the in-place transform
  spelled as a value.
- **The device claim is built.**  `tests/embedded_probe.nv` compiles
  `fftfix` to a Cortex-M4 ELF for `--target=nrf52-qemu`: a
  condition-monitoring node filling a 64-point window one ADC reading
  at a time, transforming it, and looking at which bin holds the
  energy.  `fftfix` names no type from any other module, because the
  device build compiles that file and whatever its `use` lines reach —
  so it takes no `FftNorm`, is unscaled forward and carries the factor
  in the inverse.
- **Both window gain corrections are published.**  A tone's amplitude
  is corrected by the sum of the coefficients and broadband noise by the
  sum of their squares; a package offering one of them would be wrong
  for half its callers without saying so.  `coherent_gain` and
  `noise_gain` are named for what they correct.
- **Symmetric or periodic is an explicit argument with no default**,
  because scipy's `get_window` is periodic and its
  `signal.windows.hann` is symmetric, and the two differ by one sample
  in every overlap-add reconstruction.
- **The real transform answers `n/2 + 1` bins and the plus one is
  Nyquist.**  `bin_count` exists so that nobody allocates 512 for a
  1024-point transform.
- Every vector is an exact case (a length-2 transform, a constant, an
  impulse), an identity that holds for any input (the round trip,
  Parseval, the half against the full), or a published number (the
  window formulas, numpy's frequency axes).
