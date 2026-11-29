# RealmBuilder_AI Guidance

Install help, guidance and resources for **RealmBuilder_AI**, the Minecraft
Java Edition mod available on CurseForge.

RealmBuilder_AI never downloads or installs anything for you. You install
each part below yourself, from its official source. The program's setup
check tells you what is still missing and links to the matching heading
on this page.

| What | Where it comes from |
| --- | --- |
| [Minecraft Java Edition 26.3](#minecraft) | minecraft.net |
| [Fabric Loader](#fabric-loader) | fabricmc.net |
| [Fabric API](#fabric-api) | CurseForge or Modrinth |
| [RealmBuilder_AI](#realmbuilder_ai) | CurseForge |
| [Python](#python) | python.org |
| [Python libraries](#python-libraries) | PyPI, Python's official library index |
| [An AI provider's API key](#ai-provider-api-keys) (AI Design only) | The provider you choose |

RealmBuilder_AI runs on Windows 10 and 11.

## Minecraft

Minecraft Java Edition, version 26.3, from
[minecraft.net](https://www.minecraft.net/). You also need the
[right to run commands](#permission-to-run-commands) in the world you build in.

## Fabric Loader

Fabric Loader lets Minecraft load mods.

- **With the Minecraft Launcher:** close the game and the launcher, run the
  Fabric installer from [fabricmc.net/use/installer](https://fabricmc.net/use/installer/),
  choose Minecraft 26.3 and press Install. In the Minecraft Launcher, choose
  the installation **fabric-loader-26.3** in the box beside PLAY.
- **With the CurseForge app:** create a profile for Minecraft 26.3 with
  Fabric as its mod loader.

## Fabric API

The library most Fabric mods need, RealmBuilder_AI included. Download the
file for Minecraft 26.3 from
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api) or
[Modrinth](https://modrinth.com/mod/fabric-api) and put it in your mods
folder: type `%APPDATA%\.minecraft\mods` into File Explorer's address bar
(make the `mods` folder if it is not there). The CurseForge app installs it
into a profile for you when you install it there.

## RealmBuilder_AI

Download RealmBuilder_AI from its CurseForge page (a file named
`realmbuilder_ai-mc26.3-<version>.jar`) and put it in the same mods
folder, or install it into your Fabric profile in the CurseForge app.

The mod carries the whole program. Start Minecraft with Fabric, join a
world and type `/rb setup` in chat: it unpacks the program into
`%APPDATA%\RealmBuilder_AI` and opens its control page in your browser.
`/rb open` shows the page again later.

## Python

The program runs on Python 3.10 or newer. Download it from
[python.org/downloads/windows](https://www.python.org/downloads/windows/)
and install it with its usual settings.

Do not use the Python app from the Microsoft Store: Windows keeps that
Python's files where the mod cannot find them.

To check: open Command Prompt and type `py --version`.

## Python libraries

The program needs three libraries from PyPI:
[numpy](https://pypi.org/project/numpy/),
[websockets](https://pypi.org/project/websockets/) and
[anthropic](https://pypi.org/project/anthropic/). Install them once, after
`/rb setup`:

1. In the program's setup check, the red line "RealmBuilder_AI is complete"
   names the folder to use: `python_brain` inside the version's folder in
   `%APPDATA%\RealmBuilder_AI\app` (named like `1.1.15-...`).
2. Open that folder in File Explorer, click the address bar, type `cmd` and
   press Enter. A Command Prompt opens in that folder.
3. Type `py -m pip install -r requirements.txt` and press Enter.
4. In the setup check, press **Check again**.

## Permission to run commands

RealmBuilder_AI builds with the game's own commands, as you.

- **Single player, or a multiplayer LAN world:** go into World Settings and
  make sure **Allow Commands** is ON and **LAN** is ON.
- **A server:** you must be an operator. An operator, or the server console,
  runs `/op <your name>`.
- **A Realm:** the owner opens the Realm's settings > Players and makes you
  an operator.

## AI provider API keys

Only AI Design, and asking the AI to write or change a task, need a key.
Everything else works without one. Choose the provider under Settings > AI
in the program, then paste the key there.

| Provider | Where to get a key |
| --- | --- |
| Claude (Anthropic) | [console.anthropic.com](https://console.anthropic.com/settings/keys) |
| ChatGPT (OpenAI) | [platform.openai.com](https://platform.openai.com/api-keys) |
| Gemini (Google) | [aistudio.google.com](https://aistudio.google.com/apikey) |
| Copilot (GitHub Models) | [github.com personal access tokens](https://github.com/settings/personal-access-tokens) |
| OpenRouter | [openrouter.ai](https://openrouter.ai/settings/keys) |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com/api_keys) |
| Grok (xAI) | [console.x.ai](https://console.x.ai) |

Each request is charged to your account by the provider, at its own rates.
API use is often billed separately from a chat subscription. Set a spending
limit in your provider account. RealmBuilder_AI is not responsible for any
charges from your AI provider.
