# 工作记录（workbuddy）

与 `cheatengine-mcp-bridge-main/.workbuddy/memory/` 同一套约定，本仓库只记**发布侧**的事。

## 目录

- `memory/YYYY-MM-DD.md`　按天一个文件，一天内有新工作时**追加**小节，不新开文件。
- `tmp/`　临时脚本/中间产物，可随时清空（不进版本库）。

## 写什么

每次动这个仓库（加游戏、换 exe 版本、改 README 索引、打 tag）都要留记录，内容按事实写：

1. `## 主题` 一行讲清这次干了什么、结论是什么。
2. **入仓清单**：文件路径 + 字节数（`git ls-tree -r -l HEAD -- <dir>` 的实测值），别写「大概 30MB」。
3. **提交与推送**：commit hash、tag 名、`git ls-remote` 核对到的远端 ref。
4. **宣称口径**：README 里怎么写版本/功能的，以及**没宣称什么**（例如某个组件尚未实机验证）。
5. **踩坑**：可复现的失败与绕法，一行一条。

## 不写什么

- 不写开发过程（dump/偏移/hook 细节）→ 那些留在 `cheatengine-mcp-bridge-main` 的 `.workbuddy/memory/` 与各游戏 `DEV.md`。
- 不写没有实测依据的结论；不确定就写「待验证」。
- 不把 todo 当记录，写完就该有结论。
