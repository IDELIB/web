# IMAPC 仕様書

IBM i 用 IMAP クライアント IMAPC (WRKIMAP / WRKIMAPMBX と IMAP メッセージ・コマンド) の仕様書です。
使い方は [解説書](IMAPC_guide_ja.md) を参照してください。

| 項目 | 内容 |
|---|---|
| 対象 | IBM i 7.5 (PUB400 で開発・確認) |
| 言語 | ILE RPG (フリーフォーム、SQL なし)、CL、UIM、コマンド定義 |
| 通信 | TCP ソケット (QSOSRV1/QSOSRV2)、TLS は GSKit (QSOSSLSR) |
| 版 | 日本語版 (CCSID 1399)、ドイツ語版 (CCSID 273)、US 英語版 (CCSID 37) |

## 1. 概要

IMAPC は IMAP4rev1 サーバー上のメールを 5250 画面から操作するツールです。

- メールボックスの一覧 (WRKIMAPMBX) とメッセージの一覧 (WRKIMAP) を UIM のリスト画面で表示する
- メッセージの表示 (MIME デコード、HTML のテキスト化)、既読/未読の切り替え、削除、.eml への書き出し、添付ファイルの保存を行う
- 各操作は単独のコマンド (DSPIMAPMSG など) としても実行できる
- IMAP の通信と MIME の処理はサービス・プログラム IMCCLI に API としてまとめてあり、ほかのプログラムからも使える

## 2. オブジェクト構成

| オブジェクト | タイプ | 説明 |
|---|---|---|
| WRKIMAP | *CMD / *PGM | IMAP メールの処理 (メッセージ一覧) |
| WRKIMAPMBX | *CMD / *PGM | IMAP メールボックスの処理 |
| DSPIMAPMSG | *CMD | メッセージの表示 (処理プログラム IMAPMSGC) |
| DLTIMAPMSG | *CMD | メッセージの削除 (IMAPMSGC) |
| CHGIMAPMSG | *CMD | 既読フラグの変更 (IMAPMSGC) |
| CPYIMAPMSG | *CMD | メッセージの書き出し (.eml) (IMAPMSGC) |
| SAVIMAPATT | *CMD | 添付ファイルの保存 (IMAPMSGC) |
| IMAPMSGC | *PGM | 上記 5 コマンドの共通処理プログラム |
| WRKIMAPX | *PGM | WRKIMAP の UIM アクション・リスト出口プログラム |
| IMCCLI | *SRVPGM | IMAP クライアント API (モジュール IMCCLI + IMCNET) |
| IMAPC | *BNDDIR | 結合ディレクトリー (項目 `*LIBL/IMCCLI *SRVPGM`) |
| WRKIMAP | *PNLGRP | メッセージ一覧・削除確認・メッセージ表示の画面とヘルプ |
| WRKIMAPMBX | *PNLGRP | メールボックス一覧の画面とヘルプ |
| IMCMSGF | *MSGF | WRKIMAP の DEP 検査用メッセージ (IMC0001, IMC0002) |

オブジェクト間の参照はすべてライブラリー・リスト (`*LIBL`) で解決します。
コマンドの処理プログラム、ヘルプ・パネル・グループ、メッセージ・ファイル、各プログラムが結合する IMCCLI は、どのライブラリーに復元しても動作します。

### 2.1 版と配布物

| 版 | ソース・ファイル | CCSID | オブジェクト | 保管ファイル |
|---|---|---|---|---|
| 日本語 | IDELIB1/QRPGLESRC ほか | 1399 | IDELIB1 | IDELIB2/IMAPC_JP |
| ドイツ語 | IDELIB2/IMP_SRC_DE | 273 | IDELIB2 | IDELIB2/IMAPC_DE |
| US 英語 | IDELIB2/IMP_SRC_US | 37 | IDELIB2 | IDELIB2/IMAPC_US |

保管ファイルには 2 章の 16 オブジェクトが入っています (モジュールとビルド用 CL は含みません)。

## 3. アーキテクチャ

```
 WRKIMAPMBX ──5=─▶ WRKIMAP ──2/4/5/8/9=─▶ CHGIMAPMSG / DLTIMAPMSG /
   (UIM)            (UIM)                   DSPIMAPMSG / CPYIMAPMSG /
     │                │  └─ 出口 WRKIMAPX    SAVIMAPATT  ──▶ IMAPMSGC
     └────────────────┴──────────────┬───────────────────────────┘
                                     ▼
                     *SRVPGM IMCCLI (活動化グループ IMAPC)
                       IMCCLI : IMAP プロトコル、MIME デコード
                       IMCNET : ソケット、TLS (GSKit)、CCSID 変換
```

- **活動化グループ**: すべてのプログラムは `actgrp('IMAPC')` で動き、IMCCLI は `ACTGRP(*CALLER)` です。
  IMAP のセッションは活動化グループ IMAPC の中に 1 つだけ保持されます。
- **セッションの共有**: WRKIMAP は接続後に `IMC_SetActiveHandle` でセッションを登録します。
  一覧のオプションから実行されるコマンド (IMAPMSGC) と出口プログラム WRKIMAPX は `IMC_GetActiveHandle` で同じセッションを使います。
  コマンド文字列にパスワードは含まれません。
- **WRKIMAPMBX からの呼び出し**: オプション 5 は `WRKIMAP HOST(*ACTIVE) MBOX('名前')` を実行し、WRKIMAPMBX の接続とログインをそのまま使います。
- **UIM**: 一覧は `ACTOR=UIM` のリストで、オプションは `LISTACT` のコマンドとして実行されます (F4 でプロンプト可能)。
  コマンドの実行後、UIM は出口プログラム WRKIMAPX を呼び、WRKIMAPX が一覧の行を更新します (4=削除 は行を削除、それ以外はサーバーのフラグから状況を再表示)。
- **文字コード**: サーバーとの通信は UTF-8 / US-ASCII、プログラム内部はジョブの CCSID です。
  変換は IMCNET が行います。日本語版では DBCS 部分を SO/SI で囲んだ混合データになります。

## 4. コマンド

### 4.1 WRKIMAP (IMAP メールの処理)

IMAP サーバーに接続してメールボックスを選択し、メッセージの一覧を新しい順に表示します。

| キーワード | 説明 | 値 | 既定値 |
|---|---|---|---|
| HOST | ホスト名または IP アドレス (必須) | 64 文字、`*ACTIVE` | — |
| USER | ユーザー名 | 32 文字、`*NONE` | `*NONE` |
| PASSWORD | パスワード (表示しない) | 32 文字、`*NONE` | `*NONE` |
| MBOX | メールボックス | 100 文字 | `INBOX` |
| MAXMSG | 最大表示件数 | 1 - 99999 | 100 |
| PORT | ポート番号 | 数値、`*SECMODE` | `*SECMODE` |
| SECMODE | セキュリティ方式 | `*TLS` `*STARTTLS` `*NONE` | `*TLS` |
| APPID | DCM アプリケーション ID | 16 文字 | `IMAPC_CLIENT` |
| CERTMODE | 証明書検証 | `*VERIFY` `*TRUSTALL` | `*VERIFY` |

- `HOST(*ACTIVE)`: 活動化グループ IMAPC の既存のセッションを使います。USER と PASSWORD は不要です。
- DEP 検査: HOST が `*ACTIVE` 以外のとき USER と PASSWORD は必須です (IMC0001 / IMC0002)。
- `PORT(*SECMODE)`: `*TLS` は 993、それ以外は 143。

### 4.2 WRKIMAPMBX (IMAP メールボックスの処理)

| キーワード | 説明 | 値 | 既定値 |
|---|---|---|---|
| HOST | ホスト名または IP アドレス (必須) | 64 文字 | — |
| USER | ユーザー名 (必須) | 32 文字 | — |
| PASSWORD | パスワード (必須、表示しない) | 32 文字 | — |
| PATTERN | LIST コマンドの検索パターン | 32 文字 | `*` |
| PORT / SECMODE / APPID / CERTMODE | WRKIMAP と同じ | | |

件数と未読数は `STATUS (MESSAGES UNSEEN)` で取得するため、メールボックスは選択されず、状態 (\Recent など) は変わりません。

### 4.3 メッセージ・コマンド

5 つのコマンドはすべて処理プログラム IMAPMSGC を呼びます。
WRKIMAP (または WRKIMAPMBX) で開いたセッションの、選択中のメールボックスに対して動作します。
セッションがない場合は CPF9898 (アクティブな IMAP セッションがない) で終了します。

| コマンド | 機能 | パラメーター (既定値) |
|---|---|---|
| DSPIMAPMSG | メッセージの表示 | UID |
| CHGIMAPMSG | 既読フラグ (\Seen) の変更 | UID, SEEN (`*TOGGLE` / `*YES` / `*NO`) |
| DLTIMAPMSG | メッセージの削除 | UID |
| CPYIMAPMSG | メッセージを .eml に書き出す | UID, TOSTMF (`*DFT`), REPLACE (`*NO`) |
| SAVIMAPATT | 添付ファイルの保存 | UID, DIR (`*DFT`), REPLACE (`*NO`) |

UID の範囲は 1 - 4294967295 です。

## 5. 画面

### 5.1 IMAP メールの処理 (WRKIMAP / MAINPNL)

| 列 | 内容 |
|---|---|
| OPT | オプション |
| UID | メッセージの UID |
| STS | `NEW` 未読、`READ` 既読、`ANS` 返信済み、`DLT` 削除マーク付き。添付ファイルがあると末尾に `*` |
| 差出人 | From (RFC 2047 をデコード) |
| 日付 | Date |
| 件名 | Subject (RFC 2047 をデコード) |

| オプション | 実行するコマンド |
|---|---|
| 2=既読/未読 | `CHGIMAPMSG UID(&UID) SEEN(*TOGGLE)` |
| 4=削除 | `DLTIMAPMSG UID(&UID)` (削除確認画面 CNFDLT の後) |
| 5=表示 | `DSPIMAPMSG UID(&UID)` |
| 8=エクスポート | `CPYIMAPMSG UID(&UID)` |
| 9=添付保存 | `SAVIMAPATT UID(&UID)` |

ファンクション・キー: F3=終了、F4=プロンプト、F5=最新表示、F9=コマンドの再生、F10=ジョブ・ログ表示、F12=取消し、F24=キーの続き。
画面の上部にはメールボックス名と「表示件数/総件数」を表示します。

**一覧の取得**: `FETCH n:m (UID FLAGS BODYSTRUCTURE BODY.PEEK[HEADER.FIELDS (FROM DATE SUBJECT)])` を 1 回発行し、最新の MAXMSG 件を取得します。
`BODY.PEEK` のため既読にはなりません。
添付ファイルの有無は BODYSTRUCTURE から判定します (disposition が attachment、またはファイル名があるパート)。

### 5.2 メッセージの表示 (DSPPNL)

ヘッダー (From, To, Cc, Date, Subject)、添付ファイル (`Attach:` 行)、本文を 76 桁で折り返して表示します。

| キー | 動作 |
|---|---|
| 実行、F3、F12 | 戻る |
| F7=前のメッセージ | 一覧で 1 つ上 (新しい) のメッセージを表示 |
| F8=次のメッセージ | 一覧で 1 つ下 (古い) のメッセージを表示 |
| F9=添付保存 | `SAVIMAPATT DIR(*DFT) REPLACE(*NO)` と同じ。結果は画面のメッセージ行に表示 |

F7/F8 はメールボックス内の前後のメッセージに移動し、一覧に表示されていないメッセージにも移動できます。

### 5.3 IMAP メールボックスの処理 (WRKIMAPMBX)

| 列 | 内容 |
|---|---|
| メールボックス名 | LIST の名前 (IMAP の modified UTF-7 のまま表示) |
| 属性 | `\HasChildren` `\Noselect` など |
| 件数 / 未読 | STATUS の MESSAGES / UNSEEN |

オプション 5=メッセージの処理 で WRKIMAP を `HOST(*ACTIVE)` で起動します。

## 6. メッセージの処理

### 6.1 表示 (DSPIMAPMSG)

1. `UID FETCH uid (BODY.PEEK[HEADER.FIELDS (FROM TO CC DATE SUBJECT CONTENT-TYPE CONTENT-TRANSFER-ENCODING)])` でヘッダーを取得します。
2. `UID FETCH uid (BODY.PEEK[TEXT]<0.262144>)` で本文の先頭 256 KB を取得します。どちらも既読にはしません。
3. ヘッダー値は RFC 2047 (`=?charset?B|Q?...?=`) をデコードします。
4. 本文の処理:
   - multipart は最大 5 階層まで探し、最初の text/plain を表示します。text/plain がなければ text/html を表示します。
   - Content-Transfer-Encoding (base64、quoted-printable、7bit、8bit) を戻します。
   - charset (UTF-8、ISO-2022-JP、Shift_JIS/MS932、EUC-JP、ISO-8859-1、US-ASCII) をジョブの CCSID に変換します。charset がなく ESC `$` を含む場合は ISO-2022-JP とみなします。
5. 添付ファイルは `Attach:  名前 (type, 約 nKB)` の形式で一覧表示します。本文が 256 KB を超える場合は、以降の添付ファイルが表示されない可能性がある旨を表示します。

### 6.2 HTML のテキスト化

| 対象 | 処理 |
|---|---|
| タグ | 除去。`<br>` `<p>` `<div>` `<tr>` `<li>` `<h1>`-`<h6>` などは改行 |
| 空白 | 連続する空白と改行を 1 つにまとめる (`<pre>` の中は保持) |
| コメント・スクリプト | `<!-- -->`、`<script>`、`<style>`、`<head>`、`<title>` を除去 |
| 文字参照 | `&amp;` `&lt;` `&gt;` `&quot;` `&nbsp;` などの名前付き参照と、`&#nnnn;` `&#xhhhh;` を文字に変換 |
| 表 | 入れ子のない 2 列以上の表を整形。76 桁に収まれば列をそろえ、収まらなければ 1 行目を見出しとして「見出し: 値」、1 行だけなら ` \| ` で連結。空の行と列は省略 |

### 6.3 既読フラグの変更 (CHGIMAPMSG)

`UID STORE uid +FLAGS (\Seen)` または `-FLAGS (\Seen)`。`*TOGGLE` は現在のフラグ (`UID FETCH uid (FLAGS)`) を見て反転します。

### 6.4 削除 (DLTIMAPMSG)

`UID STORE uid +FLAGS (\Deleted)` の後に `UID EXPUNGE uid` を実行します。
サーバーが UIDPLUS 拡張に対応していない場合は、ほかのメッセージを消さないように削除を行わず、エラーにします。

### 6.5 書き出し (CPYIMAPMSG)

`UID FETCH uid (BODY.PEEK[])` で取得したメッセージ全体を、UTF-8 (CCSID 1208)、改行 CRLF のストリーム・ファイルに書き出します。
`TOSTMF(*DFT)` は `/home/<ユーザー>/imap_<UID>.eml` です。

### 6.6 添付ファイルの保存 (SAVIMAPATT)

| 項目 | 仕様 |
|---|---|
| 対象 | Content-Disposition が attachment、またはファイル名 (filename / name) があるパート |
| 保存先 | `DIR(*DFT)` は `/home/<ユーザー>` |
| ファイル名 | RFC 2047 / RFC 2231 をデコード。`/` `\` と制御文字は `_`、前後の空白とピリオドを除去、200 バイトまで |
| 内容 | base64 / quoted-printable を戻した元のバイト列 |
| CCSID 属性 | テキスト (text/* または txt, csv, xml, html などの拡張子): charset から決定。charset がなければ内容から ISO-2022-JP=5054、UTF-8=1208、その他の 8 ビット=943、ASCII のみ=819。それ以外のファイル: 65535 |
| REPLACE(*NO) | 同名のファイルがあれば書き込まず、そのファイルを失敗として数える |

一部のファイルを保存できなかった場合は、件数と最初のエラーをメッセージで返します。

## 7. 通信とセキュリティ

| 項目 | 仕様 |
|---|---|
| SECMODE(*TLS) | 接続直後に TLS (既定ポート 993) |
| SECMODE(*STARTTLS) | 平文で接続し `STARTTLS` の後に TLS (既定ポート 143) |
| SECMODE(*NONE) | 暗号化なし (パスワードも平文で送られる) |
| APPID | DCM のアプリケーション ID。接続前に QSYRGAP でクライアント・アプリケーションとして登録を試みる |
| APPID の代替 | 登録に必要な権限 (*ALLOBJ / *SECADM) がない場合や、アプリケーション ID で TLS を開始できない場合は、*SYSTEM 証明書ストアで再試行する |
| CERTMODE(*VERIFY) | サーバー証明書を検証する |
| CERTMODE(*TRUSTALL) | 検証しない (推奨しない) |
| 接続のタイムアウト | 30 秒 |
| 認証 | `LOGIN` コマンド (ユーザー名とパスワードを引用符付き文字列で送信) |

## 8. メッセージ

| ID | 重大度 | 内容 |
|---|---|---|
| IMC0001 (IMCMSGF) | 30 | パラメーター USER が必要 (HOST が *ACTIVE 以外) |
| IMC0002 (IMCMSGF) | 30 | パラメーター PASSWORD が必要 (HOST が *ACTIVE 以外) |
| CPF9898 *ESCAPE | 40 | 接続・ログイン・選択の失敗、メッセージがない、削除できないなど |
| CPF9898 *COMP | — | 既読にした、削除した、書き出した、保存したなど |

## 9. IMCCLI API

サービス・プログラム IMCCLI の公開手続きです (シグニチャー `IMCCLI_V1`、プロトタイプは IMCCLI_H)。
戻り値は `IMC_OK (0)`、`IMC_NO (1)`、`IMC_BAD (2)`、`IMC_ERR (-1)` です。
応答バッファーはヒープに確保され、呼び出し側が `IMC_Free` で解放します。行の区切りは x'25' です。

| 手続き | 機能 |
|---|---|
| IMC_Connect | 接続 (host, port, secMode, appId, timeout, certMode)。セッション・ハンドルを返す |
| IMC_Login / IMC_Logout / IMC_Disconnect | ログイン、ログアウト、切断 |
| IMC_Noop | NOOP |
| IMC_Select | メールボックスの選択 (EXISTS / RECENT を返す) |
| IMC_List | LIST |
| IMC_Status | STATUS (MESSAGES, UNSEEN)。選択はしない |
| IMC_Search | UID SEARCH |
| IMC_Fetch | UID FETCH |
| IMC_Store | UID STORE (+ / - / 置換) |
| IMC_Expunge | EXPUNGE |
| IMC_Append | APPEND (ジョブ CCSID のテキストを UTF-8、CRLF で送信) |
| IMC_Command | 任意のコマンド (タグは自動付与) |
| IMC_HasCapability | CAPABILITY に指定の機能があるか |
| IMC_Free | 応答バッファーの解放 |
| IMC_LastError | 最後のエラーの文字列 |
| IMC_RegisterApp | DCM アプリケーション ID の登録 (QSYRGAP) |
| IMC_GetActiveHandle / IMC_SetActiveHandle | 活動化グループ内で共有するセッション |
| IMC_GetHeader | FETCH 応答からヘッダー値を取り出す (折り返し行を結合) |
| IMC_DecodeHeader | RFC 2047 のデコード |
| IMC_DecodeBody | Content-Transfer-Encoding と charset をデコードしてジョブ CCSID に変換 |
| IMC_DecodeRaw | Content-Transfer-Encoding だけを戻す (添付ファイルの元のバイト列) |
| IMC_CutMixed | SO/SI を壊さずに指定バイト数で切る |

## 10. ビルド

日本語版は `IDELIB1/QMAKESRC(MIMAPC)`、ドイツ語版と US 版は各ソース・ファイルのメンバー `M_IMAPC` でビルドします。

1. CRTRPGMOD: IMCNET, IMCCLI
2. CRTSRVPGM: IMCCLI (EXPORT(*SRCFILE)、`ACTGRP(*CALLER)`)
3. CRTBNDDIR / ADDBNDDIRE: IMAPC に `*LIBL/IMCCLI *SRVPGM`
4. CRTPNLGRP: WRKIMAP, WRKIMAPMBX
5. CRTBNDRPG: WRKIMAP, WRKIMAPX, WRKIMAPMBX, IMAPMSGC (`TGTCCSID(*JOB)`)
6. CRTMSGF / ADDMSGD: IMCMSGF (IMC0001, IMC0002)
7. CRTCMD: 7 コマンド (`PGM(*LIBL/...)`、`HLPPNLGRP(*LIBL/...)`、WRKIMAP は `MSGF(*LIBL/IMCMSGF)`)

- ビルド先のライブラリーはライブラリー・リストに入っている必要があります (MIMAPC は ADDLIBLE、M_IMAPC は先頭に追加)。
- M_IMAPC は実行中だけジョブの CCSID を版の CCSID (273 / 37) にし、終了時に元に戻します。
- ドイツ語版と US 版のソース・ファイルでは、メンバー名の衝突を避けるためコマンドを `C_`、パネルを `P_`、バインダー・ソースを `B_IMCCLI` という名前にしています。

## 11. 制限事項

- 表示する本文は先頭 256 KB まで。
- 一覧の件数は MAXMSG (最大 99999) まで。
- 削除にはサーバーの UIDPLUS 拡張が必要。
- メールボックス名は modified UTF-7 のまま表示 (デコードしない)。
- ジョブの CCSID で表せない文字は代替文字になる (ドイツ語版・US 版での日本語など)。
- ドイツ語版と US 版はオブジェクト名が同じため、同じライブラリーに同時に置けない。
- 認証は LOGIN のみ (OAuth などには未対応)。
