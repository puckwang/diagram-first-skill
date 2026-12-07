# 發佈新版本

版號依 [Semantic Versioning](https://semver.org/lang/zh-TW/)，tag 不加 `v`，例如 `1.5.0`。

| 步驟 | 在哪裡 | 做什麼 |
|---|---|---|
| 1 | 本 repo 的 PR | `.claude-plugin/plugin.json` 的 `version` 改成新版號 |
| 2 | 同上 | 兩份 CHANGELOG 的 `[Unreleased]` 內容移到 `## [x.y.z] - <日期>`，留下空的 `[Unreleased]`，更新檔尾的比較連結 |
| 3 | 同上 | 執行 `node scripts/build-template.mjs`，把新版號寫進樣板 |
| 4 | puck-orbit 的 PR | `marketplace.json` 與兩份 README 的版本改成新版號 |
| 5 | GitHub | 合併本 repo 的 PR，再合併 puck-orbit 的 PR。合併日不是 CHANGELOG 的日期時，先改日期 |
| 6 | GitHub | 在 `master` 的合併 commit 建立 tag 與 Release，名稱都是版號 |

Release 內文：

```markdown
各版本的完整變更請見 [CHANGELOG（台灣中文）](https://github.com/puckwang/figdoc-skill/blob/master/CHANGELOG.zh-tw.md#xyz---yyyy-mm-dd)。

See the [CHANGELOG (English)](https://github.com/puckwang/figdoc-skill/blob/master/CHANGELOG.md#xyz---yyyy-mm-dd) for the full list of changes.

更新方式／How to update：`/plugin update figdoc@puck-orbit`
```

連結的錨點是標題去掉標點，例如 `## [1.5.0] - 2026-12-07` 是 `#150---2026-12-07`。
