# RTX OneUSB public preview

USB and internal-disk packages now both detect Secure Boot ON/OFF automatically.

Earlier separate USB ON/OFF paths successfully unlocked two RTX 3090s and entered Windows automatically on one PC. Internal AUTO also has ON hardware evidence for both GPUs, Windows return and benchmarks. Both AUTO packages have completed compilation, host/regression and EFI-signature validation.

The new USB AUTO package has not yet completed physical USB installation/boot; the latest installer executables and internal AUTO OFF still lack those hardware checks. This documentation refresh preserves the tested binaries.

[USB AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-USB-Auto.zip) · [Internal AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-Internal-Auto.zip) · [Validation scope](VALIDATION.md)

ON requires firmware trust in the EFI signer. No automatic BIOS/key changes and no anti-cheat compatibility guarantee. Corresponding source, documentation and the public certificate are included.
