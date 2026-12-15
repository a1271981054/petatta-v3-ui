# Petatta V3 UI（OpenPencil 全量设计稿）

Petatta 伴宠 App V3 完整界面设计与规范板，基于 `Human Craft UI v5.0` 纯粹白昼与暖阳橘视觉体系，包含 OpenPencil 中的全部 3 个画布页面、16 张 2x 高清画板、矢量 PDF、可编辑 `.fig` 源文件以及独立可运行的 V3 交互工作台。

## 在线访问

- **全量 16 屏高清画廊（GitHub Pages）**：https://a1271981054.github.io/petatta-v3-ui/
- **V3 互动真机工作台**：https://a1271981054.github.io/petatta-v3-ui/workbench.html
- **OpenPencil / Figma 源文件**：[`design/Petatta_V3_HumanCraftUI_v5.fig`](./design/Petatta_V3_HumanCraftUI_v5.fig)
- **3 页完整矢量 PDF**：[`design/Petatta_V3_UI_All_Pages.pdf`](./design/Petatta_V3_UI_All_Pages.pdf)

---

## Page 01 · Petatta V3 一级页面 & 规范板

| 01_今日_Today (`390×1080`) | 02_社区_Vibe (`390×1100`) | 03_守护_Guard (`390×896`) | 04_服务_Serve (`390×1104`) | 05_我的_Pass (`390×1060`) |
| :---: | :---: | :---: | :---: | :---: |
| ![01_今日_Today](./screens/01-today.png) | ![02_社区_Vibe](./screens/02-vibe.png) | ![03_守护_Guard](./screens/03-guard.png) | ![04_服务_Serve](./screens/04-serve.png) | ![05_我的_Pass](./screens/05-pass.png) |

### 06_Design_System_规范板 (`2206×710`)

![06_Design_System_规范板](./screens/06-design-system.png)

---

## Page 02 · 启动引导与 AI 伴宠

| 07_启动页_Splash (`390×844`) | 08_登录_Login (`390×844`) | 09_新手引导_Onboarding (`390×920`) | 10_AI伴宠对话_AIChat (`390×940`) | 11_AI实时通话_AILive (`390×844`) |
| :---: | :---: | :---: | :---: | :---: |
| ![07_启动页_Splash](./screens/07-splash.png) | ![08_登录_Login](./screens/08-login.png) | ![09_新手引导_Onboarding](./screens/09-onboarding.png) | ![10_AI伴宠对话_AIChat](./screens/10-ai-chat.png) | ![11_AI实时通话_AILive](./screens/11-ai-live.png) |

---

## Page 03 · 社区互动与服务设置

| 12_帖子详情_PostDetail (`390×1040`) | 13_宠友主页_UserProfile (`390×1020`) | 14_私信聊天_Chat (`390×880`) | 15_医疗挂号_Medical (`390×1020`) | 16_隐私设置_Privacy (`390×1020`) |
| :---: | :---: | :---: | :---: | :---: |
| ![12_帖子详情_PostDetail](./screens/12-post-detail.png) | ![13_宠友主页_UserProfile](./screens/13-user-profile.png) | ![14_私信聊天_Chat](./screens/14-chat.png) | ![15_医疗挂号_Medical](./screens/15-medical.png) | ![16_隐私设置_Privacy](./screens/16-privacy.png) |

---

## 目录结构

```text
petatta-v3-ui/
├── index.html                               # 公开在线画廊（支持分页筛选、灯箱放大、色值复制、单屏直链）
├── workbench.html                           # Petatta V3 互动真机与四方案对比工作台
├── README.md                                # 全部 16 屏预览索引
├── screens/                                 # OpenPencil 2x 高清导出 PNG（01 ~ 16）
└── design/
    ├── Petatta_V3_HumanCraftUI_v5.fig       # OpenPencil / Figma 完整源文件（3 页，2,057 图层）
    └── Petatta_V3_UI_All_Pages.pdf          # 3 页完整矢量 PDF
```
