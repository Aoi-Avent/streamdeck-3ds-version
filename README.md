# 3DS Stream Deck

> **English summary:** Turn a New Nintendo 3DS (homebrew) into a Stream Deck-style remote pad for a Windows PC over your home LAN: macro buttons, OBS control, a touchpad mouse, and text input (an iPhone-style flick keyboard and a QWERTY keyboard). The 3DS app is written in C (libctru / citro2d); the PC server is Python 3 (no extra libraries). Documentation is mostly in Japanese. This is an unofficial hobby project and is not affiliated with Nintendo.

New Nintendo 3DS LLをPCのリモートパッド（Stream Deck風）にするプロジェクトです。3DSの下画面のボタンをタップすると、Wi-Fi経由でPCにキー送信・アプリ起動・OBS操作などを実行させます。

- **3DS側**：タッチ入力と表示だけ（C言語、libctru、citro2d）
- **PC側**：Windows、Python 3。TCPサーバー（9650）で受けて実行し、設定の正本を持つ

## ダウンロード（このリポジトリの使い方）

このリポジトリには、次の2つのファイルを置いています。

| ファイル | 中身 |
| --- | --- |
| `3ds-streamdeck-github.zip` | プロジェクト一式（3DS側のソースコード、PC側サーバー、仕様書などのドキュメント）。**まずこちらをダウンロードして展開してください** |
| `3ds-streamdeck.3dsx` | ビルド済みの3DSアプリ本体。自分でビルドしなくても、こちらを実機に入れれば使えます（PC側サーバーはZIPの中の `pc/` を使います） |

はじめ方は、ZIPを展開してから、下の「PC側のセットアップ」と「3DS側のセットアップ」の順に進めてください。初心者向けの手順は、ZIPの中の `docs/GUIDE_BEGINNER.md` にもあります。

紹介記事（note）：[New 3DS LLを「Stream Deck」にしてみた](https://note.com/aoi_avent/n/nd335c3438925)

## 現在の状態（2026-11-27）

| 部分 | 状態 |
| --- | --- |
| PC側（認証・設定画面・プロファイル・OBS） | 完成。実機で動作確認済み（Windowsのキー送信、実OBSの録画開始/停止まで） |
| 3DS側（ボタン画面） | 完成。ビルド・起動・接続・ボタン操作・ページ切替・再接続を実機で確認済み |
| タッチパッド（マウスの代わり。仕様は第9章） | 実機で**ほぼ正常**（ユーザー報告 2026-11-19。ドラッグは一度失敗して修正済み）。PC上のテストも通る（`test_mouse.py` 30/30、`3ds/test/pad_test.c` 60/60） |
| 文字入力・Aの中クリック・管理者起動（第10・11章） | 書き終え、PC上のテストは通る（`test_text.py` 20/20）。**3DSの実機は未確認**（`CHECKLIST.md` のE18〜E25） |
| フリックキーボード（iPhone風テンキー。第12章） | **コードあり。実機で make 成功・画面表示・メモ帳への入力まで確認済み（2026-11-28）。残りは `CHECKLIST.md` のF3〜F18**（PC上のテストも通る：`test_ime.py` 46/46、3DS側のC 3本）。見た目の設計は `docs/design/flick/`（模擬描画は `preview/`） |
| QWERTYキーボード（英語のみ。第13章） | **コードあり。実機は未確認（`CHECKLIST.md` のF20〜F25）。** フリック画面のヘッダーの「QWERTY」ボタンで切り替え。Ctrl・Alt・Win のショートカットも打てる |

次にやること：実機で `CHECKLIST.md` のE18〜E25（文字入力・Aの中クリック・管理者起動）。並行して、フリックキーボードのビルドと実機確認（`CHECKLIST.md` のF0〜F18。F1はiPhoneとの照合）。やさしい手順は `docs/GUIDE_BEGINNER.md`、通信仕様は `docs/SPEC.md`。

## ZIPの中の構成

| 場所 | 中身 |
| --- | --- |
| `pc/` | PC側（Windows、Python 3）。`server.py` が本体。`config.json`（設定の正本）、`profiles/`（標準プロファイル）、`test_*.py`（テスト） |
| `3ds/` | 3DS側（C、libctru / citro2d）。`source/` が本体、`Makefile` でビルド。`test/` は、PC上でコンパイルして動かせるテスト |
| `docs/` | 仕様書（`SPEC.md`が正本）、初心者向け手順（`GUIDE_BEGINNER.md`）、確認表（`CHECKLIST.md`）、設計（`design/`）、各回の変更メモ（`changes/`） |
| `docs/HANDOFF*.md`、`docs/prompts/` | AI（Claude）と作業を引き継ぐためのメモ。使うだけなら読まなくて大丈夫です |

注意：ZIPを展開すると `3ds-streamdeck/` フォルダができます。以下の説明のパスは、そのフォルダの中を指します。

注意：`pc/watch_streamdeck.bat` と `pc/silent_watch.vbs`（サーバーの見張り・自動起動用）は、`C:\3ds-streamdeck\pc` に置いている前提で書かれています。別の場所で使うときは、中のパスを書き換えてください。

ビルド済みの `.3dsx` は、このリポジトリのトップに `3ds-streamdeck.3dsx` として置いてあります。自分でビルドするときは「3DS側のセットアップ」を見てください。

## 安全について（先に読む）

- PCサーバー（ポート9650）は、同じネットワークの機器から接続できます。**自宅など、信頼できるネットワークだけで使ってください。** 公共のWi-Fiでは起動しないでください
- 接続には、起動ごとに画面に出るペアリングコード（6桁）か、保存済みのトークンが必要です。認証前のメッセージは全て無視され、5秒で切断されます
- 設定画面（`http://127.0.0.1:9651/`）は、このPCからだけ開けます。別のPCからは開けません
- 設定には `launch`（アプリ起動）や `script`（スクリプト実行）があります。`config.json` を他人から受け取ったときは、中身を確認してから使ってください
- ファイアウォールは、Pythonに**プライベートネットワークだけ**の通信を許可してください

## PC側のセットアップ（Windows）

1. Python 3 をインストールする（追加ライブラリは不要）
2. `pc/` フォルダで `python server.py` を実行する
3. 画面に出る `PAIRING CODE`（6桁）を控える。**サーバーを起動するたびに新しくなります**（ログファイルには残りません）
4. 初回に `pc/state.json` が作られ、トークンが保存されます。これを消すと、3DSは接続し直し（再ペアリング）が必要になります。他人に渡さないでください

設定を変えるときは、ブラウザで `http://127.0.0.1:9651/` を開いて保存します。保存すると、サーバーの設定と、接続中の3DSの表示が更新されます。

### プロファイル（ボタンの組み合わせ）

標準で10種類（約120キー）が入っています。一覧と「要確認」は `docs/profiles.md` を見てください。

- 起動時は `windows` から始まります
- `match` に書いたアプリが前面に来ると、自動で切り替わります（例：`obs64.exe` → OBS、`photoshop.exe` → Photoshop）
- 3DSの SELECT ボタンで、自動切替のON/OFFを切り替えます
- 手動で選ぶには、windows の3ページ目「プロファイル」から移ります。Yボタンで windows（ホーム）に戻ります。`match` が空のもの（メディア、PowerToys、定型文、テンキー、システム）には、この方法で移れます

標準プロファイルは `pc/profiles/*.json` にあります。設定画面で編集できるのは `config.json` の内容だけです。標準プロファイルを直接書き換えたときは、設定画面で一度保存するか、サーバーを再起動すると反映されます。

### OBS連携

PC側が、OBS WebSocket v5（OBS 28以降に内蔵）で操作します。追加ライブラリは不要です。

1. OBSで「ツール → WebSocketサーバー設定」を開き、「WebSocketサーバーを有効にする」をオンにする（ポートは既定の 4455）
2. 認証を有効にし、パスワードを決める
3. パスワードを次のどちらかに設定する（**`config.json` には書かないこと**）
   - `pc/obs_password.txt` を作り、1行目にパスワードを書く
   - 環境変数 `OBS_WEBSOCKET_PASSWORD`
4. OBSが別のPCにある場合だけ、環境変数 `OBS_WEBSOCKET_HOST` と `OBS_WEBSOCKET_PORT` を設定する（既定は 127.0.0.1:4455）
5. OBSを前面にすると、プロファイル「OBS」に切り替わる。「録画開始」を押して確認する

結果は3DSの上画面に出ます（例：「録画を開始しました」「OBSに接続できません」）。シーン名やマイク名はOBSの設定に合わせて `pc/profiles/obs.json` の `data` を書き換えてください（`docs/profiles.md` 参照）。

使えるOBS操作は、コード内の許可リストにあるものだけです（録画、配信、仮想カメラ、リプレイ、シーン切替、ミュート切替など）。

### exe化（任意）

1. `pip install pyinstaller`
2. `pc/build.bat` を実行する。`pc/dist/` に `3ds-streamdeck-server.exe` と、必要なファイル（`config.json`、`config_ui.html`、`profiles/`）がコピーされます
3. `state.json`、`obs_password.txt`、`logs/` は、exeと同じフォルダに作られます・置きます

### PC起動時に自動で立ち上げる

1. `Win + R` で `shell:startup` を開く
2. `3ds-streamdeck-server.exe` のショートカットを入れる

自動起動すると、ペアリングコードを見る画面がありません。コードが必要なとき（初回、`state.json` を消したあと）は、手動で起動してください。

## 3DS側のセットアップ

1. devkitPro（3DS開発用：devkitARM、libctru、citro2d、citro3d）をインストールする
2. `3ds/` で `make` を実行する。`3ds-streamdeck.3dsx` ができる（このリポジトリのトップにあるビルド済みの `.3dsx` を使ってもかまいません）
3. 実機に送る
   - 3DSでHomebrew Launcherを開いてYボタンで待機し、PCから `3dslink 3ds-streamdeck.3dsx` を実行する
   - または、`.3dsx` をSDカードの `/3ds/3ds-streamdeck/` に置き、Homebrew Launcherから起動する
4. 初回起動で、PCのIPアドレスとペアリングコードを入力する。入力した内容は、SDカードの `/3ds/3ds-streamdeck/config.txt` に保存される

操作：ボタンをタップで実行。LとRボタン、またはナビバーでページ切替。SELECTで自動切替のON/OFF。STARTで終了。**Xボタンでタッチパッド画面**（下記）。

### タッチパッド（マウスの代わり）

3DSの下画面をマウスパッドにできます。**初期設定はオン**です（設定画面でオフにできます）。

1. PCの設定画面（`http://127.0.0.1:9651/`）で「マウス操作を許可する」にチェックが入っているのを確認します（初期はオンです。外れていたらチェックを入れて、Save & Apply）
2. 3DSで **Xボタン**（戻るのはXかY）
3. なぞる＝カーソル移動、タップ＝左クリック（約0.25秒遅れて確定）、長押し＝右クリック、タップしてすぐ触り直してなぞる＝ドラッグ（Lを押したままなぞってもドラッグ）。左端はスクロール専用ゾーン（Circle Pad・C-stick上下でもスクロール）。その右隣が戻る/進む、上辺中央が中クリック（戻る/進むは SELECT で隠せる）。L=左クリック、R=右クリック、A=中クリック、B=文字入力（右上のボタンでも）

文字入力は、設定画面で「3DSのキーボードで打った文字を…入力することを許可する」にチェックが入っているときだけ動きます（初期オン。日本語も入ります）。

タスクマネージャなど管理者権限のアプリを操作するには、`pc/start_admin.bat` で起動します（`docs/SPEC.md` 第11章）。

くわしい動作は `docs/SPEC.md` の第9〜11章を見てください。

## トラブルシューティング

| 症状 | 確認すること |
| --- | --- |
| 3DSがつながらない | PCのIPが正しいか。Windowsファイアウォールで9650が許可されているか。3DSとPCが同じ2.4GHzのWi-Fiか |
| 認証に失敗する | ペアリングコードは**サーバーを起動するたびに変わる**。画面の最新のコードを使う。`state.json` を消した場合は、3DSの保存済みトークンが古くなっている（F2の対応後は自動で聞き直す） |
| ボタンを押してもキーが入らない | 管理者権限のアプリには、`server.py` も管理者で実行しないと送れない（`docs/powertoys.md`） |
| 定型文が入力されない／文字化けする | ゲーム、リモートデスクトップ、一部の古いアプリではUnicode入力が使えない |
| OBSが動かない | `OBSに接続できません` → OBSの起動とWebSocket設定。`認証に失敗` → パスワード。`OBSエラー: ...` → OBS側の状態（すでに録画中など） |
| 設定画面が開かない | `http://127.0.0.1:9651/` を、**サーバーを起動しているPC**で開く。別のPCからは仕様で開けません |
| ボタンの表示が変わらない | 設定画面で保存したか。エラーが出ていないか。`pc/logs/server.log` を確認 |

## 開発用のテスト（PC、Windows不要）

```
cd pc
python test_client.py --selftest   # 認証など27項目
python test_obs.py                 # OBS連携（疑似OBS）。obs_password.txt があると「パスワード未設定」の1項目が落ちる（14/15）。別の場所へ移して実行する
python test_profiles.py            # 標準プロファイルの検査
python test_mouse.py               # マウス操作（タッチパッド）30項目
python test_text.py                # 文字入力 20項目
python test_ime.py                 # フリックキーボード（かな・編集キー・chars）46項目
python test_qkey.py                # QWERTYキーボード（修飾キーつきの打鍵）25項目
```

3DSの操作判定（PC上でコンパイルして試せる。devkitProは不要）：

```
cd 3ds/test
gcc -std=c99 -Wall -Wextra -I../source pad_test.c ../source/pad.c -o pad_test
./pad_test                         # 60項目
```

フリックキーボードとQWERTYの判定も、同じようにPC上で試せます（コマンドは、各ファイルの先頭のコメントにあります）：`flick_test.c`（306）、`flick_ime_test.c`（364）、`flick_integration_test.c`（76）、`qwerty_test.c`（256）。3DS側の描画とつなぎの構文チェックは `sh syntax_check.sh`（devkitProなし）。

## 既知の未解決

- タッチパッドの3DS実ビルドと実機確認（`CHECKLIST.md` のE。結果次第で、区画の大きさ・感度・加速を調整する）
- C-stick のスクロールは、ボタン（デジタル）として読むため、反応しない可能性がある（未確認）
- アプリ内でIPだけ入れ直す機能がない（SDカードの `config.txt` を書き換える）
- OBSのシーン名・入力名は英語版の初期名。日本語版のOBSでは `pc/profiles/obs.json` の書き換えが必要
- 「要確認」ショートカット（`docs/profiles.md`）。Canva用プロファイルは未作成
- 「音量50%」キーは、F13を送るだけで音量が変わらない可能性がある（未確認）
- ペアリングコード（6桁）は、接続し直しながらの総当たりが理論上は可能。同じIPから10回失敗で5分ロックする対策は入っている

## ライセンス

MIT License
