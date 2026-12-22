# Release checklist

Before making the repository public:

- [ ] Add `unsafe_mca.pdf`.
- [ ] Add `unsafe-mca-instance.zip`.
- [ ] Confirm the PDF author line and acknowledgments are correct.
- [ ] Open the ZIP and confirm it contains the Lean project, scripts, paper source, README, and checksums described in the paper.
- [ ] Rebuild the Lean project from a clean extraction.
- [ ] Run the documented `leanchecker` replay.
- [ ] Confirm no private keys, tokens, personal files, or unrelated local files are included.
- [ ] Confirm you have the right to publish all included source, dependencies, and third-party material.
- [ ] Decide on a license before adding one. Do not assume that a public GitHub repository automatically grants reuse rights.
- [ ] Only then change the repository visibility from private to public, if desired.
