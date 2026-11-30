# Storyboard

Storyboard is a local motion-design editor for making videos with Claude Code or Codex. Each scene is a React component in a `.tsx` file. Ask the agent to edit one scene or work across the whole video, then scrub through the result in the live preview. When you’re ready, export an MP4.

https://github.com/user-attachments/assets/1f0c6565-9a78-4d8f-a8ba-1e75a212e519

![Storyboard editor with a live preview, scene chat, and filmstrip](docs/screenshot.png)

## Quick start

You’ll need macOS or Linux and [Node.js](https://nodejs.org) 22.12 or newer. Rendering requires FFmpeg, and chat requires one signed-in agent CLI. Interactive setup checks both and guides you through any missing requirements.

```bash
git clone https://github.com/saeedvaziry/storyboard.git
cd storyboard
./storyboard setup
```

Setup installs the locked npm dependencies with `npm ci --ignore-scripts` and downloads headless Chromium into the checkout. It also lets you choose an agent and enable optional audio generation. You can rerun setup to change those choices.

Accept the **Start Storyboard now?** prompt or run `./storyboard start` afterward. Open <http://127.0.0.1:5199> with the default settings.

![Interactive setup in the terminal](docs/setup.gif)

### Choose an agent

- **Claude Code** — Sign in with `claude auth login`. [Claude Code installation](https://code.claude.com)
- **Codex** — Use Codex CLI 0.159.0 or newer (recommended) and sign in with `codex login`. [Codex CLI installation](https://developers.openai.com/codex/cli)

Choose your default in setup. If both CLIs are available, you can switch agents from the chat selector. Codex models and reasoning levels come from its local catalog, and **Codex default** is available even before the catalog is populated.

If FFmpeg and your signed-in CLI are already in place, use `./storyboard setup --yes --provider=codex` for non-interactive setup, or pass `--provider=claude-code`. Run `./storyboard start` separately. To override the saved provider at startup, use `STORYBOARD_PROVIDER=codex ./storyboard start`.

## Make your first edit

1. Open **Example: Storyboard teaser** to explore the editor, or choose **New project** to start from scratch.
2. Select a scene in the filmstrip and scrub to the moment you want to change. In **Scene** chat, try “Make the title appear more slowly here.” The agent receives your playhead position. Use **Project** chat for changes across scenes.
3. Preview the scene or the whole video. Drag scenes to reorder them, and use **Undo** to revert the agent’s last change.
4. Choose **Render** to export an MP4 into `projects/<id>/renders/` with the default project directory.

You can drop in a soundtrack and snap cuts to detected beats, bars, or phrases. Imported sound effects and built-in synth presets can be timed from the same scene code as the animation. Optional local engines let the agent compose soundtracks and generate sound effects. [Music and sound effects](docs/music-and-sound.md)

## Commands

| Command | What it does |
| --- | --- |
| `./storyboard setup` | Install Storyboard or change setup choices |
| `./storyboard start` | Start the app and enabled engines in the background |
| `./storyboard stop` | Stop services managed by the launcher |
| `./storyboard status` | Check what’s installed and running |
| `./storyboard logs -f` | Follow the app log |
| `./storyboard doctor` | Check requirements and get suggested fixes |

## Custom address and port

`./storyboard setup --yes --host=0.0.0.0 --port=5299` saves the bind address and port. Use `./storyboard start` to apply the settings, or `./storyboard restart app` if you already started the app with the launcher. From another device, open `http://<server-LAN-IP>:5299`.

**Network access has no authentication.** Anyone who can reach the port can edit projects and use your agents. Keep Storyboard on a trusted network behind a firewall and keep the port off the public internet. [Bind address and port](docs/configuration.md#bind-address-and-port)

## Documentation

- [Using Storyboard](docs/using-storyboard.md) — editor controls, sound cues, and connecting terminal agents over MCP
- [Music and sound effects](docs/music-and-sound.md) — optional engines, hardware requirements, and downloads
- [Configuration](docs/configuration.md) — agent defaults, environment variables, and project files
- [Troubleshooting](docs/troubleshooting.md) — common setup and runtime issues
- [How it works](docs/how-it-works.md) and [Developing Storyboard](docs/development.md) — architecture and contributor workflow

Storyboard was inspired by [Caleb Porzio’s post about the editor he built for his video](https://x.com/calebporzio/status/2104945478055989489).

## License

[MIT](LICENSE) © 2026 Saeed Vaziry. The optional ACE-Step 1.5 music engine has its own MIT license. The optional Stable Audio Open 1.0 sound model is available from Hugging Face under the Stability AI Community License.
