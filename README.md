# Splinter Cell Double Agent VR

Two single-player versions of *Splinter Cell: Double Agent* are available for OpenXR on Windows. Choose the build that matches your copy of the game.

| Game you own | Download | Setup |
| --- | --- | --- |
| **Original Xbox · V2** | [Windows launcher 0.1.13](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/download/v0.1.13/DoubleAgentVR_Launcher_0.1.13.exe) | [Import a disc image · Mod 0.1.8](https://github.com/Monsterdeadwood/DoubleAgentVR/releases/tag/v0.1.13) |
| **PC Next Gen · GOG** | [Portable PC launcher 1.5.0](https://github.com/Monsterdeadwood/DoubleAgentPCVR/releases/download/pc-vr-1.5.0/Double-Agent-PC-VR-1.5.0.exe) | [PC setup and release notes](https://github.com/Monsterdeadwood/DoubleAgentPCVR) |

**PC Next Gen** uses its own folder and saves. Open the PC launcher and select **SplinterCell4.exe** or **SCDALauncher.exe** if needed. The JBA lobby is still slow in simulation.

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

[All projects by MonsterDeadWood](https://github.com/Monsterdeadwood?tab=repositories) · Each download opens the latest release for that game.

| Game | What to try | Release |
| --- | --- | --- |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Hand contact, doors and close combat in the GOG edition. | [Download](https://github.com/Monsterdeadwood/AloneInTheDark2008VR/releases/latest) |
| [American McGee’s Alice OpenXR](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR) | Explore Wonderland in stereo with motion controls. | [Download](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR/releases/latest) |
| [Assassin’s Creed VR](https://github.com/Monsterdeadwood/AC1VR) | The original campaign, first-person climbing and weapon handling. | [Download](https://github.com/Monsterdeadwood/AC1VR/releases/latest) |
| [Assassin’s Creed II VR](https://github.com/Monsterdeadwood/AC2VR) | Climb the rooftops of Venice, swim and fight with tracked hands. | [Download](https://github.com/Monsterdeadwood/AC2VR/releases/latest) |
| [Battlefield 3 VR · Campaign](https://github.com/Monsterdeadwood/BF3VR) | Play the single-player campaign with tracked weapons. | [Download](https://github.com/Monsterdeadwood/BF3VR/releases/latest) |
| [Battlefield 3 VR · Multiplayer](https://github.com/Monsterdeadwood/BF3VR-PvP) | Host or join matches in Venice Unleashed. | [Download](https://github.com/Monsterdeadwood/BF3VR-PvP/releases/latest) |
| [Battlefield 3 VRevamp](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp) | Choose between the campaign and multiplayer builds. | [Download](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp/releases/latest) |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Cockpit view, steering and boost in Paradise City. | [Download](https://github.com/Monsterdeadwood/BUrnOutPvr/releases/latest) |
| [Counter-Strike: Global Offensive VR](https://github.com/Monsterdeadwood/CSGOVR) | CS:GO Legacy with bots, weapon handling and private matches. | [Download](https://github.com/Monsterdeadwood/CSGOVR/releases/latest) |
| [Crysis 2 VRedux VR](https://github.com/Monsterdeadwood/C2VR) | Telekinesis, weapon handling and time-of-day transitions. | [Download](https://github.com/Monsterdeadwood/C2VR/releases/latest) |
| [INSIDE VR](https://github.com/Monsterdeadwood/INSIDEVR) | A first-person perspective on Playdead’s world. | [Download](https://github.com/Monsterdeadwood/INSIDEVR/releases/latest) |
| [LIMBO VR](https://github.com/Monsterdeadwood/LIMBOVR) | OpenXR and a portable launcher for the original PC game. | [Download](https://github.com/Monsterdeadwood/LIMBOVR/releases/latest) |
| [Metro 2033 VR](https://github.com/Monsterdeadwood/Metro2033VR) | The original 2010 campaign with VR weapons and movement. | [Download](https://github.com/Monsterdeadwood/Metro2033VR/releases/latest) |
| [MORDHAU VR](https://github.com/Monsterdeadwood/MordhauVR) | Practice melee combat with a bot on PC. | [Download](https://github.com/Monsterdeadwood/MordhauVR/releases/latest) |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy with solo PvE and LAN PvE or PvP. | [Download](https://github.com/Monsterdeadwood/SiegeVR/releases/latest) |
| [Rainbow Six Siege VR · Chimera](https://github.com/Monsterdeadwood/SiegeVR-Chimera) | A separate PC launcher for build 11726982 and an experimental Quest 3 helper. | [Download](https://github.com/Monsterdeadwood/SiegeVR-Chimera/releases/latest) |
| [Rainbow Six Vegas VR](https://github.com/Monsterdeadwood/Vegas1VR) | Play the 2006 game’s Mexico missions with tracked controls. | [Download](https://github.com/Monsterdeadwood/Vegas1VR/releases/latest) |
| [Shadowrun (2007) VR](https://github.com/Monsterdeadwood/ShadowrunVR) | Stereo rendering, tracked weapons and controller-driven buy menus. | [Download](https://github.com/Monsterdeadwood/ShadowrunVR/releases/latest) |
| [Splinter Cell Double Agent VR · PC](https://github.com/Monsterdeadwood/DoubleAgentPCVR) | The GOG Next Gen campaign with first-person stealth and two-handed rifle control. | [Download](https://github.com/Monsterdeadwood/DoubleAgentPCVR/releases/latest) |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked lightsabers and Force Grip. | [Download](https://github.com/Monsterdeadwood/TFU2VR/releases/latest) |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Slow, stop and reverse time in the single-player campaign. | [Download](https://github.com/Monsterdeadwood/TimeShiftVR/releases/latest) |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Pilot movement and Titan cockpits using R1Delta. | [Download](https://github.com/Monsterdeadwood/Titanfall1VR/releases/latest) |
| [You Are Empty VRedux](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | The original campaign with atmospheric changes and OpenXR support. | [Download](https://github.com/Monsterdeadwood/YouAreEmptyAEVR/releases/latest) |
