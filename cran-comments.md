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
- GitHub Actions (r-lib/actions): macOS arm64, Windows, Ubuntu x86_64 (R
  devel, release, oldrel-1), Ubuntu arm64: all pass.
- win-builder R-release and R-devel: OK.
- Alpine Linux (musl, in a container), R-devel, gcc/gfortran 15.2:
  `R CMD check --as-cran --no-manual` OK apart from a WARNING about the
  `-Wno-ignored-attributes` flag set in that container's `config.site`.
- Fedora 44 (in a container), R-devel built with gcc 16.2
  AddressSanitizer and UndefinedBehaviorSanitizer: `R CMD check --as-cran
  --no-manual` with no sanitizer report (the only WARNING concerns the container's own
  `-Wno-*` flags); a second build with the Fortran instrumented as well
  passes the tests with no sanitizer report.

## R CMD check results

0 errors | 0 warnings | 0 notes (local, macOS, 2026-12-02)

- "installed package size" may be reported on some platforms: the library
  bundles MUMPS, PORD and METIS.

## Reverse dependencies

All five (conos, multbxxc, r2sundials, sccore, Uno): `R CMD check` from
source against this version, Status OK. multbxxc, r2sundials and Uno built
against rmumps 5.9.1-1 pass their examples and tests when run with this
version. Uno 2.9.3-1, to be submitted separately, also passes
`R CMD check --as-cran` against this version.
