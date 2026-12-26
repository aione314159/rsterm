<div align="center">

[English](README.md) · [繁體中文](README.zh-TW.md)

![rsterm with connection groups on the left and two split terminals](docs/hero.png)

# rsterm

**A terminal and connection manager for macOS: local shells, SSH, SFTP, Telnet and serial ports in one window.**

[![Platform: macOS 12+](https://img.shields.io/badge/macOS-12%2B-000000?logo=apple&logoColor=white)](#requirements)
[![Architecture: Apple silicon](https://img.shields.io/badge/Apple%20silicon-arm64-555555)](#requirements)
[![Written in Rust](https://img.shields.io/badge/Rust-2024-b7410e?logo=rust&logoColor=white)](#how-it-is-built)
[![Status: in development](https://img.shields.io/badge/status-in%20development-d29922)](#status)

rsterm is written in Rust and draws its interface with GPUI. It works much like Tabby, with one main difference: the connections on the left are grouped, and each group can be collapsed.

[💡 Features](#features) · [⌨️ Shortcuts](#shortcuts) · [🔒 Passwords and safety](#passwords-and-safety) · [🚧 Status](#status) · [🐞 Report a problem](../../issues/new)

</div>

---

## Status

rsterm is in development. **This repository holds only this description for now.** The source code and a download are not published yet, and no license has been chosen.

The interface is in Traditional Chinese only.

## Features

**Connections**

- Local shells, SSH, Telnet and serial ports
- Groups that collapse one by one or all together, with the number of connections and their state
- SSH with passwords, keys, an agent or interactive login; several jump hosts, SOCKS5 and HTTP proxies; local, remote and SOCKS5 forwarding
- Reconnects after a lost connection, if you turn it on
- Imports profiles from Tabby and from `~/.ssh/config`. Both are only read, never changed

**Terminal**

- Split panes that reuse the SSH connection, so there is no second login
- Search, command snippets with variables, and session logs
- Input to several panes at once
- Nine color schemes, your own schemes, and `.itermcolors` import and export
- Four interface styles: Classic, Fluent 2, Liquid Glass and Material 2

**Files**

- An SFTP panel beside the terminal that can follow its current folder
- A two-column file manager for this Mac and the remote host
- Large transfers resume after a pause or a lost connection
- Edit a remote file in a local editor; it is uploaded when you save

**More**

- Markdown notes and reminders for each host
- Plugins in any language, run as separate programs

## Shortcuts

| Keys | Action |
|---|---|
| ⌘T | New local terminal |
| ⌘E | Find a profile, or type `user@host:port` to connect |
| ⌘⇧D / ⌘D | Split to the right / downwards |
| ⌘F | Search in the terminal |
| ⌘⇧X | Insert a command snippet |
| ⌘⇧I | Type into several panes |
| ⌘, | Settings, where the shortcuts can be changed |

## Passwords and safety

- Passwords and key passphrases are kept in the macOS keychain, never in a settings file.
- An unknown host key is shown before you connect. A changed key stops the connection.
- Hosts marked as production get a colored band. Pasting several lines there asks first, and deleting files needs a one-second press.
- Plugins run with your user account. rsterm cannot limit what they read or send, so enable only those you trust.

## Requirements

- A Mac with Apple silicon
- macOS 12 or later. Versions with the older system look have not been tested yet

Windows and Linux are not supported.

## How it is built

Rust 2024, [GPUI](https://www.gpui.rs) for the interface, `alacritty_terminal` for terminal emulation and `russh` for SSH.

rsterm is an independent project. It is not affiliated with Tabby.
