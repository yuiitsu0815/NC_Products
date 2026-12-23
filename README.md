# NC_Products

Nemoharu Creative の配布用ツールのダウンロード置き場です。ファイルは [Releases](https://github.com/yuiitsu0815/NC_Products/releases) にあります。
Downloads for Nemoharu Creative tools. Files are on the [Releases](https://github.com/yuiitsu0815/NC_Products/releases) page.

ソースコードはここには置いていません。
Source code is not hosted here.

## ツール / Tools

| ツール / Tool | 内容 / Description | 対応 / Requirements |
| --- | --- | --- |
| NC_SmartScreenShot | シーケンスマーカーの位置のフレームを PNG（8/16bit）・JPEG で一括書き出しする Premiere Pro プラグイン<br>A Premiere Pro plugin that exports the frames at your sequence markers as PNG (8/16-bit) or JPEG in one go | Premiere Pro 2025 (25.6+) – 2027 / Windows・macOS |
| NC_AudioAnalyzer | DAW のマスターに挿して、いま鳴っている音を一画面で見るアナライザー（VST3 プラグイン＋スタンドアロン版）<br>An all-in-one analyzer for your DAW's master that shows what is playing right now on one screen (VST3 plug-in + standalone) | Windows 10 / 11 (64-bit)・VST3 DAW |
| NC_MarkerCut_PreComp | マーカーの位置でコンポを区切り、区間ごとの CUT コンポ（CUT_01, CUT_02 …）を一度に作る After Effects スクリプト<br>An After Effects script that splits a comp at its markers and creates a CUT comp (CUT_01, CUT_02 …) for each section in one go | After Effects 2026 – 2027 / Windows（日本語版で確認済み / tested on the Japanese version） |
| NC_SmartPrecomp | 選んだレイヤーを前後に余白を付けてプリコンポーズし、IN / OUT のマーカーを付ける After Effects スクリプト<br>An After Effects script that precomposes the selected layers with handles before and after, and adds IN / OUT markers | After Effects 2026 – 2027 / Windows（日本語版で確認済み / tested on the Japanese version） |
| NC_ColorPalette | 色をグループごとに登録しておき、選んだレイヤー（シェイプ・テキスト・平面）の色をワンクリックで変える After Effects のパネル<br>An After Effects panel that keeps your colors in groups and changes the color of the selected layers (shape, text, solid) with one click | After Effects 2026 – 2027 / Windows（日本語版で確認済み / tested on the Japanese version） |
| NC_CameraCuts | Unreal Engine のカメラカットを CSV に書き出し、After Effects でレンダー映像をカットごとに分けて、カメラ別にプリコンポーズする 2 本組のスクリプト<br>A pair of scripts that exports Unreal Engine camera cuts to CSV, then splits the rendered footage at those cuts in After Effects and precomposes it per camera | Unreal Engine 5.1+（5.8.4 で確認済み / tested on 5.8.4）・After Effects 2026 – 2027 / Windows（日本語版で確認済み / tested on the Japanese version） |

## インストール / Install

**Premiere Pro プラグイン（`.ccx`） / Premiere Pro plugins (`.ccx`)**

1. Release から使う言語の `.ccx`（`_ja` = 日本語 / `_en` = English）をダウンロード
   Download the `.ccx` for your language (`_ja` = Japanese / `_en` = English) from Releases
2. ダブルクリックしてインストール（Creative Cloud にサインインしておく）
   Double-click it to install (sign in to Creative Cloud first)

**NC_AudioAnalyzer（`.exe`）**

1. Release から `NC_AudioAnalyzer-Setup-<版>.exe` をダウンロードして実行（日本語・英語共通）
   Download and run `NC_AudioAnalyzer-Setup-<version>.exe` from Releases (Japanese & English)
2. 「Windows によって PC が保護されました」と出たら「詳細情報」→「実行」
   If Windows shows "Windows protected your PC", click "More info" → "Run anyway"

**After Effects スクリプト（`.zip` の中の `.jsx`・`.jsxbin`） / After Effects scripts (`.jsx` or `.jsxbin` in a `.zip`)**

1. Release から `.zip` をダウンロードして展開
   Download the `.zip` from Releases and unzip it
2. After Effects の「ファイル → スクリプト → スクリプトファイルを実行」で `.jsx`（または `.jsxbin`）を選ぶ（After Effects の `Scripts` フォルダに置くと「ファイル → スクリプト」に並ぶ）
   Run the `.jsx` (or `.jsxbin`) from File → Scripts → Run Script File in After Effects (put it in the After Effects `Scripts` folder to list it under File → Scripts)
3. パネルのスクリプト（NC_ColorPalette）は `Scripts\ScriptUI Panels` フォルダに置いて再起動すると、「ウィンドウ」メニューから開ける
   Put panel scripts (NC_ColorPalette) in the `Scripts\ScriptUI Panels` folder and restart to open them from the Window menu

**NC_CameraCuts の Unreal Engine 用スクリプト（`.py`） / Unreal Engine script in NC_CameraCuts (`.py`)**

1. 必要なプラグインと手順は、`.zip` の中の `README.md` を見る
   See `README.md` in the `.zip` for the required plugins and steps

## 利用規約 / Terms of Use

ダウンロードした時点で[利用規約](https://nemoharu-creative.com/terms)に同意したものとみなします。
By downloading, you agree to the [Terms of Use](https://nemoharu-creative.com/terms).
