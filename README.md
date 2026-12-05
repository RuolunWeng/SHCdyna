# SHCdyna

![SHCdyna, Smart Hand Computer](screenshot/logo_SHCdyna_IFC24_v1.jpeg)

SHCdyna runs interactive Faust instruments on Android and iOS. A Faust DSP describes the sound, and SHCUI metadata defines the touch interface. You can play with sliders, buttons, XY pads, motion sensors, a microphone, soundfiles, OSC, and MIDI. LiSiLoG develops SHCdyna for musical performance, instrument design, teaching, and workshops.

## Downloads and documentation

| Platform | Start here |
| --- | --- |
| Android | Get the signed [Android 1.4.2 APK](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.2). Interpreter/MIR is the default; verified Wasmtime AOT is opt-in. OSC and bidirectional MIDI CC are available in both runtimes. |
| iOS | Get SHCdyna 1.5.2 from the [App Store](https://apps.apple.com/app/shcdyna/id6504476288). iOS uses its interpreter. |
| macOS and Windows | Get [Desktop Companion 1.4.0](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.0) to author, package, transfer, and manage Pieces. |

[English guide](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-en-US) · [简体中文](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-zh-CN) · [Français](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-fr-FR) · [Technical manual](https://github.com/RuolunWeng/SHCdyna/wiki/Manual_EN)

Android 1.4.0 introduced the SHCUI styles below. Android 1.4.2 adds per-Piece OSC and MIDI settings, bidirectional MIDI 1.0 CC, checked same-name Piece replacement, and audio shutdown fixes. iOS 1.5.2 expands SHCUI with knobs, menus, radio selectors, numeric entries, LED indicators, and numerical meters.

## Start with a Piece

1. Open **Piece** on the phone and try the built-in **SHC_UI** demo. It shows the controls in silence. For sound, open a teaching Piece or try [SHC_demo.FaustPiece](example/SHC_demo.FaustPiece).
2. Edit a Faust DSP in Workshop, FaustIDE, or Playground. Package the source and any required soundfiles and libraries as a `.FaustPiece`. The archive's main `.dsp` has the same base name as the Piece.
3. Open **Browse Sources** in Desktop Companion and send the Piece to Android over USB, or share it to iOS. Use a `.FaustPieceCollection` to transfer and manage multiple Pieces and their updates.
4. On Android, try the Interpreter first. To use AOT, use Desktop Companion to build and deploy a verified module for the target phone and Piece. Look for **[AOT]** in the title. When an AOT build is missing, stale, or incompatible, the interpreter is the fallback.

## SHCUI and OSC

SHCUI places controls on named tabs using percentage coordinates and RGBA colors. Android supports numeric entries, rotary knobs, menus, and radio choices, as well as LED and numeric meters. Standard controls also include momentary buttons, toggles, sliders, XY pads, and cue actions. Menu and radio options carry explicit DSP values.

<p>
  <img src="screenshot/android-shcui-knobs.png" alt="SHC_UI rotary controls on Android AOT" width="250">
  <img src="screenshot/android-shcui-menu.png" alt="SHC_UI menus on Android AOT" width="250">
</p>

You can assign short OSC paths with Faust metadata. For example, `[osc:/gain]` maps incoming 0–1 to the control's actual range. Android 1.4.2 applies saved OSC settings when a Piece loads; OSC is off by default on new installs and upgrades preserve prior behavior. Interpreter and verified AOT support OSC. MIDI CC is independently configurable and available in both runtimes. For setup, syntax and a small DSP example, use the [SHCUI and OSC reference](https://github.com/RuolunWeng/SHCdyna/wiki/Manual_EN).

## Relationship to Faust and faust2smartphone

[Faust](https://faust.grame.fr/) provides the DSP language and compilation tools. [faust2smartphone](https://github.com/RuolunWeng/faust2smartphone) is LiSiLoG's related open-source toolkit for generating editable standalone iOS and Android projects from Faust. SHCdyna uses the same musical and gestural approach and loads Faust Pieces inside one performance app.

Development and support by Allen Weng and Christophe Lebreton at [LiSiLoG](https://www.lisilog.com/en/). For technical questions, see the [Wiki](https://github.com/RuolunWeng/SHCdyna/wiki) or open an [issue](https://github.com/RuolunWeng/SHCdyna/issues).
