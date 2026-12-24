# NlaWindowDock — NLAの反復で演出キューを増やさない

[配布ZIPをダウンロード](./NlaWindowDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


BlenderのアクションをNLAで再利用するとき、スケールや反復を変えると同じアクション時刻が何度も現れます。例えば、ゲートの絵が開き切るキューを最終フレームに1回だけ置きたいのに、逆再生では途中周回の始点にも現れます。このツールは、指定した整数シーンフレーム窓の**実際の出現数と窓外出現**を照合し、固定した尺を保ちながら、許可済みNLA設定の組合せを選びます。

English（配布ZIP内: `README.en.md`） · 実測タイミング照合票（配布ZIP内: `examples/cue-window-card.pdf`） · 方法・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## すぐ試す

ZIPを展開し、Python 3.10以降で実行（計画CLIに外部ライブラリ不要）。

    python3 nlawindowdock.py examples/cue-window.json
    python3 nlawindowdock.py examples/budget.json --output my-plan.json
    python3 nlawindowdock.py examples/partial-tail.json
    python3 nlawindowdock.py examples/infeasible.json

主例では8つの既存設定を3つの共有設定名に整理し、指摘18件を0件へ。変更コスト16。変更コスト上限14なら4設定が必要です。何を実現できないかは各候補の `checks` に記録され、窓外の出現フレームも列挙します。解がなければHOLD。出力先ファイルが既に存在すると上書きしません。

## Blenderで確かめる

`examples/native/cue-window-before.blend` と `cue-window-after.blend` をBlender 4.3.2で開きます。合成シーンの各Emptyに、時刻追跡用のX（64＋アクションフレーム）と非単調な動きYを持つアクションが割り当てられています。NLA Editorでストリップを選択し、Sidebarを開いてAction ClipのStart/End、Playback Scale、Repeat、Reversedを確認してください。タイムラインのキューマーカーは相対窓の先頭にあります。最終案のシーンで gate-open の開始20、周回境界26、最終32フレームを表示し、Xを確認すると66→66→72。境界26は次の周回の始端、最終32は最後の周回の終端です。逆再生の seal-fall は60/66/72フレームにおいて X=72/72/66 になります。

`examples/native/partial-tail-after.blend` は1.25反復の例。アクション範囲2..8・スケール2で長さ15、開始10、終端25、終端のアクション時刻は3.5。完全周回の終端8にはなりません。

自分のシーンには、JSONで現状・候補・キュー窓を記述し、結果の選択名に対応するsource/scale/repeat_quarters/reverseを手動でNLAに転記してください。実ファイルは自動変更しません。ストリップのstart/endと設定を転記後に再確認してください。既存のFCurveやメッシュは変更しない設計です。

## 入力

- `recipes`: 1〜14個の許可済み設定名。sourceは0〜64の整数フレーム範囲 [a,b]（a<b）。scaleは文字列 "1/2","1","2" のいずれか。repeat_quarters=2..12（4が1反復、5が1.25反復）、reverseは真偽。
- `clips`: 1〜16件。id、シーン開始start（0..4096）、固定duration（1..128、終端を含めるとduration+1サンプル）、old設定名、allowed（候補名→変更コスト、旧0・変更は正整数）、cues。
- cueのsource_halfはアクション時刻を2倍した整数の閉区間。例 [7,7] は3.5フレーム、[8,10]は4〜5フレーム。1件に1〜10個の重複しないローカルシーンフレーム窓（0..duration）。各窓にcount=[最少,最多]を指定。全窓外の出現は不可。窓内なら何番目のフレームでもよい。
- budget（任意）は総変更コスト上限。固定尺は現在の設定と一致必須。候補の尺不一致は候補単位の不適合。
- 最適化は使用した設定**名**の数、変更コスト、入力クリップ順の設定名辞書順。同じパラメーターの異なる設定名も別名として扱います。未入力の設定を自動探索しません。

## 対象外

1オブジェクトにつき1 Action Clip、単一トラック、全影響、Replace、Nothing、ブレンドなし、時間/影響アニメーションなし、FCurve/ストリップモディファイアなし、重なりなし。スケールは二進正確な3種類。整数フレームのサンプルのみ。キューはソース時刻の通過イベントや音・マーカーの自動発火ではありません。サブフレーム・実際の動作連続性・モーションブラー・他トラック・マルチスロットAction・タイムストレッチ・Rig制約・任意のBlender版は対象外。動きの意味や美しさは最終目視で確認してください。すべて架空例、ネット接続不要。
