# 碧琪 (Pinkie Pie) — Codex & 豆包 & Claude Desktop Pet 🎈🧁

基于碧琪（Pinkie Pie）形象制作的动态桌宠，同时兼容 **OpenAI Codex Desktop Pet (v2)**、**豆包桌宠（PetAgent / 通用动图）** 与 **Claude 桌宠**。

![Pinkie Pie Preview](preview_hero.png)

## 安装方法

### 1. OpenAI Codex 桌面端（Codex Pets v2）
将仓库根目录的 `pet.json` 和 `spritesheet.webp` 复制到 Codex 桌宠目录即可（不会影响任何现有记忆、Skill 或配置）：

```powershell
# Windows
mkdir "$env:USERPROFILE\.codex\pets\pinkie-pie" -Force
Copy-Item pet.json, spritesheet.webp "$env:USERPROFILE\.codex\pets\pinkie-pie\"
```
```bash
# macOS / Linux
mkdir -p ~/.codex/pets/pinkie-pie
cp pet.json spritesheet.webp ~/.codex/pets/pinkie-pie/
```
在 Codex 桌面端中输入 `/pet` → **Settings → Appearance → Pets → Refresh**（或托盘彻底退出重开）选择 **「碧琪 (Pinkie Pie)」**。

### 2. 豆包桌宠（`doubao-pet/`）
- **PetAgent (`CianLaw/pet-agent`)**：将 [`doubao-pet/pet-agent/pinkie-pie/`](doubao-pet/pet-agent/pinkie-pie/) 复制到 PetAgent 的 `assets/skin/`，点击 **刷新列表** 切换（支持自动眨眼）。
- **通用豆包 / Python / Electron 桌宠**：直接使用 [`doubao-pet/animations/`](doubao-pet/animations/) 中的透明 `pet.png` 和 9 套状态 `.gif`。

### 3. Claude 桌宠（`claude/`）
直接使用 [`claude/`](claude/) 下的透明 `pet.png`、`spritesheet.webp` 及常用状态 `.gif`。

## 完整动作帧预览
![Full Spritesheet Preview](preview_sheet.png)
