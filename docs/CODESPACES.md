# 在 GitHub Codespaces 里部署（云端运行）

不用在本地装 Python，浏览器里就能把三体监工台跑起来。本仓库的 `.devcontainer/devcontainer.json` 已配好：建 Codespace 时自动初始化工作区，启动容器时自动以演示模式拉起 8765 端口并转发。

## 三步

1. 打开 <https://github.com/andrewbaird3259-boop/TriBody-Agents> → 绿色 **Code** → **Codespaces** 标签 → **Create codespace on main**。
2. 等待首次构建（约 1–2 分钟）。完成后终端会自动出现 `TriBody Cockpit [DEMO] listening on http://0.0.0.0:8765`。
3. 底部 **端口 / Ports** 面板里找到 `8765 · TriBody 监工台`，点地球图标或在浏览器中打开；编辑器也会弹一次「在浏览器中打开」提示。

地址后缀：

- `/` 三体监工台
- `/orbit` 全屏 3D 星盘
- `/widget` 独立小窗

## 切到实盘模式

演示模式的数据是合成的。要接真实遥测（CLI 写入额度、会话、派单事件），在终端停掉演示进程后重启：

```bash
pkill -f "tribody serve"
bash scripts/start.sh --host 0.0.0.0 --port 8765
```

然后按 README「第一个可验证起步任务」写入额度与派单事件。

## 额度提醒

个人账号每月有 120 core-hours 的 Codespaces 免费额度（2 核机器约等于每月 60 小时）。不用时在 <https://github.com/codespaces> 里 **Stop** 或删除 Codespace，停机不计费，只有存储会计入配额。

## 边界说明

Codespaces 里的容器不是你的本机，看不到本机 Codex / Claude / Gemini CLI 的会话与额度。云端适合看界面、试交互、演示；真实监工仍建议在自己电脑上跑（`scripts/setup.cmd` → `scripts/start-demo.cmd`）。
