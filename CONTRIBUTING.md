# Contributing

Thanks for reading. This is a research repository: findings, measurements and design notes. There's no code to patch, but there's a lot you can help with.

## Ways to help

- **Review the security design.** Options A and B in the README's [Security](README.md#security) section aren't built yet. If you know Secure Boot, TPMs or dm-verity, I'd love your review in [Discussions](https://github.com/aryanhv/omarchy-fast-boot/discussions).
- **Measure your own machine.** If you try any of the changes, open an issue with the **Measurement on your machine** form: your hardware, your Omarchy version, and before and after times.
- **Fix a mistake.** A wrong number, a broken link or an unclear sentence: open an issue with the **Correction** form, or a pull request for small text fixes in the hand-written files below.
- **Security problems:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## How the files are organized

- **Written by hand:** README.md, AGENTS.md, docs/how-it-works.md, docs/hardware.md, docs/how-i-did-it.md, docs/index.md and proposals/README.md. Pull requests are welcome here.
- **Copied from my working notes:** the research logs (docs/investigation.md, timings.md, improvements.md, pr-candidates.md, credits-and-links.md, tpm-explained.md), the proposals and the evidence files. These are regenerated, so a pull request there may be overwritten. Please open an issue instead.
- **AI agents:** start with [AGENTS.md](AGENTS.md).

## Ground rules

- A measured number needs its method: cold boots, the same boot path on both sides, log times over stopwatch times.
- Be respectful: see the [code of conduct](CODE_OF_CONDUCT.md).
- Contributions are shared under the same license as everything else here, [CC BY 4.0](LICENSE).
