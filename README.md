# SuperTeam · 汉末废柴堆

说一句话，召唤你的专属梦之队。

SuperTeam 是一套运行在 WorkBuddy 上的「点子快速落地」角色工具集：以汉末三国人物为角色内核，用连接主义的方式组织团队、插件、画布与向导。免费、开源、零部署，文件就在项目目录里，开箱即用。

## 三份使用手册

本仓库按「父项目 + 两个二级项目」组织，每份手册都可独立作为知识库交给 AI 阅读。

| 手册 | 定位 | 一句话 |
| :--- | :--- | :--- |
| [超级团队使用手册](SuperTeam/README.md) | 父项目主手册、索引与知识库 | 82 位三国人物、五层架构、三层操作、向导与套件全索引 |
| [超级学堂（SuperLore）使用手册](SuperTeam/SuperLore/README.md) | 二级项目：教学范式 | 罗辑斩万象拆课 → 七种方式跨会话执行 → 云开天自明出画像 |
| [超级现场（SuperLive）使用手册](SuperTeam/SuperLive/README.md) | 二级项目：互动剧情范式 | 搭台看大戏产剧情包 → 七星锦囊铺配包校验 → 铜雀老戏台播放 |

## 核心概念

- **连接主义，不是符号主义**：角色不是冰冷的 NPC，各有性格、关系与惯用语；任务由团队按八阶段协作推进，每完成一个阶段停下来等你审核，成果先给你看，你说「保存」才写成文件。
- **五层架构**：向导层（`wizards/`）编排流程 → 插件层（`plugins/`）执行具体功能、画布层（`canvas/`）操作数据 → 人设层（`characters/`）与职责层（`roles/`）定义角色 → 核心层（`prompt.md`）定义运行规则。插件与画布通过标准 JSON 互通。
- **三层操作**：基本场景（和团队对话，`@某人` / `@部门名` / `@所有人`）、应用场景（按需加载插件与画布）、定制场景（自己造人设、插件、画布）。
- **单一入口 Skill**：`superteam` 负责核心团队、全部规则与两个二级项目的自动分流；不需要切换 Skill，说出需求，团队会自己读取对应手册并分流。

## 目录导览

```
.
├── README.md                  <- 本文件：仓库门牌与总入口
├── LICENSE                    <- CC BY-NC-SA 4.0 全文（与 SuperTeam/LICENSE 一致）
├── .workbuddy/skills/         <- 唯一入口 Skill：superteam
└── SuperTeam/                 <- 父项目本体
    ├── README.md              <- 主手册（详见上方链接）
    ├── NOTICE                 <- 设计资产声明
    ├── LICENSE                <- 许可证原件
    ├── THIRD-PARTY-LICENSES.md
    ├── prompt.md              <- 核心层：团队架构与运行规则
    ├── characters/            <- 人设层：13 个分部门文件，共 82 位三国人物
    ├── roles/                 <- 职责层：各部门职责提示词
    ├── refs/                  <- 数据层：呈现样式、群聊样式、模式数据、验收细则
    ├── wizards/               <- 向导层：5 个流程编排向导
    ├── plugins/               <- 插件层
    ├── canvas/                <- 画布层
    ├── SuperLore/             <- 二级项目：超级学堂
    └── SuperLive/             <- 二级项目：超级现场
```

## 快速上手

1. 在 WorkBuddy 中打开本仓库，开一个新对话（新装 Skill 需新对话才会被识别）。
2. 说「启动」或 `超级团队，@荀彧 你好`，CEO 荀彧会按人设打招呼并展示团队名单。
3. 直接说需求，团队会自己判断加载哪个插件、画布或向导；也可以直接点名使用。

完整操作、5 个向导清单与套件索引见 [超级团队使用手册](SuperTeam/README.md)。不想逐字读？把对应手册交给 WorkBuddy，让团队直接按手册回答。

## 许可与声明

- **文本与代码**：采用 [CC BY-NC-SA 4.0 国际许可协议](LICENSE)（署名、非商业、相同方式共享）。
- **设计资产**：系统设计方案、架构逻辑、方法论等由 [NOTICE](SuperTeam/NOTICE) 单独管理，不纳入上述 CC 授权；二级项目另有各自声明。
- **第三方组件**：见 [THIRD-PARTY-LICENSES.md](SuperTeam/THIRD-PARTY-LICENSES.md)。

| 项目 | 许可证 | NOTICE |
| :--- | :--- | :--- |
| 超级团队（父项目） | [LICENSE](SuperTeam/LICENSE) | [NOTICE](SuperTeam/NOTICE) |
| 超级学堂 SuperLore | [LICENSE](SuperTeam/SuperLore/LICENSE) | [NOTICE](SuperTeam/SuperLore/NOTICE) |
| 超级现场 SuperLive | [LICENSE](SuperTeam/SuperLive/LICENSE) | [NOTICE](SuperTeam/SuperLive/NOTICE) |

非商业使用无需授权，欢迎分享；商业使用请先联系 NOTICE 中的授权邮箱。
