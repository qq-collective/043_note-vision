# QQ #043 — Note Vision

**note.com の記事を収集して、自分の思考と対話するRAGチャットアプリ**

---

## 概要

noteに書いた記事をナレッジベースとして取り込み、AIがその内容をもとに応答するClone Chatアプリ。質問のたびに関連記事を自動抽出して参照する（RAG方式）ため、記事が増えても重くならない設計。

---

## 使い方

### Stage 1 · Fetch
1. noteのユーザーID（例：`modern_oxalis208`）を入力
2. 取得上限ページ数を設定（1ページ=10件）
3. 「記事リスト取得」を押す
4. 一覧からチェックボックスで記事を選択
   - 「スキ上位20件」ボタンで精選した記事だけを選ぶのがおすすめ

### Stage 2 · Select
1. 「選択記事の本文を取得」を押す
2. 取得完了後、「Clone Chatを構築する」を押す

### Stage 3 · Clone Chat
1. Anthropic APIキーを入力（`sk-ant-...`）
2. 自由に質問する
3. 回答の下に「参照した記事タイトル」が表示される

---

## 技術仕様

- **スタック:** Vanilla JS / 単一HTMLファイル / GitHub Pages
- **API:** note非公式API（`/api/v2/creators/{id}/contents`、`/api/v3/notes/{key}`）
- **AI:** Anthropic Messages API（claude-sonnet）
- **ストレージ:** localStorage（記事データ・APIキーを保存）
- **RAG方式:** キーワードマッチで上位4件を抽出、systemプロンプトに挿入

---

## 注意事項

- noteの非公式APIのため、仕様変更により動作しなくなる可能性あり
- 有料記事は本文取得不可
- APIキーはlocalStorageに保存されます（共有端末での使用注意）

---

*QuestQueries (QQ) — turning everyday moyamoya into apps through AI dialogue.*
