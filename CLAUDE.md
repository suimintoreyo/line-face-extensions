# line-face-extensions

線画アバター（line-face）の PC アプリに入れる拡張機能の公開カタログ。署名済みの書き出し物だけを置く。

## 主な場所
- `catalog.json`（と `catalog-2.json`）：拡張機能の一覧（名前・版・すること・指紋と署名）
- `packages/`：署名した拡張機能の中身（`<名前>-<版>.json`）

## 決まりごと
- ここのファイルは手で書かない。元のソースは `~/dev/simply_face_tracking/extensions/` にあり、そちらで `npm run ext:build` して書き出す（手順は simply_face_tracking の `.claude/skills/release/SKILL.md`）
- 公開リポジトリなので、commit・push の前に中身を確かめる
- あとで「なんでこうしたんだっけ」となりそうな設計の決定をしたら ADR（`docs/adr/`）に書く。その辺りの設計を変える前には関係する ADR を読む。小さな変更には要らない
- 目的と、外から見える約束ごと（API・MCP・データの形など）は `INTENT.md` に書く。中身の作りは書かず、作り直せるようにしておく。中身を変える前に `INTENT.md` を読み、目的や約束ごとを変えるときは `INTENT.md` も直す。決めた理由は今までどおり ADR に書く
