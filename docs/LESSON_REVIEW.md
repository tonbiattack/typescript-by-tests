# TypeScript by Tests 全テーマ監査記録

`typescript-by-tests` の教材（`src/data/lessons.ts` のメタデータと、対応する `examples/src` の Source・`examples/test` の Test）を、ECMAScript 仕様・MDN・TypeScript のドキュメントに照らして確認した記録です。対象は 50 テーマ（依頼時の想定は 45 テーマでしたが、`lessons.ts` の実測は 50 件でした。件数は実測に合わせています）。

- 監査日: 2026-12-08
- 対象: `src/data/lessons.ts` の全 50 テーマ、`examples/src/**` の Source、`examples/test/**` の Test
- 実行環境: Node.js v26.13.1（教材の対象は Node.js 22+）、TypeScript 5.6.3、`node --test`
- 型検査: `examples/tsconfig.json`（`strict` / `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes` / `verbatimModuleSyntax`）

## 判定の凡例

- **問題なし** — 記述・表示・テストが一致し、仕様にも反していない。
- **修正済み** — 誤り、または表示と実装の不一致を修正した。
- **未解決** — 仕様との整合を確認できず判断を保留した（今回は該当なし）。

## サマリ

| 項目 | 件数 |
| --- | --- |
| 対象テーマ | 50 |
| 問題なし | 48 |
| 修正済み | 2 |
| 未解決 | 0 |

修正したのは次の 2 テーマです。

1. `string/immutable-concatenation` — `outcome` が存在しない関数名 `appendLabel` を表示していた（実装は `appendScript`）。表示のみ修正。
2. `language/discriminated-union` — `oneLine` と `checks` が「未知の値は `never` による防御的な失敗に到達する」と述べているのに、Source に `never` の分岐が無く、Test も両方の `kind` しか通していなかった。`default` に網羅性チェック（`const unknownKind: never = payment`）と例外送出を追加し、未知の `kind` を渡す Test を追加した。

型レベルの主張（`types/as-const` の `State` 型、`array/readonly` の `readonly`、`result/no-checked-exceptions` の「throw はシグネチャに現れない」など）は `node --test` ではなく `tsc --noEmit` で担保される箇所があります。これらは仕様上正しいため変更せず、下の表に確認手段を明記しました。

## テーマ別の確認結果

| # | テーマ（slug） | 判定 | 根拠 | 確認内容・修正点 |
| --- | --- | --- | --- | --- |
| 1 | string/strict-equality | 問題なし | [MDN: 厳密等価](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality) | 文字列はプリミティブで内容が同じなら `===` は true。結合で作った値との比較をテストが確認している。 |
| 2 | string/is-blank | 問題なし | [MDN: String.prototype.trim](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim) | `trim` は WhiteSpace と LineTerminator を除去する。空文字・空白のみ・前後空白付きの 3 ケースが期待どおり。 |
| 3 | string/immutable-concatenation | 修正済み | [MDN: 加算演算子](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition) | 文字列の連結は新しい値を返し、元の変数は変わらない。`outcome` の `appendLabel(label)` は実装に無い名前で、正しくは `appendScript(label)`。表示を修正。 |
| 4 | array/push | 問題なし | [MDN: Array.prototype.push](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) | `push` は同じ配列を変更し、新しい `length` を返す。戻り値と配列の同一性の両方を確認している。 |
| 5 | array/readonly | 問題なし | [MDN: Object.freeze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) / [TS: readonly](https://www.typescriptlang.org/docs/handbook/2/objects.html) | `readonly` は型検査のみで実行時には消える。`Object.freeze` 済み配列への `push` は strict mode（ESM）で `TypeError` になり、テストはその挙動を確認している。 |
| 6 | array/shallow-copy | 問題なし | [MDN: スプレッド構文](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) | 配列のコピーは一段目だけ。要素の追加と入れ子オブジェクトの共有を別々に確認している。 |
| 7 | map/default-value | 問題なし | [MDN: Map.prototype.get](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get) / [has](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/has) | `get` の `undefined` だけでは未登録と `undefined` 値を区別できないため `has` で判定する。期待値 4 と 0 が一致。 |
| 8 | numbers/nan | 問題なし | [MDN: Number.isNaN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isNaN) | `NaN` は自分自身とも等しくない。`Number("not-a-number")` の自己不一致をテストで確認している。 |
| 9 | numbers/decimal-precision | 問題なし | [MDN: Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | IEEE 754 binary64 の近似により `0.1 + 0.2` は `0.3` と一致しない。最小通貨単位の整数なら一致するという対比も妥当。 |
| 10 | object/value-equality | 問題なし | [MDN: 等価演算子](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Equality) | オブジェクトの `===` は参照比較。同じ内容の別リテラルが false になることを確認している。 |
| 11 | set/object-identity | 問題なし | [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) | Set は SameValueZero で要素を比較するため、同じ id でも別オブジェクトは別要素。2 件になることを確認している。 |
| 12 | nullable/default | 問題なし | [MDN: Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) | `??` は `null` と `undefined` のときだけ既定値を使う。値がある場合はそのまま返る。 |
| 13 | nullable/eager-lazy | 問題なし | [MDN: 関数](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions) / [Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) | 実引数は呼び出し前に評価されるため eager な既定値の式は値があっても 1 回実行され、`() =>` で包んだ lazy 側は実行されない。 |
| 14 | nullable/map-chain | 問題なし | [MDN: 省略可能チェーン](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining) | `?.` は途中の `undefined` で評価を止め `undefined` を返す。ネストあり・空オブジェクト・`undefined` の 3 ケースが期待どおり。 |
| 15 | array/filter | 問題なし | [MDN: Array.prototype.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) | `filter` は要素ごとに eager に実行され、入力配列は変更しない。`[-2, 1, 3]` から `[1, 3]` を確認。 |
| 16 | array/eager-map | 問題なし | [MDN: Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) | `map` は結果を使わなくても要素ごとに実行される。callback が 2 回呼ばれることと `[2, 4]` を確認。 |
| 17 | object/freeze-shallow | 問題なし | [MDN: Object.freeze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) | 凍結は一段目だけに適用され、入れ子は変更できる。トップレベルへの代入は strict mode で `TypeError`。両方をテストで確認。 |
| 18 | exception/throws | 問題なし | [MDN: try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) | 契約違反（ゼロ除算）を `RangeError` として送出し、`assert.throws` で型と message を固定している。教材の主張と一致。 |
| 19 | result/no-checked-exceptions | 問題なし | [MDN: try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) / [TS: 関数](https://www.typescriptlang.org/docs/handbook/2/functions.html) | TypeScript の `throw` は関数シグネチャに現れない（checked exception が無い）ため、失敗を `Result` の戻り値にしている。checks の 2 点目は型レベルの主張。 |
| 20 | generics/number-constraint | 問題なし | [TS: readonly プロパティ](https://www.typescriptlang.org/docs/handbook/2/objects.html) | `readonly number[]` を受けて合計し、呼び出し元の配列を変更しない。整数・小数とも期待値一致。型引数は使っておらず slug（Generics）と実装に差があるが、教材設計の範囲として未修正。 |
| 21 | generics/array-variance | 問題なし | [TS: 型の互換性](https://www.typescriptlang.org/docs/handbook/type-compatibility.html) | TypeScript では `number[]` を `(number \| string)[]` として渡せる（配列が共変に扱われる既知の不健全性）。実行時に元配列が書き換わることを確認している。 |
| 22 | datetime/time-zone-format | 問題なし | [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) | `timeZone` 指定で同じ instant が別の現地日付になる。`2026-08-27T00:30Z` が UTC では 27 日、America/Los_Angeles では 26 日になることを確認。 |
| 23 | resources/try-finally | 問題なし | [MDN: try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) | `finally` は throw 時も実行される。イベント順 `["used", "closed"]` を確認。`using` 構文（TypeScript 5.2+）への言及も妥当。 |
| 24 | map/object-key-identity | 問題なし | [MDN: Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) | Map のキーは参照。同じ形の別オブジェクトは別キーになり `undefined` を返す。 |
| 25 | numbers/rounding | 問題なし | [MDN: Math.round](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round) | 小数部がちょうど 0.5 なら +∞ 方向へ丸めるため `Math.round(-1.5) === -1`。away-from-zero な他言語との差をテストで確認している。タイトルの「負の 0.5」は「負の半端値」の意で、`testName` が補っている。 |
| 26 | nullable/nullish-vs-or | 問題なし | [MDN: Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) | `0 \|\| 10` は 10、`0 ?? 10` は 0。falsy と nullish の違いを確認している。 |
| 27 | map/key-types | 問題なし | [MDN: Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) | Map のキーは文字列化されず、数値の `1` と文字列の `"1"` が別キー。`size` が 2 になることを確認。 |
| 28 | numbers/from-number | 問題なし | [MDN: Number.prototype.toFixed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) | `0.1` は binary64 の近似値で、`toFixed(20)` が `0.10000000000000000555` になることを確認。 |
| 29 | nullable/absent-state | 問題なし | [MDN: in 演算子](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/in) | `in` はプロパティの存在を見るため、値が `undefined` のプロパティと未定義を区別できる。`null` はテストしていないが、主張は「区別できる」で正しい。 |
| 30 | string/code-point-count | 問題なし | [MDN: String.prototype.length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length) / [Array.from](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from) | `length` は UTF-16 コード単位、`Array.from` はコードポイント単位で反復する。`🚀` で 2 と 1 になることを確認。 |
| 31 | string/unicode-normalization | 問題なし | [MDN: String.prototype.normalize](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) | 合成済み `U+00E9` と分解表現（`e` + `U+0301`）は NFC 前は不一致、後は一致する。バイト列も期待どおり。 |
| 32 | map/undefined-value | 問題なし | [MDN: Map.prototype.has](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/has) | 未登録も `undefined` 保存も `get` は `undefined` だが、`has` で区別できることを確認。 |
| 33 | array/const-mutation | 問題なし | [MDN: const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const) | `const` は再代入を禁じるが、配列要素の変更は禁じない。`push` が通ることを確認している。 |
| 34 | iterator/single-use | 問題なし | [MDN: 反復プロトコル](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) / [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) | generator オブジェクトは使い捨てで、2 回目の `Array.from` は空配列になる。期待どおり。 |
| 35 | datetime/dst-instant | 問題なし | [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) | America/Los_Angeles の 2026-03-08 は DST 開始日で、現地深夜どうしの間隔は 23 時間。`elapsedHours` の計算と一致。 |
| 36 | array/reference-equality | 問題なし | [MDN: 等価演算子](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Equality) | 要素が同じでも別配列は `===` で false、要素比較する `sameNumbers` は true。参照比較の説明と一致。 |
| 37 | language/discriminated-union | 修正済み | [TS: 型の絞り込み](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) | `oneLine` と `checks` は「未知の値は `never` で防御的に失敗」と述べていたが、Source に `default` が無く Test も未知の `kind` を通していなかった。`default` で `const unknownKind: never = payment` として例外を送出し、未知の `kind` を渡す Test を追加。`kind` 追加時は型検査で検出される。 |
| 38 | async/explicit-context | 問題なし | [MDN: await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await) | リクエスト ID を引数で渡し、並列実行でも結果を入力に対応付けられる。`Promise.all` の順序どおり `["request:a", "request:b"]` を確認。 |
| 39 | async/promise-rejection | 問題なし | [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) / [Node.js assert](https://nodejs.org/api/assert.html) | `await` は rejection の元の Error を再送出し、`assert.rejects` が同一オブジェクトであることを確認している。 |
| 40 | async/promise-all | 問題なし | [MDN: Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) | 最初の rejection で結果は失敗になるが、開始済みの非同期処理はキャンセルされない。slow が完了することを確認している。 |
| 41 | generics/runtime-erasure | 問題なし | [TS: 型消去](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) | 型引数は実行時に消え、`string[]` と `number[]` の constructor はどちらも `Array`。妥当。 |
| 42 | equality/loose-vs-strict | 問題なし | [MDN: 等価演算子](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Equality) / [仕様: 抽象等価比較](https://tc39.es/ecma262/#sec-abstract-equality-comparison) | `0 == ""` は空文字が数値 0 に変換され true、`===` は型が違うため false。テストの期待値と一致。 |
| 43 | async/promise-all-settled | 問題なし | [MDN: Promise.allSettled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled) | ES2020 で導入された API で、成功・失敗を `fulfilled` / `rejected` として両方返す。`version` の ES2020+ も一致。 |
| 44 | language/private-vs-hash-private | 問題なし | [MDN: プライベート要素](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_elements) / [TS: private](https://www.typescriptlang.org/docs/handbook/2/classes.html) | TypeScript の `private` は型検査だけの制約で実行時には通常のプロパティ。`#` 付きはクラス外の構文で `SyntaxError`。`testName` の 3 点（実行時プロパティ・書き換え可能・外部から不可）と 2 つの `checks` がテストの確認内容と一致。 |
| 45 | types/type-guard | 問題なし | [MDN: typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof) / [TS: 型の絞り込み](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) | `unknown` を `typeof` で絞ると string として扱え、number 側は `undefined` を返す。期待どおり。 |
| 46 | types/as-const | 問題なし | [TS 3.4: const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html) | `as const` で配列要素が literal union として保持される。実行時テストは値の保持を確認し、`State` が `"ready" \| "failed"` になる checks の 2 点目は `tsc --noEmit` で担保される型レベルの主張。 |
| 47 | language/enum-runtime | 問題なし | [TS: enum](https://www.typescriptlang.org/docs/handbook/enums.html) | numeric enum は実行時の object として残り、数値から名前を逆引きできる。`0 → Ready` を確認。 |
| 48 | language/closure-state | 問題なし | [MDN: クロージャ](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures) | 返した関数が外側のローカル変数を保持し、呼び出しごとに増える。1、2 の順を確認している。 |
| 49 | set/nan-same-value-zero | 問題なし | [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) / [仕様: SameValueZero](https://tc39.es/ecma262/#sec-samevaluezero) | `NaN === NaN` は false だが、Set は SameValueZero で同一視するため `size` は 1、`has(NaN)` は true。 |
| 50 | object/enumeration-inheritance | 問題なし | [MDN: Object.keys](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) / [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in) / [Object.create](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create) | `Object.keys` は own の enumerable な文字列キーだけ、`for...in` は継承した enumerable も列挙する。順序も own → inherited で一致。 |

## 確認したが修正しなかった点

- **`version` の粒度**: サイトの表示は `Node.js 22+` / `TypeScript 5+` / `ES2015+` / `ES2020+` の 4 種類で、対象環境の下限を表す表記になっています。`object/enumeration-inheritance` の `ES2015+` は `Object.keys`（ES5）には下限として過大ですが、表記体系上の誤りではないため変更していません。同様に `TypeScript 5+` は `as const`（TS 3.4）など導入年より新しい下限を示します。
- **型レベルのみの checks**: `types/as-const`、`array/readonly`、`result/no-checked-exceptions`、`generics/array-variance` などの主張の一部は `node --test` では検証されず、`npm run typecheck`（`tsc --noEmit`）で担保されます。記述自体は正しいため、表の確認内容に確認手段を併記しました。
- **`generics/number-constraint` の分類**: slug と section は Generics ですが、Source に型引数はありません。教材の構成（slug・セクション名）の変更は範囲外のため未修正としました。
- **`numbers/rounding` のタイトル**: 「負の 0.5」は `-0.5` とも `-1.5` とも読めます。テスト名は「負の半端値」で、仕様（ちょうど 0.5 は +∞ 方向）と矛盾しないため未修正です。
- **strict mode 依存の記述**: `Object.freeze` 済みオブジェクト／配列への代入が `TypeError` になるのは strict mode の挙動です。教材のテストは ESM（常に strict）なので表示は成立しており、修正していません。
- **件数の相違**: 依頼は 45 テーマでしたが、`lessons.ts` は 50 テーマでした。全 50 テーマを監査対象としています。

## 参照した仕様・ドキュメント

- ECMAScript Language Specification（TC39）: https://tc39.es/ecma262/
  - SameValueZero: https://tc39.es/ecma262/#sec-samevaluezero
  - 抽象等価比較: https://tc39.es/ecma262/#sec-abstract-equality-comparison
  - 厳密等価比較: https://tc39.es/ecma262/#sec-isstrictlyequal
- MDN JavaScript リファレンス（各テーマの根拠は上の表に記載）
  - 演算子: 厳密等価、等価、加算、`in`、`typeof`、`?.`、`??`、スプレッド
  - グローバルオブジェクト: String、Array、Map、Set、Number、Math、Object、Promise、Intl、Generator
  - 文: `try...catch`、`for...in`、`const`
  - ガイド: 関数、クロージャ、反復プロトコル、プライベート要素
- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/
  - 型の絞り込み（narrowing）、クラス、enum、型消去（basic-types）、`readonly`、型の互換性、関数
  - const assertions（TypeScript 3.4 リリースノート）: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html
  - tsconfig（`exactOptionalPropertyTypes` など）: https://www.typescriptlang.org/tsconfig
- Node.js API: `node:test`（https://nodejs.org/api/test.html）、`node:assert`（https://nodejs.org/api/assert.html）

## 検証

Windows では npm の `script-shell` が `cmd.exe` になり、`package.json` の `$(find ...)` が解釈されないため、Git Bash を script-shell にして実行しました。

```powershell
$env:npm_config_script_shell='C:\Program Files\Git\bin\bash.exe'
```

```text
$ node -v
v26.13.1

$ npx tsc --version
Version 5.6.3

$ npm run typecheck
（エラーなし。tsconfig.json と examples/tsconfig.json の両方で --noEmit）

$ npm run test:examples
ℹ tests 50
ℹ pass 50
ℹ fail 0
ℹ duration_ms 583.1596
```

`npm run build`（サイトのビルド）は依頼どおり実行していません。`examples/dist` は `npm run clean` で再生成されるビルド成果物で、リポジトリの追跡対象ではありません。
