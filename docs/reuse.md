# 抽卡网站的复用方案

[项目首页](../README.md) · [仓库交接](sources.md) · [客户端](client.md) · [提交计划](roadmap.md)

**优先沿用现有前端。** 第一次验证只做一件事，给已有的开包界面接上一包 CardNH 测试卡，看看能否完成揭晓、跳过、查看图鉴。能保留的页面继续用。先把这条路径跑通，再决定是否需要引入新框架。

## 已选基线与来源

CardNH 在自己的主仓库开发，首个复用目标来自 [zhitian111/100bcards 的连抽版](https://github.com/zhitian111/100bcards/blob/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6/multi/index.html#L13125-L13197)。该 fork 与上游的版本核对结果见[仓库交接表](sources.md)。C00 只做静态核对，C01 开始验证界面能否独立运行。

| 来源 | 已核对的事实 | 接入方式 |
| --- | --- | --- |
| [《四万分之一》原站](https://ani.linxy.dev/) | 首页可见开包、图鉴、奖杯和市场。暂未确认由原作者发布且许可公开修改、再分发的源码仓库 | 用作玩法参考。若日后取得适用授权的源码，再评估可复用的页面 |
| [BInBilibili/hvv-ACGN100b](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/README.md) | 维护者称其为离线镜像，自行改过卡池和部分玩法。[镜像中的说明](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/game.js#L5338-L5345)将玩法来源指向 eric-thy/100bcards | 与需求最接近，可用于核对模块和交互。尚未找到覆盖原站及镜像改动的代码许可，暂不把整份镜像并入公开项目 |
| [eric-thy/100bcards](https://github.com/eric-thy/100bcards/blob/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6/README.md#L46-L57) | 另一个以历史人物为主题的改版。仓库标明代码采用 [MIT](https://github.com/eric-thy/100bcards/blob/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6/LICENSE)，排除了游戏内容和卡面。[维护者回复](https://github.com/eric-thy/100bcards/issues/6#issuecomment-7438406889)说明自己只对改版负责 | 现有公开资料下，优先核对并复用能分离、授权明确的改版代码。保留版权与许可声明，单独核实继承自更早网站的部分 |

[GitHub 的许可说明](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)区分了公开仓库的查看、fork 与修改再分发权限。CardNH 按模块引入可复用的改动，保留相应声明。原项目的整页文件包含人物数据、文案与内嵌资源，不直接作为 CardNH 的发布页。

## 先试哪几处

在同一提交下，对照 `index.html`、`original/index.html` 和 `multi/index.html` 定位新增交互。以下候选尚未导入或运行。提交记录帮助确定改动来源，实际引入时还要核对依赖和许可范围。

| 可追溯的改动 | 尽量保留 | CardNH 要改什么 |
| --- | --- | --- |
| [新增连抽版](https://github.com/eric-thy/100bcards/commit/3deb859eaaba197ac7350568a740da050f0bc141)及[结果滚动修正](https://github.com/eric-thy/100bcards/commit/b588516f89a0238bf0d4d1652c23e920340cb891) | 连抽开关、可开数量提示、结果列表与滚动 | [连抽入口](https://github.com/eric-thy/100bcards/blob/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6/multi/index.html#L13125-L13197)同时执行抽取、收集、奖杯和扣包。保留操作与展示，把这些状态变更交给同一次 CardNH 结算 |
| [新增存档导入与导出](https://github.com/eric-thy/100bcards/commit/79e641b3506324e6e2466c0b232a4a13833be095) | 存档弹窗、选文件、复制与下载操作 | 在[存档入口](https://github.com/eric-thy/100bcards/blob/dcc9d90d2bb01b4dfe5d1623679dbcaeba1ffac6/multi/index.html#L14110-L14160)改接 CardNH 存档格式，使用独立存储空间，拒绝误导入其他游戏的存档 |
| [说明和存档弹窗的本地化](https://github.com/eric-thy/100bcards/commit/f82b4c01fecb50ba548cc8de2b56216319937e6b) | 界面切换语言时更新弹窗的处理 | 接入中英文界面词条，物品译名从模组数据加载。人物文案、头像、旧品牌和原站请求都不随项目发布 |

## 《四万分之一》的交互参考

下表以镜像的 `2338a233` 为定位样本。原站与镜像有差异，这些文件不能视作已选 fork 的组成部分。这里只记录交互与规则的差别，待有明确授权后再评估代码复用。

| 模块 | 优先复用 | 需要适配的边界 |
| --- | --- | --- |
| [开包与结果展示](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/game.js#L3286-L3355) | 揭晓顺序、跳过、再开、结果汇总 | 界面接收已经保存的结果。重播、断网和补图都不能再次扣包 |
| [图鉴](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/game.js#L2760-L2808)和[市场](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/game.js#L3919-L3950) | 分类浏览、筛选、搜索、货架及领取交互 | 作品对应模组，系列、主题和整合包通过成员关系叠加。商店增加解锁条件和预下载 |
| [卡池](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/anime-pool.js#L141-L178)与[稀有度](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/anime-economy.js#L50-L83) | 索引构建和权重选择中适用的部分 | 原有普通抽法在档内直接选卡。改为先抽档、再等概率抽模组、最后在模组内抽卡。移除跨包回退 |
| [卡面](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/anime-face.js#L65-L134)和[启动加载](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/anime-boot.js#L8-L20) | 占位、可见时加载、详情入口 | 接入六维评分、卡牌资源依赖与浏览器渲染。首页只加载轻量索引 |
| [奖杯](https://github.com/BInBilibili/hvv-ACGN100b/blob/2338a233afc1ba83ba46b05b3d2126d4d4b07d16/js/anime-trophy.js#L92-L129) | 目标进度和领奖反馈 | 将角色统计换成模组发现、变体、整合包和毕业条件，停用原主题专属奖励 |

**一次验收同时检查复用和玩法。** 用同档分别含 200 张和 1 张卡的两个模组开包，验证两者各占一半。再让同一份已结算结果分别走逐张揭晓、跳过和断网重试，检查收藏和库存只更新一次。最后确认网页不再请求原站数据、写入原站存档或包含旧素材。每处保留的代码记录上游修订、来源文件、许可与本地改动。
