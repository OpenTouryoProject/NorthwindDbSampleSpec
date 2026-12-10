# 実装の記録：受注管理（ORD）

[実装の記録](../ImplementationNotes.md) / [決定記録：受注管理](../Decisions/Orders.md) / [イベント仕様書](../EventSpec/Orders.md)

**実装入力ではない**（[読み方](../ImplementationNotes.md#読み方)）。記録した実装：OpenTouryoProject/VerifyCaTddForOT@0f5d460（ブランチ `verify`。2026-12-10。OpenTouryoProject/OpenTouryoCodingAgentAssets#22 の 29 回目まで）。

- 3 つのケース（ケース 1：MVC_Sample・net48、ケース 2：MVC_Sample_Core・net10.0、ケース 3：WebForms_Sample）とも、SC-ORD-01〜05 を作った（ケース 1・3 の SC-ORD-02〜05 は 11 回目以降）。
- B層（`Shared/Business/OrdTfBusiness.cs`）と D層は、3 つのケースで共用する。D層は 25 回目から、1 つの表への CRUD を生成した Dao（`Shared/Dao/Dao*.cs`）で行い、ほかは `CmnDao` と SQL（`resource/Sql/OrdTf*`）で行う（IMP-ORD-X06）。
- 日付の入力：受注一覧は、ケース 1・3 が文字の入力（`yyyy/MM/dd`）、ケース 2 が `<input type="date">`（作者の判断）。受注詳細（登録・編集）と出荷ダイアログは、3 つのケースとも日付の入力。
- 2026-11-26 のレビューで決め直した・補った決定（DEC-ORD-24・27・44・66・73〜78、DEC-CMN-08）は、5 回目（受注管理の直し）で実装に入った。

## 「定めない」とした決定の実装

### IMP-ORD-10 datetime の下限より前の受注日の検索条件

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-10](../Decisions/Orders.md#dec-ord-10-datetime-の下限より前の受注日の検索条件) |
| 実装 | 形式（`yyyy/MM/dd` の存在する日付）の検査だけを行い、下限の検査はしない。値はそのまま SQL のパラメタに渡す。<br>**確かめていない**：`datetime` の範囲外の値で、パラメタの設定か実行で例外になり、基盤のエラー画面へ移る（IMP-CMN-07）と見込む<br>3 つのケースで共通（B層）。受注一覧の受注日は、ケース 1・3 が文字の入力、ケース 2 が日付の入力 |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`TryParseDate`・`SetConditions`） |
| テスト | 期待にしていない |

### IMP-ORD-11 検証エラーの直後の一覧と、他の利用者による変更

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-11](../Decisions/Orders.md#dec-ord-11-検証エラーの直後の一覧と他の利用者によるデータの変更) |
| 実装 | 「直前の表示」は、**保持した直前の条件・ページで取り直した結果**。検証エラーのとき、直前の条件（ケース 1・2 は hidden の `P*`、ケース 3 は ViewState）で検索し直して一覧を出す。そのため、間に他の利用者が受注を足す・消すと、件数・行が変わる。ケース 1・2・3 とも同じ |
| 場所 | ケース 1・2：`OrdTfController.Search`、ケース 3：`Aspx/OrdTf/OrdTf.aspx.cs`（`UOC_footerScreen_btnMain1_Click`） |
| テスト | 期待にしていない |

### IMP-ORD-12 並べ替えで、並べ替えた列の値が同じ行の並び

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-12](../Decisions/Orders.md#dec-ord-12-一覧の並べ替えで並べ替えた列の値が同じ行の並び) |
| 実装 | どの列で並べ替えても、最後のキーを受注 ID の**降順**にする（昇順で並べ替えたときも降順）。ページが重ならず抜けないため。ケース 1・2・3 で同じ（SQL を共用） |
| 場所 | `resource/Sql/OrdTfSearch.xml`（`ORDER BY` の `SELECT name="SortKey"`）、`Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfSearch`） |
| テスト | 同じ値の中の順は期待にしていない。全ページで重ならず抜けないことは B層で期待にする（`OrdTfSearch_並べ替えで同じ値が続いても全ページで重ならず抜けない`） |

### IMP-ORD-13 並べ替える列に NULL があるときの並び

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-13](../Decisions/Orders.md#dec-ord-13-一覧の並べ替えで並べ替える列に-null-があるときの並び) |
| 実装 | SQL Server の既定のまま：昇順で NULL が先頭、降順で末尾。ケース 1・2・3 で同じ（SQL を共用） |
| 場所 | `resource/Sql/OrdTfSearch.xml` |
| テスト | 期待にしていない（既定の並びで受注日が NULL の受注が末尾になることは、DEC-ORD-08 として期待にする） |

### IMP-ORD-16 並べ替えで、現在の並べ替え列・方向の示し方

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-16](../Decisions/Orders.md#dec-ord-16-一覧の並べ替えで現在の並べ替え列方向を画面に示すか)（示す。形は実装に任せる） |
| 実装 | ケース 2：見出しの `th` に `aria-sort`（`ascending`・`descending`）を付け、CSS の疑似要素で「▲」「▼」を見出しのボタンの後に出す。並べ替えを選んでいないときは、既定の並びに合わせて受注日に `descending` を付ける。<br>ケース 1・3：選んだ列の `th` に `aria-sort` と強調の class `table-active` を付ける（矢印は出さない。並べ替えを選んでいないときは付けない）。<br>どのケースも、見出しの文字には印を入れない |
| 場所 | ケース 2：`MVC_Sample_Core/MVC_Sample/Views/OrdTf/Index.cshtml`（`AriaSort`）、ケース 1：`MVC_Sample/MVC_Sample/Views/OrdTf/Index.cshtml`、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTf.aspx.cs`（`ShowList`） |
| テスト | `aria-sort` だけを期待にする（ケース 2 は受注 ID を昇順にしたときの値、ケース 1・3 は出荷ダイアログを閉じる前後で同じ値。矢印・class は期待にしない） |

### IMP-ORD-18 受注詳細の顧客住所の区切り

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-18](../Decisions/Orders.md#dec-ord-18-受注詳細の顧客住所の区切り)、DEC-ORD-45（編集）、DEC-ORD-65（帳票の宛先） |
| 実装 | 区切りは半角空白。NULL と空白だけの要素を除いて連結する。受注詳細・編集の顧客住所（顧客の 5 項目）と、帳票の宛先（出荷先の 6 項目）で同じ関数を使う。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`JoinAddress`・`AddressSeparator`） |
| テスト | 要素の順と、空の要素を詰めることだけを期待にする（区切りの文字は期待にしない。B層の `OrdTfDetail_顧客住所は空の要素を詰めて連結する`、3 つのケースの E2E `詳細_顧客住所は空の要素を詰めて連結する` など） |

### IMP-ORD-21 受注 ID の無い・数値でない受注詳細の URL

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-21](../Decisions/Orders.md#dec-ord-21-受注-id-の無い数値でない受注詳細の-url) |
| 実装 | ケース 2：アクションの引数は `int id` で、値が無い・数値でないと 0 になる。受注 0 は無いので `ERR-NOTFOUND` になり、保持された一覧状態で一覧へ戻ってエラーを出す。<br>ケース 3：受注 ID を整数として読めないときは、保持された一覧状態の一覧へ戻す（メッセージは出さない）。<br>ケース 1：引数は `int id`（MVC 5）。値が無い・数値でないと、MVC のエラーの処理に移ると見込む。**確かめていない** |
| 場所 | ケース 1・2：`OrdTfController.cs`（`Detail`）、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/OrdTfDetail.aspx.cs`（`UOC_FormInit`） |
| テスト | 期待にしていない |

### IMP-ORD-27 状況の判定で、出荷日と要求納期を時刻まで比べるか

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-27](../Decisions/Orders.md#dec-ord-27-状況の判定で出荷日と要求納期を時刻まで比べるか)（4 回目の実装の時点では「定めない」。2026-11-26 に「日付の単位で比べる」に決め直した＝今は定めないではない） |
| 実装 | 決め直しのとおり、日付の単位で比べる。出荷済：`出荷日の日付 > 要求納期の日付` なら納期遅延（同じ日は時刻に関係なく遅延にしない）。未出荷：`要求納期の日付 < 当日` なら納期遅延。<br>4 回目までの実装は、出荷済を時刻まで比べていた（5 回目で直した）<br>出荷状況の「納期遅延」の検索条件も、日付の単位で比べる。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`JudgeStatus`）、`resource/Sql/OrdTfSearch.xml`（`ShippedStatus` の `LATE`） |
| テスト | 決め直しのとおり期待にする（5 回目から。B層の `OrdTfDetail_状況の判定`・`OrdTfSearch_状況の判定は日付の単位で比べる`・`OrdTfSearch_出荷状況の納期遅延は日付の単位で比べる` など） |

### IMP-ORD-30 受注詳細（登録・編集）の項目単位の検証の文言

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-30](../Decisions/Orders.md#dec-ord-30-受注詳細登録編集の項目単位の検証の文言)、DEC-ORD-56（出荷ダイアログ） |
| 実装 | 項目の直下に出す文言（「〈項目〉は必須です。」の形を基本にした）：<br>・必須：「顧客は必須です。」「担当者は必須です。」「受注日は必須です。」「商品は必須です。」「単価は必須です。」「割引率は必須です。」「数量は必須です。」「出荷日は必須です。」「配送業者は必須です。」<br>・存在：「指定された顧客は存在しません。」「指定された担当者は存在しません。」「指定された配送業者は存在しません。」「指定された商品は存在しません。」<br>・形式：「受注日は yyyy/MM/dd の形式で指定してください。」「要求納期は yyyy/MM/dd の形式で指定してください。」「出荷日は yyyy/MM/dd の形式で指定してください。」<br>・数値：「送料は 0 以上の数値で指定してください。」「単価は 0 以上の数値で指定してください。」「割引率は 0 以上 1 以下の数値で指定してください。」「数量は 1 以上の整数で指定してください。」<br>・桁数：「最大 n 文字で入力してください。」<br>・画面の即時の検査（3 つのケース）：「単価は 0 以上の数値で入力してください。」「割引率は 0 以上 1 以下の数値で入力してください。」「数量は 1 以上の整数で入力してください。」「送料は 0 以上の数値で入力してください。」（B層の文言と語尾が違う）<br>・日付の入力途中（3 つのケース）：「日付は yyyy/MM/dd の形式で指定してください。」（ケース 1・2 の出荷ダイアログは「出荷日は yyyy/MM/dd の形式で指定してください。」） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`ValidateSave`・`UOC_OrdTfShipSave`・`CheckLength`）、ケース 1・2：`Views/OrdTf/Edit.cshtml`・`ordtf-ship.js`、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx(.cs)`・`OrdTfShip.aspx(.cs)` |
| テスト | 期待にしていない（どの項目に空でない違反が出るかを確かめる） |

### IMP-ORD-31 受注日が要求納期より後のときの文言

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-31](../Decisions/Orders.md#dec-ord-31-受注日が要求納期より後のときの文言) |
| 実装 | 「要求納期は受注日以降の日付を指定してください。」（関連チェック。共通メッセージ領域）。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`MsgDateRelation`） |
| テスト | 期待にしていない（関連チェックとして共通メッセージ領域に空でないエラーが出ることを確かめる） |

### IMP-ORD-33 出荷先の上書きの確認の文言

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-33](../Decisions/Orders.md#dec-ord-33-出荷先の上書きの確認の文言) |
| 実装 | 「入力済みの出荷先を、選択した顧客の住所で上書きします。よろしいですか？」（3 つのケースで同じ）。<br>ケース 1・2：ブラウザの `window.confirm`。<br>ケース 3：基盤の Yes/No のダイアログ（`ShowYesNoMessageDialog`。表題「確認」） |
| 場所 | ケース 1・2：`Views/OrdTf/Edit.cshtml`（`MSG_OVERWRITE`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`MsgOverwrite`・`CustomerID_Changed`） |
| テスト | 期待にしていない（確認が出ることと、取り消すと上書きしないことを確かめる） |

### IMP-ORD-38 受注詳細（登録・編集）の数値の上限と小数の桁

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-38](../Decisions/Orders.md#dec-ord-38-受注詳細登録編集の数値の上限と小数の桁) |
| 実装 | 登録・編集の上限は DB の型の範囲：送料・単価は `money` の上限（922337203685477）、数量は `smallint` の上限（32767）、割引率は 1。超えると数値の違反（IMP-ORD-30 の文言。B層で検査し、画面の即時の検査は下限だけ）。<br>小数の桁は検査しない（DB の型に渡したときの丸めに任せる。**丸め方は確かめていない**）。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`ValidateSave`・`MaxMoney`・`MaxQuantity`） |
| テスト | 期待にしていない |

### IMP-ORD-41 編集で、廃番商品の行の選択肢に「（廃番）」を付けるか

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-41](../Decisions/Orders.md#dec-ord-41-編集で廃番商品の行の選択肢に廃番を付けるか) |
| 実装 | 付けない。その行の選択肢に、商品マスタの商品名をそのまま足す（3 つのケースで同じ） |
| 場所 | ケース 1：`MVC_Sample/MVC_Sample/Models/ViewModels/OrdTfEditViewModel.cs`（`ProductOptionsFor`）、ケース 2：`MVC_Sample_Core/MVC_Sample/Views/OrdTf/Edit.cshtml`（`ProductOptionsFor`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`ProductOptionsFor`） |
| テスト | 期待にしていない（選択状態で残ることだけを確かめる） |

### IMP-ORD-42 商品の単価が NULL のときの明細の単価の初期値

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-42](../Decisions/Orders.md#dec-ord-42-商品の単価が-null-のときの明細の単価の初期値) |
| 実装 | 単価の欄を空にする。そのまま保存すると「単価は必須です。」（3 つのケースで同じ） |
| 場所 | ケース 1・2：`OrdTfController.ProductInfo`（`unitPrice` を空で返す）・`Views/OrdTf/Edit.cshtml`（`loadProduct`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`LineProduct_Changed`） |
| テスト | 期待にしていない |

### IMP-ORD-44 在庫超過の警告（複数の行が超えたとき）

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-44](../Decisions/Orders.md#dec-ord-44-在庫超過の警告の表示先)（4 回目の実装の時点では、複数の行が超えたときの出し方は定めない。2026-11-26 に「超える行が残る間は消さない」と補った） |
| 実装 | 共通メッセージ領域に「在庫数を超えています。」を 1 行だけ出す（行ごとには出さない）。数量・商品・行が変わるたびに全行で判定し、超える行が 1 行でも残る間は消さない（在庫が空の行は数えない）。<br>4 回目までの実装は、変えた行だけで判定し、ほかの行が超えていても消していた（5 回目で直した）<br>ケース 1・2 は画面の script で、ケース 3 は値を変える操作（AutoPostBack）のたびにサーバで全行を判定し直す |
| 場所 | ケース 1・2：`Views/OrdTf/Edit.cshtml`（`refreshWarning`・`MSG_STOCK`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`RenderMessages`・`MsgStock`） |
| テスト | 補った決定のとおり期待にする（5 回目から。3 つのケースの E2E `在庫超過_超える行が残る間は警告を消さない_*`・`在庫超過_在庫が空の行は超える行に数えない` など） |

### IMP-ORD-47 保存する日付が 1753/01/01 より前のとき

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-47](../Decisions/Orders.md#dec-ord-47-保存する日付が-17530101-より前のとき)、DEC-ORD-56 ④（出荷日） |
| 実装 | 下限の検査はしない（IMP-ORD-10 と同じ）。出荷日は、受注日がある受注なら「出荷日は受注日以降を指定してください。」の検証で先に止まる。<br>**確かめていない**：受注日・要求納期と、受注日が NULL の受注の出荷日は、DB に渡したときに例外になり、基盤のエラー画面へ移ると見込む<br>3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`ValidateSave`・`UOC_OrdTfShipSave`・`MsgShippedBeforeOrder`） |
| テスト | 期待にしていない（範囲の端 `1753/01/01`・`9999/12/31` が通ることだけを B層で確かめる） |

### IMP-ORD-49 編集の保存で、読み込み時の明細を名乗るのに DB に無い行

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-49](../Decisions/Orders.md#dec-ord-49-編集の保存で読み込み時の明細を名乗るのに-db-に無い行を受け取ったとき) |
| 実装 | 保存のトランザクションの中で、受注が今持っている明細の商品 ID を DB から読み、画面が送る「読み込み時の商品 ID」と照らす。DB に無い・ほかの行が先に名乗った商品 ID の名乗りは認めず、**新しい行として扱う**（廃番・重複・存在の検査をそのまま当てる）。<br>名乗りは、商品を変えていない行を先に、次に商品を変えた行を前から順に認める。削除の印は、同じ商品の既存の行が残るときは無視する（明細が 0 行にならない）。<br>結果：検証を通る名乗り（廃番でない商品など）は、その商品の明細として**挿入され、エラーにならない**（B層のテスト `OrdTfSave_編集で読み込み時に無かった行にOriginalProductIDを付けても廃番商品は足せない` は廃番の場合）。<br>3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`LoadExistingProducts`・`ResolveOrigins`・`ValidateSave`・`UOC_OrdTfSave`） |
| テスト | 検証を外さないこと、削除の印があっても明細が 0 行にならないことを期待にする（行の扱いは期待にしない。B層の `OrdTfSave_編集で読み込み時の行だと名乗ってもDBに無ければ商品マスタに無い商品はVAL_EXISTS`・`OrdTfSave_編集で削除の印と同じ商品の行を残しても明細は1行以上残る` など） |

### IMP-ORD-54 在庫不足のときの出荷ダイアログの内訳

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-54](../Decisions/Orders.md#dec-ord-54-在庫不足err-bizのときの出荷ダイアログ)（内訳の在庫を最新にするかは定めない） |
| 実装 | 最新にする。エラーのとき、ダイアログの中身（選択肢・内訳・出荷済／未出荷の別）を DB から読み直して組み直し、入力値と保持した行バージョンだけを残す（3 つのケースとも） |
| 場所 | ケース 1・2：`OrdTfController.ShipSave`（`CallShipInit` で読み直す）、ケース 3：`Aspx/OrdTf/OrdTfShip.aspx.cs`（`UOC_dialogScreen_btnMain1_Click`・`Show`） |
| テスト | ダイアログに留まり入力が残ることだけを期待にする（内訳の値は期待にしていない） |

### IMP-ORD-56 出荷ダイアログの入力（④⑤）

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-56](../Decisions/Orders.md#dec-ord-56-出荷ダイアログの入力に受注詳細の入力の決定を広げるか) ④（出荷日が 1753/01/01 より前）・⑤（取消の加算で在庫が `smallint` の上限を超える） |
| 実装 | ④は IMP-ORD-47 のとおり。⑤は検査しない。3 つのケースで共通（B層）。<br>**確かめていない**：⑤は加算の UPDATE で算術のあふれの例外になり、トランザクションがロールバックされて基盤のエラー画面へ移ると見込む |
| 場所 | `resource/Sql/OrdTfShipIncreaseStock.sql`、`Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfShipCancel`） |
| テスト | 期待にしていない |

### IMP-ORD-61 在庫不足の商品名を列挙するときの区切りと並び

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-61](../Decisions/Orders.md#dec-ord-61-在庫不足の商品名を列挙するときの区切りと並び) |
| 実装 | 「在庫が不足しています：」の後に、商品名を全角の読点「、」で区切って続ける。並びは商品 ID の昇順（内訳の読み込みの並び）。検査の後の引き落としで 0 件になった商品は、その商品名 1 つで同じエラーにする。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`DecreaseStock`・`MsgShortSeparator`）、`resource/Sql/OrdTfShipStockLines.sql` |
| テスト | 不足するすべての商品名が含まれることだけを期待にする（B層の `OrdTfShipSave_在庫が不足する商品が複数なら全商品名を列挙する`） |

### IMP-ORD-62 在庫が NULL の商品の出荷の確定・取消

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-62](../Decisions/Orders.md#dec-ord-62-在庫unitsinstockが-null-の商品の出荷の確定取消) |
| 実装 | 在庫不足にしない（内訳でも強調しない）。確定・取消のどちらでも、在庫は NULL のまま（NULL への加減算）。商品の行バージョンは +1 する。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`DecreaseStock`）、`resource/Sql/OrdTfShipDecreaseStock.sql`・`OrdTfShipIncreaseStock.sql` |
| テスト | 期待にしていない（内訳の在庫が空であることだけ。B層の `OrdTfShipInit_内訳の在庫がNULLなら空`） |

### IMP-ORD-63 受注日が NULL の受注の「受注日 <= 出荷日」

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-63](../Decisions/Orders.md#dec-ord-63-受注日が-null-の受注で出荷日の受注日--出荷日の検証) |
| 実装 | 比べない（違反にしない）。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfShipSave`） |
| テスト | 期待にしていない |

### IMP-ORD-65 帳票の宛先の区切り

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-65](../Decisions/Orders.md)（区切りは定めない） |
| 実装 | 半角空白 1 つ。出荷先の名前・住所・市区町村・地域・郵便番号・国の順に、空（NULL・空白だけ）の要素を詰めて連結する（顧客住所と同じ部品。IMP-ORD-18）。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfReport` の `ShipToText`・`JoinAddress`・`AddressSeparator`） |
| テスト | 各要素が順に含まれることと、空の要素が詰められることだけを期待にする（区切りの文字は期待にしない） |

### IMP-ORD-71 受注 ID・帳票種別が要件に違反する帳票の URL

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-71](../Decisions/Orders.md#dec-ord-71-受注-id帳票種別が要件に違反する帳票の-url) |
| 実装 | 帳票種別：3 つのケースとも、`invoice` 以外（無い・不正）は納品書として出す。<br>受注 ID：ケース 2 は IMP-ORD-21 と同じ（0 になり `ERR-NOTFOUND`、一覧へ戻る）。ケース 3 は、無い・数値でなければメッセージ無しで保持された一覧状態の一覧へ戻す。ケース 1 は MVC のエラーの処理に移ると見込む（**確かめていない**） |
| 場所 | ケース 1・2：`OrdTfController.Report`、ケース 3：`Aspx/OrdTf/OrdTfReport.aspx.cs`（`UOC_FormInit`） |
| テスト | 期待にしていない |

### IMP-ORD-72 帳票の合計の強調表示

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-72](../Decisions/Orders.md#dec-ord-72-帳票の合計の強調表示) |
| 実装 | 強調しない（受注詳細の合計は `fw-bold`、帳票の合計には付けない）。3 つのケースとも |
| 場所 | ケース 1・2：`Views/OrdTf/Report.cshtml`、ケース 3：`Aspx/OrdTf/OrdTfReport.aspx` |
| テスト | 期待にしていない（目で見る確認の対象） |

### IMP-ORD-79 出荷ダイアログでの商品マスタに無い明細の警告

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-79](../Decisions/Orders.md#dec-ord-79-出荷ダイアログでの商品マスタに無い明細の警告) |
| 実装 | 警告は出さない（3 つのケースとも）。内訳の行を DEC-ORD-77 のとおり出すだけ |
| 場所 | ケース 1・2：`Views/OrdTf/Ship.cshtml`、ケース 3：`Aspx/OrdTf/OrdTfShip.aspx.cs`（`RenderMessages`） |
| テスト | 期待にしていない |

### IMP-ORD-80 出荷済で版も古い受注の削除のエラー

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-80](../Decisions/Orders.md#dec-ord-80-出荷済で版も古い受注の削除のエラー) |
| 実装 | 出荷済の検査を先に行う：削除のトランザクションの中で、受注の `ShippedDate` を更新ロック付きで読み、出荷済なら `ERR-BIZ`「出荷済の受注は削除できません。」。版（RowVersion）の検査は、その後の生成した Dao の受注の削除〔`DaoOrders.S4_Delete`。主キーと RowVersion〕（0 件なら `ERR-CONFLICT`）。両方に当たると `ERR-BIZ` になる。3 つのケースで共通（B層） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfDelete`）、`resource/Sql/OrdTfLockOrderShipped.sql`、`Shared/Dao/DaoOrders.cs`（`S4_Delete`） |
| テスト | 期待にしていない |

### IMP-ORD-82 商品マスタに無い明細の警告の重なり

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-82](../Decisions/Orders.md#dec-ord-82-商品マスタに無い明細の警告の重なりと消す時機) (a)・(c)（(b) は決定がある） |
| 実装 | (a) 保存の完了後の受注詳細：完了メッセージ（情報）と警告の両方を、1 件 1 行・エラー → 警告 → 情報の順で出す。<br>(c) 編集：在庫超過の警告と両方を、種類ごとに 1 行で出す。<br>どちらも、規約「画面共通」の「同時に当たるメッセージをすべて出す」（6 回目）に合わせた作り（3 つのケースとも） |
| 場所 | (a)：ケース 1：`Models/ViewModels/OrdTfDetailViewModel.cs`（`Rows`）、ケース 2：`Views/OrdTf/Detail.cshtml`・`_OrdTfMessages.cshtml`、ケース 3：`Aspx/OrdTf/OrdTfDetail.aspx.cs`（`AddMessage`・`RenderMessages`）。<br>(c)：ケース 1・2：`Views/OrdTf/Edit.cshtml`（`refreshWarning`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`RenderMessages`） |
| テスト | 規約の期待として期待にする（3 つのケースの E2E。(a) `保存_完了の情報と商品マスタに無い明細の警告が両方出る` など、(c) `警告_在庫超過と商品マスタに無い明細が両方出る_読み込みと解消` など。種類の順も確かめる） |

### IMP-ORD-84 画面の script が出す重複のエラーを消す時機

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-84](../Decisions/Orders.md#dec-ord-84-編集で画面の-script-が出す重複のエラーと出ている警告が重なるとき)（エラーを消す時機は定めない） |
| 実装 | 空でない、重複しない商品を選んだとき（どの行でも）に、重複のエラーの行を消す。警告の行はそのまま（3 つのケースとも。ケース 3 はポストバックで行う） |
| 場所 | ケース 1・2：`Views/OrdTf/Edit.cshtml`（`MSG_DUP`・`loadProduct` の `dropRow('dup')`）、ケース 3：`Aspx/OrdTf/OrdTfEdit.aspx.cs`（`MsgDup`・`LineProduct_Changed`） |
| テスト | 重複の選択の直後だけを期待にする |

### IMP-ORD-85 出荷ダイアログの送信中の 2 回目の止め方

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-85](../Decisions/Orders.md#dec-ord-85-出荷ダイアログの確定取消ajaxの送信中にもう一度押したとき)（止め方・処理中の表示は実装に任せる） |
| 実装 | ケース 1・2：script に送信中の印（`sending`）を持ち、印がある間は確定・取消のボタンを押しても送らない。ボタンは無効にせず、処理中の表示も出さない（押しても反応が無いように見える）。応答で画面が移らないとき（エラーで中身が差し替わる・通信の失敗）に印を戻す。<br>ケース 3：Ajax にせず、子画面のポストバックで行う。規約「WebForms」の `FxDoubleTransmissionCheck`（`Fx_OnSubmit`）が送信中の 2 回目を止める（処理中ダイアログが出る） |
| 場所 | ケース 1：`MVC_Sample/MVC_Sample/Scripts/app/ordtf-ship.js`（`post`）、ケース 2：`MVC_Sample_Core/MVC_Sample/wwwroot/js/app/ordtf-ship.js`（`post`）、ケース 3：`Aspx/OrdTf/OrdTfShip.aspx` |
| テスト | 送信が 1 件であることだけを期待にする（ケース 3 の取消は、確認を出す送信と「はい」の合計 2 件） |

### IMP-ORD-99 帳票種別の表示名とドロップダウンの関連づけ

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-ORD-99](../Decisions/Orders.md)（関連づけは仕様にしない） |
| 実装 | 関連づける：`<label id="reportTypeLabel" for="reportType">帳票種別＊</label>`（3 つのケースとも） |
| 場所 | ケース 1・2：`Views/OrdTf/Report.cshtml`、ケース 3：`Aspx/OrdTf/OrdTfReport.aspx` |
| テスト | 期待にしていない（表示名の文字と、印刷で消えることだけを期待にする） |
## 仕様の問いにしなかった実装の決定

### IMP-ORD-X01 メッセージ ID

| 項目 | 内容 |
| :--- | :--- |
| 対象 | [DEC-CMN-01](../Decisions/Common.md#dec-cmn-01-メッセージの定め方)・IMP-CMN-01 |
| 実装 | `ORDTF001` 受注日の形式（一覧）・`ORDTF002` 受注日の前後関係（一覧）・`ORDTF003` `ERR-NOTFOUND`・`ORDTF004` `ERR-CONFLICT`・`ORDTF005` 出荷済は編集できない（編集の読み込みと保存〔DEC-ORD-100〕）・`ORDTF006` 保存・出荷の検証の違反（文言は関連チェックの先頭、無ければ項目単位の先頭）・`ORDTF007` 在庫不足・`ORDTF008` 出荷されていない受注の取消・`ORDTF009` 出荷済の受注は削除できない。<br>画面のコードは、保存の戻りの ID（`MsgIdShipped`・`MsgIdConflict`・`MsgIdNotFound`）で遷移先と表示を分ける（ケース 3 は出荷も ID で分ける。ケース 1・2 の出荷は文言で分ける） |
| 場所 | `Shared/Business/OrdTfBusiness.cs`（`MsgId*`） |
| テスト | 期待にしていない |

### IMP-ORD-X02 状態の持ち方

| 項目 | 内容 |
| :--- | :--- |
| 対象 | `EV-ORD-102` 手順 5・共通の処理「一覧状態の保持」、各画面の `RowVersion` の保持 |
| 実装 | ・一覧の直前の条件・ページ・並べ替え：ケース 1・2 は hidden（`P*`）、ケース 3 は ViewState。<br>・一覧状態の画面遷移をまたぐ保持（詳細・編集・帳票から戻る）：ケース 1・3 は Session に `[Serializable]` の `OrdTfListState`、ケース 2 は Session に JSON。<br>・行バージョン：ケース 1・2 は hidden（受注詳細・編集・出荷ダイアログ）、ケース 3 は ViewState（`PRowVersion`、編集は ViewState の画面モデル `OrdTfEditModel`）。<br>・編集の明細の読み込み時の値（商品 ID・単価・割引率・数量・商品名）：ケース 1・2 は hidden、ケース 3 は `OrdTfEditModel`。B層は読み込み時の行かどうかを DB で決める（IMP-ORD-49）。<br>・出荷ダイアログの「表示時点の出荷済／未出荷の別」：ケース 1・2 は hidden、ケース 3 は ViewState。B層は DB の `ShippedDate` を使う（DEC-ORD-60）。<br>・画面をまたぐメッセージ（POST の後の遷移）：ケース 1 は TempData の文字列、ケース 2 は TempData の JSON、ケース 3 は Session の 1 回だけ出す値 |
| 場所 | ケース 1・2：`OrdTfController`（`SaveState`・`LoadState`・`PushRow`／`PushMessage`）と各ビューの hidden。ケース 3：`Aspx/OrdTf/OrdTf.aspx.cs`（`OrdTfListState`）、`OrdTfDetail.aspx.cs`（`OrdTfDetailNotice`）、各 `.aspx.cs` の ViewState |
| テスト | 期待にしていない（振る舞いだけを確かめる） |

### IMP-ORD-X03 トランザクション

| 項目 | 内容 |
| :--- | :--- |
| 対象 | 削除・保存・出荷の確定・取消（`EV-ORD-203`・`308`・`402`・`403`） |
| 実装 | 分離レベルはすべて `ReadCommitted`（ケース 1・3 は `DoBusinessLogic`、ケース 2 は `DoBusinessLogicAsync` に渡す）。業務例外でフレームワークがロールバックする。<br>・削除：出荷済の確かめ（更新ロック付きの読み取り）→ 明細の削除 → 受注の削除（RowVersion を条件にする）。<br>・編集の保存：今の明細を読む → 検証 → 受注の更新（RowVersion を条件にし、RowVersion を +1。0 件なら競合と無しを分ける）→ 更新できたときだけ `ShippedDate` を更新ロック付きで読み、出荷済なら `ERR-BIZ` でロールバック（DEC-ORD-100。版の確かめが先なので、版も古ければ `ERR-CONFLICT`）→ 明細の削除・更新・挿入。<br>・出荷の確定：受注の行を更新用に取ってから在庫を検査し、在庫は読んだ値で書き戻さず `UnitsInStock - Quantity` の条件付き更新で引く（検査の後に他の要求が在庫を変えても負にしない）→ 受注の更新（RowVersion を条件にする）。取消も同じロックの後に在庫を戻す |
| 場所 | ケース 1・2：`OrdTfController`（`Iso`）、ケース 3：各 `.aspx.cs`（`Iso`）。`Shared/Business/OrdTfBusiness.cs`（`UOC_OrdTfDelete`・`UOC_OrdTfSave`・`LockShipOrder`・`DecreaseStock`・`UOC_OrdTfShipCancel`）、`resource/Sql/OrdTfLockOrderShipped.sql`・`OrdTfShipLockOrder.sql`・`OrdTfShipDecreaseStock.sql`、`Shared/Dao/DaoOrders.cs` |
| テスト | 件数と結果を期待にする（B層の `OrdTfShipSave_同じ行バージョンの2回目は競合で在庫は1回しか引かれない`・`OrdTfSave_編集で出荷済の受注はERR_BIZで止まり受注と明細は何も更新されない`・`OrdTfSave_編集で行バージョンが違えばERR_CONFLICTでロールバック` など） |

### IMP-ORD-X04 画面の作り

| 項目 | 内容 |
| :--- | :--- |
| 対象 | 確認ダイアログ・メッセージの種類・出荷ダイアログ・印刷 |
| 実装 | ・確認ダイアログ：ケース 1・2 はブラウザの `window.confirm`（削除・出荷の取消・出荷先の上書き・編集のキャンセル）。ケース 3 は OpenTouryo の Yes/No のダイアログ（`ShowYesNoMessageDialog`。「はい」は別のポストバック）。<br>・メッセージの種類：3 つのケースとも行ごとの class（エラー `text-danger`・警告 `text-warning`・情報 `text-info`）で区別し、1 件 1 行、エラー → 警告 → 情報の順に出す（ケース 1 は `OrdTfMessageRow`、ケース 2 は部分ビュー `_OrdTfMessages.cshtml`、ケース 3 は各 `.aspx.cs` の `RenderMessages`）。<br>・多重クリックの抑止：ケース 1・2 はフォームの送信で `Fx_OnSubmit`（日付の検証のある受注一覧・編集は、検証の後に呼び、`false` なら送信を止める）。出荷ダイアログは IMP-ORD-85。ケース 3 は `FxDoubleTransmissionCheck`（出荷の子画面も含む）。<br>・出荷ダイアログ：ケース 1・2 は元の画面に重ねる部分ビュー（`Ship.cshtml`。`ordtf-ship.js` が取得し、確定・取消の応答は遷移先か部分ビュー）。ケース 3 は別のウィンドウに開く子画面（子画面用の Master Page `dialogScreen.master`）で、閉じると元の画面を読み直す。<br>・印刷：3 つのケースとも、帳票の画面の `@media print` で操作用の要素（帳票種別・印刷・戻る・ヘッダ・左メニュー・フッタのボタン）を消し、`window.print()` で印刷する |
| 場所 | ケース 1：`MVC_Sample/MVC_Sample/Views/OrdTf/*.cshtml`・`Scripts/app/ordtf-ship.js`・`Models/ViewModels/OrdTfMessageRow.cs`、ケース 2：`MVC_Sample_Core/MVC_Sample/Views/OrdTf/*.cshtml`・`wwwroot/js/app/ordtf-ship.js`、ケース 3：`WebForms_Sample/WebForms_Sample/Aspx/OrdTf/*.aspx(.cs)`・`Aspx/Common/Master/dialogScreen.master` |
| テスト | 確認が出ること・class の区別と並び・印刷の媒体で消えることを期待にする（文言は仕様が決めたものだけ） |

### IMP-ORD-X05 テストが固定した契約

| 項目 | 内容 |
| :--- | :--- |
| 対象 | B層の引数・戻り値の形、画面の id・class |
| 実装 | 各画面を作った回のテスト仕様の 1 章（「テストが固定する契約」）に決めた形で作った。後の回は、既存の契約を変えない形で足した。ここには写さない |
| 場所 | VerifyCaTddForOT の `docs/spec/test3-testfirst-OrdTf*-tests.md`（画面を作った回の 1 章） |
| テスト | 契約そのもの |

### IMP-ORD-X06 D層（生成した Dao と共通の Dao）

| 項目 | 内容 |
| :--- | :--- |
| 対象 | B層が使う D層（3 つのケースで共用） |
| 実装 | 1 つの表への CRUD（一覧の条件検索を除く）は、OpenTouryo の D層自動生成ツールの CLI で生成した Dao を使う（25 回目）。<br>・`DaoOrders`：`S3_Update`（編集の保存・出荷の確定・取消）、`S4_Delete`（削除）、`D5_SelCnt`（競合と無しの見分け）<br>・`DaoOrder_Details`：`D4_Delete`（受注の明細の一括削除）、`S4_Delete`・`S3_Update`（編集の明細）、`D2_Select`（編集の保存の今の明細）<br>・`DaoCustomers`・`DaoProducts`：`S2_Select`（選択・保存の検証）、`DaoEmployees`・`DaoShippers`：`D5_SelCnt`（存在）<br>生成した SQL は、更新の SET で `RowVersion` を +1 し、更新・削除の WHERE の `RowVersion` は値を渡したときだけ条件になる（B層は必ず渡す）。<br>共通の Dao（`CmnDao` と `resource/Sql/OrdTf*`）のまま残したもの：一覧の検索、登録（生成物は新しい受注 ID を返さないため）、選択肢、複数の表を結ぶ読み取り、ロック付きの読み取り、在庫の増減 |
| 場所 | 生成物：`Shared/Dao/Dao{Orders,Order_Details,Customers,Employees,Products}.cs`、`resource/Sql/Dao<表>_*`。生成の設定（テンプレートの写し・CLI の引数）：`tools/DaoGen/`、VerifyCaTddForOT の `docs/spec/test3-testfirst-OrdTfGenDao-decisions.md`。生成物は手で直していない。使う所：`Shared/Business/OrdTfBusiness.cs` |
| テスト | 振る舞いは変えていない（置き換えの前後で B層・E2E の全件が合格）。RowVersion の渡し忘れは `OrdTfSave_編集で行バージョンが違えばERR_CONFLICTでロールバック` などが捕まえる |
