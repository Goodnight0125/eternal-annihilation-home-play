# 第三方與外部美術／音效授權紀錄 (Asset Credits & Licenses)

本原型（`eternal-annihilation-home`）採用 **Asset-First** 原則，所有第三方 2.5D 場景建築、地面材質、炮台與戰鬥特效音效均源自公開免版稅（CC0 / 開源授權）資源，並經色調與尺寸標準化後整合至 `apps/web/public/assets/`。

## 1. Kenney CC0 遊戲美術與音效素材包

* **作者**: Kenney (Kenney.nl)
* **授權條款**: Creative Commons Zero (CC0 1.0 Universal) — 可免費使用於個人與商業專案，無須強制署名但於此保留完整來源紀錄。
* **本專案加工處理**:
  * 於 `apps/web/src/renderer/assetManager.ts` 執行執行期離屏畫布（Offscreen Canvas）透明邊距自動裁切（Auto-trim）、冷色深灰藍戰術調色（Cold-Slate Grading）與白色受擊剪影（Hit-flash Silhouette）生成，以統一畫面明度與《明日方舟》風格深色戰術介面視覺語言。
  * 於 `apps/web/src/audio/tacticalSfx.ts` 載入 OGG 音效至 Web Audio `AudioBuffer`，搭配微幅音高隨機化（±3%–8%）與並發限制。

| 素材包名稱 | 官方來源 | 本專案引用路徑 | 用途 |
| :--- | :--- | :--- | :--- |
| **Kenney Sci-Fi RTS** | <https://kenney.nl/assets/sci-fi-rts> | `apps/web/public/assets/terrain/water.png`<br>`apps/web/public/assets/props/{tree_alien,tree_large,ore_rock,crystal_green}.png` | 水域地表、林木、礦脈、異常晶體節點與農林作物幼苗 |
| **Kenney Space Kit (Isometric Renders)** | <https://kenney.nl/assets/space-kit> | `apps/web/public/assets/buildings/{home_core,warehouse,generator,charging_station,miner,processor,workshop,research_station,outpost,conveyor_belt,turret,watchtower,barricade,eco_beacon}.png`<br>`apps/web/public/assets/props/{crystal_deposit,rock_boulder,salvage_crate}.png` | 2.5D 等距家園核心、工業建築群、防禦工事與物流貨物箱 |
| **Kenney Tower Defense Top-Down** | <https://kenney.nl/assets/tower-defense-top-down> | `apps/web/public/assets/terrain/{plains,forest,ore_hills,slate_deck,battle_cover_pad}.png`<br>`apps/web/public/assets/buildings/turret_head.png`<br>`apps/web/public/assets/props/{muzzle,explosion_1,explosion_2}.png` | 開放世界草地/林地/岩層、戰術戰場甲板磚、掩體基座、動態旋轉砲塔頂部、槍口焰與爆炸特寫 |
| **Kenney Sci-Fi Sounds** | <https://kenney.nl/assets/sci-fi-sounds> | `apps/web/public/assets/audio/{deploy,shot_smg,shot_sniper,explosion,merge,melee,alert}.ogg` | 棋子部署、射擊、重砲轟炸、三合一升星與警報音效（勝利音效使用 Web Audio 合成和弦琶音） |
| **Kenney Impact Sounds** | <https://kenney.nl/assets/impact-sounds> | `apps/web/public/assets/audio/{click,deposit}.ogg` | 短促 UI 點擊（`impactGeneric_light_000.ogg`）與資源入庫反饋音效 |

## 2. UI 戰術圖示庫

* **Lucide Icons (`lucide-react`)**
  * **來源**: <https://lucide.dev/>
  * **授權條款**: ISC License
  * **用途**: 頂部遙測欄、家園終端分頁、任務追蹤、外交面板與戰場指令按鈕之線條矢量圖示。

## 3. 原型專屬矢量角色立繪與 SD 棋子精靈

* **作者**: 專案原型自製多層矢量 SVG（位於 `apps/web/public/assets/guides/*.svg` 與 `apps/web/public/assets/units/*.svg`）
* **內容**: 4 位全息引路人半身立繪、3 位功能型單位、5 種戰鬥職業 SD 幹員、3 種野生生物與 2 類遺跡/襲擊敵方單位（[原型] 識別設計）。
