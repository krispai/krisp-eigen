# Krisp modifications to Eigen

This repository publishes the Eigen source files that Krisp has modified, in the form
required by Section 3.2 of the [Mozilla Public License 2.0](LICENSE) under which Eigen is
distributed. Krisp Audio SDK binaries are built against Eigen 3.4.0 with these
modifications applied (Eigen is compiled into the SDK through ONNX Runtime). Krisp SDK
packages released after this repository was created also carry the same files in their
`licenses/eigen/` folder; this repository exists so that customers of earlier releases
can obtain them too.

## Base version

- Eigen **3.4.0**, as released by the Eigen project
- Source archive: <https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.bz2>
- SHA-256: `b4c198460eba6f28d34894e3a5710998818515104d6e74e5cc331ce31e46e626`
- Unmodified Eigen source: <https://gitlab.com/libeigen/eigen>

Eigen is built with `EIGEN_MPL2_ONLY` defined, so only MPL 2.0 licensed Eigen code is
used; no LGPL-licensed Eigen code is included.

## Modified files

| File | Change |
|---|---|
| [`Eigen/src/Core/PartialReduxEvaluator.h`](Eigen/src/Core/PartialReduxEvaluator.h) | Fix vectorized reductions for `Eigen::half` (compile error in expressions such as `Eigen::Matrix<Eigen::half, 3, 1>::Random().maxCoeff()`) |

The file in this repository is the complete modified file. The exact change is also
available as a diff against Eigen 3.4.0 in
[`patches/0001-vec-reduce-half.patch`](patches/0001-vec-reduce-half.patch).

The change is a backport of upstream Eigen commit
[`b0fe14213ec4c8615de485fe4c2bcd4bab0cbd19`](https://gitlab.com/libeigen/eigen/-/commit/b0fe14213ec4c8615de485fe4c2bcd4bab0cbd19)
("Fix vectorized reductions for Eigen::half", Alex Druinsky, 2021-10-20), which landed in
Eigen after the 3.4.0 release. No other Eigen files were modified.

## Reproducing the modified sources

```sh
curl -LO https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.bz2
tar xjf eigen-3.4.0.tar.bz2
cd eigen-3.4.0
patch -p1 < /path/to/patches/0001-vec-reduce-half.patch
```

Alternatively, copy `Eigen/src/Core/PartialReduxEvaluator.h` from this repository over the
same path in an unmodified Eigen 3.4.0 tree.

## License

The files in this repository are distributed under the Mozilla Public License 2.0; the full
license text is in [`LICENSE`](LICENSE) (Eigen's `COPYING.MPL2`). Eigen's own licensing note
is reproduced in [`COPYING.README`](COPYING.README). Copyright in the Eigen sources remains
with their respective authors, as stated in each file's header.
