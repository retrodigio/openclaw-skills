# OpenClaw Skills

Custom skills for [OpenClaw](https://github.com/openclaw/openclaw) agents.

## Skills

| Skill | Description |
|-------|-------------|
| [red-team](./red-team/) | Adversarial multi-agent debate engine for stress-testing decisions |

## Installation

Install individual skills via [ClawHub](https://clawhub.com):

```bash
clawhub install red-team
```

Or clone this repo and symlink into your skills directory:

```bash
git clone https://github.com/retrodigio/openclaw-skills.git
ln -s $(pwd)/openclaw-skills/red-team ~/.openclaw/skills/red-team
```

## License

MIT
