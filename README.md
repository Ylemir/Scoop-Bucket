# Scoop Bucket

This is a [Scoop](https://scoop.sh) bucket based on [Scoop BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate) containing [manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) for Windows applications.

## Applications

This bucket currently contains the following applications:

| Application | Description |
| ----------- | ----------- |
| [argus](https://argustask.com) | 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit. |
| [dblab](https://github.com/danvergara/dblab) | The database client every command line junkie deserves. |
| [disktree](https://github.com/tobi/disktree) | A treemap for finding and removing what fills your disk |
| [dnspick](https://github.com/palemoky/dnspick) | 🚀 Pick the DNS that fits you |
| [envx](https://github.com/mikeleppane/envx) | A powerful and secure environment variable manager for developers, featuring an intuitive Terminal User Interface (TUI) and comprehensive command-line interface. |
| [filebrowser](https://filebrowser.org) | 📂 Web File Browser |
| [flow](https://flow-control.dev) | Flow Control: a programmer's text editor |
| [gitlogue](https://github.com/unhappychoice/gitlogue) | A cinematic Git commit replay tool for the terminal, turning your Git history into a living, animated story. |
| [gonzo](https://www.controltheory.com/gonzo/) | Gonzo! The Go based TUI log analysis tool |
| [halp](https://halp.cli.rs/) | A CLI tool to get help with CLI tools 🐙 |
| [intelli-shell](https://lasantosr.github.io/intelli-shell/) | Like IntelliSense, but for shells |
| [keystats](https://keystats.vercel.app) | Keyboard & Mouse Stats for macOS/Windows |
| [litemonitor](https://litemonitor.cn) | 一款轻量级、高度可定制的 Windows桌面和任务栏硬件性能监控工具，支持监测 CPU、GPU、内存、磁盘、网速、FPS 计数、插件扩展及内存清理。A lightweight, customizable hardware monitor for the Windows desktop & taskbar. Features CPU/GPU/RAM/Network monitoring, FPS counter, plugin support, and memory optimization. |
| [mouseinc](https://docs.shuax.com/MouseInc/) | Simple but powerful mouse gestures for Windows |
| [mousemaster](https://github.com/petoncle/mousemaster) | Efficiently control your mouse with keyboard inputs for a completely mouseless experience. |
| [mouser](https://github.com/TomBadash/Mouser) | A lightweight, open-source, fully local alternative to Logitech Options+ for remapping Logitech HID++ mice. |
| [nipaplay](https://github.com/MCDFsteve/NipaPlay-Reload) | NipaPlay-Reload 是一个现代化的跨平台视频播放器，集成了弹幕显示、多格式字幕支持、多音频轨道切换，新番查看等功能 |
| [octopus](https://github.com/bestruirui/octopus) | One Hub All LLMs For You \| 为个人打造的 LLM API 聚合网关 |
| [projecteye](https://github.com/Planshit/ProjectEye) | 护眼 - 定时提醒 |
| [renai](https://github.com/ylemir/renai) | AI based image renaming CLI |
| [rscoop](https://github.com/AmarBego/Rscoop) | A desktop GUI for the Scoop package manager. |
| [rustyfiles](https://rustyfiles.com) | A fast file manager |
| [snibypassgui](https://snib.racpast.com) | 直连 Discord、GreasyFork 等常用网站 \| 一个通过 Nginx 反向代理等实现绕过 SNI 阻断的工具 |
| [sonora](https://sonorahq.org/) | A native, familiar music streaming client |
| [sshx](https://sshx.io) | Fast, collaborative live terminal sharing over the web |
| [sunnycapturer](http://sunnycapturer.xmuli.tech/) | 简单且漂亮的跨平台截图软件，支持离线 OCR、图片翻译、贴图和钉图等功能 |
| [termora](https://termora.app) | Termora is a terminal emulator and SSH client for Windows, macOS and Linux. |
| [tursotui](https://github.com/mikeleppane/tursotui) | A keyboard-driven terminal UI for browsing, querying, and administering Turso and SQLite databases — built with Rust, ratatui, and vim-inspired navigation. |


## Usage

To add this bucket to your Scoop installation:

```powershell
scoop bucket add ylem-bucket https://github.com/Ylemir/Scoop-Bucket
```

To install any of the applications:

```powershell
scoop install <app-name>

# or

scoop install ylem-bucket/<app-name>
```

## Contributing

If you'd like to contribute to this bucket, feel free to submit a pull request with a new manifest file or improvements to existing ones.

You can use [scoop-create](https://github.com/Ylemir/Scoop-Create) to help generate manifest files for GitHub releases.

Alternatively, you can manually create a manifest. See the [Scoop Wiki](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) for more details.

## Scripts

This bucket includes utility scripts in the `bin/` directory:

### update-readme.ps1

Automatically generates and updates the applications table in README.md by parsing all JSON manifests in the bucket.

**Usage:**
```powershell
.\bin\update-readme.ps1 [-BucketPath <path>] [-ReadmePath <path>]
```

**Parameters:**
- `-BucketPath`: Path to the bucket directory (default: `.\bucket`)
- `-ReadmePath`: Path to README.md (default: `.\README.md`)

**Example:**
```powershell
.\bin\update-readme.ps1
```

### check-upstream.ps1

Checks if applications in this bucket already exist in official Scoop buckets (main/extras) by name or content matching.

**Usage:**
```powershell
.\bin\check-upstream.ps1 [-Buckets <array>] [-ShowMatches] [-ShowMissing] [-ShowPaths]
```

**Parameters:**
- `-Buckets`: Official buckets to check against (default: `@("main", "extras")`)
- `-ShowMatches`: Display apps found in official buckets (default: `$true`)
- `-ShowMissing`: Display apps not found in official buckets (default: `$false`)
- `-ShowPaths`: Show file paths for matches (default: `$true`)

**Requirements:** Requires `ripgrep` (rg) to be installed.

**Example:**
```powershell
# Show all matches with paths
.\bin\check-upstream.ps1
```

## License

This project is licensed under the [MIT License](LICENSE).
