# khmk

KHMK is a soft-fork of Keychron's QMK firmware targetting Keychron keyboards using HPmicro MCU's (most if not all HE 8K series).

The result of it being a soft-fork is full compatibility with tooling such as [VIA](https://www.usevia.app/) (support will be PR'd later on)

<!-- Maybe.
### Option A: Use Keychron Launcher (no code required)

If you just want to remap keys, tune Hall Effect settings, or change lighting, you don't need to build firmware:

1. Open [Keychron Launcher](https://launcher.keychron.com/) in a Chromium-based browser such as Google Chrome, Microsoft Edge, Brave, Opera, or Vivaldi
2. Connect your Keychron keyboard via USB
3. Remap keys, configure layers, adjust lighting, and fine-tune HE sensitivity — changes apply instantly

Keychron Launcher works out of the box with no JSON import required, and supports features beyond VIA such as Hall Effect actuation point tuning and rapid trigger configuration. Safari and other non-Chromium browsers will not work with Keychron Launcher. -->

### Build from source

Set up your build environment and compile custom firmware:

```bash
python3 -m pip install qmk
qmk setup hpmicro-cult/khmk
qmk compile -kb keychron/MODEL/ansi_encoder -km KEYMAP
qmk flash -kb keychron/MODEL/ansi_encoder -km KEYMAP
```

More build examples:

```bash
make keychron/MODEL/ansi_encoder:KEYMAP
make keychron/MODEL/ansi/rgb:KEYMAP
make keychron/MODEL/ansi_encoder:KEYMAP:flash
```

See the [QMK build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and [make guide](https://docs.qmk.fm/#/getting_started_make_guide) for details. New to QMK? Start with the [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

<!-- This will be uncommented when there is at least 1 keyboard supported (will be C3 HE 8K)
## Supported Keyboards

All board definitions live under [`keyboards/keychron/`](keyboards/keychron/).

| Series | Boards | Type |
|--------|--------|------|
| **Q HE** | Q1 HE, Q2 HE, Q3 HE, Q4 HE, Q5 HE, Q6 HE, Q12 HE | Hall Effect, wireless |
| **Q / Q Max** | Q0, Q1 v1/v2, Q1 Max, Q2, Q3, Q4, Q5, Q6, Q7, Q8, Q9, Q9 Plus, Q10, Q11, Q12, Q60, Q65 | Mechanical, various |
| **K HE** | K2 HE, K4 HE, K6 HE, K8 HE, K10 HE | Hall Effect, wireless |
| **K Max / K Pro** | K4 Max, K8 Max, K8 Pro, K9 Max | Mechanical, wireless |
| **V / V Max** | V1, V1 8K, V1 Max, V2, V3, V4, V5, V5 Max, V6, V6 v2, V6 Max, V7, V8, V10 | Mechanical, wired/wireless |
| **C Pro** | C1 Pro, C1 Pro v2, C1 Pro 8K, C2 Pro, C2 Pro v2, C2 Pro 8K, C3 Pro, C3 Pro 8K | Mechanical, wired |
| **S / X** | S1, X0 | Mechanical |
| **Lemokey** | L1 HE, P1 HE, P2 HE | Hall Effect gaming |

Each board folder contains its own `readme.md` with exact build targets, product links, and reset instructions. -->

## Contributing

Contributions are always welcome, whether it's a new keymap, a bug fix, or documentation improvement. See [`docs/contributing.md`](docs/contributing.md) for guidelines on submitting pull requests.

## License

This project is licensed under the [GNU General Public License v2.0](LICENSE).
