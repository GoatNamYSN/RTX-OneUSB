# RTX OneUSB public preview

> **League of Legends / Riot Vanguard:** Compatibility is not guaranteed, including with Secure Boot ON. Testing encountered boot-policy/device-verification errors. Stock Windows boot does not remove an enrolled custom certificate. Read the [Vanguard warning](USER-GUIDE.md#league-of-legends-and-riot-vanguard) before installation.

USB and internal-disk packages now both detect Secure Boot ON/OFF automatically.

Earlier separate USB ON/OFF paths successfully unlocked two RTX 3090s and entered Windows automatically on one PC. Internal AUTO also has ON hardware evidence for both GPUs, Windows return and benchmarks. Both AUTO packages have completed compilation, host/regression and EFI-signature validation.

The new USB AUTO package has not yet completed physical USB installation/boot; the latest installer executables and internal AUTO OFF still lack those hardware checks. This documentation refresh preserves the tested binaries.

[USB AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-USB-Auto.zip) · [Internal AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-Internal-Auto.zip) · [Validation scope](VALIDATION.md)

ON requires firmware trust in the EFI signer. No automatic BIOS/key changes and no anti-cheat compatibility guarantee. Corresponding source, documentation and the public certificate are included.
