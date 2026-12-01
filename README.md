# Boatrace Open API Archive

[![v1](https://img.shields.io/badge/Boatrace_Open_API_Archive-v1-blue)](https://github.com/boatraceopenapi/api-archive/tree/gh-pages/docs/v1)
[![license](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[![pages-build-deployment](https://github.com/boatraceopenapi/api-archive/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/boatraceopenapi/api-archive/actions/workflows/pages/pages-build-deployment)
[![archive](https://github.com/boatraceopenapi/api/actions/workflows/archive.yml/badge.svg)](https://github.com/boatraceopenapi/api/actions/workflows/archive.yml)

---

## ⚠️ 注意事項

**本 API を利用する前に、以下の内容をご確認ください。**

- **本リポジトリは、本家 [boatraceopenapi/api](https://github.com/boatraceopenapi/api) の過去のデータを公開するリポジトリです。ドキュメント・仕様・注意事項などは本家をご確認ください。**
- **非公式です。** BOAT RACE 公式サイトおよび関連団体とは一切関係ありません。
- **正確性・完全性は保証していません。** 収集・変換の都合により、欠損や誤りが含まれる可能性があります。
- **公式な情報が必要な場合は、必ず BOAT RACE 公式サイトをご確認ください。**
- **利用は自己責任でお願いします。**

---

## 📝 概要

本家の対応期間は前年の01月01日以降です。本リポジトリでは、それより前のデータを含め、本家の JSON を先月末の分までコピーして公開しています。ファイルには手を加えていないので、JSON は本家と同じものです。

| 項目 | 内容 |
|---|---|
| 対応レース場 | 全国 24 場すべて（1 日分のデータに全場の情報を含む） |
| 取得可能なデータ | 出走表・直前情報・結果 |
| 1 日ずつ（GitHub Pages） | 直近 7 年（当年と前 6 年） |
| 年ごと（Releases の zip） | 前年までの全期間（2020年01月01日以降） |
| 更新 | 月が替わると、先月分を本家からコピー |

---

## 🌐 エンドポイント

### 1 日ずつ取得する

対応期間: **直近 7 年（当年と前 6 年。先月末まで）**

```bash
https://boatraceopenapi.github.io/api-archive/v1/YYYY/YYYYMMDD.json
```

- `YYYY` → 年
- `YYYYMMDD` → 年月日
- 日付は日本標準時（JST / UTC+9）基準

> データが存在しない日付（対応期間外・未来日付など）を指定した場合、GitHub Pages の仕様により HTTP 404 が返されます。

### 年ごとにまとめて取得する

対応期間: **前年までの全期間（2020年01月01日以降）**

```bash
https://github.com/boatraceopenapi/api-archive/releases/download/v1-YYYY/v1-YYYY.zip
```

- `YYYY` → 年
- zip の中身は `YYYY/YYYYMMDD.json` です（1 日ずつ取得するときの URL と同じ並び）。
- 年の一覧は [Releases](https://github.com/boatraceopenapi/api-archive/releases) で確認できます。

```bash
curl -fLO https://github.com/boatraceopenapi/api-archive/releases/download/v1-2020/v1-2020.zip
unzip v1-2020.zip
```

---

## 📦 レスポンス仕様

レスポンスの JSON 構造・各フィールドの詳細については、本家のスキーマドキュメントを参照してください。

→ [docs/v1/schema.md](https://github.com/boatraceopenapi/api/blob/gh-pages/docs/v1/schema.md)

`stadium_number`（レース場）や `place_number`（着順）などのコード値の意味は、本家のコード表を参照してください。

→ [docs/v1/codes.md](https://github.com/boatraceopenapi/api/blob/gh-pages/docs/v1/codes.md)

---

## 🤖 AI エージェントで利用する場合

Claude Code や Codex などの AI エージェントに過去のデータの取り込みを任せる場合は、次の URL を読ませてください。取得方法を AI 向けにまとめています。

```
https://boatraceopenapi.github.io/api-archive/llms.txt
```

---

## 📄 ライセンス

Boatrace Open API Archive のソースコードは [MIT license](LICENSE) の下で公開されています。

API で配信しているデータは BOAT RACE 公式サイトの公開情報を基にしており、MIT license の対象ではありません。データの権利は本プロジェクトにはないため、データの利用条件（商用利用を含む）についてお答えすることはできません。利用の可否は元データの権利者にご確認ください。
