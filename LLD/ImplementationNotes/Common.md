# 実装の記録：共通（CMN）

[実装の記録](../ImplementationNotes.md) / [決定記録：共通](../Decisions/Common.md) / [共通仕様](../../HLD/Common.md)

**実装入力ではない**（[読み方](../ImplementationNotes.md#読み方)）。記録した実装：OpenTouryoProject/VerifyCaTddForOT@0f5d460（ブランチ `verify`。2026-12-10。OpenTouryoProject/OpenTouryoCodingAgentAssets#22 の 29 回目まで）。

## IMP-CMN-01 メッセージ ID

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-01](../Decisions/Common.md#dec-cmn-01-メッセージの定め方)（メッセージは文言で定め、ID は実装で決める） |
| 実装 | モジュールごとに B層の定数で持つ。受注管理は `ORDTF001`〜`ORDTF009`（[IMP-ORD-X01](./Orders.md#imp-ord-x01-メッセージ-id)）。画面に出すのは文言だけで、ID は出さない。画面のコードは、戻りの ID（`MsgIdShipped`・`MsgIdConflict`・`MsgIdNotFound`）で遷移先と表示を分ける（3 つのケースとも） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`MsgId*` の定数）。ID で分けるのは、ケース 1・2：`OrdTfController`（`Edit`・`Save`）、ケース 3：`OrdTfEdit.aspx.cs`・`OrdTfShip.aspx.cs` |
| テスト | ID は期待にしていない（文言を期待にする） |

## IMP-CMN-06 共通メッセージ領域に前の知らせがあるときのエラー

| 項目 | 内容 |
| :--- | :--- |
| 対象 | DEC-CMN-06（取り消し。[DEC-CMN-10](../Decisions/Common.md#dec-cmn-10-共通メッセージ領域で検証エラーと直前の-0-件の知らせが重なるとき) で「両方出す」に決め直した＝今は定めないではない） |
| 実装 | 決め直しのとおり、関連チェックのエラーと直前の 0 件の知らせを両方出す（エラー → 情報。1 件 1 行）。項目単位の違反のときも 0 件の知らせを残す（DEC-CMN-11）。ケース 1・2・3 とも同じ。<br>4 回目までの実装は、共通メッセージ領域が 1 つの文言だけを持ち、関連チェックのエラーが前の情報を置き換えていた（ケース 2 は 6 回目、ケース 1・3 は 8 回目で直した） |
| 場所 | ケース 1：`MVC_Sample/MVC_Sample/Controllers/OrdTfController.cs`（`Search`・`ShowError`・`ShowList`）と `Views/OrdTf/Index.cshtml`（`#messageArea`）、ケース 2：`MVC_Sample_Core/MVC_Sample/Controllers/OrdTfController.cs`（同じ 3 つ）と `Views/OrdTf/_OrdTfMessages.cshtml`、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTf.aspx.cs`（`UOC_footerScreen_btnMain1_Click`・`ShowError`・`ShowList`・`RenderMessages`） |
| テスト | 決定のとおり期待にする（3 つのケースの `OrdTfScreenTests`） |

## IMP-CMN-07 DB への接続・実行の失敗（ERR-DB）

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-07](../Decisions/Common.md)（画面での振る舞いは定めない） |
| 実装 | 画面のコード（コントローラ・コードビハインド）も B層も DB の例外を捕まえず、OpenTouryo の基盤の異常終了の処理に任せる（基盤のエラー画面へ移る）。共通仕様 7 節の文言「データベースに接続できませんでした。…」は出さない。3 つのケース・5 画面とも同じ。<br>Ajax の要求（ケース 1・2 の出荷ダイアログ、登録・編集の顧客・商品の情報）では、出荷ダイアログは JSON でない応答をダイアログの中に差し込み、顧客・商品の情報は画面を変えないと見込む。**確かめていない**（コードの読みだけ） |
| 場所 | ケース 1・2：`OrdTfController.cs`（全アクション。例外の処理を書いていない）・`ordtf-ship.js`（`handle`）・`Views/OrdTf/Edit.cshtml`（顧客・商品の `fetch`）、ケース 3：`Aspx/OrdTf/*.aspx.cs`、B層：`Shared/Business/OrdTfBusiness.cs` |
| テスト | 期待にしていない（DB を落とせない） |

## IMP-CMN-09 ページ番号の入力で整数として受ける値

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-09](../Decisions/Common.md#dec-cmn-09-ページ番号の入力で整数として受ける値) |
| 実装 | ケース 2：前後の空白を除き、符号付きの整数として読む（`BigInteger.TryParse`。`AllowLeadingSign`・`InvariantCulture`）。` 3 `・`+3`・`03` は 3 として移る。<br>ケース 1・3：Enter の画面の script と、サーバの両方が `^-?[0-9]+$` で確かめる。合わない値は、script が今のページ番号に戻して送らない。` 3 `・`+3` は移らず、`03` は 3 として移る。<br>全角の数字は、どのケースも整数でないとして移らないと見込む。**確かめていない**（コードの読みだけ） |
| 場所 | ケース 2：`MVC_Sample_Core/MVC_Sample/Controllers/OrdTfController.cs`（`ParsePageNo`）、ケース 1：`MVC_Sample/MVC_Sample/Controllers/OrdTfController.cs`（`ParsePageInput`）と `Views/OrdTf/Index.cshtml`（ページ番号の Enter の script）、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTf.aspx.cs`（`ParsePageInput`）と `OrdTf.aspx`（同じ script） |
| テスト | 期待にしていない（半角の整数の範囲外と、空・数値でない・小数だけを期待にする） |

## IMP-CMN-14 日付の入力途中の値の後、次の操作の後の日付欄

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-14](../Decisions/Common.md)（定めない） |
| 実装 | ケース 2：受注一覧の受注日は `type="date"`。入力途中の値は、検索のときだけ画面の script が送信を止めて項目の直下に形式の違反を出す。ページ移動・ページ番号の入力・並べ替えは止めないので、ブラウザが空として送り、サーバが空で描き直す（欄は空になる）と見込む。**確かめていない**（コードの読みだけ）。<br>ケース 1・3：受注一覧の受注日は文字の入力（`yyyy/MM/dd`）で、入力途中の値は起こらない（入れた文字はサーバに届き、DEC-CMN-12 の「入れた値のまま」に当たる） |
| 場所 | ケース 2：`MVC_Sample_Core/MVC_Sample/Views/OrdTf/Index.cshtml`（受注日の `type="date"`・送信の script）、`Controllers/OrdTfController.cs`（`Move`・`Sort`・`Display`）。ケース 1：`MVC_Sample/MVC_Sample/Views/OrdTf/Index.cshtml`。ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTf.aspx` |
| テスト | 期待にしていない（ケース 2 の `OrdTfScreenTests`「メッセージ_前の検索のエラーは次の操作の後に消える」は、入力途中の値のとき欄の値を見ない。ケース 1・3 は場面が無い） |
