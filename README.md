# obsidian-git-zh

Obsidian 插件 [obsidian-git](https://github.com/Vinzent03/obsidian-git) 的**选项设置界面简体中文汉化补丁**。

- **当前适配上游版本**：`obsidian-git v2.44.0`
- **当前发布版本**：`v2.44.0-zh.1`
- **修改范围**：仅汉化插件选项设置界面中的用户可见文案（共 248 处），不修改任何配置键名（`data.json`）、插件功能逻辑、命令行为或网络请求。

---

## 汉化覆盖范围

覆盖 `obsidian-git` 设置界面的全部页面、分组、选项、下拉菜单、按钮、输入占位符与校验提示：

- **自动（Automatic）**：定时提交/推送/拉取间隔、停止编辑后自动执行、Glob 规则等
- **提交（Commit）**：手动/自动提交信息、占位符（`{{date}}` / `{{hostname}}` / `{{numFiles}}` / `{{files}}`）、提交脚本与预览
- **同步（Sync）**：拉取与合并策略、变基自动贮藏、冲突策略、提交并同步行为
- **编辑器（Editor）**：合并冲突解决显示位置、变更块（Hunk）管理、**行作者信息（Line author information）**完整子页面
- **视图（Views）**：源代码管理视图、差异视图、历史视图
- **界面（Interface）**：信息/错误通知、状态栏、文件菜单集成
- **身份（Identity）**：Git 服务器认证信息、仓库作者名称与邮箱
- **高级（Advanced）**：子模块更新、仓库范围限制、超时、自定义 Git 路径与环境变量、仓库目录、设备禁用
- **调试与支持（Debugging & Support）**：调试信息复制、控制台快捷键提示、赞助链接

---

## 使用方法

> 请先确认你在 Obsidian 中安装的 **Git (`obsidian-git`)** 插件版本与本仓库 Release 标注的版本一致（当前为 **`v2.44.0`**）。跨版本直接替换可能导致兼容性问题。

### 1. 下载汉化文件

前往本仓库的 [Releases](../../releases) 页面，下载对应版本的 `main.js` 文件（也可直接获取本仓库根目录的 `main.js`）。

### 2. 找到本地插件目录

进入你的 Obsidian 笔记库（Vault）目录下的插件文件夹：

- **macOS / Linux**：`<你的笔记库路径>/.obsidian/plugins/obsidian-git/`
- **Windows**：`<你的笔记库路径>\.obsidian\plugins\obsidian-git\`

> 提示：`.obsidian` 为隐藏文件夹。在 macOS 访达中可按 `Cmd + Shift + .` 显示隐藏文件；在 Windows 文件资源管理器中可勾选“查看 → 显示 → 隐藏的项目”。

### 3. 备份并替换 `main.js`

1. 将插件目录中原有的 `main.js` 重命名备份为 `main.js.bak`。
2. 将下载的汉化版 `main.js` 复制到该目录中，保持文件名为 `main.js`。

### 4. 重新加载插件

- **方法一**：完全退出并重新启动 Obsidian。
- **方法二**：打开 Obsidian `设置 → 第三方插件`，关闭 **Git** 插件开关后再重新打开。

完成后，进入 **Git** 插件设置页面即可看到简体中文界面。

---

## 恢复原版

如需恢复官方英文版界面，只需删除汉化后的 `main.js`，并将此前备份的 `main.js.bak` 重命名回 `main.js`，随后重启 Obsidian 或重新启用插件即可（也可直接在 Obsidian 插件市场重新安装官方版）。

---

## 文件校验

当前版本 `v2.44.0-zh.1` 对应的 `main.js` SHA-256 校验值：

```text
aa6359219357ddb163ebddd0c4a992cc8ca5d2f2732f1816cbb2b7e7b8502016  main.js
```

验证命令示例：

```bash
# macOS / Linux
shasum -a 256 main.js

# Windows (PowerShell)
Get-FileHash .\main.js -Algorithm SHA256
```

---

## 注意事项

- 在 Obsidian 中通过插件市场**升级 `obsidian-git`** 会自动覆盖 `main.js`，从而恢复官方英文界面；请等待适配新版本的汉化 Release 后再替换。
- 本仓库仅分发汉化后的设置界面产物文件 `main.js` 与使用说明，不包含任何个人配置（`data.json`）。

---

## 致谢与许可

- 原版插件：[vinzent03/obsidian-git](https://github.com/Vinzent03/obsidian-git)（MIT License）。
- 本项目仅对其构建产物中的设置界面文本进行简体中文本地化，原项目版权及开源协议归原作者所有。
