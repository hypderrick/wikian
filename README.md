# Wikian


Wikian 是一款桌面版 Obsidian 插件。它连接本机的 Codex CLI 或 Claude Code，让你在 Obsidian 里查询笔记、基于库内资料创作，并按需整理知识库。

## 安装

需要桌面版 Obsidian，以及本机已配置并可用的 Codex 或 Claude Code（任选一个）。

### 方式一：让 AI 帮你装（推荐）

在电脑上打开 Codex 或 Claude Code，将下面整段发给它。请使用本机的 Codex 或 Claude Code 对话窗口。

```text
请帮我安装 Obsidian 插件 Wikian，按下面的步骤做，每一步做完再做下一步：

1. 问我 Obsidian 知识库文件夹的完整路径（就是 Obsidian 打开的那个文件夹）。检查里面有没有 .obsidian 文件夹；没有的话停下来问我，是不是改过配置文件夹的名字。
2. 下载 https://github.com/hypderrick/wikian/releases/latest/download/Wikian.zip 和 https://github.com/hypderrick/wikian/releases/latest/download/SHA256SUMS.txt，校验 Wikian.zip 的 SHA-256 和文件里写的一致，不一致就停下来告诉我。
3. 解压到一个临时文件夹。
4. 请我完全退出 Obsidian，等我回复「已退出」再继续。
5. 目标文件夹是 <知识库>/.obsidian/plugins/wikian/，不存在就新建。只把解压出来的 main.js、manifest.json、styles.css 复制进去，覆盖同名文件。这个文件夹里的其他文件（特别是 data.json）一个都不要删、不要改。
6. 读取新的 manifest.json，告诉我装好的版本号。
7. 提醒我：重新打开 Obsidian，到「设置 → 第三方插件」关闭安全模式并启用 Wikian。
8. 删除临时文件夹。

除了 .obsidian/plugins/wikian/ 里那三个文件，不要改动知识库里的任何笔记和 Obsidian 的其他设置。
```

### 方式二：自己手动装

1. 下载 [Wikian.zip](https://github.com/hypderrick/wikian/releases/latest/download/Wikian.zip) 并解压，得到 wikian 文件夹。
2. 完全退出 Obsidian。
3. 打开知识库文件夹，进入 .obsidian/plugins/。Mac 可在访达按 Cmd+Shift+. 显示隐藏文件，Windows 可在资源管理器「查看」中勾选「隐藏的项目」。如果没有 plugins 文件夹，请新建。如果使用自定义配置目录，请用它替代 .obsidian。
4. 把整个 wikian 文件夹放进去。
5. 打开 Obsidian，在「设置 → 第三方插件」关闭安全模式并启用 Wikian。

## 更新

管理核心会自动更新。Release 说明写着「需要手动更新插件本体」时，请使用以下方式更新。

### 方式一：在 Wikian 里直接更新（推荐）

1. 打开 Wikian 侧栏的「查询&创作」，选择 Codex，把聊天权限切到「自动审批」。在 Wikian 设置里开启查询联网。
2. 发送下面的提示词。收到覆盖清单时，核对三个文件名，再回复确认。
3. 完成后把聊天权限和联网设置恢复到原来的状态。
4. 完全退出并重新打开 Obsidian，让新版生效。

```text
请帮我把 Wikian 插件更新到最新版，按步骤做，每一步做完再做下一步：

1. 你现在的工作目录就是我的知识库。读取 .obsidian/plugins/wikian/manifest.json，告诉我当前版本。找不到这个文件就停下来告诉我，不要继续。
2. 在系统临时目录（不要放在知识库里）下载 https://github.com/hypderrick/wikian/releases/latest/download/Wikian.zip 和 https://github.com/hypderrick/wikian/releases/latest/download/SHA256SUMS.txt，下载失败就停下来说明原因。校验 Wikian.zip 的 SHA-256 和文件里写的一致，不一致就停下来告诉我。
3. 解压，读取新的 manifest.json。如果版本和当前一样，告诉我已经是最新版，删除临时文件，结束。
4. 只用新的 main.js、manifest.json、styles.css 覆盖 .obsidian/plugins/wikian/ 里的同名文件。这个文件夹里的其他文件（特别是 data.json）一个都不要删、不要改。
5. 删除临时文件，告诉我「原来版本 → 新版本」，提醒我完全退出并重新打开 Obsidian 后生效。

除了这三个文件，不要改动知识库里的任何笔记和设置。
```

### 方式二：手动更新

下载并解压 [Wikian.zip](https://github.com/hypderrick/wikian/releases/latest/download/Wikian.zip)，完全退出 Obsidian。把新版的 main.js、manifest.json、styles.css 复制到知识库配置目录的 plugins/wikian/，覆盖同名文件，保留 data.json 和其他文件。然后重新打开 Obsidian。

## 功能
- **查询&创作**：在侧栏提问或创作。首次启用后即可查询、创作和切换聊天权限，无需登录 Wikian。回答的引用默认折叠在「知识库依据」。输入 `@` 可以引用库内笔记。
- **整理**：查看待整理资料，确认后再开始分批处理。
- **定稿和维护**：在侧栏处理定稿并维护知识库。

## 开通进阶功能

查询&创作免费不限次数。整理、定稿和维护需要开通，首次使用时按提示输入手机号，尚未开通时可进入开通窗口。

## 版权与使用



© 2026 何耀澎。Wikian 自有部分保留所有权利。


允许下载、安装和使用本仓库提供的 Wikian 安装包。未经权利人许可，请勿将 Wikian 自有部分二次分发、转售或作为独立产品发布。随包分发的第三方组件适用各自的许可证。


