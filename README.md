<div align="center">

# 🎛️ Softube Weiss MM-1 Mastering Workflow — Video Tool

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://lamiagharbi4-spec.github.io/softube-weiss-mm-1/)

[![ps](https://img.shields.io/badge/ps-5%2B-e11d48?style=flat-square&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/downloads-312k-f43f5e?style=flat-square&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-win_11-be123c?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-active-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Softube Weiss MM-1 brings the character of a classic mastering compressor straight into your Windows session, letting you sculpt dynamics and loudness with a visual confidence that keeps your ears and eyes in sync. Load it on a master bus or a single stem and the gain-reduction metering becomes a live picture of how your transients and body are being shaped, so every move is one you can see before you commit. Accessible engineers at any level and priced the working studio, it slots into your existing VST3 or AAX chain like it was always part of the rack. Whether you are gluing a drum bus, taming peaks on a finished mix, or adding quiet density to a vocal stem, the MM-1 turns final-stage dynamics into a workflow you can trust and repeat across a whole album.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Mastering-grade compression engine** — applies the Weiss MM-1 gain-reduction curve to full mixes or single stems, keeping dynamics musical instead of squashing them flat.
- **Stereo-linked and split operation** — move both channels together a rock-solid image, or break the link when one side needs its own treatment.
- **Gain-reduction metering** — a live readout of exactly how much compression is happening, so you shape by eye and ear before you commit to a render.
- **Sidechain filtering** — steer the trigger away from the low end so bass energy doesn't pump the whole mix.
- **Input and output gain staging** — drive the compressor or trim the result without touching your host fader, keeping A/B comparisons honest.
- **Preset recall** — save and reload your settings per project or as starting points the next master.
- **Low-latency monitoring** — audition settings inside the session without forcing a buffer change mid-take.
- **Offline bounce support** — the rendered file matches what you heard in real time.
- **Parameter automation** — expose controls to your DAW's automation lanes level-matched comparisons and moving targets across a track.
- **Visual workflow integration** — behaves like any other VST3/AAX plugin in your rack, slotting into existing templates and recall chains without friction.

## How It Works

The MM-1 works by listening to your mix the way a mastering engineer does: it watches the peaks that steal headroom, then gently pulls them back into line so the whole track breathes with the same authority. Inside the plugin, a faithful recreation of the Weiss gain-reduction curve does the heavy lifting, while a sidechain filter tells the compressor which frequencies should trigger the work and which should pass through untouched. You point it at a master bus or a single stem, set how much movement you want, and watch the gain-reduction meter dance: a needle that swings a little means you are gluing; a needle that slams means you have gone too far.

The signal path stays deliberately short. Audio enters, gets trimmed at the input stage so you can push the compressor into action, passes through the dynamics engine where attack and release decide whether transients survive or get rounded off, then exits through an output stage that lets you match loudness before and after. Stereo linking keeps both channels moving together a rock-solid image; unlink them and each side gets its own leash. Every control is exposed to your host's automation, so you can sweep a threshold across a section and hear the mix open up in real time.

Because the plugin runs natively on Windows and as a 64-bit VST3 or AAX, it slots into the templates you already trust. Drop it after corrective EQ, before the final limiter, and the limiter inherits a mix that has already been tamed. Save a preset each project's target loudness, audition in real time, then bounce offline and trust that the file you render is the file you heard. The metering is the compass: gain reduction tells you how hard the compressor is working, level readouts on both sides tell you whether your loudness match is honest. Set, listen, adjust, render.

## Workflow

The session starts when you drop Softube Weiss MM-1 onto a bus or a full mix. From there, the route from raw material to a finished master runs in a clear, repeatable arc.

**Set the stage.** Choose where the plugin sits before touching a single control. On a full mix, the classic placement is a dedicated master chain: corrective EQ first, MM-1 next, then the final limiter. On stems, load one instance per bus so each element gets its own gain-reduction curve before the mix bus ties everything together.

**Find the working point.** Drive the input stage until the gain-reduction meter starts to breathe, then pull back. Aim a couple of dB of movement on a master—enough to feel the glue, not enough to flatten the life out of the transient. The meter is your visual anchor: watch it react, learn its rhythm, and treat it like a moving picture of the dynamics you're shaping.

**Tame the low end first.** Engage the sidechain filter so the deep frequencies stop pulling the whole curve down. Once the bottom is stable, the rest of the mix can breathe without pumping, and the stereo image holds its shape through the loudest sections.

**Balance the picture.** Keep the compressor linked a master so both channels move together, and switch to unlinked only when a stem truly favors one side. Compensate gain so the level before and after matches—fair A/B listening depends on it, and so does every judgment that follows.

**Save the curve.** Store a preset named the project and target loudness. Presets become checkpoints: recall them between sessions, compare versions side by side, and build a library of starting points that echo the records you love.

**Print with confidence.** Audition in real time, then bounce offline and confirm the rendered file sounds like what you heard. The last look is a quick sweep of the reduction meter across the finished file—if the picture matches the intention, the master is release-ready.

## Tips and Best Practices

Audition the compressor in context, not solo: keep the full mix playing and toggle bypass on the MM-1 itself so you hear dynamics movement against the whole picture rather than a single stem.
- Let the gain reduction meter be your visual anchor; on a finished master, aim gentle 1–3 dB movement on peaks so the mix breathes instead of flattening.
- Set attack a touch slower than instinct suggests transient-rich material, then speed it up only until the kick and snare stop ducking under the rest of the mix.
- Tame the sidechain filter before touching the threshold; rolling low end out of the detector keeps bass from pumping the entire master and lets you compress harder with less visual drama.
- Level-match with the output trim every time you change a setting—loudness bias is the fastest way to fool your ears during an A/B.
- Build your chain in this order predictable results: corrective EQ, then the MM-1, then a limiter; the limiter should be catching the last few peaks, not doing the heavy lifting.
- Save a named preset per project target so recall across sessions stays consistent, and keep an untouched "flat capture" preset as a neutral starting point new masters.
- Run real-time the final tweak pass, then bounce offline and null-check the render against what you heard; this confirms the plugin behaves identically in both modes.
- On stems, work at modest ratios and let the master stage carry the final density—stacking aggressive settings on individual stems compounds quickly and eats headroom.
- Automate the output trim rather than the threshold when a section needs to open up; it keeps the compression character steady while the level breathes with the arrangement.

## FAQ

### Does the plugin work without an internet connection?

Yes. After the initial authorization step, Softube Weiss MM-1 runs entirely on your Windows machine. Sessions, offline bounces, and preset recalls all happen locally, so you can keep mixing on a plane, in a treated room, or anywhere the router is not cooperating.

### How much disk space should I set aside?

The plugin itself and its factory presets occupy roughly 500 MB. Leave a couple of gigabytes open on the project drive so session preset files and host caches have room to breathe, especially if you keep several album projects on the same disk.

### Which Windows versions run it?

Windows 64-bit (version or later) and Windows 64-bit are the supported targets. 32-bit hosts are outside the scope, so peek at your DAW's architecture before you load the plugin the first time.

### Can I run it on a shared or work machine?

Yes, provided the workstation meets the requirements and your license allows activation there. Clear it with whoever manages the machine's software policy first, and keep an eye on your activation count if you move between studio and home rigs.

### Where do saved presets live?

Presets land in your host's plugin preset directory, usually under your user documents folder. Copy that folder to a backup drive or a cloud-synced location if you want your MM-1 curves to follow you between machines.

### Why does the gain reduction meter move even when the mix sounds unchanged?

That is the compressor doing its quiet work. Transparent mastering compression often shows a dB or two of movement while the perceived loudness stays steady. Watch the meter alongside your ears, and level-match with the output trim before deciding whether a setting is actually improving the master.

### Can I use it on individual stems, or only on the full mix?

Both workflows are fair game. Drop it on a drum bus, a vocal stem, or the full master. On stems, small amounts of reduction glue parts together; on the master, keep the moves gentle so the limiter downstream still has room to work.

### What is the best order in the master chain?

A reliable starting point is corrective EQ first, then Softube Weiss MM-1 dynamics, then the final limiter. That way the limiter reacts to already-controlled peaks instead of fighting the compressor the same transients.

### Does automating the controls cause clicks?

The plugin is designed smooth parameter changes, but keep automation curves gentle on threshold and ratio during a render. A/B checks, automate the output trim as well so the comparison stays honest.

### How do I keep CPU use predictable during big sessions?

Run the plugin in real-time while you audition settings, and switch to offline bounce the final render. If a session is stacked with instances, freeze stems you are not actively tweaking so the mastering chain keeps its headroom.

### Can I recall a master from an old session?

Yes, as long as the session file references the plugin by its VST3 or AAX identifier and the preset is still available in the host's preset folder. Save a named preset per project so recall stays consistent months later.

## License

This plugin is released under the MIT license, giving you room to run, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software. The full text lives in the LICENSE file at the root of this project.

The practical shape of it: drop Softube Weiss Mm 1 into any session, personal or client-facing, and shape dynamics however you like. Fork the source, remix the interface, fold the MM-1 engine into your own mastering template, or ship it inside a commercial bundle — the license text asks only that the copyright notice and permission notice travel along with every copy or substantial portion of the software.

The software is provided as-is, without warranty of any kind, express or implied, including warranties of merchantability, fitness a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

In workflow terms: think of the license as the cleanest possible gain stage — it sits transparently in the chain, adds no color, and lets your signal pass through untouched. Attribution is the only makeup gain it asks; you keep every bit of creative headroom the plugin gives you.