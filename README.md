# Splinter Cell Double Agent VR

Two single-player versions of *Splinter Cell: Double Agent* are available for OpenXR on Windows. Choose the build that matches your copy of the game.

| Game you own | Download | Setup |
| --- | --- | --- |
| **Original Xbox · V2** | [Windows launcher 0.1.13](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/download/v0.1.13/DoubleAgentVR_Launcher_0.1.13.exe) | [Import a disc image · Mod 0.1.8](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/tag/v0.1.13) |
| **PC Next Gen · GOG** | [StreamPlus preview ZIP](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/download/pc-gog-streamplus-20261228/DoubleAgentPCVR_StreamPlus_20261228.zip) | [Use your SCDA-Offline folder](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/tag/pc-gog-streamplus-20261228) |

**PC Next Gen** uses its own folder and saves. Extract the ZIP and open **RUN.bat**. If needed, drag **SCDA-Offline** onto **RUN.bat**. Back up `work/pc_vr/lab/native/profile` before updating. The JBA lobby is still slow in simulation.

[Report a playtest issue](https://github.com/Monsterdeadwood/DoubleAgentVR/issues) · Please include your game version and headset.

## Original Xbox V2 launcher

[![Double Agent VR Launcher 0.1.12 with the original Xbox disc import and Play VR button](assets/launcher/double-agent-launcher.jpg)](assets/launcher/double-agent-launcher.jpg)

The Windows launcher imports your original Xbox disc image, prepares the game and opens it in OpenXR.

![Double Agent VR in Iceland, with Sam’s hands and shadow visible on the ice](assets/double-agent-vr.jpg)

## The VR playtest

- **Stereo and head tracking** bring the Xbox campaign into an OpenXR headset.
- **Motion controllers** move Sam’s hands and aim his weapon. The HUD sits on the wrist.
- **OPSAT in VR** opens on a curved screen. Tilt the right stick down, use **A** to select and **B** to go back.
- **Three hand models** are available in the launcher. Choose **Original Xbox**, **Reworked VR**, or **PC Iceland**. The PC Iceland arms are included with the mod.
- **Recenter from the controller.** Tap left Menu to recenter the open screen or tracking during a mission. Hold Menu to pause.
- **Head-directed turning.** When you walk or aim, Sam’s body follows horizontal head turns past 16°. The right stick also turns him.

![The launcher’s hand-model selector with three illustrated choices](assets/hand-models.png)

## Install and play

1. Open `DoubleAgentVR_Launcher_0.1.13.exe` or extract the launcher ZIP and run `RUN.bat`.
2. Select your original Xbox *Double Agent* disc image (ISO or XISO). The launcher also accepts supported archives containing the image. For a split RAR, select part 1 with all volumes in the same folder.
3. Let the launcher download the verified tools and prepare the game from your disc. First setup needs internet and space for the imported disc and generated game files.
4. Start your PC headset’s OpenXR runtime and click **PLAY VR**.

You’ll need 64-bit Windows, a PCVR headset with an active OpenXR runtime, and your own copy of the original Xbox game. The current launcher includes VR mod **0.1.8**. Existing players can use **Updates** to download the launcher and mod separately while keeping their imported disc and saves.

**PLAY VR** applies the graphics preset with 8192 shadow maps, softer shadow filtering, extended light distance, GTAO, TAA and 16× texture filtering.

## Huge thanks to the Chaos Theory VR developers

> I learned a lot from the people who brought *Chaos Theory* to VR. Studying your work saved me a huge amount of time and helped me get *Double Agent VR* to playtesting much sooner. Thank you for sharing your work and making it possible to learn from the details.

- **slick (IAmFarb)** for the single-player *Chaos Theory* VR mod. Your work on controller input, Sam’s hands and rendering both eyes in the same game tick gave me a reference for the campaign. [SCCT VR on GitHub](https://github.com/IAmFarb/SCCT-VR)
- **damian3k and contributors** for the *Chaos Theory* multiplayer VR mod, including **Michiel Huiskens (mic79)** for head culling in v0.8.5. Your work on stereo projection, visibility and the HUD sped up my investigation of those systems in *Double Agent*. [SCCT Versus VR on GitHub](https://github.com/damian3k/scct-versus-vr) · [mic79 on GitHub](https://github.com/mic79)
- **TGP482, Joshhhuaaa and the SCDA-XBERecomp contributors** for the native Windows port of the Xbox game that *Double Agent VR* builds on. [SCDA-XBERecomp on GitHub](https://github.com/TGP482/SCDA-XBERecomp)

## Playtest feedback

This is an early campaign build. If you hit a problem, include your mission, headset, OpenXR runtime and what you were doing. The launcher’s **Send to Discord** button makes a local diagnostics ZIP you can attach to your report. [Open an issue](https://github.com/Monsterdeadwood/DoubleAgentVR/issues/new)

![The original OPSAT displayed on the curved screen in XR Sim](assets/opsat.jpg)

## Other VR mods

More PCVR projects by MonsterDeadWood.

| Game | What to look for |
| --- | --- |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Tracked flashlight, item handling and stereo rendering. |
| [American McGee’s Alice OpenXR](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR) | Wonderland in stereo and a stained-glass launcher for campaign presets. |
| [Assassin’s Creed 1 VR](https://discord.com/channels/747967102895390741/1561892823492595742) | Altaïr’s movement, first-person views and cinematic experiments. |
| [Battlefield 3 VRevamp](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp) | Campaign VR, tracked weapon handling and day/night testing. |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Stereo driving, VR camera and controller input for steering and boost. |
| [CS:GO Legacy VR](https://github.com/Monsterdeadwood/CSGOVR) | Windows launcher, bot matches, LAN play and tracked weapon handling. |
| Counter-Strike: Source VR | Early research into stereo rendering and head tracking. Private project. |
| [Crysis 2 VR](https://github.com/Monsterdeadwood/C2VR) | Tracked weapon handling, telekinesis and time-of-day transitions. |
| Insurgency VR | Early PCVR research project. Private project. |
| [Metro 2033 (2010) VR](https://github.com/Monsterdeadwood/Metro2033VR) | The original PC release with VR weapon and physics experiments. |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy PCVR alpha with a Windows launcher, solo PvE and LAN testing. |
| [Shadowrun (2007) VR](https://github.com/Monsterdeadwood/ShadowrunVR) | Experimental OpenXR stereo, tracked weapons and controller-driven buy menus. |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked lightsabers and Force-grab experiments. |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Slow, stop and reverse time from the VR controllers. |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Pilot gameplay and Titan cockpits, using the R1Delta launcher. |
| [You Are Empty VRedux](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | A rework of the original game with an OpenXR playtest and atmospheric changes. |
