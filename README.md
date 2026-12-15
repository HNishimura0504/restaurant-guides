# レストランガイド 総合インデックス

> **このリポジトリ（`HNishimura0504/restaurant-guides`）＝ ガイド成果物の単一の正。**
> 1冊分の HTML・写真・PDF が**同じフォルダに揃っている**（HTML の `src="img/<市>/…"` がそのまま解決する）。
> 2026-08-21 に `ai-memory` から分離した（メモリ本体を軽く保つため）。
>
> | 置き場 | 中身 |
> |---|---|
> | **本リポジトリ** | ガイド一式（HTML・`*_places.json`・`img/`・完成PDF）。**編集・再生成はここで行う** |
> | `ai-memory` | 作り方の規約 `topics/restaurant-guides/notes/playbook.md`、進捗ログ `log/`、写真取得スクリプト `assets/`、本インデックスへの参照 |
> | `ai-memory-archive` | 2026-08-21 以前の全履歴（旧パス `topics/restaurant-guides/output/…`）。**過去版を追うときだけ見る** |
>
> 本リポジトリのコミット履歴は 2026-08-21 の1コミットから始まる（それ以前は `ai-memory-archive` 側にある）。

レストランガイド（フル形式: 実写写真付きHTML + スマホ判型PDF）の保管場所。

**構成は「国 → 行政区分」の2段で統一**する。
- 日本: `japan/<県ローマ字>/` に `<市ローマ字>.html`・`<市和名>美食ガイド_スマホ版.pdf`・`img/<市ローマ字>/`
- 欧州: `europe/<国ローマ字>/` に `<都市ローマ字>.html`・`<都市和名>美食ガイド_スマホ版.pdf`・`img/<都市ローマ字>/`
- アジア(日本以外): `asia/<国ローマ字>/` に同様
- 北米: `north_america/<国ローマ字>/` に同様（1都市を複数のエリア別ガイドに分ける場合は `<都市>_<エリア>.html` のように都市名を前置する。ホノルルは `waikiki` / `alamoana` / `honolulu_other`）

同じ県・国のフォルダが既にあれば**新規フォルダを作らず既存へ追加**し、本インデックスへ1行足す。

> PDFはGitHubのプレビューではタップジャンプが効かない。**ファイルを開いて「Download raw file」でダウンロードし、PDFビューアで開く**と目次・マップのピンからジャンプできる。

## 日本

| 都道府県 | 都市 | 店数 | 場所 |
|---|---|---:|---|
| 北海道 | 札幌市 | 71 | [japan/hokkaido/](japan/hokkaido/) |
| 北海道 | 旭川市 | 44 | [japan/hokkaido/](japan/hokkaido/) |
| 青森県 | 青森市 | 46 | [japan/aomori/](japan/aomori/) |
| 青森県 | 八戸市 | 47 | [japan/aomori/](japan/aomori/) |
| 岩手県 | 盛岡市 | 50 | [japan/iwate/](japan/iwate/) |
| 岩手県 | 一関市 | 40 | [japan/iwate/](japan/iwate/) |
| 宮城県 | 仙台市 | 74 | [japan/miyagi/](japan/miyagi/) |
| 宮城県 | 石巻市 | 53 | [japan/miyagi/](japan/miyagi/) |
| 秋田県 | 秋田市 | 56 | [japan/akita/](japan/akita/) |
| 秋田県 | 横手市 | 47 | [japan/akita/](japan/akita/) |
| 山形県 | 山形市 | 57 | [japan/yamagata/](japan/yamagata/) |
| 山形県 | 鶴岡市 | 50 | [japan/yamagata/](japan/yamagata/) |
| 福島県 | 福島市 | 57 | [japan/fukushima/](japan/fukushima/) |
| 福島県 | 郡山市 | 53 | [japan/fukushima/](japan/fukushima/) |
| 茨城県 | 水戸市 | 54 | [japan/ibaraki/](japan/ibaraki/) |
| 茨城県 | つくば市 | 53 | [japan/ibaraki/](japan/ibaraki/) |
| 栃木県 | 宇都宮市 | 79 | [japan/tochigi/](japan/tochigi/) |
| 栃木県 | 小山市 | 47 | [japan/tochigi/](japan/tochigi/) |
| 群馬県 | 前橋市 | 49 | [japan/gunma/](japan/gunma/) |
| 群馬県 | 高崎市 | 48 | [japan/gunma/](japan/gunma/) |
| 埼玉県 | さいたま市 | 70 | [japan/saitama/](japan/saitama/) |
| 埼玉県 | 川口市 | 62 | [japan/saitama/](japan/saitama/) |
| 千葉県 | 千葉市 | 69 | [japan/chiba/](japan/chiba/) |
| 千葉県 | 船橋市 | 64 | [japan/chiba/](japan/chiba/) |
| 東京都 | 東京23区 | 70 | [japan/tokyo/](japan/tokyo/) |
| 東京都 | 八王子市 | 67 | [japan/tokyo/](japan/tokyo/) |
| 神奈川県 | 横浜市 | 68 | [japan/kanagawa/](japan/kanagawa/) |
| 神奈川県 | 川崎市 | 71 | [japan/kanagawa/](japan/kanagawa/) |
| 新潟県 | 新潟市 | 67 | [japan/niigata/](japan/niigata/) |
| 新潟県 | 長岡市 | 48 | [japan/niigata/](japan/niigata/) |
| 富山県 | 富山市 | 55 | [japan/toyama/](japan/toyama/) |
| 富山県 | 高岡市 | 47 | [japan/toyama/](japan/toyama/) |
| 石川県 | 金沢市 | 57 | [japan/ishikawa/](japan/ishikawa/) |
| 石川県 | 白山市 | 45 | [japan/ishikawa/](japan/ishikawa/) |
| 福井県 | 福井市 | 54 | [japan/fukui/](japan/fukui/) |
| 福井県 | 坂井市 | 46 | [japan/fukui/](japan/fukui/) |
| 山梨県 | 甲府市 | 46 | [japan/yamanashi/](japan/yamanashi/) |
| 山梨県 | 甲斐市 | 40 | [japan/yamanashi/](japan/yamanashi/) |
| 長野県 | 長野市 | 49 | [japan/nagano/](japan/nagano/) |
| 長野県 | 松本市 | 49 | [japan/nagano/](japan/nagano/) |
| 岐阜県 | 岐阜市 | 50 | [japan/gifu/](japan/gifu/) |
| 岐阜県 | 大垣市 | 47 | [japan/gifu/](japan/gifu/) |
| 静岡県 | 静岡市 | 72 | [japan/shizuoka/](japan/shizuoka/) |
| 静岡県 | 浜松市 | 73 | [japan/shizuoka/](japan/shizuoka/) |
| 愛知県 | 名古屋市 | 72 | [japan/aichi/](japan/aichi/) |
| 愛知県 | 豊田市 | 53 | [japan/aichi/](japan/aichi/) |
| 三重県 | 津市 | 51 | [japan/mie/](japan/mie/) |
| 三重県 | 四日市市 | 53 | [japan/mie/](japan/mie/) |
| 滋賀県 | 大津市 | 52 | [japan/shiga/](japan/shiga/) |
| 滋賀県 | 草津市 | 47 | [japan/shiga/](japan/shiga/) |
| 大阪府 | 大阪市 | 72 | [japan/osaka/](japan/osaka/) |
| 大阪府 | 吹田市 | 49 | [japan/osaka/](japan/osaka/) |
| 大阪府 | 藤井寺市 | 45 | [japan/osaka/](japan/osaka/) |
| 大阪府 | 堺市 | 72 | [japan/osaka/](japan/osaka/) |
| 京都府 | 京都市 | 71 | [japan/kyoto/](japan/kyoto/) |
| 京都府 | 宇治市 | 45 | [japan/kyoto/](japan/kyoto/) |
| 兵庫県 | 神戸市 | 72 | [japan/hyogo/](japan/hyogo/) |
| 兵庫県 | 姫路市 | 72 | [japan/hyogo/](japan/hyogo/) |
| 奈良県 | 奈良市 | 50 | [japan/nara/](japan/nara/) |
| 奈良県 | 橿原市 | 45 | [japan/nara/](japan/nara/) |
| 和歌山県 | 和歌山市 | 50 | [japan/wakayama/](japan/wakayama/) |
| 和歌山県 | 田辺市 | 45 | [japan/wakayama/](japan/wakayama/) |
| 鳥取県 | 鳥取市 | 45 | [japan/tottori/](japan/tottori/) |
| 鳥取県 | 米子市 | 45 | [japan/tottori/](japan/tottori/) |
| 島根県 | 松江市 | 46 | [japan/shimane/](japan/shimane/) |
| 島根県 | 出雲市 | 45 | [japan/shimane/](japan/shimane/) |
| 岡山県 | 岡山市 | 72 | [japan/okayama/](japan/okayama/) |
| 岡山県 | 倉敷市 | 50 | [japan/okayama/](japan/okayama/) |
| 広島県 | 広島市 | 72 | [japan/hiroshima/](japan/hiroshima/) |
| 広島県 | 福山市 | 50 | [japan/hiroshima/](japan/hiroshima/) |
| 山口県 | 山口市 | 44 | [japan/yamaguchi/](japan/yamaguchi/) |
| 山口県 | 下関市 | 50 | [japan/yamaguchi/](japan/yamaguchi/) |
| 徳島県 | 徳島市 | 53 | [japan/tokushima/](japan/tokushima/) |
| 徳島県 | 阿南市 | 52 | [japan/tokushima/](japan/tokushima/) |
| 香川県 | 高松市 | 72 | [japan/kagawa/](japan/kagawa/) |
| 香川県 | 丸亀市 | 57 | [japan/kagawa/](japan/kagawa/) |
| 愛媛県 | 松山市 | 78 | [japan/ehime/](japan/ehime/) |
| 愛媛県 | 今治市 | 51 | [japan/ehime/](japan/ehime/) |
| 高知県 | 高知市 | 49 | [japan/kochi/](japan/kochi/) |
| 高知県 | 南国市 | 43 | [japan/kochi/](japan/kochi/) |
| 福岡県 | 福岡市 | 72 | [japan/fukuoka/](japan/fukuoka/) |
| 福岡県 | 北九州市 | 73 | [japan/fukuoka/](japan/fukuoka/) |
| 佐賀県 | 佐賀市 | 50 | [japan/saga/](japan/saga/) |
| 佐賀県 | 唐津市 | 45 | [japan/saga/](japan/saga/) |
| 長崎県 | 長崎市 | 50 | [japan/nagasaki/](japan/nagasaki/) |
| 長崎県 | 佐世保市 | 50 | [japan/nagasaki/](japan/nagasaki/) |
| 熊本県 | 熊本市 | 72 | [japan/kumamoto/](japan/kumamoto/) |
| 熊本県 | 八代市 | 45 | [japan/kumamoto/](japan/kumamoto/) |
| 大分県 | 大分市 | 50 | [japan/oita/](japan/oita/) |
| 大分県 | 別府市 | 46 | [japan/oita/](japan/oita/) |
| 宮崎県 | 宮崎市 | 51 | [japan/miyazaki/](japan/miyazaki/) |
| 宮崎県 | 都城市 | 44 | [japan/miyazaki/](japan/miyazaki/) |
| 鹿児島県 | 鹿児島市 | 72 | [japan/kagoshima/](japan/kagoshima/) |
| 鹿児島県 | 霧島市 | 45 | [japan/kagoshima/](japan/kagoshima/) |

小計 94冊 / 5216店

## 欧州

| 国 | 都市 | 店数 | 場所 |
|---|---|---:|---|
| ベルギー | ブリュッセル | 36 | [europe/belgium/](europe/belgium/) |
| ベルギー | ヘント | 37 | [europe/belgium/](europe/belgium/) |
| ベルギー | ルーベン | 99 | [europe/belgium/](europe/belgium/) |
| ベルギー | リエージュ | 37 | [europe/belgium/](europe/belgium/) |
| ベルギー | ブルージュ | 37 | [europe/belgium/](europe/belgium/) |
| ベルギー | アントワープ | 38 | [europe/belgium/](europe/belgium/) |
| オランダ | アムステルダム | 36 | [europe/netherlands/](europe/netherlands/) |
| オランダ | デルフト | 36 | [europe/netherlands/](europe/netherlands/) |
| オランダ | ロッテルダム（巻末に「キンデルダイク風車群周辺」の節・6店を含む） | 51 | [europe/netherlands/](europe/netherlands/) |
| ドイツ | ケルン | 73 | [europe/germany/](europe/germany/) |
| ドイツ | フランクフルト | 37 | [europe/germany/](europe/germany/) |
| ドイツ | ハイデルベルク | 46 | [europe/germany/](europe/germany/) |
| ドイツ | ニュルンベルク | 73 | [europe/germany/](europe/germany/) |
| ドイツ | ドレスデン | 71 | [europe/germany/](europe/germany/) |
| ドイツ | ポツダム | 46 | [europe/germany/](europe/germany/) |
| ドイツ | ローテンブルク・オプ・デア・タウバー | 38 | [europe/germany/](europe/germany/) |
| フランス | パリ | 36 | [europe/france/](europe/france/) |
| フランス | モン・サン＝ミシェルと湾岸 | 44 | [europe/france/](europe/france/) |
| ルクセンブルク | ルクセンブルク市 | 45 | [europe/luxembourg/](europe/luxembourg/) |
| ドイツ | フュッセン・ノイシュヴァンシュタイン（ホーエンシュヴァンガウ／シュヴァンガウ） | 35 | [europe/germany/](europe/germany/) |
| ドイツ | オーバーヴェーゼル・ライン渓谷（ザンクト・ゴアール／バッハラッハ） | 27 | [europe/germany/](europe/germany/) |
| クロアチア | ドブロブニク | 36 | [europe/croatia/](europe/croatia/) |

小計 17冊 / 704店

## アジア（日本以外）

| 国 | 都市 | 店数 | 場所 |
|---|---|---:|---|
| ネパール | カトマンズ | 63 | [asia/nepal/](asia/nepal/) |

小計 1冊 / 63店

## 北米

| 国 | 都市（エリア） | 店数 | 場所 |
|---|---|---:|---|
| アメリカ（ハワイ州） | ホノルル・ワイキキ | 46 | [north_america/usa/](north_america/usa/) |
| アメリカ（ハワイ州） | ホノルル・アラモアナ周辺（カカアコ・ワード・マッカリー） | 45 | [north_america/usa/](north_america/usa/) |
| アメリカ（ハワイ州） | ホノルル・その他エリア（ダウンタウン・チャイナタウン・カパフル・カイムキ・カハラ・カリヒ ほか） | 50 | [north_america/usa/](north_america/usa/) |
| アメリカ（ハワイ州） | ハワイ島・ヒロ | 45 | [north_america/usa/](north_america/usa/) |
| アメリカ（ハワイ州） | ハワイ島・カイルア・コナ | 45 | [north_america/usa/](north_america/usa/) |
| アメリカ（ハワイ州） | ハワイ島・ワイメア・コハラ | 41 | [north_america/usa/](north_america/usa/) |

小計 6冊 / 272店

**合計 117冊 / 6267店**（2026-11-29 時点。`notion/stores_extract.py` がガイド本文の店カードを数えた実測値。日本の小計は未検証のまま据え置き）

## 進行中の発注

**47都道府県ガイド**（毎日01:06 JSTに1県2都市ずつ自動作成）。進捗・都市ペア・手順は [`log/prefecture_guide_progress.md`](../log/prefecture_guide_progress.md) が正本。
単発の指名依頼（欧州8都市・カトマンズなど）の実行ログは [`log/spot_order_guides.md`](../log/spot_order_guides.md)。
作成手法（写真ルール・パイプライン・店数基準）は [`notes/playbook.md`](../notes/playbook.md)。

## 補足

- `japan/kansai_markdown_simple_20260801.md` — 最初期のMarkdown簡易版（吹田・大阪・藤井寺・京都の62店）。フル形式版が上位互換なので参照用。
- `<都市>_places.json` は Google Places API から取得した place_id・写真リソース名の control ファイル（フランクフルトのみ未作成）。
- **来歴**: 欧州8都市は 2026-08-06 まで公開リポジトリ `HNishimura0504/test` のルート直下にあったものを、本リポジトリ（非公開）へ集約した。ルーベンの写真は `img/` 直下に散在していたため `img/leuven/` へ正規化し、HTML の参照も更新済み。
- **ルーベン差し替え（2026-08-17）**: 2026-08-06 の集約時に混入していた旧19店版（Street View 外観写真＝現行ルール違反）を、正規の36店版（test ブランチ `claude/restaurant-database-expansion-ihrmop`・料理/店内実写のみ）へ全面差し替え。写真36枚＋他7都市238枚の全数目視検証済み（違反はルーベン旧版のみ）。PDFは #90 の内部リンク後処理（明示的宛先化）適用済み。
- 旧 `pref_guides/` は `japan/` へ改称（2026-08-06）。旧 `kansai_guides/` は 2026-08-06 に県別へ統合済み。
- **神奈川・新潟の写真とPDFを追加（2026-08-24）**。2026-08-21 の分離時、この2県はHTMLと
  control ファイルだけが移り、`img/` と完成PDFが ai-memory 側のワークツリーに残っていた
  （ai-memory の `.gitignore` がバイナリを弾くため、どちらの git にも入っていなかった）。
  今回収容し、**全冊が「HTML・写真・PDF が同じフォルダに揃う」状態**になった。
