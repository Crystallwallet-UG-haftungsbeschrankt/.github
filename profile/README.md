# Crystallwallet UG (haftungsbeschränkt)

We build [BitNeryvo](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo), a DIY Bitcoin signing device based on the Waveshare RP2350-Touch-LCD-3.5. I prepare the transaction in Sparrow Wallet. On BitNeryvo I check each recipient address, amount and the network fee before I approve the signature.

[![Front, angled and rear views of BitNeryvo in its transparent orange case](https://raw.githubusercontent.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/f32d0eb7c95c41639624aa64e2866d4da8629442/artwork/gallery/bitneryvo-rc4.png)](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/f32d0eb7c95c41639624aa64e2866d4da8629442/artwork/gallery/bitneryvo-rc4.png)

The rendering shows the RC4 interface in our R6 frame and R4 cover. [Image credits](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/f32d0eb7c95c41639624aa64e2866d4da8629442/artwork/gallery/CREDITS.md)

## Build, update or use BitNeryvo

- **New module.** Our [parts and assembly guide](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/HARDWARE.md) covers the display module, printable enclosure and mounting screws. The factory-new first installer is still awaiting a complete hardware acceptance test. [Installation status](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/INSTALLATION.md#factory-new-reference-module)
- **Configured wallet.** Our [1.2.3-RC5/E11 pre-release](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/releases/tag/v1.2.3-rc5) includes the signed firmware, Windows updater and checksums. I check the [device requirements and rollback instructions](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/INSTALLATION.md) before updating.
- **Sparrow Wallet.** Our illustrated guides show how I [import a watch-only account and check the first address](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/USER_NOTICE.md#sparrow-export) and [return a signed transaction to Sparrow](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/USER_NOTICE.md#psbt-signer).

## Verify the firmware

We rebuilt RC5 from [this exact source revision](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/tree/eeefdc5e6da8bfbc2fc559783e67f92917e54906). All **219,572 loaded bytes** matched the published signed firmware after the signing transformation. The verifier also checked the production signature, signing metadata and padding. I can repeat the comparison on a computer without connecting a wallet. [Build guide](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/b59a747b1880039f7cd78b22f33440a336366a0e/docs/BUILD.md) · [Verification run](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/actions/runs/48043852196) · [Source correction in PR #23](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/pull/23)

Our [device security report](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/RC5_SECURITY_REPORT.md) records what we tested on the reference wallet. Our [RNG report](https://github.com/Crystallwallet-UG-haftungsbeschrankt/bitneryvo-security-reports) documents a raw-data capture on a separate board. A validated estimate of the source’s physical min-entropy and an independent whole-device audit are still outstanding. We welcome [independent review findings](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/issues/6). We receive suspected vulnerabilities through our [private reporting channel](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/security/policy).

## Deutsch

Wir entwickeln BitNeryvo als Bitcoin-Signiergerät zum Selbstbau. Für den Selbstbau nutzen wir die hier aufgeführten [Bauteile und Gehäusedateien](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/HARDWARE.md). Der [signierte RC5-Download](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/releases/tag/v1.2.3-rc5) ist für bereits eingerichtete Wallets vorgesehen. Unser [Diagramm zum Update](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/INSTALLATION.md#first-boot-and-recovery) zeigt, wann ich nach einer Übertragung neu starten kann.

Für Sparrow zeigen wir, wie ich die [Empfangsadresse nach dem Import vergleiche](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/USER_NOTICE.md#sparrow-export) und eine [Transaktion am Wallet freigebe](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/USER_NOTICE.md#psbt-signer).

Mit unserer [Anleitung zum Nachbau](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/b59a747b1880039f7cd78b22f33440a336366a0e/docs/BUILD.md) vergleiche ich den Inhalt der signierten Firmware. Unser [Sicherheitsbericht auf Deutsch](https://github.com/Crystallwallet-UG-haftungsbeschrankt/BitNeryvo/blob/main/docs/RC5_SECURITY_REPORT.de.md) beschreibt die Gerätetests und ihre Grenzen.

[Project website / Projektseite](https://crystallwalletug.com/bitneryvo/) · [Contact / Kontakt](mailto:kontakt@crystallwalletug.com) · [Company details / Impressum](https://crystallwalletug.com/impressum/) · [Teddy on GitHub](https://github.com/CrystallWalletDe) · [TEDDYSOLUTIONS on Hackaday.io](https://hackaday.io/TEDDYSOLUTIONS)
