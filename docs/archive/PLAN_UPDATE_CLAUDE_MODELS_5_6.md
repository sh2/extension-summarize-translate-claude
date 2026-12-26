# Claude Opus 5.6 / Sonnet 5.6 追加と Claude Opus 4.5 削除の実装計画

## 背景・目的

Anthropic が Claude Opus 5.6（`claude-opus-5-6`）および Claude Sonnet 5.6（`claude-sonnet-5-6`）をリリースし、あわせて Claude Opus 4.5（`claude-opus-4-5-20251101`）が Deprecated になった。拡張機能のモデル選択ドロップダウンと API マッピングをこれに追随させる。

- **追加:** Claude Opus 5.6、Claude Sonnet 5.6（2026/12/21 リリース）
- **削除:** Claude Opus 4.5（2026/11/23 Deprecated、2027/1/22 退役予定）

参照:

- <https://platform.claude.com/docs/en/about-claude/pricing>
- <https://platform.claude.com/docs/en/about-claude/model-deprecations>
- <https://platform.claude.com/docs/en/models/opus-5-6/overview>
- <https://platform.claude.com/docs/en/models/sonnet-5-6/overview>

## 確認結果

公式ドキュメントの Pricing / Model Deprecations テーブルと収録済みモデルの照合結果。

| モデル | API ID | 状態 | 料金（Input / Output per MTok） | 対応 |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 | `claude-opus-5-6` | 新規（Active / Latest） | \$4 / \$20 | 追加 |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | 新規（Active / Latest） | \$2 / \$10 | 追加 |
| Claude Opus 4.5 | `claude-opus-4-5-20251101` | **Deprecated**（2026/11/23、2027/1/22 退役予定） | \$5 / \$25 | 削除 |
| Claude Fable 5.2 / 5.1 / 5 | `claude-fable-5-2` / `-5-1` / `-5` | Active | — | 維持 |
| Claude Opus 5.5 / 5 / 4.8 / 4.7 / 4.6 | `claude-opus-5-5` / `-5` / `-4-8` / `-4-7` / `-4-6` | Active | — | 維持 |
| Claude Sonnet 5.5 / 5 / 4.6 | `claude-sonnet-5-5` / `-5` / `-4-6` | Active | — | 維持 |
| Claude Haiku 5.5 / 4.5 | `claude-haiku-5-5` / `-4-5` | Active | — | 維持 |
| Claude Mythos 5.2 / 5.1 / 5 | `claude-mythos-5-2` / `-5-1` / `-5` | Active（要認証） | — | 追加しない |
| Claude Mythos Preview | `claude-mythos-preview` | Deprecated（2026/6/9） | — | 元々未収録のため対応不要 |
| Claude Opus 4.1 / Opus 4 / Sonnet 4.5 / Sonnet 4 | 各 ID | Retired | — | 元々未収録のため対応不要 |

**Deprecated 対応の対象は Claude Opus 4.5 のみ。** `pricing` ページ上では Retired バッジはまだ付いていないが、`model-deprecations` ページで Deprecated になっている。その他の収録済み 13 モデルはすべて Active のため維持する。

## 設計決定

| # | 項目 | 決定内容 |
| --- | --- | --- |
| 1 | `DEFAULT_LANGUAGE_MODEL` | `"5.5-haiku"` のまま変更しない（最速・最安を維持） |
| 2 | Opus 4.5 の削除 | Deprecated のため退役予定日（2027/1/22）を待たずに削除し、選択肢から外す |
| 3 | Opus 4.5 保存済みユーザーの扱い | 追加実装は不要。`templates.html` から `<option>` が消えると `<select>.value` への代入結果は空文字列になり、`options.js` / `popup.js` / `results.js` の既存フォールバックが `DEFAULT_LANGUAGE_MODEL` を設定する |
| 4 | 並び順 | `modelMappings` は既存の規約（Fable → Opus 5.x → Sonnet 5.x → Haiku 5.x → 4.x 系、各グループ新しい順）に合わせ、`"5.6-opus"` を `"5.5-opus"` の直前、`"5.6-sonnet"` を `"5.5-sonnet"` の直前に挿入する。`templates.html` は各 `<optgroup>` の先頭に追加する |
| 5 | Adaptive Thinking 対応 | Opus 5.6 / Sonnet 5.6 は Adaptive Thinking が常時有効（デフォルト effort: `medium`）。`extension/utils.js` は `getResponseContent()` で `block.type === "text"` の抽出、`streamGenerateContent()` で `json.delta?.type === "text_delta"` の抽出に対応済みのため追加改修は不要 |
| 6 | `max_tokens: 4096` と `stop_reason: "max_tokens"` の扱い | 今回のモデル更新では既存の挙動を変更しない（`utils.js:359` / `utils.js:393` の `max_tokens: 4096`、および `service-worker.js:204` の `response.ok` でのキャッシュ保存を維持）。思考トークンも `max_tokens` に含まれるため、長文検証で `stop_reason: "max_tokens"` による空・途中出力が発生する場合は、上限引き上げやキャッシュ抑止を別タスクで対応する |
| 7 | Mythos 5.2 / 5.1 / 5 | 認証が必要（方針として対象外）のため追加しない |
| 8 | ロケール変更 | なし（モデル名は `templates.html` にハードコード、i18n 対象外） |
| 9 | `anthropic-version` ヘッダー | `"2023-06-01"` のまま変更不要 |
| 10 | リクエストパラメータ | 変更なし。`temperature` / `top_p` / `top_k` は元々送信していない |
| 11 | manifest のバージョン | 変更しない（バージョン bump は別コミットで実施） |
| 12 | CHANGELOG | 変更しない（タグ単位でリリース時に追記する運用のため） |

## 変更内容

### 1. `extension/utils.js` — `getModelId()`

`modelMappings` に `"5.6-opus"` と `"5.6-sonnet"` を追加し、`"4.5-opus"` を削除する。

```javascript
const modelMappings = {
  "5.2-fable": "claude-fable-5-2",
  "5.1-fable": "claude-fable-5-1",
  "5-fable": "claude-fable-5",
  "5.6-opus": "claude-opus-5-6",
  "5.5-opus": "claude-opus-5-5",
  "5-opus": "claude-opus-5",
  "5.6-sonnet": "claude-sonnet-5-6",
  "5.5-sonnet": "claude-sonnet-5-5",
  "5-sonnet": "claude-sonnet-5",
  "5.5-haiku": "claude-haiku-5-5",
  "4.8-opus": "claude-opus-4-8",
  "4.7-opus": "claude-opus-4-7",
  "4.6-opus": "claude-opus-4-6",
  "4.6-sonnet": "claude-sonnet-4-6",
  "4.5-haiku": "claude-haiku-4-5"
};
```

### 2. `extension/templates.html` — `languageModelTemplate`

Claude Opus グループと Claude Sonnet グループを以下のように更新する。

```html
<optgroup label="Claude Opus">
  <option value="5.6-opus">Claude Opus 5.6</option>
  <option value="5.5-opus">Claude Opus 5.5</option>
  <option value="5-opus">Claude Opus 5</option>
  <option value="4.8-opus">Claude Opus 4.8</option>
  <option value="4.7-opus">Claude Opus 4.7</option>
  <option value="4.6-opus">Claude Opus 4.6</option>
</optgroup>
<optgroup label="Claude Sonnet">
  <option value="5.6-sonnet">Claude Sonnet 5.6</option>
  <option value="5.5-sonnet">Claude Sonnet 5.5</option>
  <option value="5-sonnet">Claude Sonnet 5</option>
  <option value="4.6-sonnet">Claude Sonnet 4.6</option>
</optgroup>
```

## 検証手順

1. `npm run lint` がエラーなく通ること
2. `extension/templates.html` の `<option value="...">` 一覧と `extension/utils.js` の `modelMappings` のキーが過不足なく一致すること（15 モデル）
3. 拡張機能を読み込み → Options ページ / popup → 各ドロップダウンで以下を確認する
   - Claude Opus グループ先頭に `Claude Opus 5.6` が表示され、`Claude Opus 4.5` が表示されないこと
   - Claude Sonnet グループ先頭に `Claude Sonnet 5.6` が表示されること
4. `Claude Opus 5.6` / `Claude Sonnet 5.6` のそれぞれについて、ストリーミング ON / OFF の両方で、同じ結果タブから「初回要約 → 追加質問」を実行し、以下を確認する
   - 初回要約（`service-worker.js` 経由）と追加質問（`results.js` の `askQuestion()` 経由）の**両方**で、API リクエストの `model` フィールドが `claude-opus-5-6` / `claude-sonnet-5-6` であること
   - 思考ブロックを除外してテキストのみが正しく表示されること
   - 代表的な長文ページでも `max_tokens: 4096`（思考トークン込み）の上限に引っかかって本文が空・途中で切れることなく最後まで生成されること（もし `stop_reason: "max_tokens"` による空・途中出力が発生した場合は、`service-worker.js:204` で HTTP 成功扱いとしてキャッシュされるため、別タスクとして起票・対応する）
5. 削除前の `"4.5-opus"` が `chrome.storage.local` に残っている状態で popup / Options / results を開き、選択が `Claude Haiku 5.5`（既定値）にフォールバックし、実行時の API リクエストで実際に `claude-haiku-5-5` が送信されること
6. 既存モデル（例: `Claude Haiku 5.5`、`Claude Fable 5.2`）が引き続き選択・実行できること

## 注意事項

- Claude Opus 5.6 は公式ドキュメント上、ゼロデータ保持（ZDR）の対象外組織では 30 日データ保持が必須であり、満たさない場合は API から `400` エラーが返る。拡張機能側でのコード対応は不要だが、動作確認時に留意する。
