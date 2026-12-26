# 音の弁別課題（Audio Discrimination Battery）

日本語 · [English guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English#readme)

## 概要

3つの音を順に聞き、ほかの2つと異なる音が1番目と3番目のどちらかを選びます。回答に応じて音の違いが変化し、どの程度の違いを聞き分けられるかを課題ごとに推定します。

## オンラインで実施

**[統合版で4課題を開始する](https://ryuya-dot-com.github.io/Audio_Discrimination/)**<br>
4課題を続けて実施します。最後に **結果をダウンロード** を選ぶと、全課題の結果が1つのCSVファイルに保存されます。

**1課題だけ実施する**<br>
各課題の終了時にCSVのダウンロードが自動で始まります。

| 単独版 | 操作手順と測定条件 |
| --- | --- |
| [タスク1を開始](https://ryuya-dot-com.github.io/Audio_Discrimination/pitch_discrimination/) | [タスク1の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination/blob/main/pitch_discrimination/README.md) |
| [タスク2を開始](https://ryuya-dot-com.github.io/Audio_Discrimination/formant_discrimination/) | [タスク2の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination/blob/main/formant_discrimination/README.md) |
| [タスク3を開始](https://ryuya-dot-com.github.io/Audio_Discrimination/duration_discrimination/) | [タスク3の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination/blob/main/duration_discrimination/README.md) |
| [タスク4を開始](https://ryuya-dot-com.github.io/Audio_Discrimination/risetime_discrimination/) | [タスク4の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination/blob/main/risetime_discrimination/README.md) |

測定対象を参加者に伏せる場合は、**統合版の開始リンクだけ**を共有してください。単独版のURLやタブ名、各課題のガイド、このページの研究者向け情報には課題名が含まれます。

## 使い方

1. **IDを入力します。** 統合版では **順番を決めて進む** を選び、実施順を確認して **最初のタスクへ** 進みます。単独版では **説明へ進む** を選びます。
2. **練習を開始** を選びます。3つの音が流れ、回答ボタンが有効になったら、異なる音が最初なら **1**、最後なら **3** を選びます。各課題で5回練習します。回答するたびに正誤が表示されます。
3. **本番を開始** を選ぶか、スペースキーを押します。回答方法は練習と同じです。本番中は正誤や試行数が表示されません。
4. **結果を保存します。** 統合版では最初の3課題の終了時に **次のタスクへ** を選び、4課題目の終了後に **結果を見る** → **結果をダウンロード** を選びます。単独版でダウンロードが始まらない場合は **結果をダウンロード** を選びます。

**CSVの保存を確認するまで、ページを閉じたり再読み込みしたりしないでください。** 未保存の結果は失われます。同じIDを入力しても途中から再開はできません。

## 結果とCSVの読み方

各課題の終了時に推定閾値が表示されます。統合版の最後には4課題分が一覧で表示されます。CSVは**本番の1試行につき1行**で、練習の回答は含みません。

- **統合版（18列）**　ファイル名の例は `S01_audio_discrimination.csv` です。`task_id` ごとに `threshold_estimate` を確認してください。同じ課題の全行に最終値が入ります。
- **単独版（13列）**　ファイル名は `<参加者ID>_<課題ID>_discrimination.csv` です。最終行の `mean_reversal_so_far` が推定閾値です。

閾値は、音声ファイルに対応するステップ番号で表します。ステップの調整方向が変わることを折り返しと呼びます。閾値は2回目以降の折り返し時点のステップの平均です。折り返しが2回未満なら値は空欄です。

<details>
<summary>CSVの全項目を確認する</summary>

| 共通の13列 | 意味 |
| --- | --- |
| `subject_id` | 入力したID |
| `trial` | 各課題内の本番試行番号。1から始まります。 |
| `stimulus_step` | 異なる音として提示した刺激のステップ番号 |
| `odd_position`, `correct_answer` | 異なる音の位置と正解の番号。どちらも1または3です。 |
| `response`, `correct` | 選んだ番号と正誤。正解は1、不正解は0です。 |
| `rt_ms` | 回答が可能になってから選択するまでの時間（ミリ秒） |
| `step_before`, `step_after` | 回答に基づく調整前と調整後のステップ番号 |
| `step_size_used` | その試行の調整に設定されたステップ幅。実際の変化量が0の場合もあります。 |
| `num_reversals_after` | 今回の回答を含めた折り返しの累計回数 |
| `mean_reversal_so_far` | その時点までの折り返しの平均ステップ。初回は除きます。 |

| 統合版だけの5列 | 意味 |
| --- | --- |
| `task_id`, `task_label` | 課題IDと実際の課題名 |
| `task_order` | その参加者が課題を実施した順番（1〜4） |
| `stimulus_requested_step` | プログラムが提示を指定したステップ番号 |
| `threshold_estimate` | 課題終了時の推定閾値。小数点以下2桁で記録されます。 |

</details>

## 実験仕様と測定方法

<details>
<summary>研究者向けの課題対応表と測定条件を開く</summary>

| 画面表示 | 課題ID | 測定対象 |
| --- | --- | --- |
| リスニングタスク1 | `pitch` | ピッチの弁別 |
| リスニングタスク2 | `formant` | フォルマントの弁別 |
| リスニングタスク3 | `duration` | 持続時間の弁別 |
| リスニングタスク4 | `risetime` | 立ち上がり時間の弁別 |

例えば、参加者 `S01` がリスニングタスク2の単独版を終えると、`S01_formant_discrimination.csv` が保存されます。

- **実施順**　統合版では同じIDで同じ課題順になります。異なるIDでも順番が一致することがあります。タスク番号は課題の種類を表し、実施順は `task_order` に記録されます。リスニングタスク2を最初に実施した場合、`task_id` は `formant`、`task_order` は `1` です。
- **練習**　標準音にステップ1、異なる音にステップ100を使います。
- **本番**　異なる音はステップ51から始まり、回答に応じて2〜101の範囲で変化します。調整幅は折り返し回数に応じて10、5、2、1と小さくなります。各課題は75試行または7回の折り返しのうち、先に達した時点で終了します。
- **時間設定**　音と音の間は500ミリ秒、3音目の終了から回答開始までは500ミリ秒、回答後の待機は1,000ミリ秒です。

</details>

## ローカルでの実行方法

1. GitHubの **Code** → **Download ZIP** でリポジトリ全体をダウンロードし、展開します。
2. 統合版は展開したフォルダ直下の `index.html` をブラウザで開きます。単独版は対象の課題フォルダ内の `index.html` を開きます。
3. 音声の読み込みに必要なため、次の配置とファイル名を維持してください。各課題フォルダに、それぞれ専用のスクリプトと101個の音声ファイルがあります。

```text
Audio_Discrimination-main/
├── index.html
├── script.js
├── pitch_discrimination/
│   ├── index.html
│   ├── pitch_discrimination.js
│   └── Stimuli/  (1.flac … 101.flac)
├── formant_discrimination/
├── duration_discrimination/
└── risetime_discrimination/
```

## 注意事項

- IDはCSVのファイル名とデータに残ります。氏名の代わりに、研究用に割り当てたIDを使ってください。
- 実施前に、使用する端末とブラウザで音声再生とCSVの保存を確認してください。
- 音声が流れない場合は、タブのミュート設定と出力先を確認してください。オンラインでは通信状態、ローカルでは各課題の `Stimuli` フォルダも確認してください。
