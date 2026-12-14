# 仓库接入、数据证据与许可

[项目首页](../README.md) · [网站复用](reuse.md) · [数据生产](data.md) · [提交计划](roadmap.md)

本页记录 2026-12-14 的公开资料核对结果。样本来自指定版本的公开文本和模型元数据。尚未在游戏中执行导出，也未把第三方图片、模型、语言包或游戏代码放入 CardNH。

## 1. 仓库分工与版本基线

### 仓库交接表

| 用途 | 仓库 | 分支 | C00 核对结果 |
| --- | --- | --- | --- |
| 主项目 | [zhitian111/CardNH](https://github.com/zhitian111/CardNH) | `main` | 接入时为空仓库。设计、前端、生成器、测试与后续提交均在此维护 |
| 前端 fork | [zhitian111/100bcards](https://github.com/zhitian111/100bcards) | `main` | 保持只读，固定在 [dcc9d90d](https://github.com/zhitian111/100bcards/tree/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6) |
| 前端上游 | [eric-thy/100bcards](https://github.com/eric-thy/100bcards) | `main` | 核对时与 fork 指向[同一提交](https://github.com/eric-thy/100bcards/tree/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6)，用于追踪改动及许可 |

前端基线为 `dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6`。已比对 fork 和上游的 `README.md`、`LICENSE`、`index.html`、`original/index.html`、`multi/index.html`，五个文件的 Git 对象 ID 分别一致。C00 仅记录这些证据。后续按[复用方案](reuse.md)逐项接入，记录文件、修订、许可和本地修改。

### 数据与工具候选

| 仓库或资料 | 用途 | 首次接入建议 |
| --- | --- | --- |
| [ATM10](https://github.com/AllTheMods/ATM-10) | 首个整合包版本、任务、脚本及配置样本 | 固定提交，读取所需资料 |
| [Create](https://github.com/Creators-of-Create/Create) | 名称、标签、变体与模型分类验证 | 固定游戏与模组版本，不需要整库 fork |
| [CFPA 简体中文语言包](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package) | 对应版本的译名 | 固定修订，记录使用范围、署名和协议 |
| [Registry Dump](https://github.com/PssbleTrngle/RegistryDump) | 现代版本注册表 ID，按类型及命名空间输出 JSON | 先验证现有工具，若要增加字段再考虑 fork |
| [Pack Master](https://github.com/otectus/Pack-Master) | Forge 1.20.1 的配方、战利品、实体等导出候选 | 在 ATM9 阶段验证，不作为 ATM10 的依赖 |
| [NESQL Exporter](https://github.com/D-Cysteine/nesql-exporter) | GTNH 的 NEI 物品、矿物词典、GT5 配方与任务候选 | 进入 GTNH 阶段再评估改动 |
| [ATM9](https://github.com/AllTheMods/ATM-9) 和 [GTNH](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack) | 跨版本回归与老版本适配 | 按后续工作需要读取 |

现阶段无需额外 fork 数据或导出工具仓库。若后续需要长期维护工具补丁，再在对应的工具 fork 中提交改动，在 CardNH 记录所用版本。

## 2. ATM10 与 Create 静态样本

- ATM10 固定在 [ede11733](https://github.com/AllTheMods/ATM-10/tree/ede117332efda67784d59557e2dde71a8af819ba)。[清单](https://github.com/AllTheMods/ATM-10/blob/ede117332efda67784d59557e2dde71a8af819ba/config/crash_assistant/modlist.json)记录了 Minecraft 1.21.1 对应的 Create 6.0.10。该清单有 497 条记录，去重并排除空值后有 491 个非空模组 ID，含加载器等非收藏内容。两者都不能直接作为整合包解锁分母。
- Create 固定在 [mc1.21.1-6.0.10](https://github.com/Creators-of-Create/Create/tree/mc1.21.1-6.0.10)。[中文语言表](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/resources/assets/create/lang/zh_cn.json)包含 3,619 个键。仅匹配 `block.create.<名称>`、`item.create.<名称>`、`entity.create.<名称>` 三段基础键，分别有 643、99、9 个。实体中有坐垫、包裹和投射物，实体数不能当成生物数。

### 复核机械动力任务章节

输入为 [ATM10 机械动力任务章节](https://github.com/AllTheMods/ATM-10/blob/ede117332efda67784d59557e2dde71a8af819ba/config/ftbquests/quests/chapters/create.snbt)。这里统计全章引用，包含展示图标和奖励。正式导入需要区分任务目标、奖励、占位和实际可得物品。

| 步骤 | 本步变化 | 累计 |
| --- | ---: | ---: |
| 取全章 `id` 字段中的不同 `create:*` 引用 | 96 | 96 |
| 展开过滤器中显式可选的物品，补上两种活塞 | +2 | 98 |
| 展开 4 个标签，共 65 个条目，其中 3 个已经计入 | +62 | 160 |
| 试行下述变体合并，把 65 个条目归为 8 组，另保留 95 个候选 | −57 | 103 |

4 份标签分别为[座椅 16 种](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/generated/resources/data/create/tags/item/seats.json)、[邮箱 16 种](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/generated/resources/data/create/tags/item/postboxes.json)、[包裹 14 种](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/generated/resources/data/create/tags/item/packages.json)、[桌布 19 种](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/generated/resources/data/create/tags/item/table_cloths.json)。合并建议为座椅 1 组、邮箱 1 组、普通与稀有包裹 2 组、染色桌布和 3 类特殊材质桌布共 4 组。

最初 96 个 ID 中有 94 个可直接匹配中英文名。另两个不同尺寸的纸壳包裹共享翻译键，见 [PackageItem 的命名逻辑](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/logistics/box/PackageItem.java)。**103 是这组规则下的候选数**，不能代表模组全部卡牌或最终通过审核的数量。

### 特色物品与翻译

[ATM10 星之祭坛配方](https://github.com/AllTheMods/ATM-10/blob/ede117332efda67784d59557e2dde71a8af819ba/kubejs/server_scripts/modpack/runic_multis/recipes/star_altar.js)既引用 `allthetweaks:atm_star`，也引用 `kubejs:atm_star_shard_1` 等脚本条目。[ATM9 配方](https://github.com/AllTheMods/ATM-9/blob/main/kubejs/server_scripts/modpack/atm_star.js)也引用同一颗星，合成方式有差异。导入时要分别验证注册来源、配方、版本和限定入口。

在 [ATM 之星任务章节](https://github.com/AllTheMods/ATM-10/blob/ede117332efda67784d59557e2dde71a8af819ba/config/ftbquests/quests/chapters/chapter_2_the_star.snbt)中抽查了 All The Tweaks 的 13 个及 Allthemodium 的 11 个不同 ID。按物品或方块翻译键，在 CFPA 的 [All The Tweaks](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/tree/1f2d3559b9862dd9b896b40473b09ee0b12a9849/projects/assets/all-the-tweaks/1.21/allthetweaks/lang) 和 [Allthemodium](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/tree/1f2d3559b9862dd9b896b40473b09ee0b12a9849/projects/assets/allthemodium/1.21/allthemodium/lang) 两份 1.21 语言目录里，24 个都有中英文匹配。其他模组仍需独立统计。

### 模型结构抽查

追踪 15 个 Create 物品模型的父级声明，按依赖的展示方式分组。

| 类别 | 数量 | 样本 ID 末段 |
| --- | ---: | --- |
| [平面物品](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/generated/resources/assets/create/models/item/precision_mechanism.json) | 4 | precision_mechanism、andesite_alloy、super_glue、goggles |
| [常规方块或组合几何](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/resources/assets/create/models/block/mechanical_arm/item.json) | 9 | shaft、gearbox、cogwheel、mechanical_arm、brass_casing、red_seat、package_frogport、wrench、steam_engine |
| [OBJ 加载器](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/resources/assets/create/models/block/water_wheel/item.json) | 2 | water_wheel、large_water_wheel |

上述分类只验证了元数据。渲染还要处理父级、纹理坐标、展示角度、特殊加载器和缺失资源。可参考 [NeoForge 模型文档](https://docs.neoforged.net/docs/1.21.1/resources/client/models/)、[自定义渲染路径](https://docs.neoforged.net/docs/1.21.1/resources/client/models/bakedmodel/)和 [Three.js 多场景渲染](https://threejs.org/manual/pages/multiple-scenes.html)。

## 3. 关系和内容来源

- [MC 百科的模组关系说明](https://bbs.mcmod.cn/thread-2771-1-1.html)区分前置、拓展和联动。[机械动力](https://www.mcmod.cn/class/2021.html)及[汽鸣铁道](https://www.mcmod.cn/class/8230.html)可用于检验关系方向。尚未确认星图有可供本项目批量复用的官方导出接口。
- [Modrinth 版本接口](https://docs.modrinth.com/api/operations/getversion/)可以补充版本依赖。必需、可选、冲突和内嵌信息只能提供线索，附属归属还要结合作者说明和实际内容。
- 抽卡网站的来源、可复用改动、授权范围及文件定位见[网站复用方案](reuse.md)。

## 4. 公开发布时如何分开处理

| 类别 | 处理方式 |
| --- | --- |
| CardNH 自主代码 | 拟采用 MIT。确定权利人和实际代码来源后再加入对应许可文件 |
| 复用的前端代码 | 引入时保留适用许可、版权和署名。记录上游、提交、文件及本地更改，检查内嵌字体、图片和数据，避免把第三方内容归到 CardNH 的许可下 |
| 自制文案、图标、示例数据 | 记录作者、适用许可和可用范围，保证示例能够随仓库独立发布 |
| CFPA 译名 | 按[项目授权说明](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/blob/1f2d3559b9862dd9b896b40473b09ee0b12a9849/README.md)及 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)署名、链接、标明改动、非商用，改编内容以相同协议共享。与自主代码分开存放和标注 |
| MC 百科 | [页面页脚](https://www.mcmod.cn/class/8230.html)说明开放公共编辑内容除另有声明外使用 BY-NC-SA 3.0。使用关系线索时保留来源，不据此推定站内图片、星图数据或第三方作品均已授权 |
| 模组模型、纹理、音效与文字 | 逐版本核对授权。以 [Create 6.0.10 许可](https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/LICENSE.md)为例，指定资源目录保留所有权利，其余部分适用 MIT。未确认可用的文件采用原创替代或占位 |
| 导出工具 | 单独记录工具版本与许可。[Registry Dump 项目页](https://modrinth.com/mod/registry-dump)与[仓库许可文件](https://github.com/PssbleTrngle/RegistryDump/blob/main/1.21.x/LICENSE.md)的标注有差异。若要修改或再发布，先核对实际版本。工具的许可不能代替被导出内容的授权 |
| 品牌与网站 | 以 CardNH 为主标题。依据 [Minecraft 使用指南](https://www.minecraft.net/zh-hans/usage-guidelines)核对品牌、素材、非官方声明、维护者和联系方式。免费分享给朋友也要区分允许展示和允许再分发的范围 |

建议为每份第三方内容记录作者、原始 URL、版本或哈希、许可链接、变更说明及允许分发的渠道。发布时从这些记录生成署名页与资源清单，分别检查公开 Git 仓库、静态站点和分享图。不要把整合包、原始 JAR、未授权的资源目录、个人存档或本机绝对路径打入发布物。
