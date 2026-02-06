# AI OS (GlobalAssistant) ![Alpha](https://img.shields.io/badge/status-alpha-red)

Desktop AI assistant for macOS with Claude Code integration.

## Features

- **Global Hotkey**: Ctrl+Option+Space brings up the assistant panel
- **Claude Integration**: Built-in Claude conversation UI with streaming responses
- **Terminal Tabs**: Multi-tab terminal for Claude Code CLI
- **Session Management**: Resume past conversations
- **Screen Context**: Capture accessibility context from active windows

## Requirements

- macOS 14.0+
- Apple Silicon (ARM64)
- Accessibility permissions (for screen context and hotkey)

## Installation

1. Download the latest release zip
2. Extract and move `GlobalAssistant.app` to `/Applications` or `~/Applications`
3. On first launch, grant Accessibility permissions when prompted
4. Use Ctrl+Option+Space to toggle the assistant panel

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+Option+Space | Toggle panel |
| Cmd+T | New terminal tab |
| Cmd+W | Close tab |
| Cmd+1-9 | Switch tabs |
| Cmd+Shift+R | Restart app |

## Note

This is a binary-only release. Source code is not publicly available.
