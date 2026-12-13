# Run your first BoardProof check

A USB trace can connect both endpoints and still cross a gap in the ground copper beneath it. That gap forces the return current to take a longer path. In this walkthrough, you'll find the gap on a sample board, inspect it in an offline report, and compare the result with a board that has continuous ground.

BoardProof complements KiCad's ERC and DRC with electrical, manufacturing, thermal, and two-layer return-path checks. It reads your saved design files locally. You can run the checks without uploading your project or changing the board.

## Choose how to run BoardProof

- **Command line (KiCad 8, 9, or 10).** [Install and verify the CLI](https://github.com/tymm0/boardproof/blob/main/guides/installation.md). Run `boardproof --version` in your terminal to confirm it's on your path. Use this option for the sample below.
- **KiCad PCB Editor.** [Choose the plugin ZIP for your system](https://github.com/tymm0/boardproof/blob/main/plugins/kicad-native/README.md). The plugin includes the verification engine. For installation through Plugin and Content Manager, use KiCad 9 or 10 on Windows, or KiCad 10.0.1 or later on Linux and macOS. Once installed, skip to [Check your own project](#check-your-own-project).

## Find the gap on a sample board

Download [split.kicad_pcb](https://raw.githubusercontent.com/tymm0/boardproof/v1.0.0/tests/fixtures/rp/rp001_usb_crosses_bcu_split/split.kicad_pcb) and [clean.kicad_pcb](https://raw.githubusercontent.com/tymm0/boardproof/v1.0.0/tests/fixtures/rp/rp001_usb_crosses_bcu_split/clean.kicad_pcb) into an empty folder. If your browser displays text, save each file with its original `.kicad_pcb` extension. Open a terminal in that folder.

Run just the return-path checks on the first board.

```sh
boardproof check split.kicad_pcb --engines rp --html-out split.html
```

You should see one error.

```text
error[RP-001]: High-speed trace crosses a gap in its ground reference
```

**Exit code 1 is expected.** BoardProof found a problem and wrote the report. Open `split.html` in your browser and select `RP-001`. Find the `USB_DP` trace on the front copper layer (`F.Cu`) at X = 4.00 mm, Y = 0.00 mm. Compare it with the ground pour on the back layer (`B.Cu`). For the next **2.000 mm** of the trace, there's no connected ground directly underneath.

On your own board, you could route the trace over continuous ground or restore the pour beneath it. To read the rule explanation and check the second sample, run these commands.

```sh
boardproof explain RP-001
boardproof check clean.kicad_pcb --engines rp
```

The second board has continuous ground beneath the trace. Expect zero findings and exit code `0`. The `--engines rp` option limits both runs to return-path checks.

## Check your own project

Refill copper zones and save your project in KiCad so BoardProof can read the latest layout.

**From the terminal**, run all applicable checks from your project folder. Replace the filename and example manufacturer with your own. If you've already configured a manufacturer in `boardproof.toml`, omit `--fab jlcpcb`.

```sh
boardproof check my-board.kicad_pro --fab jlcpcb --html-out report.html
```

Open `report.html` to inspect each finding. If manufacturer-specific checks are missing, check the report for a missing manufacturer or an unsupported layer count or copper thickness.

**In PCB Editor**, choose **Run BoardProof Check**. Use your project settings or select a manufacturer and silkscreen process. Click a finding to select the affected items. After editing the board, refill zones, save, and rerun the check.

## Where to go next

- [Save project settings, specify net currents, or document a waiver](https://github.com/tymm0/boardproof/blob/main/guides/configuration.md)
- [Look up a rule or compare fabricator profiles](https://github.com/tymm0/boardproof/blob/main/guides/rules-reference.md)
- [Run BoardProof in GitHub Actions](https://github.com/tymm0/boardproof/blob/main/action/README.md). Publishing findings and report artifacts is opt-in.

A clean report covers only the enabled checks that applied to your design. It cannot establish safety or regulatory compliance, or replace engineering review and testing.
