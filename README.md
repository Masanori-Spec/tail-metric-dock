# TailMetricDock — 横と縦のメトリクスを、一緒に詰める

[配布ZIPをダウンロード](./TailMetricDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


静的TrueTypeのhmtx/vmtxは、末尾に同じadvanceが続く場合、2字目以降をベアリングだけで格納できます。水平だけに最適化した字形順が、垂直の圧縮を損ねることがあります。TailMetricDockは、固定GIDの先頭領域、並び替え可能な連続ブロック、先行関係を守り、**横・縦の生テーブル合計サイズ**を最小化します。字形、文字割り当て、字送り、ベアリングを変更しません。

English（配布ZIP内: `README.en.md`） · 照合PDF（配布ZIP内: `examples/metric-card.pdf`） · 方法・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## 計画を試す

ZIPを展開し、Python3.10以降で実行。計画だけなら標準ライブラリのみ。

    python3 tailmetricdock.py examples/joint-tail.json
    python3 tailmetricdock.py examples/cross-block.json

主例の23字形ではhmtx+vmtx=184→142B。水平だけ最小化(156B)、垂直だけ最小化(148B)との比較も出力します。jointは最小合計、同値なら元のブロック順からの逆転数最少、次にブロック名辞書順。先行制約で全順序固定のfixed-chainは改善なし。prefix-only、両メトリクスの全字advance同じall-match、ブロック中途で片側だけ閉じるcross-blockも同梱。

## 実フォントを書き出す

fontTools 4.61.1を使用した限定アダプター。使用中のフォントは必ずバックアップし、別ファイルへ出力してください。

    python3 inspect_font.py examples/fonts/joint-tail-mixed-before.ttf examples/joint-tail-grouping.json --output my-spec.json
    python3 tailmetricdock.py my-spec.json --font examples/fonts/joint-tail-mixed-before.ttf --output-font trial.ttf --output trial.json

主例の元のGID順と各文字のメトリクスを照合し、名前単位で順序を変更。出力TTFを再読込してメトリクス、cmap、展開した輪郭、複合字形参照、対象範囲のGSUB/GPOSを照合します。実TTF全体2224→2184B（mixed cmap）。

**生メトリクスの削減はフォント全体の削減と同じではありません。** 同じ字幅で連番cmapの合成前ファイルは、生メトリクスが42B減ってもcmapが60→102Bとなり、TTFは2124→2128Bに増加。既定ではHOLD_TOTAL_GROWTH、診断JSONは返し、TTFを書きません。cross-blockも1624→1636BでHOLD。研究用途で効果を見たい場合にだけ明示フラグを使います。

    python3 tailmetricdock.py examples/joint-tail.json --font examples/fonts/joint-tail-before.ttf --output-font experiment-metric-only.ttf --allow-metric-only

同梱のjoint-tail-metric-only.ttfとcross-block-metric-only.ttfはこの明示指定で生成した反例です。全体サイズの候補を総当たり最適化するツールではありません。font全体が増える場合に別の順序が全体では有利かもしれませんが、この版では選びません。

## 自分のフォントで指定するもの

grouping JSONはprefix_count（.notdefを含む先頭固定字形数）、blocks（現順序の連続ブロックIDとcount）、precedence（[先,後]の配列）。全字形を重複なく覆い、元の順序で先行制約を満たすこと。最大12ブロック・256字形。inspect_font.pyが現在の順序とhmtx/vmtx（advance, bearing）を抽出して計画入力を作ります。既存出力パスは上書きしません。

GIDが変わるブロックがあるため、**数字GIDを直接参照する外部データ、GIDに固定契約のあるフォントは対象外**。先頭とブロック内順序は保つが、ブロック内GIDの絶対値までは維持しない。静的・ヒンティングなし・post format2字形名あり・glyf TrueType・hmtx/vmtxあり、cmap format4/12、GSUB 1/4 と GPOS PairPos format1（通常値レコード、フラグなし、layout v1.0）だけを対象とする。CFF、可変フォント、色字形、フォントコレクション、WOFF、GDEF、MATH、未知テーブル、任意のフォント最適化は対象外。元のフォントにこれらがあれば出力拒否。アーカイブはすべてオリジナル合成字形、PUAのみ（空白以外）。実フォントの表示互換性・全アプリ・長文・サブセット化との相互作用は別途検証してください。

実アプリを見たい場合は examples/native/inkscape のSVGとPNG、RAQMの横縦組PNGを参照。同じファミリ名のbefore/afterを同時インストールせず、隔離フォント環境の結果を使ってください。
