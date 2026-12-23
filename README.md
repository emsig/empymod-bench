# bench

Published benchmark results of `empymod` using `asv`. The rendered version can
be found on [emsig.xyz/empymod-asv](https://emsig.xyz/empymod-asv).

The benchmarks themselves are hosted in the
[github.com/emsig/empymod-asv](https://github.com/emsig/empymod-asv)-repo.

- `results/`: results of the current suite (from empymod v2.0.3).
- `suite-v1/`: results of the first suite (from the first commit up to
  November 2021; tag `suite-v1` in empymod-asv). The rendered version is on
  [emsig.xyz/empymod-bench](https://emsig.xyz/empymod-bench) (branch
  `gh-pages` of this repo).

## Summary of the results

Run of December 2026 (Apple M4 Pro, one thread), v2.0.3 to v2.6.3. Changes in
run time with Python 3.12, relative to v2.0.3:

| Version | Change                                                       | Cause |
|---------|--------------------------------------------------------------|-------|
| v2.1.3  | `wavenumber` 9-16 % slower, `dipole`/`bipole` up to 12 %     | fix for numba 0.54 |
| v2.3.0  | import time halved (0.24 s to 0.12 s)                        | lazy SciPy imports ([#202](https://github.com/emsig/empymod/pull/202)) |
| v2.3.0  | `check_hankel` 89 % faster, `check_time` 38 % (55 % from v2.3.2) | libdlf ([#205](https://github.com/emsig/empymod/pull/205)) |
| v2.3.2  | Fourier DLF (one of the cases) 17 % faster                   | [#216](https://github.com/emsig/empymod/pull/216) |
| v2.6.1  | `wavenumber` 20-24 % slower, `reflections` 26-28 %           | fix for numba 0.68 ([#257](https://github.com/emsig/empymod/pull/257)) |
| v2.6.3  | `wavenumber` as in v2.0.3 (within 1 %), `reflections` within 4 % | fastmath in all kernels ([#271](https://github.com/emsig/empymod/pull/271)) |

- Python 3.14 (from v2.3.2): v2.6.3 is the fastest version; `wavenumber` is
  7-10 % faster than in v2.3.2, inversion-like calls 2-5 %.
- Hankel QWE is 7 % slower since v2.1.2.
- The memory did not change noticeably.
- Not real: `time_analytical` (Python 3.12) is 18 % faster for 6 single
  commits, without a related change of the code.
