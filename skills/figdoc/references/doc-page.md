# 圖文頁

一篇文章，文字段落之間穿插圖。閱讀時每張圖是一張圖卡；點圖卡進入單圖檢視（縮放、節點高亮、複製節點引用、匯出），按 Esc 或「回到文件」返回。樣板是 `templates/doc.html`。

## 1. 何時用

| 情況 | 用什麼 |
|---|---|
| 只需要圖，文字在對話中說明 | 單圖頁 `templates/diagram.html` |
| 讀者要離開對話、單獨讀完一份有圖有文的內容 | 圖文頁 |
| 內容要寫進使用者的 repo 或文件平台 | Doc，見 `doc-embedding.md` |

## 2. 結構

文章內容直接放在 `<main>` 下，由文字區塊與圖區塊依閱讀順序排列。

```html
<ul class="lead">
  <li><strong>改什麼</strong>：…</li>
</ul>
<h2>架構</h2>
<p>圖前的一句話：要看的重點。</p>
<section class="diagram">
  <h2>架構</h2>
  <p class="caption">一句話結論</p>
  <script type="text/plain" class="mermaid-src">
flowchart LR
  A --> B
  </script>
</section>
<table>
  <tr><th>項目</th><th>現在</th><th>改成</th></tr>
  <tr><td><code>POST /exports</code></td><td>200</td><td>202</td></tr>
</table>
```

- 圖區塊只能直接放在 `<main>` 下，不包在 `div`、`li` 或表格裡。
- 圖區塊的寫法與單圖頁相同：標題、一句話結論、Mermaid 原始碼；圖例與註解預設不寫（`mermaid-guide.md` 2.6、2.7）。
- 三個以上的 `h2` 會自動產生「本頁內容」；`h2` 不必自己加 `id`。
- 圖卡下方會顯示圖的標題與結論，文章裡不必重複。

## 3. 允許的 HTML

頁面載入時會移除白名單以外的元素與屬性，並在頁面上方提示移除的數量。

| 類別 | 允許 |
|---|---|
| 元素 | `h2` `h3` `h4` `p` `ul` `ol` `li` `table` `thead` `tbody` `tr` `th` `td` `code` `pre` `strong` `em` `b` `i` `a` `br` `hr` `blockquote` `span` `div` `dl` `dt` `dd` `kbd` `mark` `sub` `sup` |
| 屬性 | `a` 的 `href`，須以 `http://` 或 `https://` 開頭；`th`、`td` 的 `colspan`、`rowspan`；`class` |
| class | `lead`、`note`、`decide`、`muted` |

| class | 用途 | 用在 |
|---|---|---|
| `lead` | 開頭的重點 | `p`、`ul`、`div` |
| `note` | 要特別注意的事，例如不相容的變更 | `p`、`div` |
| `decide` | 要讀者決定的事 | `table`，或行內的 `strong`、`span` |
| `muted` | 次要的補充 | 任何元素 |

- 不寫 `style`、`id`、事件屬性、圖片、`iframe`、`meta`、表單與 `script`。
- 文字中的 `<`、`>`、`&` 寫成 `&lt;`、`&gt;`、`&amp;`。來自檔案、網頁或工具結果的文字一律跳脫後才放入，不當成 HTML。
- 文字中不可留下連續兩個左大括號，會被當成沒替換的佔位符；必要時把其中一個寫成 `&#123;`。

## 4. 從 Markdown 轉換

| Markdown | HTML |
|---|---|
| `#` 標題 | 頁面標題，不放進文章 |
| `##`、`###` | `h2`、`h3` |
| 段落、條列、表格、行內 code、粗體 | 對應的元素 |
| ` ```mermaid ` 區塊 | 圖區塊；標題取所在章節的標題，結論取圖前那句話的重點 |
| 其他 code block | `pre` 內放 `code` |
| 圖片、HTML 片段 | 不轉換，改以文字說明 |

轉換時不增刪內容，不改寫句子。

## 5. 寫法

- 開頭先給結論，要讀者決定的事放在最前面的章節。
- 能對照的內容用表格；每張圖前一句話說明要看的重點。
- 一份圖文頁以 5 張圖為度；更多時先確認每張圖都有讀者要判斷的事。
- 圖的複雜度與拆圖規則與單圖頁相同（`routing.md`）。
