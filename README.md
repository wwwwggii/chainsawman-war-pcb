# CHAINSAW MAN // CH.98 WAR — 双面 PCB 艺术纪念卡

<div align="center">

![PCB Showcase](assets/pcb-showcase.png)

**《链锯人》（Chainsaw Man）第二部第一话「第一話 戦争、襲来」主题双面 PCB 艺术板**  
**96.0 × 72.0 mm · 2-Layer FR-4 · 哑黑阻焊 × 白丝印 × ENIG 沉金 · 预留 `NFC1`–`NFC6` 扩展焊盘**

[![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro%20v4.1.126-1e88e5?style=flat-square)](hardware/ProDoc_PCB3_4_CLEAN_2026-12-05.epro2)
[![Gerber](https://img.shields.io/badge/Gerber-Ready%20to%20Order-2e7d32?style=flat-square)](gerber/2331.zip)
[![Process](https://img.shields.io/badge/Finish-Matte%20Black%20%2B%20ENIG-d4af37?style=flat-square)](#打样推荐参数)
[![Size](https://img.shields.io/badge/Board-96.0%20%C3%97%2072.0%20mm-546e7a?style=flat-square)](#机械尺寸与焊盘说明)

</div>

---

## ✨ 设计亮点

- **正面（Top）· 黑白漫画丝印（零露金）**：  
  还原《链锯人》第二部开篇（第 98 话）三鹰朝 / 战争恶魔「夜」名场面。顶层无铜箔走线与阻焊开窗，纯以**白色丝印油墨**与**哑光黑阻焊底色**构成高反差黑白漫画质感，避免露铜反光干扰画面。
- **背面（Bottom）· 哑黑沉金 × 波奇塔**：  
  采用**哑黑阻焊 + ENIG 沉金 + 白色丝印**三色层次设计：
  - 左/中下方为「**第一話 戦争、襲来**」及 `CH.98 // WAR` 章节标题白丝印；
  - 右上角圆形雷达刻度盘内嵌入**沉金波奇塔（Pochita）叼吐司**插画（铜皮开窗呈金色本体，白丝印表现吐司与高光，黑阻焊勾勒五官与链锯锯齿）；
  - 四周搭配取景框角标、标尺刻度、底部对称沉金科技风折线装饰，以及右侧 `JLCJLCJLCJLC` 客编占位符。
- **扩展与穿戴结构**：  
  板卡角落配备 `Ø3.0 mm` 挂绳/钥匙扣孔，底部居中设计 `12.0 × 1.2 mm` 长条开槽、`2 × Ø1.0 mm` 非金属化定位孔，以及 6 路 `NFC1`–`NFC6` 沉金贴片焊盘，可用于扩展外接 NFC 模组或悬挂展示。

---

## 🖼️ 成品效果与正反面高清预览

### 成品工艺效果图

![成品最终图片及效果](assets/final-effect-preview.jpg)

### Gerber 渲染单面高清视图

| 正面（Front — 黑白漫画丝印 · 零露金） | 背面（Back — 哑黑沉金 × 波奇塔） |
| :---: | :---: |
| ![Front Render](assets/pcb_front.png) | ![Back Render](assets/pcb_back.png) |

---

## 📐 机械尺寸与焊盘说明

![Mechanical and Pad Specifications](assets/board-dimensions.png)

| 项目 | 规格参数 | 备注 |
| :--- | :--- | :--- |
| **外形尺寸** | `96.00 × 72.00 mm` | 四角圆角 `R2.0 mm` |
| **板层结构** | 2 层板（FR-4） | 工程叠层约 `1.6 mm`（FR-4 `59.449 mil`，1 oz 铜厚） |
| **挂绳孔** | `1 × Ø3.0 mm` NPTH | 圆心距左上角（正面视角）`5.5 mm`（`X=5.5, Y=66.5 mm`） |
| **底部开槽** | `12.0 × 1.2 mm` Slot Cutout | `X = 42.0 ~ 54.0 mm`，`Y = 4.4 ~ 5.6 mm` |
| **底部定位孔** | `2 × Ø1.0 mm` NPTH | `X = 41.4 / 54.6 mm`，`Y = 2.1 mm`（孔距 `13.2 mm`） |
| **扩展焊盘** | `6 × SMD`（`PAD1`–`PAD6`） | 位于底层（Bottom），尺寸 `0.8 × 2.2 mm`，间距 `1.60 mm`（`63 mil`），网络 `NFC1`–`NFC6`（无板载螺旋线圈） |

---

## 🛠️ 使用说明

1. **直接下单打样（零门槛）**：  
   前往本仓库右侧 **[Releases](https://github.com/wwwwggii/chainsawman-war-pcb/releases)** 下载产物包中的 `2331.zip`（或直接使用仓库内 [`gerber/2331.zip`](gerber/2331.zip)），上传至嘉立创（JLCPCB）PCB 下单页面，按下方推荐工艺选择 **哑光黑阻焊 + 白色丝印 + 沉金（ENIG）** 即可。
2. **二次修改图纸**：  
   下载 `ProDoc_PCB3_4_CLEAN_2026-12-05.epro2`，在 **嘉立创 EDA 专业版（EasyEDA Pro `v4.1.126` 及以上）** 中打开「文件 → 打开 → 本地工程」，即可编辑文字、丝印图案或焊盘，修改后重新一键导出 Gerber 即可。
3. **佩戴与扩展说明**：  
   - **挂件 / 卡牌展示**：左上角（正面视角）`Ø3.0 mm` 孔可直接穿挂绳或装钥匙扣。  
   - **NFC 扩展**：底部预留 `NFC1`–`NFC6` 六路贴片焊盘、`12.0 × 1.2 mm` 过线槽与两侧 `Ø1.0 mm` 定位孔，可用于连接外部 NFC 小板/FPC 天线（本板本身未集成板载螺旋线圈）。

---

## 🏭 打样推荐参数

使用 [`gerber/2331.zip`](gerber/2331.zip) 可直接上传至嘉立创（JLCPCB）下单，推荐选择以下工艺以获得最佳质感：

| 下单选项 | 推荐配置 | 说明 |
| :--- | :--- | :--- |
| **板子层数** | 2 层 | 顶层无走线，底层含铜皮艺术画与焊盘 |
| **板厚** | `1.6 mm`（或 `1.2 mm`） | 卡片收藏推荐 `1.6 mm` 更有质感 |
| **阻焊颜色** | **哑光黑（Matte Black）** | 强烈推荐哑黑，正面漫画黑色更纯正、不反光 |
| **字符颜色** | 白色（White） | 正面漫画留白与背面大字均依赖高遮盖白丝印 |
| **表面处理** | **沉金（ENIG）** | 展现波奇塔、边框、折线与焊盘的金属质感并防氧化 |
| **客编位置** | 指定位置（`JLCJLCJLCJLC`） | 背面右侧边沿已预留嘉立创客编占位字符 |

---

## 📁 仓库目录结构

```text
.
├── assets/
│   ├── board-dimensions.png       # 外形尺寸、开孔与 NFC1–NFC6 焊盘分布图
│   ├── final-effect-preview.jpg   # 正反面成品工艺对比效果图
│   ├── pcb-showcase.png           # 双面高清渲染总览图
│   ├── pcb_back.png               # 背面高清渲染图（从 Gerber 生成）
│   └── pcb_front.png              # 正面高清渲染图（从 Gerber 生成）
├── gerber/
│   └── 2331.zip                   # 完整 Gerber 生产包（含钻孔与飞针测试坐标，可直接下单）
├── hardware/
│   └── ProDoc_PCB3_4_CLEAN_2026-12-05.epro2  # 嘉立创 EDA 专业版（v4.1.126）工程源文件
├── LICENSE
└── README.md
```

---

## ⚠️ 版权与免责声明

- 本仓库中的 PCB 工程文件、Gerber 文件与技术文档采用 [MIT License](LICENSE) 开源，仅供个人学习、DIY 收藏与非商业用途。
- 《链锯人》（Chainsaw Man / チェンソーマン）角色「三鹰朝 / 战争恶魔」「波奇塔」及相关漫画原作画面版权归原作者**藤本树（藤本タツキ）**及**集英社**所有，请勿将本设计用于任何商业售卖行为。
