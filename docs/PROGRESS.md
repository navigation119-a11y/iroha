# 進捗記録（ここから再開する）

> 最終更新: 2026-12-08（実作業: 2026-11-21〜23）
> 企画書: `../iroha_makeshop_project_brief.md` ／ ロードマップ: `PLAN.md`

## 現在地：Phase C・B 完了、静的サイト公開済み。EC路線の判断待ち

```
[✅ 設計] → [✅ Phase C 静的サイト] → [✅ Phase B MakeShop投入キット] → [✅ GitHub公開]
                                                                      → [⏸ Phase A MakeShop実装] 保留
                                                                      → [⏸ BASE恒久デモ] 判断待ち
```

## 公開済みの成果物

| 項目 | 場所 |
|---|---|
| **恒久デモサイト** | https://navigation119-a11y.github.io/iroha/ |
| リポジトリ（public） | https://github.com/navigation119-a11y/iroha |
| 配信元 | `gh-pages` ブランチ（`site/` の中身のみを subtree で切り出し） |

### サイト更新手順
```sh
node site/build.mjs                         # 再生成
git add -A && git commit -m "..." && git push
git subtree split --prefix site -b tmp && git push -f origin tmp:gh-pages && git branch -D tmp
```

## 完了フェーズの要点

### Phase C（静的サイト）— 完了ゲート合格
- 57ページ（TOP/ALL ITEMS/カテゴリ×5/商品×45/ABOUT/GIFT GUIDE/NEWS/FAQ/POLICY）＋プレースホルダSVG186枚
- 検証済み: 45商品データ企画書と完全一致・リンク3,383件エラー0・全ページ架空注記・WCAG AAコントラスト（「彩色地にはink文字」ルール）・ビルド決定論性（2回ビルドでハッシュ一致）
- レビュー履歴: fact-check機械検査＋critic2名（企画書整合/実装品質）の敵対的レビューを通過。採択18項目＋色マッピング修正を反映済み

### Phase B（MakeShop投入キット）— 完了ゲート合格
- `makeshop/` に: 商品CSV（UTF-8 BOM版・Shift_JIS版・仮フォーマット）/カテゴリCSV/列対応表/クリエイターモード用Smartyテンプレ3点＋common.css/商品PNG45枚(800×800・sips変換)/README.md(投入手順6ステップ)/CHECKLIST.md(要確認34件)
- CSVの列は**仮**。実テンプレ（新85列）を管理画面からDL後に転記する設計（`makeshop/csv/README.md`参照）

### 調査ノート
- `makeshop-notes.md` … MakeShop仕様（CSV85列・クリエイターモード・Smartyタグ・無料体験15日）
- `base-notes.md` … BASE仕様（無料恒久の条件・本名公開必須・規約グレー・HTML編集App）

## ⏸ 保留中の判断（再開時にまずここから）

**EC路線の選択**（2026-11-23時点でユーザー回答「まだ決めない」）:

| 選択肢 | 内容 | 備考 |
|---|---|---|
| A. BASE＋MakeShop両方 | BASE=恒久ライブデモ、MakeShop=15日体験で検証＋キャプチャ | 推奨案。アカウント2つ必要 |
| B. BASEのみ | 恒久デモ優先、MakeShop実装は見送り | 本名公開が必須条件 |
| C. 従来案 | 静的サイト＋MakeShop15日 | BASEのリスク回避 |

- MakeShopを維持契約する案は却下済み（月約¥13,750かかるため）
- 静的サイトの公開は済んでいるので、どの路線でも急ぐ必要なし

## 再開手順

### Phase A（MakeShop実装）をやる場合
1. ユーザーが https://www.makeshop.jp/ で無料体験開設（**開設した日から15日カウント開始**。作業できる日に開設）
2. ログイン済みChromeタブを開いた状態で開始 → `makeshop/README.md` の6ステップに沿ってブラウザ操作で実装
3. `makeshop/CHECKLIST.md` の要確認34件を実機で消化
4. 管理画面・実装・テスト注文のキャプチャを撮り、ポートフォリオ掲載用に整理（企画書§9-9）

### BASEをやる場合
1. `base-notes.md` の要確認4件を実機確認
2. BASE Template言語用テーマ＋BASE形式CSVの変換を builder に委譲（site/とdata/products.jsonから流用）
3. 全品在庫0（SOLD OUT）・全ページ架空注記で公開

## 運用メモ（CLAUDE.md準拠）
- 新しい路線判断・重要GO/NO-GO時は `/model fable` を提案 → 終了後 `/model opus` へ
- 委譲: builder=量産実装 / fact-check=機械検査 / researcher=Web調査 / critic=敵対的レビュー（ゲート前にN名並列）
- 不変条件: 商品データ変更禁止・架空注記必須・MakeShop/BASE仕様を推測で断定しない・画像内文字禁止（PLAN.md参照）

## 環境メモ
- GitHub: navigation119-a11y（デフォルトSSHキー・ポートフォリオ用に選択済み）／noikawa-gif（`~/.ssh/config`の`github-noikawa`エイリアス）
- GitHub API: macOSキーチェーンの保存済み認証（navigation119-a11y）で利用可
- gh CLI未インストール（必要ならbrewで導入可）
