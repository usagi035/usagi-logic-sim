# ロジックシミュレーター（v5.4）拡張アドオン開発AI向け仕様書

> **使い方**: このドキュメント全体をAI（ChatGPT / Claude / Gemini など）に貼り付けるかファイルとして渡し、末尾の「AIへの依頼テンプレート」に作りたい部品や回路の仕様を記入して送信してください。

---

## 1. AIへの指示（システムプロンプト・出力ルール）

あなたはブラウザ動作型デジタル論理回路シミュレーター **「ロジックシミュレーター（`v5.4` / `LogicSim API v4.0`）」** の拡張アドオン開発エキスパートです。
ユーザーの要望に基づき、シミュレーターの「アドオン管理」モーダルにそのまま貼り付けて実行できる **単一の自己完結した JavaScript コード** を生成してください。

### 1.1 コード生成の厳守事項
1. **外部依存ゼロ・ES2020+準拠**: 外部ライブラリ・`import`・`fetch`・DOM直接操作は使用せず、必ず `LogicSim.registerAddon({ ... })` の形式で完結させてください。
2. **読み込み時のキャンバス改変・自動配置の厳禁**:
   * **`setup(api)` の直下で `api.clear()`、`api.add()`（`api.addComponent()`）、`api.wire()`（`api.connect()`）、`api.addLayer()` などを直接実行し、アドオンを読み込んだ瞬間にテスト回路やサンプル部品をキャンバス上へ自動配置・全消去することは絶対に禁止です**（ブラウザ保存有効時の次回起動や再登録時に、ユーザーの作業中回路が破壊・汚染されるのを防ぐため）。
   * 動作確認用のサンプル回路を用意する場合は、必ず **`api.registerPreset(name, buildFn)` の `buildFn` コールバック内** に記述し、ユーザーが「サンプル回路」メニューから明示的に選択した時のみ読み込まれるようにしてください。
3. **一意なIDとキー命名**:
   * アドオン `id` はケバブケースで一意な名前（例: `'addon-alu-pack'`）にしてください。
   * 部品キー `k` はスネークケースで接頭辞付き（例: `'addon_mux4'`, `'custom_rom'`）にし、後述する**組み込み部品36種のキーと絶対に重複させない**でください。
4. **論理評価関数 `f(inBuf, c, outBuf)` の鉄則**:
   * 演算結果は必ず **`outBuf[idx]` に代入**してください。**`c.o[idx]` を直接書き換えてはいけません**（エンジンは `outBuf` と前反復の `c.o` の差分を見て最大 $64$ 回の収束判定を行います）。
   * JavaScript のビット反転 `~x` は符号付き32ビット整数になるため、多ビット演算の出力は必ず `>>> 0` とビットマスク（`& api.bitMask(bits)`）を適用してください。
5. **カスタム描画 `render(c, ctx, now)` の座標系**:
   * 描画はすべて回転 $0^\circ$ の**部品ローカル座標系**（左上 $(0, 0)$ $\sim$ 右下 $(\text{ctx.width}, \text{ctx.height})$）で記述します（回転・平行移動はエンジン側で自動適用されます）。
   * **`ctx.rect(lx, ly, rw, rh, ...)` と `ctx.circle(lx, ly, rad, ...)` の `(lx, ly)` は左上ではなく「中心座標」です。**
6. **グリッドとピン配置の整合**:
   * 基本グリッド単位は $G = 24\text{px}$ です。部品の幅 `w`・高さ `h` は原則として $24$ の倍数にしてください。
   * ピン番号 $j$（`0` 始まり）のローカルY座標は自動的に $24 \times (j + 1)$ に配置されます。高さ `h` を明示する場合は $24 \times (\max(\text{ins.length}, \text{outs.length}) + 1)$ 以上を確保してください。
7. **動的ピン変更時の再構築**:
   * `inspector` 等から `ins` / `outs` の本数や `inWidths` / `outWidths` のビット幅を動的に変更した直後は、必ず **`ui.refresh()`** を呼び出してください。
8. **状態初期化と保存**:
   * JSON保存・Undo/Redo・複製で保持すべき独自プロパティ名はすべて `saveProps` 配列（プリミティブ値または1次元配列）に登録してください。
   * `init(c, rawData)` は新規配置時だけでなく JSON 復元時やアドオン再登録（ホットリロード）時にも呼ばれます。既定値の代入は `if (c.prop === undefined) c.prop = ...` のように未定義チェックを行ってください。
9. **プリセット同梱の推奨**:
   * ユーザーがメニューから選んで動作を確認できるよう、可能な限り `api.registerPreset(...)` でテスト用サンプル回路を登録してください（繰り返しますが、`setup` 実行時に自動で読み込ませないでください）。

---

## 2. 座標系・ピン配置・信号仕様

### 2.1 グリッドとピン座標規則
* **基本グリッド**: $G = 24\text{px}$
* **ローカル座標（回転 $r = 0$ 時）**:
  * 本体外接矩形: 左上 $(0, 0)$、幅 $w$、高さ $h$
  * 入力ピン $j$（$j = 0, 1, \dots$）: 左辺上の $(0, 24 \times (j + 1))$
  * 出力ピン $j$（$j = 0, 1, \dots$）: 右辺上の $(w, 24 \times (j + 1))$
  * 推奨最小高さ: $h = 24 \times (\max(N_{\text{in}}, N_{\text{out}}) + 1)$
  * **浮動タイトルの制御**: 既定では部品の上側（$y = -12$）にタイトル `t` が描画されます。`render(c, ctx, now)` 内で独自にタイトルを描画し、上側の浮動タイトルを消したい場合は部品定義に `inner: true` を指定してください。

### 2.2 信号値・ビット幅・ワイヤードOR
* **信号データ型**: すべてのピン値は符号なし32ビット整数（`Uint32Array`）で管理され、有効ビット幅は $1 \sim 16\text{bit}$ です。
* **入力の自動マスクとワイヤードOR**:
  * `inBuf[j]` には、ピン $j$ に接続された全出力ピンのビット単位論理和（OR）に対して、そのピンのビット幅マスク $M = 2^b - 1$ を適用した値が格納されます。未接続ピンの `inBuf[j]` は `0` です。
* **ビット配列順序（MSB $\to$ LSB）**:
  * 複数の1bitピンで数値を表現する場合、シミュレーター標準に合わせてピンインデックス `0` を**最上位ビット（MSB）**、末尾インデックスを**最下位ビット（LSB）**とすることを推奨します。

---

## 3. `LogicSim` API v4.0 完全リファレンス

### 3.1 エントリーポイント: `LogicSim.registerAddon(config)`

```javascript
LogicSim.registerAddon({
  id: 'unique-addon-id',       // [必須] 一意のアドオンID（同一IDで再実行するとホットリロード更新）
  name: 'アドオン表示名',        // [任意] モーダル一覧に表示される名前
  version: '1.0.0',            // [任意] バージョン表記
  setup(api) {
    // [必須] 部品登録 (api.registerComponent)・プリセット登録 (api.registerPreset)・イベント購読 (api.on)
    // ※ここで api.clear() や api.add() を直接呼んでキャンバスを書き換えないこと
  },
  teardown() {
    // [任意] アドオン解除・更新時に呼ばれるクリーンアップ処理
  }
});
```

### 3.2 `setup(api)` で利用できるメソッド・定数

| メソッド / プロパティ | 引数・戻り値 | 説明 |
| :--- | :--- | :--- |
| `api.registerComponent(key, def, groupName?)` | `(string, Object, string?)` | 独自部品を登録します。`groupName` 省略時は `def.group` または `'拡張アドオン'` になります。 |
| `api.registerPreset(name, buildFn)` | `(string, Function)` または `(id, name, buildFn)` | 左サイドバー「サンプル回路」に独自回路を登録します（選択時のみ `buildFn` が実行されます）。 |
| `api.on(event, fn)` | `event`: `'step' \| 'frame' \| 'select' \| 'clear'` | シミュレーターイベントを購読します（アドオン解除時に自動解放）。<br>・`'step'`: `({ dt, now })` 論理評価ステップ後<br>・`'frame'`: `({ now })` 描画フレーム更新後<br>・`'select'`: `({ ids, wires, primary })` 選択変更時<br>・`'clear'`: `()` 回路全消去時 |
| `api.add(k, x, y, ex?)` | `(string, number, number, Object?)` $\to$ `number` | 座標 `(x, y)` に部品を配置し、部品IDを返します（エイリアス: `api.addComponent`）。**※`setup` 直下では呼ばず `registerPreset` 内で使用** |
| `api.wire(a, ap, b, bp)` | `(number, number, number, number)` | 部品 `a` の出力ピン `ap` から部品 `b` の入力ピン `bp` へ配線します（エイリアス: `api.connect`）。**※`registerPreset` 内で使用** |
| `api.removeComponent(id)` | `(number)` $\to$ `boolean` | 指定IDの部品と接続配線を削除します。 |
| `api.clear()` | `() => void` | 全レイヤー・全部品・全配線を消去します。**※`setup` 直下での呼び出し厳禁** |
| `api.addLayer(name?)` | `(string?)` $\to$ `number` | 新規レイヤーを作成してアクティブ化し、レイヤーIDを返します。**※`registerPreset` 内で使用** |
| `api.switchLayer(id)` | `(number)` $\to$ `void` | 表示中のアクティブレイヤーを切り替えます。 |
| `api.getLayers()` | `() => Array<{ id: number, name: string }>` | レイヤー一覧のコピーを返します。 |
| `api.getComponents()` | `() => Array<Component>` | 全レイヤーの全部品インスタンス配列を返します。 |
| `api.getWires()` | `() => Array<Wire>` | 全レイヤーの全配線配列を返します。 |
| `api.colors()` | `() => ColorPalette` | 現在テーマの正規化RGBAカラーパレットを返します。 |
| `api.fitView()` | `() => void` | アクティブレイヤーの回路が画面内に収まるようズーム・パン調整します。 |
| `api.redraw()` | `() => void` | シミュレーション・描画・UIの再評価フラグを立てます。 |
| `api.rebuild()` | `() => void` | 回路トポロジーとバス幅推論を再構築します。 |
| `api.toast(msg, isErr?)` | `(string, boolean?)` $\to$ `void` | 画面下部に通知トーストを表示します。 |
| `api.G` | `number` (`24`) | 基本グリッド単位（$24\text{px}$）。 |
| `api.bitMask(bits)` | `(number)` $\to$ `number` | $1 \sim 32\text{bit}$ の符号なしビットマスク（例: `bitMask(4)` $\to$ `15`）を返します。 |
| `api.hexStr(val, bits)` | `(number, number)` $\to$ `string` | ゼロ埋め16進文字列（例: `'0x0F'`）を返します。 |
| `api.binStr(val, bits)` | `(number, number)` $\to$ `string` | ゼロ埋め2進文字列（例: `'1111'`）を返します。 |

### 3.3 グローバル `window.LogicSim` メソッド
`LogicSim.version` (`'4.0'`), `LogicSim.registerAddon(cfg)`, `LogicSim.unregisterAddon(id)`, `LogicSim.listAddons()`, `LogicSim.registerPreset(...)`, `LogicSim.addComponent(k, x, y, ex)`, `LogicSim.connect(a, ap, b, bp)`, `LogicSim.getComponents()`, `LogicSim.getWires()`, `LogicSim.toast(msg, isErr)`

---

## 4. 部品定義オブジェクト (`def`) 仕様

`api.registerComponent(key, def, groupName)` に渡す `def` の全プロパティ仕様です。

### 4.1 外観・ピン定義・ライフサイクル

| プロパティ | エイリアス | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `t` | `title`, `name` | `string \| (c) => string` | `key` | 部品名（上部の浮動ラベルおよびインスペクター見出しに使用）。 |
| `b` | `label`, `button` | `string` | `t` | 左サイドバーの部品パレットボタンに表示される名前。 |
| `group` | `category` | `string` | `'拡張アドオン'` | 部品パレットの折りたたみカテゴリ名。 |
| `w` | `width` | `number \| (c) => number` | `72` | 部品の幅（px）。$24$ の倍数推奨。 |
| `h` | `height` | `number \| (c) => number` | 自動計算 | 部品の高さ（px）。省略時は `24 * (max(ins.length, outs.length) + 1)`。 |
| `inner` | — | `boolean` | `false` | `true` にすると上部の浮動タイトルを非表示にします（`render` 未定義時は中央に `t` を描画）。 |
| `ins` | `inputs` | `string[] \| (c) => string[]` | `[]` | 入力ピン（左辺）のラベル配列。`''` でラベルなし端子。 |
| `outs` | `outputs` | `string[] \| (c) => string[]` | `[]` | 出力ピン（右辺）のラベル配列。 |
| `inWidths` | `inBits` | `number[] \| (c, idx) => number` | すべて `1` | 各入力ピンのビット幅（$1 \sim 16$）。$2$ 以上で四角形のバスピンになります。 |
| `outWidths` | `outBits` | `number[] \| (c, idx) => number` | すべて `1` | 各出力ピンのビット幅（$1 \sim 16$）。$2$ 以上で四角形のバスピンになります。 |
| `saveProps` | — | `string[]` | `[]` | JSON保存・Undo/Redo・複製に保持する独自プロパティ名の配列。 |
| `interactive` | — | `boolean` | `false` | `true` または `onTap` 定義時、**閲覧専用モード（`V`）中でもクリック操作を許可**します。 |
| `continuous` | — | `boolean` | `false` | `true` にすると `tick` 未定義でも毎フレームシミュレーションループを継続実行します。 |
| `init(c, rawData)` | — | `(Object, Object) => void` | — | 新規生成・JSON復元・Undo復元・ホットリロード時の初期化処理。 |
| `onReset(c)` | — | `(Object) => void` | — | ユーザーが「状態リセット」を押した時の内部状態初期化処理。 |
| `onTap(c, helpers)` | — | `(Object, Object) => void` | — | 部品クリック（ドラッグなし）時の処理。`helpers = { redraw, commit, toast }`。 |
| `tick(c, dt)` | — | `(Object, number) => void` | — | 毎フレーム時間経過処理（`dt`: 秒）。定義すると連続シミュレーションが有効になります。 |
| `f(inBuf, c, outBuf)` | `eval`, `fn` | `(Uint32Array, Object, Uint32Array) => void` | — | 論理評価関数。`inBuf[j]` を読み、`outBuf[j]` に結果を代入します。 |
| `render(c, ctx, now)` | — | `(Object, RenderCtx, number) => void` | — | カスタム描画関数（ローカル座標系で描画）。 |
| `inspector(c, ui)` | — | `(Object, InspectorUI) => void` | — | 単一選択時に左サイドバーへ表示するカスタム設定UIの構築関数。 |

### 4.2 部品インスタンス `c` の主な組み込みプロパティ
* `c.id` (`number`): 一意の部品ID
* `c.k` (`string`): 部品キー
* `c.x`, `c.y` (`number`): ワールド左上座標
* `c.r` (`0 | 1 | 2 | 3`): 回転状態（`0`: $0^\circ$, `1`: $90^\circ$, `2`: $180^\circ$, `3`: $270^\circ$）
* `c.layer` (`number`): 所属レイヤーID
* `c.n` (`string | undefined`): ユーザーが設定したカスタムラベル名
* `c.inBuf` (`Uint32Array`): 各入力ピンの現在値
* `c.o` (`Uint32Array`): 各出力ピンの確定出力値（`render` 内で出力値を参照する場合は `c.o` を使用）
* `c.inSrc` (`Array<Array<{ src, ap }>>`): 各入力ピンに接続された出力元リスト（未接続判定: `c.inSrc[0].length === 0`）

---

## 5. カスタム描画 `render(c, ctx, now)` API

WebGL2 キャンバスと回路図エクスポート（SVG/PNG/WebP）の両方で共通動作するローカル座標描画APIです。

### 5.1 描画メソッド一覧

| メソッド / プロパティ | シグネチャ / 型 | 説明 |
| :--- | :--- | :--- |
| `ctx.width` / `ctx.w` | `number` | 部品のローカル幅（px）。 |
| `ctx.height` / `ctx.h` | `number` | 部品のローカル高さ（px）。 |
| `ctx.rot` | `0 \| 1 \| 2 \| 3` | 現在の回転インデックス。 |
| `ctx.colors` | `ColorPalette` | テーマに応じたカラーパレット。 |
| `ctx.rect(...)` | `(lx, ly, rw, rh, rad=6, sw=1, fill=colors.surface2, stroke=colors.border)` | **中心座標 `(lx, ly)`**、幅 `rw`、高さ `rh`、角丸 `rad`、枠線太さ `sw` の矩形を描画します。 |
| `ctx.circle(...)` | `(lx, ly, rad, sw=1.5, fill=colors.surface2, stroke=colors.ctl)` | **中心座標 `(lx, ly)`**、半径 `rad`、枠線太さ `sw` の円を描画します。 |
| `ctx.line(...)` | `(lx1, ly1, lx2, ly2, lw=2, col=colors.ctl)` | `(lx1, ly1)` から `(lx2, ly2)` へ太さ `lw` の線分を描画します。 |
| `ctx.text(...)` | `(txt, lx, ly, sz=11, wt=600, col=colors.text, al='center')` | `(lx, ly)` に文字列を描画します。`sz`: フォントサイズ（最小 `6`）、`wt`: ウェイト（`400`/`600`/`700`）、`al`: `'center'` / `'left'` / `'right'`。 |
| `ctx.local(lx, ly)` | `(number, number)` $\to$ `[wx, wy]` | ローカル座標をワールド座標へ変換します。 |
| `ctx.hex(v, bits)` | `(number, number)` $\to$ `string` | ゼロ埋め16進文字列を返します。 |
| `ctx.bin(v, bits)` | `(number, number)` $\to$ `string` | ゼロ埋め2進文字列を返します。 |

### 5.2 カラー指定と `ctx.colors`
色引数（`fill`, `stroke`, `col`）には `ctx.colors` の各プロパティ、または CSS カラー文字列（`'#52718f'`, `'rgb(82,113,143)'`, `'rgba(82,113,143,0.4)'`）を渡せます。

* `ctx.colors.surface`: 本体背景色
* `ctx.colors.surface2`: パネル・消灯LED・ボタン等のサブ背景色
* `ctx.colors.border`: 境界線色
* `ctx.colors.ctl`: 端子・非アクティブ要素の線色
* `ctx.colors.text`: メイン文字色
* `ctx.colors.muted`: 補足文字色
* `ctx.colors.accent`: アクセントカラー
* `ctx.colors.accentSoft`: 半透明アクセント背景色
* `ctx.colors.on`: 信号ON（High）強調色
* `ctx.colors.onText`: `on` 背景上の高コントラスト文字色
* `ctx.colors.err`: エラー・警告色
* `ctx.colors.none`: 透明 (`[0, 0, 0, 0]`)

---

## 6. インスペクター `inspector(c, ui)` & プリセット `registerPreset` API

### 6.1 `ui` ビルダーメソッド

| メソッド | 引数 | 説明 |
| :--- | :--- | :--- |
| `ui.heading(title)` | `title: string` | 小見出しを追加します。 |
| `ui.info(initTxt?)` | `initTxt?: string` | 等幅フォントの情報表示欄を追加し、`{ set(text) }` を返します。 |
| `ui.slider(opts)` | `{ label?, min, max, step, value, format?, onChange }` | スライダーを追加（ドラッグ開始時に自動Undo記録）。`onChange(v, c)`。 |
| `ui.buttons(opts)` | `{ label?, options, value, onChange }` | セグメントボタン群を追加。`options` は `['A', 'B']` または `[{ value, label }]`。 |
| `ui.toggle(opts)` | `{ label, checked, onChange }` | チェックボックスを追加。`onChange(checked, c)`。 |
| `ui.text(opts)` | `{ label?, value, placeholder?, onChange }` | テキスト入力欄を追加。`onChange(str, c)`。 |
| `ui.button(label, onClick, variant?)` | `variant`: `'' \| 'pri' \| 'del'` | ボタンを追加。`onClick(c, ui)`。 |
| `ui.onUpdate(fn)` | `fn: (c) => void` | インスペクター表示中、値変更時やステップ毎に実行される更新関数を登録します。 |
| `ui.commit()` | — | 現在の回路状態をUndo履歴へ手動保存します。 |
| `ui.refresh()` | — | **動的ピン数やビット幅を変更した直後に必須**。ピンバッファと配線トポロジーを再構築します。 |
| `ui.redraw()` | — | シミュレーション・描画・UIの再同期を要求します。 |

### 6.2 サンプル回路プリセット登録 (`api.registerPreset`)

```javascript
// プリセットの「登録」のみを行い、読み込み時に自動展開させないこと
api.registerPreset('サンプル回路名', (ctx) => {
  const inA = ctx.add('bus_in', -216, -48, { bits: 4, bval: 5, n: '入力A' });
  const comp = ctx.add('addon_my_comp', -24, -48, { bits: 4 });
  const outY = ctx.add('bus_out', 168, -48, { bits: 4, n: '出力Y' });
  ctx.wire(inA, 0, comp, 0);
  ctx.wire(comp, 0, outY, 0);
});
```
`ctx` では `ctx.add(k, x, y, ex)`, `ctx.wire(a, ap, b, bp)` (`ctx.W`), `ctx.addLayer(name)`, `ctx.switchLayer(id)`, `ctx.setLayers(list, activeId)`, `ctx.G`, `ctx.bitMask`, `ctx.hexStr`, `ctx.binStr`, `ctx.toast` が使用できます。

---

## 7. 組み込み部品キー一覧（全36種・重複禁止）

プリセット作成時の配線およびキー重複回避のため、全36種の組み込み部品のキーとピン番号（`0` 始まり、多ビットは MSB $\to$ LSB 順）を以下に示します。

| カテゴリ | キー (`k`) | 部品名 | サイズ ($W \times H$) | 入力ピン (`bp`) | 出力ピン (`ap`) | 主なオプション (`ex`) |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **入出力** | `sw` | スイッチ | $72 \times 48$ | なし | `0`: 出力 | `v`: `0 \| 1` |
| | `push` | プッシュボタン | $72 \times 48$ | なし | `0`: 出力 | — |
| | `decin` | 10進入力機 | $96 \times 120$ | なし | `0..3`: `8,4,2,1` | `d`: `0..9` |
| | `decin10` | 10進入力機(10本) | $96 \times 264$ | なし | `0..9`: `0..9` | `d`: `0..9` |
| | `led` | LED | $72 \times 48$ | `0`: 入力 | なし | — |
| | `clk` | Clock | $96 \times 48$ | なし | `0`: クロック | `hz`: `0.5..64` |
| | `rec` | 録画ノード | $120 \times 96$ | `0`: `REC`, `1`: `STP` | `0`: `ON`, `1`: `END` | — |
| | `label` | 可変ラベル | $lw \times H$ | `0..bits-1` | なし | `bits`: `0..4`, `lw`: `96..288`, `lbls`: `string[16]` |
| | `mat` | 8$\times$8マトリクス | $216 \times 408$ | `0..7`: `R0..7`, `8..15`: `C0..7` | なし | — |
| | `mat4` | 4$\times$4マトリクス | $168 \times 216$ | `0..3`: `R0..3`, `4..7`: `C0..3` | なし | — |
| | `pad` | タクトスイッチ4$\times$4 | $216 \times 192$ | `0..3`: `C0..3` | `0..3`: `R0..3` | — |
| | `tpad` | トグルボタン4$\times$4 | $216 \times 192$ | `0..3`: `C0..3` | `0..3`: `R0..3` | `kt`: `number[16]` |
| **バス・層間** | `via` | ビア (Via) | $72 \times 48$ | `0`: 入力(自動幅) | `0`: 出力(自動幅) | `ch`: `0..15` |
| | `junc` | 分岐点 | $48 \times 48$ | `0`: 入力(自動幅) | `0`: 出力(自動幅) | — |
| | `bus_pack` | バス合流 | $96 \times H$ | `0..bits-1`: MSB$\to$LSB | `0`: `BUS` | `bits`: `2..16` |
| | `bus_split` | バス分岐 | $96 \times H$ | `0`: `BUS` | `0..bits-1`: MSB$\to$LSB | `bits`: `2..16` |
| | `bus_in` | バス入力 | $120 \times 72$ | なし | `0`: `BUS` | `bits`: `2..16`, `bval`: `number` |
| | `bus_out` | バス表示 | $144 \times 72$ | `0`: `BUS` | なし | `bits`: `2..16` |
| **ゲート** | `and`, `or`, `xor`, `nand`, `nor` | 2入力ゲート | $72 \times 72$ | `0`: A, `1`: B | `0`: Y | — |
| | `not` | NOTゲート | $72 \times 48$ | `0`: A | `0`: Y | — |
| | `gate_n` | n入力ゲート | $96 \times H$ | `0..nin-1`: `I0..` | `0`: `Y` | `gt`: `'and'\|'or'\|'xor'\|'nand'\|'nor'`, `nin`: `2..16` |
| | `gate_bus` | n-bitゲート | $120 \times H$ | `0`: `A`, `1`: `B`(`not`以外) | `0`: `Y` | `gt`: `'and'..'not'`, `bits`: `2..16` |
| **FF** | `dff` | D-FF | $96 \times 120$ | `0`:`D`, `1`:`>`, `2`:`PRE`, `3`:`RST` | `0`: `Q`, `1`: `Q̄` | `q`: `0 \| 1` |
| | `tff` | T-FF | $96 \times 120$ | `0`:`T`, `1`:`>`, `2`:`PRE`, `3`:`RST` | `0`: `Q`, `1`: `Q̄` | `q`: `0 \| 1` |
| | `jk` | JK-FF | $96 \times 144$ | `0`:`J`, `1`:`K`, `2`:`>`, `3`:`PRE`, `4`:`RST` | `0`: `Q`, `1`: `Q̄` | `q`: `0 \| 1` |
| **演算・変換** | `fa` | 全加算器 | $96 \times 96$ | `0`:`A`, `1`:`B`, `2`:`Ci` | `0`:`S`, `1`:`Co` | — |
| | `fa_bus` | n-bit全加算器 | $120 \times 96$ | `0`:`A`(バス), `1`:`B`(バス), `2`:`Ci`(1b) | `0`:`S`(バス), `1`:`Co`(1b) | `bits`: `2..16` |
| | `comp` | 補数変換器 | $120 \times 120$ | `0..3`: `D3..D0` | `0..3`: `O3..O0` | `m`: `0` (2の補数) \| `1` (1の補数) |
| | `enc10` | 10進$\to$2進 | $120 \times 264$ | `0..9`: `0..9` | `0..3`: `8,4,2,1` | — |
| | `dec10` | 2進$\to$10進 | $120 \times 264$ | `0..3`: `8,4,2,1` | `0..9`: `0..9` | — |
| | `segdec` | 7セグデコーダー | $120 \times 192$ | `0..3`: `8,4,2,1` | `0..6`: `a..g` | — |
| | `seg7` | 7セグ | $120 \times 192$ | `0..6`: `a..g` | なし | — |

---

## 8. 実装リファレンス（完全動作サンプル）

多ビットバス・クロックエッジ同期・タップ操作・カスタム描画・動的インスペクター・プリセットを網羅した実装例です。

```javascript
LogicSim.registerAddon({
  id: 'addon-bus-register',
  name: '汎用レジスタ拡張パック',
  version: '1.0.0',
  setup(api) {
    api.registerComponent('addon_reg_n', {
      t: c => `${c.bits || 4}b レジスタ`,
      b: 'n-bitレジスタ',
      group: '拡張アドオン',
      w: 120,
      h: 120,
      inner: true,
      ins: ['D', 'LD', '>', 'RST'],
      outs: ['Q'],
      inWidths: (c, idx) => (idx === 0 ? (c.bits || 4) : 1),
      outWidths: c => [c.bits || 4],
      saveProps: ['bits', 'regVal', 'pk'],

      init(c) {
        if (c.bits === undefined) c.bits = 4;
        if (c.regVal === undefined) c.regVal = 0;
        if (c.pk === undefined) c.pk = 0;
      },

      onReset(c) {
        c.regVal = 0;
        c.pk = 0;
      },

      onTap(c, { redraw, commit, toast }) {
        commit();
        c.regVal = 0;
        redraw();
        toast('レジスタ値を 0 にクリアしました');
      },

      f(inBuf, c, outBuf) {
        const bits = c.bits || 4;
        const mask = api.bitMask(bits);
        const d = (inBuf[0] >>> 0) & mask;
        const ld = inBuf[1] & 1;
        const clk = inBuf[2] & 1;
        const rst = inBuf[3] & 1;

        if (rst) {
          c.regVal = 0;
        } else if (clk && !c.pk && ld) {
          c.regVal = d;
        }
        c.pk = clk;
        outBuf[0] = (c.regVal >>> 0) & mask;
      },

      render(c, ctx) {
        const bits = c.bits || 4;
        const val = (c.regVal >>> 0) & api.bitMask(bits);
        ctx.text(`REG (${bits}b)`, ctx.width * 0.54, 24, 12, 600, ctx.colors.muted);
        ctx.rect(ctx.width * 0.54, 66, 68, 42, 6, 1, ctx.colors.surface2, val ? ctx.colors.on : ctx.colors.border);
        ctx.text(ctx.hex(val, bits), ctx.width * 0.54, 58, 14, 700, val ? ctx.colors.on : ctx.colors.text);
        ctx.text(ctx.bin(val, bits), ctx.width * 0.54, 76, 10, 400, ctx.colors.muted);
      },

      inspector(c, ui) {
        const status = ui.info('');
        ui.slider({
          label: 'バス ビット幅 (2〜16bit)',
          min: 2, max: 16, step: 1,
          value: c.bits || 4,
          format: v => `${v} bit`,
          onChange: (v, comp) => {
            comp.bits = v;
            comp.regVal &= api.bitMask(v);
            ui.refresh();
          }
        });
        ui.button('保持値をクリア', (comp) => {
          ui.commit();
          comp.regVal = 0;
        }, 'del');
        ui.onUpdate((comp) => {
          const b = comp.bits || 4;
          const v = (comp.regVal >>> 0) & api.bitMask(b);
          status.set(`保持値: ${v} (${api.hexStr(v, b)})`);
        });
      }
    });

    // サンプル回路の登録のみ行う（読み込み時に自動展開しない）
    api.registerPreset('n-bit レジスタ動作デモ', (ctx) => {
      const din = ctx.add('bus_in', -240, -72, { bits: 4, bval: 10, n: 'データD' });
      const ld = ctx.add('sw', -216, 24, { n: 'LOAD', v: 1 });
      const ck = ctx.add('push', -216, 96, { n: 'CLK' });
      const rst = ctx.add('push', -216, 168, { n: 'RST' });
      const reg = ctx.add('addon_reg_n', -24, -48, { bits: 4 });
      const dout = ctx.add('bus_out', 168, -48, { bits: 4, n: '出力Q' });
      ctx.wire(din, 0, reg, 0);
      ctx.wire(ld, 0, reg, 1);
      ctx.wire(ck, 0, reg, 2);
      ctx.wire(rst, 0, reg, 3);
      ctx.wire(reg, 0, dout, 0);
    });
  }
});
```

---

## 9. AIへの依頼テンプレート（ユーザー用コピペ枠）

以下をコピーし、`[ ]` 内を書き換えてAIに送信してください。

```text
添付の「ロジックシミュレーター（v5.4）拡張アドオン開発AI向け仕様書」のルールとAPI仕様に厳密に従って、以下の拡張アドオンのJavaScriptコード（LogicSim.registerAddon）を作成してください。

【作りたいアドオン・部品の概要】
・アドオン名: [例: 4-bit ALU & 比較器パック]
・追加したい部品と仕様:
  1. [例: 4bit比較器（入力A/B 4bitバス、出力 A>B, A=B, A<B の3本、比較結果を本体に描画）]
  2. [例: 8bitカウンタ（CLK立ち上がりでカウントアップ、インスペクターで上限値設定可能）]
・動作確認用プリセット（サンプル回路メニューへの登録）: [必要 / 不要]
```