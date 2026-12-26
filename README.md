# ConvexPartitionBerth | 制約付き最小凸分割のGodot静的フットプリント

[配布ZIPをダウンロード](./ConvexPartitionBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: README.en.md） · 抽象形状比較（配布ZIP内: examples/comparison.png） · 検証記録（配布ZIP内: docs/VERIFICATION.md） · [MIT](LICENSE)

ゲーム地形や装飾の静的2D衝突範囲。GodotのCollisionPolygon2DのSOLIDSでは凹多角形を内部凸分割します。自動分割個数を最小にしたり、特定の分割線や一片の頂点上限を指定して編集可能な凸shapeへ保存したい場合、ConvexPartitionBerthは既存頂点だけで**制約込みの最小個数**を厳密に求めます。

## 使い方

Python 3.10以上・標準ライブラリのみ（計画本体）。Native出力には別途Godot 4 CLI（実測4.8-stable、godotがPATHにあること）。合成比較画像の再生成にはPillow。通信・ログイン・有料API不要。

```sh
# 数理計画のみ（READY、plan.json）
python convex_partition.py examples/five-to-three/spec.json my-plan
# 実Godot保存・再読込・物理点/ray検証を必須にする
python convex_partition.py examples/five-to-three/spec.json my-verified --native
# 必須分割線と頂点数制約の例
python convex_partition.py examples/mandatory-seam/spec.json my-seam --native
python convex_partition.py examples/cap-four/spec.json my-cap --native
```

新規出力フォルダを指定。原本JSONや既存Godotプロジェクトは変更しません。READYは数理成立のみの計画、--nativeで実検証が通るとPASSとして source.tscn、partitioned.tscn とplan.jsonが生成されます。HOLD（終了2）は計画/理由のみ、未検証sceneは出力しません。元と候補のnative scenesは独立し、両方同じcollision_layer=1、mask=0の静的抽象フットプリントです。彩色Polygon2D/Line2Dは編集用見本で物理結果に影響しません。既存のゲームに組込む際は必要なレイヤー/マスクを設定してください。

入力JSONのpointsは巡回順の3〜14点・整数XY（±4096以内）。時計回りでも可（頂点IDを維持して正向きへ正規化）。required/forbiddenは0始まりの元頂点ID対（重複なし）で、有効な内部対角線のみ。max_verticesは3〜14、既定は入力頂点数。一片の頂点上限を要求する場合、標準Godot分割より片数が**増える**ことも合理的です。

## 厳密性

単純ポリゴンの内部を通り、境界を横切ったり接触したり、他頂点を貫通しない対角線を整数外積と厳密有理数の内外判定で判定。必須対角線同士の非交差を検査し、禁止辺を排除。既存頂点のみ、strict convex（連続3点がcollinearでない、全角が180°未満）に限定。補助頂点なし。

非自明な合法分割には少なくとも1本の内部対角線があり、その対角線を最初に分割すれば両部分多角形内の最適問題に帰着するので、メモ化再帰で全合法分割を網羅できます。必須対角線が残るときは先にその線を分割しても最適解を失いません。目的は片数最小、その同数の中で分割線の長さ二乗和最小、次いで元頂点ID対の辞書順。結果の面積2倍の厳密和、外周辺の1回出現、内部辺2回逆向き出現、全対角線の合法・非交差、制約、片数=対角線数+1を照合。追加頂点を許す場合やweak convex分割の最適性は主張しません。

Godot公式Geometry2D.decompose_polygon_in_convexとCollisionPolygon2D SOLIDSは既存凸分割機能。本作は制約付き・この限定集合における厳密最小性、編集可能なConvexPolygonShape2D、実native receiptの組み合わせが差。標準分割を置換した方が速い等の速度主張はありません（ノード個数などのトレードオフあり）。

## Native検証と限界

- ResourceSaverでnative sceneを保存し、参照されない一時node IDを除去、安定なshape IDを付けた配布sceneを再読込。実shape数と頂点を照合。比較時のみ別collision layerに置いて同じ座標で点/ray query。
- native点判定は元外周から0.001以内を除外し、格子点＋内部seamの1/4,1/2,3/4点＋全凸片中心を必須確認。外部始点rayは頂点や辺の曖昧な交差を除外。厳密な境界交点/外向法線と両native結果を比較（位置・法線成分ベクトル誤差許容0.002）。非整数の実ray計算は浮動小数であり数学上の完全一致とは分けています。
- **静的占有集合、外部rayの最初の境界交差**が対象。動的物理挙動、接触マニホールド、滑走、内部継ぎ目の衝突法線、CCD、継続的な時間シミュレーション、速度/メモリ改善は保証しません。穴/自己交差/重複/連続collinear点、無効・交差必須辺、strict convexで不成立、仕事量上限（25,000状態/250,000分割試行）やnative不一致はHOLD。
- 分割可能な合成15件中10 PASS/5 HOLD。両nativeで8,692点・1,176外部ray、1,092hit、内部seam63点、全凸片中心31点一致。最大位置誤差0.0000114、法線誤差0.0000001。独立同一probeの凸半平面clipも全一致。制約なし55形状の標準とのcount比較は44同数、10形状1片減、1形状2片減（5→3）。制約例は標準より片数が増える場合あり。
- 独立平面half-edge面抽出＋全非交差対角線集合の440形状（48,616集合、29,244面集合、13,887合法分割）で最適片数・二次コスト・辞書順一致、410成立/30不成立、不正10HOLD。すべて自作の抽象ゲーム/装飾形状、無音・外部素材なし。

```sh
python -B tests/oracle.py
python -B tests/native.py fresh-examples
```

同じ生成先で中断後再実行すると、各完成spec/plan/scene hash一致を確認して再開します。合成結果はexamplesに含みます。
