# Official CI kernel certificate: run 47107336173 on commit 65c515a3

`kernel-certificate-run47107336173.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15720622745) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/collatz-terras-density/actions/runs/47107336173 (conclusion: success)
- Commit: 65c515a3eef43c47e5116be3e63b6c491fa86d95 (main, "Merge pull request #2 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 06:36 CT (12:36 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 3ebca1913f40f19dd5bc86dc8f9ccb65d3802066e78e251ced7a607ae9732e80

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 65c515a3 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.34.0`
- build.log: `Build completed successfully (8 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 17 theorems in 5 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 6 of 6 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43937911835) are unchanged and kept as history.
