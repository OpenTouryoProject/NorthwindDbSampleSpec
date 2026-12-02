# 実装の記録：共通（CMN）

[実装の記録](../ImplementationNotes.md) / [決定記録：共通](../Decisions/Common.md) / [共通仕様](../../HLD/Common.md)

**実装入力ではない**（[読み方](../ImplementationNotes.md#読み方)）。記録した実装：OpenTouryoProject/VerifyCaTddForOT@e44ae41（ブランチ `verify`。2026-12-02。OpenTouryoProject/OpenTouryoCodingAgentAssets#22 の 10 回目まで）。

## IMP-CMN-01 メッセージ ID

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-01](../Decisions/Common.md#dec-cmn-01-メッセージの定め方)（メッセージは文言で定め、ID は実装で決める） |
| 実装 | モジュールごとに B層の定数で持つ。受注管理は `ORDTF001`〜`ORDTF008`（[IMP-ORD-X01](./Orders.md#imp-ord-x01-メッセージ-id)）。画面に出すのは文言だけで、ID は出さない |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`MsgId*` の定数） |
| テスト | ID は期待にしていない（文言を期待にする） |

## IMP-CMN-06 共通メッセージ領域に前の知らせがあるときのエラー

| 項目 | 内容 |
| :--- | :--- |
| 対象 | DEC-CMN-06（取り消し。[DEC-CMN-10](../Decisions/Common.md#dec-cmn-10-共通メッセージ領域で検証エラーと直前の-0-件の知らせが重なるとき) で「両方出す」に決め直した＝今は定めないではない） |
| 実装 | 決め直しのとおり、関連チェックのエラーと直前の 0 件の知らせを両方出す（エラー → 情報。1 件 1 行）。項目単位の違反のときも 0 件の知らせを残す（DEC-CMN-11）。ケース 1・2・3 とも同じ。<br>4 回目までの実装は、共通メッセージ領域が 1 つの文言だけを持ち、関連チェックのエラーが前の情報を置き換えていた（ケース 2 は 6 回目、ケース 1・3 は 8 回目で直した） |
| 場所 | ケース 1・2：`OrdTfController`（`Search`）とビュー、ケース 3：`Aspx/OrdTf/OrdTf.aspx.cs` |
| テスト | 決定のとおり期待にする |

## IMP-CMN-07 DB への接続・実行の失敗（ERR-DB）

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-07](../Decisions/Common.md)（画面での振る舞いは定めない） |
| 実装 | 画面のコード（コントローラ・コードビハインド）は DB の例外を捕まえず、OpenTouryo の基盤の異常終了の処理に任せる（基盤のエラー画面へ移る）。共通仕様 7 節の文言「データベースに接続できませんでした。…」は出さない |
| 場所 | 各画面のコントローラ（例外の処理を書いていない） |
| テスト | 期待にしていない（DB を落とせない） |

## IMP-CMN-09 ページ番号の入力で整数として受ける値

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-09](../Decisions/Common.md#dec-cmn-09-ページ番号の入力で整数として受ける値) |
| 実装 | ケース 2：前後の空白を除き、符号付きの整数として読む（`BigInteger.TryParse`。`AllowLeadingSign`・`InvariantCulture`）。` 3 `・`+3`・`03` は 3 として移る。<br>ケース 1・3：`^-?[0-9]+$` に合う値だけを整数とする。` 3 `・`+3` は整数でないとして移らず、`03` は 3 として移る。<br>全角の数字（`３`）は、どのケースも整数でないとして移らないと見込む。**確かめていない**（すべてコードの読みだけ） |
| 場所 | ケース 2：`MVC_Sample_Core/MVC_Sample/Controllers/OrdTfController.cs`（`ParsePageNo`）、ケース 1：`MVC_Sample/MVC_Sample/Controllers/OrdTfController.cs`（`ParsePageInput`）、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTf.aspx.cs`（`ParsePageInput`） |
| テスト | 期待にしていない（半角の整数の範囲外と、空・数値でない・小数だけを期待にする） |
