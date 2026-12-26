<div align="center">

[English](README.md) · [繁體中文](README.zh-TW.md)

![rsterm：左側是連線群組，右側是兩個分割的終端機](docs/hero.png)

# rsterm

**macOS 的終端機與連線管理工具：本機 shell、SSH、SFTP、Telnet 與序列埠都在同一個視窗。**

[![平台：macOS 12+](https://img.shields.io/badge/macOS-12%2B-000000?logo=apple&logoColor=white)](#系統需求)
[![架構：Apple 晶片](https://img.shields.io/badge/Apple%20%E6%99%B6%E7%89%87-arm64-555555)](#系統需求)
[![以 Rust 撰寫](https://img.shields.io/badge/Rust-2024-b7410e?logo=rust&logoColor=white)](#使用的技術)
[![狀態：開發中](https://img.shields.io/badge/%E7%8B%80%E6%85%8B-%E9%96%8B%E7%99%BC%E4%B8%AD-d29922)](#目前狀態)

rsterm 用 Rust 撰寫，介面以 GPUI 繪製。操作方式參考 Tabby，主要的不同是左側的連線會分組，每一組都可以收合。

[💡 功能](#功能) · [⌨️ 快速鍵](#快速鍵) · [🔒 密碼與安全](#密碼與安全) · [🚧 目前狀態](#目前狀態) · [🐞 回報問題](../../issues/new)

</div>

---

## 目前狀態

rsterm 還在開發中。**這個 repo 目前只有這份說明。** 原始碼與下載檔尚未公開，也還沒決定授權條款。

介面目前只有繁體中文。

## 功能

**連線**

- 本機 shell、SSH、Telnet 與序列埠
- 群組可以逐一或全部收合，標題顯示連線數量與狀態
- SSH 支援密碼、金鑰、agent 與互動式登入；多層跳板、SOCKS5 與 HTTP 代理；本機、遠端與 SOCKS5 轉送
- 可以開啟斷線後自動重連
- 從 Tabby 與 `~/.ssh/config` 匯入設定檔，只讀取，不修改原檔

**終端機**

- 分割窗格沿用同一條 SSH 連線，不必再登入一次
- 搜尋、可帶變數的常用指令片段、輸出記錄
- 同時輸入到多個窗格
- 九種內建配色，可以自訂，也可以匯入與匯出 `.itermcolors`
- 四種介面風格：經典、Fluent 2、Liquid Glass、Material 2

**檔案**

- 終端機旁的 SFTP 面板，可以跟著終端機目前的資料夾
- 本機與遠端並列的雙欄檔案管理
- 大檔案暫停或斷線後可以續傳
- 用本機編輯器修改遠端檔案，存檔後自動上傳

**其他**

- 每台主機的 Markdown 備忘錄與提醒
- 插件可以用任何語言撰寫，以獨立程式執行

## 快速鍵

| 按鍵 | 動作 |
|---|---|
| ⌘T | 新的本機終端機 |
| ⌘E | 搜尋設定檔，或輸入 `user@host:port` 直接連線 |
| ⌘⇧D／⌘D | 向右／向下分割 |
| ⌘F | 在終端機內搜尋 |
| ⌘⇧X | 插入常用指令片段 |
| ⌘⇧I | 同時輸入到多個窗格 |
| ⌘, | 設定，也可以在這裡更改快速鍵 |

## 密碼與安全

- 密碼與金鑰的 passphrase 只存在 macOS 鑰匙圈，不會寫進設定檔。
- 連到未知的主機前會先顯示主機金鑰。金鑰改變時會停止連線。
- 標示為正式機的主機有色帶。在上面貼上多行文字會先詢問，刪除檔案要按住 1 秒。
- 插件以你的帳號執行。rsterm 無法限制它讀取或傳送什麼，只啟用你信任的插件。

## 系統需求

- Apple 晶片的 Mac
- macOS 12 以上。採用舊版系統外觀的 macOS 尚未測試

不支援 Windows 與 Linux。

## 使用的技術

Rust 2024，介面用 [GPUI](https://www.gpui.rs)，終端機模擬用 `alacritty_terminal`，SSH 用 `russh`。

rsterm 是獨立的專案，與 Tabby 沒有關係。
