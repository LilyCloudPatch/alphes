# alphes：LilyPatch 立绘源仓

各作 `package.json` 记录本仓可构建的版本、目标、最低适配器与图片清单。集成频道已收录的游戏及版本另见 [plugins 目录](https://github.com/LilyCloudPatch/plugins/blob/main/plugins.json)。

| 目标版本 | alphes 版本 | 图片资源 |
|---|---|---:|
| [TH07 1.00b](th07/package.json) | 0.2.1 | 31 |
| [TH08 1.00d](th08/package.json) | 0.1.0 | 157 |
| [TH09 1.50a](th09/package.json) | 0.1.0 | 625 |
| [TH095 1.02a](th095/package.json) | 0.1.0 | 20 |
| [TH14 1.00b](th14/package.json) | 0.3.0 | 100 |
| [TH15 1.00b](th15/package.json) | 0.2.0 | 100 |

TH07 1.00b 的 31 个位置包括 28 张 BGRA／RGB565 PNG 和三张 baseline JPEG。选机图保留底图武器文字；其余 BGRA 与 RGB565 经已核准的原生槽位合成。源包的最低绑定为 0.1.28，具体版本见[TH07 清单](th07/package.json)。

TH08 已导入156张上游PNG对应的157张完整PNG，覆盖168个原纹理位置及1张独立标题图。
幽幽子普通／符卡容器的同名图合成范围不同，因此符卡使用独立完整图片。
保留上游设计所需的画布与裁片；全部完整原生像素已离线回读核对。
独立标题的原生同步／异步加载及完整立绘、249裁片、108处有限位置／移动变化已离线验证。
适配器保留原ANM字节及控制流；四作本地游戏验收范围见下方记录。
th08/package.json锁定图片，正常建包只读取本仓；适配器固定映射不在本仓交付。

本仓维护经审核的游戏内立绘 PNG 与逐项锁，不是 plugins 集成发布仓。
艺术由 Dairi 创作，上游打包维护者 DTM9025；不得将素材署名为 LilyPatch 创作。
TH07、TH08、TH09、TH095 的上游补丁另署名 SuperChrim。
TH14/TH15 已有发布记录保持历史范围。2026-10-15 用户确认 TH15 功能正常及 Steam 首次中文
分辨率框通过；正式候选完成签名、资源 guard 与自动回归后发布。

TH15 从 DTM9025/DTM commit `6d2e44fb6d6bfd9dcced2b5f8ab9b358e6547530`
的 alphes/th15 导入。100 张 PNG 绑定 th15_100b 原像素哈希、长度、尺寸与位置；
Extra 复用第三/六关的 12 个纹理槽，共 112 次原上传。该历史发布版本采用身体右下锚定裁切、表情配准，以及 cut-in / 选人图等比适配。原全不透明槽进行 alpha
合成，其他槽整体覆盖；PNG 半透明边缘保留，不发布上游 ANM 或 MSG 脚本。

`face/enemy6/face06bs2.png` 与 `face/enemy6/face06lo.png` 在原版没有同名纹理，
登记为排除项。上游另行修改 ANM/MSG 来实现的额外姿态不属于当前像素替换能力。
TH15 声明为 th15/package.json；正常构建只读取本仓，不直接读取 DTM 镜像。
当前新引擎原尺寸导入入口为 LilyPatch/content/tools/new_engine_alphes.py；通用签名组装入口为 LilyPatch/content/tools/package_source.py，DB 与测试证据只在
LilyPatch/build/th15/alphes-review；私钥不进入本仓。

素材使用依据沿用项目所有者提供并审核的 Dairi 素材利用規約，原文归档于
LilyPatch/content/upstream-sync/dairi-usage-terms.ja.txt。该依据用于已审核的游戏内
立绘替换包，不授权将素材单独作为自由素材集再分发。发布须保留 Dairi / DTM9025
署名；TH14 与 TH15 分别实测，发布物不得包括游戏原始档案或上游可执行代码。

六作均以 `<game-id>/package.json` 声明资源、guard、目标及依赖/冲突。格式为通用 `lilypatch.package-source.v1`，其他插件也可使用同一构建器。正常建包仅需package.json与其声明的图片。原导入/派生审核记录维护在LilyPatch/content/<game>/packages/alphes，不保留在本源仓，也不作为正常建包依赖。

2026-10-28 本地原尺寸候选：TH14 0.3.0、TH15 0.2.0，内容版本 2026.1028.1，均要求 LilyPatch 0.1.3。
两作各 100 张完整 PNG 保留上游原设计所需画布，由自研适配器承接纹理、裁片、位置/移动和必要绘制层。
TH14 覆盖 130 个原位置，TH15 覆盖 112 个原位置；原像素 guard 和精确目标保持。
随后用户已确认 TH07/TH08/TH14/TH15 本地候选通过游戏内验收；未另报的逐图、路线与组合不推定覆盖。
TH08 另报启动器切页问题，由 LilyPatch 独立处理。该批次的本地验收与集成发布分别记录；缺槽的两个 TH15 额外姿态仍不在范围内。
