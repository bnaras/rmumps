## Submission

rmumps 5.9.2-1 updates the bundled MUMPS from 5.9.1 to 5.9.2, a bug-fix
release (among the fixes: an uninitialized value in the solution phase,
unsafe pointer manipulation in the C in-place conversions, mixed-precision
deallocation and memory estimates).

- The bundled sources are regenerated from the pristine 5.9.2 tarball by the
  pipeline kept in the source repository (`tools/`, excluded from the
  tarball), as in 5.9.1-1. All patches apply unchanged.
- The `DMUMPS_STRUC_C` layout is unchanged, so packages that link to rmumps
  need no rebuild.
- No other change to the package.

## Test environments

- macOS 27.2 (arm64), R 4.6.2, Apple clang 21, GNU Fortran 16.2:
  `R CMD check --as-cran` Status OK (2026-12-02).
- TO BE RUN: GitHub Actions (macOS, Windows, Ubuntu x86_64 R devel, release,
  oldrel-1, Ubuntu arm64); Debian gcc with the CRAN flags, LTO, clang and
  LLVM flang, sanitizers; Alpine musl; win-builder R-release and R-devel.

## R CMD check results

0 errors | 0 warnings | 0 notes (local, macOS, 2026-12-02)

- "installed package size" may be reported on some platforms: the library
  bundles MUMPS, PORD and METIS.

## Reverse dependencies

- Uno 2.9.2-2 (the CRAN binary, built against rmumps 5.9.1-1) passes its
  tests when run with this version.
- TO BE RUN: Uno, r2sundials and multbxxc from source and as binaries built
  against 5.9.1-1; conos and sccore.
