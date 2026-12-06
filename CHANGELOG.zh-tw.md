# Changelog

[English](CHANGELOG.md) | 台灣中文

本專案的所有重要變更都記錄在此檔案。

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本號遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/)。

## [Unreleased]

## [1.5.0] - 2026-12-07
### Added
- 新增圖文頁（`templates/doc.html`）：一篇文章，圖以圖卡穿插在文字之間；點圖卡進入單圖檢視，按 Esc、「回到文件」或瀏覽器的上一頁返回
- 新增圖文頁的 HTML 白名單：載入時移除不允許的元素與屬性，並在頁面上方提示數量
- 新增 `references/doc-page.md`：圖文頁的結構、允許的 HTML、從 Markdown 轉換的規則
### Changed
- **不相容**：改名為 `figdoc`。plugin 與 Skill 的名稱、安裝指令、`skills/figdoc/` 資料夾與 repo (`puckwang/figdoc-skill`) 都改名，已安裝的要重新安裝；瀏覽器裡已存的設定會沿用
- 調整建置腳本：同一份樣式與程式產出 `diagram.html` 與 `doc.html` 兩個樣板，`--check` 兩者都檢查
- 調整「不用圖」的條件：另一張圖已經畫出同樣的節點與連線時不再畫
- 調整 `classDef` 的規則：一定要改底色時，同時指定文字色

## [1.4.0] - 2026-11-23
### Added
- 新增畫筆：筆、螢光筆、雷射筆、橡皮擦、復原、清除；觸控筆不必切換即可畫，筆跡可畫到圖外並跟著平移縮放，可帶進匯出與列印，不保存 (PR #8)
- 新增 Agent 註解（`{{NOTES}}`）：節點旁顯示編號徽章，點擊後在浮動列顯示全文，說明視窗列出全部註解，卡片匯出時列為腳註 (PR #8)
- 新增節點上下游高亮：滑鼠移入、點擊或鍵盤巡覽節點即高亮上下游，可複製節點引用貼回對話 (PR #8)
- 新增「複製給 Claude」問題回報：錯誤訊息、狀態列與 ⋯ 選單可複製錯誤、圖名、原始碼與環境資訊 (PR #8)
- 新增匯出大小（1x／2x／4x／最大）、卡片版面與匯出配色，超過瀏覽器上限時自動縮小並提示實際像素 (PR #8)
- 新增下載 PDF 與列印／向量 PDF (PR #8)
- 新增按 ? 開啟操作提示，說明視窗底部顯示版本與 GitHub 連結 (PR #8)
- 新增頁面自我檢查：樣式未生效或標題留著佔位符時在狀態列提示 (PR #8)
### Changed
- 調整 HTML 頁面為無限畫布：任何縮放狀態都能拖曳平移，觸控板雙指平移、捏合縮放，背景加上淡點陣 (PR #8)
- 調整說明視窗預設收合成左上小卡，不攔截拖曳 (PR #8)
- 調整鍵盤操作：方向鍵平移、+／− 縮放、0 全圖、1 原始大小；切換圖改用 PageUp／PageDown 或目錄內的 ←／→ (PR #8)
- 調整「重設」按鈕改名為「全圖」 (PR #8)
- 調整 Agent 產出 HTML 的流程：複製樣板後以 grep 找出佔位符並只替換該段，不再整檔讀取樣板 (PR #8)

## [1.3.0] - 2026-11-18
### Added
- 新增整頁全螢幕
- 新增每張圖的個別方向選單（跟隨頁面／垂直／水平）
- 新增說明視窗，顯示頁面摘要與目前這張圖的結論、圖例、原始碼
### Changed
- 調整 HTML 頁面為單圖檢視：一次一張圖撐滿視窗並自動符合大小，以目錄、‹ ›、←／→ 切換，網址同步 #diagram-N
- 調整控制項為浮動：目錄在左上，說明、設定、全螢幕在右上，工具列在下方
- 調整方向「自動」為依視窗方向：橫向轉為水平、直向轉為垂直
- 調整自動符合大小最多放大到 150%，寬螢幕時避開說明視窗，窄螢幕預設收合說明視窗
- 調整目錄與設定面板改用 Popover API，工具列改為單一 Tab 停留點並以方向鍵移動
- 調整下載、複製圖片與複製原始碼收進工具列的 ⋯ 選單，結果以提示訊息顯示
### Removed
- 移除寬度切換（寬版／標準）
### Fixed
- 修正標籤含 `<br>` 時無法匯出 PNG／JPEG／WebP，且下載的 SVG 不是合法 XML

## [1.2.0] - 2026-10-12
### Added
- 新增方向切換（自動／垂直／水平），橫向螢幕自動轉為水平 (PR #5)
- 新增每張圖的縮放與平移 (PR #5)
- 新增寬度切換（寬版／標準） (PR #5)
- 新增下載選單（SVG／PNG／JPEG／WebP）與複製圖片 (PR #5)
- 新增兩張圖以上時的自動目錄 (PR #5)
- 新增 ASCII 決策樹樣板 (PR #5)
- 新增 README 的 ASCII 與 HTML 範例 (PR #5)
### Changed
- 調整 HTML 圖說為一句結論，圖例預設不寫且收合 (PR #5)
- 調整 ASCII 輸出順序為結論、圖、圖例、例外 (PR #5)
### Removed
- 移除「原始大小／符合寬度」與「下載 SVG」按鈕，改由縮放控制與下載選單取代 (PR #5)

## [1.1.0] - 2026-10-11
### Added
- 新增 HTML 樣板的模式切換（自動／淺色／深色） (PR #3)
- 新增 Mermaid Theme 選單，選擇記錄於 localStorage (PR #3)
### Changed
- 調整圖的預設配色為 Mermaid 內建 redux-color／redux-dark-color (PR #3)
- 調整頁面為中性灰配色，畫布背景依 Theme 深淺變化 (PR #3)
- 調整 mermaid-guide：front matter 不可指定 theme，classDef 範例色改為 #E5484D (PR #3)
### Removed
- 移除 HTML 頁面的 render 成功訊息 (PR #3)

## [1.0.0] - 2026-10-11
### Added
- 新增 diagram-first Skill，依複雜度以 ASCII 或 Mermaid（ELK）HTML 附圖，並支援嵌入文件 (PR #1)
- 新增 .claude-plugin/plugin.json，支援以 Claude Code plugin 安裝 (PR #2)
### Fixed
- 修正 claude.ai 同步失敗 (PR #2)

[Unreleased]: https://github.com/puckwang/figdoc-skill/compare/1.5.0...HEAD
[1.5.0]: https://github.com/puckwang/figdoc-skill/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/puckwang/figdoc-skill/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/puckwang/figdoc-skill/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/puckwang/figdoc-skill/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/puckwang/figdoc-skill/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/puckwang/figdoc-skill/releases/tag/1.0.0
