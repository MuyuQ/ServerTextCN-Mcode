# ServerTextCN_Mcode · 服务器文本汉化

在 WoW 3.3.5a 里把已收录的 NPC 问候、对话菜单、训练师文字，以及部分战场、系统和首领公告显示为中文。插件只用本地词典，不调用网络翻译或 AI，也不上传记录。

[下载源码 ZIP](https://github.com/MuyuQ/ServerTextCN-Mcode/archive/refs/heads/main.zip) · [使用与补译指南](docs/USAGE.md) · [更新记录](CHANGELOG.md) · [反馈问题](https://github.com/MuyuQ/ServerTextCN-Mcode/issues)

## 装好后，先找一个 NPC 试试

1. 完全退出游戏，备份旧插件和要保留的账号记录。解压后找到**直接含有** `ServerTextCN_Mcode.toc` 的文件夹，确保它叫 `ServerTextCN_Mcode`，放到 `Interface/AddOns/` 下。不要多套一层仓库目录。
2. 把旧的 `Mcode_ServerTextCN`、`Mcode_BGTextCN` 备份到 `AddOns` 外，再重新启动游戏，启用插件。若旧战场插件仍在运行，公告翻译会暂停，但窗口仍能使用。
3. 输入 **`/stcn`**。打开“窗口汉化”，检查功能和收集开关。与 NPC 对话，逐层点开菜单。已经收录的句子会显示中文，不能确定的保留原文。

| 遇到的情况 | 在哪里找 |
|---|---|
| 有一句英文没翻 | “未汉化记录”里选中它，点“复制反馈” |
| 中文意思不对 | “查看汉化记录”里对照原文和译文，注明哪里不对 |
| 战场、系统或首领公告 | 切到“战场播报与屏幕公告”页，核对对应来源 |
| 完整任务正文、物品提示、头顶姓名、玩家聊天 | 不在通用处理范围内。请保留截图，不要仅凭没有记录就判断插件没装好 |

`/stcn on` 和 `/stcn off` 同时启停两种汉化，保留各自收集设置。`/stcn dump` 查看记录摘要及词典版本；`/stcn debug` 只在排查窗口匹配问题时使用。

## 版本与补译

以 [TOC](ServerTextCN_Mcode.toc) 查看插件发布版本。当前 TOC 是 **3.7.25**，`Core.lua` 的版本常量与之相同。20261209 发布的 3.7.24 中，`Core.lua` 的版本常量是 **3.7.3**；使用那一版时两处数字不同，不一定是装错了。报告问题时请附上 TOC、窗口词典和公告词典版本，以及原文、位置和重现步骤。先删去不便公开的玩家信息。

窗口问候和菜单在 `ServerTextCN_Mcode_Data.lua`，公告规则在 `AnnouncementRules.lua`。这两份可以分别更新，不能用插件版本代替词典版本。当前不靠模糊相似度直接套用译文，也不执行玩家存档中的翻译规则。准备样本、核对变量、更新版本和退回备份的具体方法见[使用与补译指南](docs/USAGE.md)。

作者：**Mcode**。感谢提供原文、截图和误译反馈的玩家。
