# AIR3‑ElizaOS‑UnrealE55‑SDK

A fork of the [Convai Unreal Engine SDK](https://github.com/Conv-AI/Convai-UnrealEngine-SDK) for exploring AIR³ and ElizaOS character interactions in Unreal Engine 5.5.

## Overview

The Unreal plugin handles the character's side of a conversation. A player can speak to a MetaHuman, hear recorded or streamed speech and trigger an action in the scene. The fork retains Convai's C++ classes and Blueprint interfaces.

| Start here | What to look for |
|---|---|
| [Chatbot component](Source/Convai/Private/ConvaiChatbotComponent.cpp) | Record and play voice, start a gRPC response stream and dispatch named actions to Blueprints. |
| [Face sync](Source/Convai/Private/ConvaiFaceSync.cpp) | Map facial animation data to blend shapes during speech. |
| [Module setup](Source/Convai/Convai.Build.cs) | Inspect audio capture, networking and platform dependencies before building. |

For a first experiment, play a recorded voice clip on your character and check the facial rig separately. For a gameplay action, give the owning Blueprint a matching event with no arguments or a single `ConvaiResultAction` parameter.

## AIR³ integration

The intended setup pairs the character with an ElizaOS agent, a language model and speech services. The included conversation path still calls Convai over gRPC. A fully local deployment requires connecting your own inference and speech services and replacing the remote calls. Language support depends on the speech recognition and synthesis backends.

## Quick Resources
* Project site: <https://airewardrop.xyz>
* Community chat: <https://t.me/AIR3Community>
* X feed / live calls: <https://x.com/AIRewardrop>
* Discord: <https://discord.gg/S4f87VdsHt>

Need help fast? Tag **@funboynft** in Telegram or open a GitHub issue.

---

## Compatibility
* Unreal Engine 5.5
* Metahumans, Daz3D, Reallusion, ReadyPlayerMe, Avaturn and any custom SkeletalMesh
* Windows 64‑bit, macOS ARM/Intel, Linux
  *Mobile and console exports on the roadmap*

---

## Optional integrations
* Speech‑to‑Text / Text‑to‑Speech (Whisper, Coqui, Piper, etc.)
* Dynamic character updates (personality, memory, custom knowledge graphs)

---

## Coming Soon
* Long‑term memory (vector DB & wallet events)
* Marketplace builds for iOS & Linux
* Swarm‑ready Agents (multiple personas in one level)

---

# Installation

## Prerequisites
| Platform | Required tools |
|----------|----------------|
| All      | Git, Python 3.8+ |
| Windows  | Visual Studio 2022 (Desktop + Game workloads) |
| macOS    | Xcode 15+ |
| Android  | Android Studio + NDK r26 |
| Optional | CUDA 11.8+ for Nvidia Audio2Face |

If you host a model locally, size the machine for the chosen model, quantization and context length separately from the Unreal build.

---

## Install Options

### 1  Pre‑built Release
If you have a prebuilt package for the correct engine version, extract its plugin folder into the corresponding Marketplace directory.

```text
Windows : C:\Program Files\Epic Games\UE_5.x\Engine\Plugins\Marketplace
macOS   : /Users/<you>/UnrealEngine/UE_5.x/Engine/Plugins/Marketplace
```

Enable the plugin under *Edit → Plugins* and restart Unreal. Check the name in the package’s `.uplugin` file.

---

### 2  Build from Source on Windows

> Use a clean checkout. [Build.py](Build.py) pulls the latest changes, removes `Content/` and `Source/ThirdParty/`, downloads fresh archives and invokes Unreal’s `RunUAT.bat`. Back up any local assets first.

```bash
git clone https://github.com/0xfunboy/AIR3-ElizaOS-UnrealE55-SDK.git
cd AIR3-ElizaOS-UnrealE55-SDK
python Build.py "C:\Program Files\Epic Games\UE_5.5" -TargetPlatforms=Win64
```

The script forwards extra flags to Unreal’s `BuildPlugin` command.

Copy the packaged plugin folder from **Output/** into your Engine or Project `/Plugins` directory.

---

### 3  Manual Build (no precompiled zips)

1. Clone the repo.
2. Download `Content.zip` and `ThirdParty.zip` using the archive references in [Build.py](Build.py). Extract the content archive at the project root and the third-party archive under `Source/`.
3. Edit `Source/Convai/Convai.Build.cs` → set `bUsePrecompiled = false;`
4. Make sure your UE project is C++ (create an empty class if it’s Blueprint‑only).
5. Move the plugin folder to `<YourProject>/Plugins/`.
6. Open the project; tap **Yes** when Unreal asks to compile the plugin.
7. Enable the plugin in *Edit → Plugins* and restart once more.

---

## AIR³ studio integration example

For an external studio watcher, the following example maps generated speech and monitor assets to local folders. These paths describe the studio setup and require a watcher in your project.

| Variable | Default path | What it does |
|----------|--------------|--------------|
| `MetahumanSpeechPath` | `C:/air3_studio/upload/audio` | Watches for new `.wav`, plays latest with lip‑sync |
| `BigMonitorPath`      | `C:/air3_studio/upload/video1` | Watches for new `.mp4`, swaps on large monitor |
| `DeskMonitorPath`     | `C:/air3_studio/upload/video2` | Watches for new `.jpg`, updates desk monitor |
| `BigMonitorAudio`     | Boolean | Mute/unmute big‑monitor video audio |

The intended watcher checks every second and skips files it has already played. It finishes the current clip before playing the most recent arrival.

---

## Contributing
PRs welcome — especially for:

* Linux/iOS build scripts
* Deeper ElizaOS hooks (agent memory, wallet callbacks)
* Additional animation rigs (quadruped, stylized)

---

## License
The retained [Convai Apache-2.0 license](LICENSE.md) governs its covered SDK code. See [LICENSING.md](LICENSING.md) for eligible 0xfunboy additions and third-party terms.

---

## AIR3 Token Utility
Holding **$AIR3** isn’t required, but it unlocks perks:

* premium GPU binaries
* extended LLM context size
* priority feature votes and support

Contract: `2jvsWRkT17ofmv9pkW7ofqAFWSCNyJYdykJ7kPKbmoon`

---

### Join the Conversation
* Telegram Dev Chat – <https://t.me/AIRewardrop>
* Community Hub – <https://t.me/AIR3Community>
* X Updates – <https://x.com/AIRewardrop>
* Discord – <https://discord.gg/S4f87VdsHt>

Happy building! 🚀
