# 程序与终端运行原生截屏规范

向报告嵌入程序或命令行运行结果截图时，按本规范执行跨平台真机原生截屏。

## 真实性红线

- 只使用真实终端原生截屏，禁止用 SVG/HTML 伪造模拟终端图。
- 若当前无桌面会话或受权限/沙箱阻断无法截屏，直接向用户说明原因，请求放行桌面截屏或经同意后改以等宽文本输出块嵌入。

## 先探测，再原生截屏

不预设特定终端或桌面环境；先探测当前 OS、已安装终端与原生窗口截屏方式，在真实终端内运行命令并按窗口抓取原生 PNG：

- **Windows**：启动本机终端（Windows Terminal `wt` / PowerShell / `cmd`），通过窗口句柄 `HWND`（如 PowerShell `PrintWindow` / `CopyFromScreen` 或等效原生截屏）抓取该终端窗口。
- **macOS**：启动本机终端（Terminal / iTerm2 等），通过窗口 ID 调用 `screencapture -l <windowID>` 抓取该终端窗口。
- **Linux**：探测当前会话（Wayland / X11）与本机已安装终端（`alacritty`、`kitty`、`gnome-terminal`、`konsole`、`foot`、`xterm` 等），调用对应原生窗口截屏工具（Wayland 如合成器窗口截屏 / `grim` / `spectacle`；X11 如 `import -window <id>` / `maim -i <id>` / `scrot -u`）抓取该终端窗口。

## 窗口尺寸与防截断

- 沿用本机真实提示符与终端环境。
- 先将临时窗口调至独立/浮动，并按输出最大列宽与行数设定紧凑尺寸（约 `68～84` 列、字号 `14～18 pt`）。
- 清屏后执行真实命令，确认无折行、无顶行滚出且输出完整再截屏；结束后关闭临时窗口并恢复原窗口焦点。
