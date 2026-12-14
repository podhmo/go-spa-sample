# Inertia v3 サーバーサイド実装仕様 (Go / net/http のみ)

2026-12-14。対象は Inertia v3 のサーバープロトコルを、外部フレームワークなし・Go 標準ライブラリだけで実装すること。参照実装は `laravel/go-framework` `0.x` (`30fc230a60f7c3db7cef75092b979404a664e66a`) の `inertia/{inertia,page,props,resolve}.go` と、`inertiajs/inertia` `3.x` (`1144406ab22cefe4145530aabd1154a915c8518a`, `@inertiajs/core` 3.11.0) のクライアント実装。v2 以前のドキュメント・記事は参照しない。

## 1. 実装の責務

サーバー実装が担うのは次の 5 つ。

1. 通常のブラウザ遷移には root HTML を返し、その中に page object を JSON で埋め込む。
2. `X-Inertia` を持つリクエストには page object だけを JSON で返す。
3. partial reload・deferred prop・once prop・merge prop・scroll prop などのメタデータを page object に載せる。
4. asset version mismatch、外部リダイレクト、fragment 付きリダイレクトを Inertia 専用の 409 応答に変換する。
5. flash data・validation errors・history 制御フラグを、利用可能な session 仕組みに橋渡しする。

`net/http` には session も template レンダリング規約も response オブジェクトもない。したがって、HTTP 入出力は標準ライブラリで行い、session だけは小さい interface をアプリケーション側が差し込む設計にする。外部パッケージは使わない。

## 2. HTTP プロトコル

### 2.1 リクエストヘッダー

クライアントは次のヘッダーを送りうる。ヘッダー名の比較は HTTP なので case-insensitive に扱う。

| header | 意味 |
| --- | --- |
| `X-Inertia` | Inertia visit。値は通常 `true` |
| `X-Inertia-Version` | クライアントが保持する asset version |
| `X-Inertia-Partial-Component` | partial reload 対象 component 名 |
| `X-Inertia-Partial-Data` | 要求する prop path の comma 区切り (`only` + `reset`) |
| `X-Inertia-Partial-Except` | 除外する prop path の comma 区切り |
| `X-Inertia-Reset` | merge せず置き換える prop path の comma 区切り |
| `X-Inertia-Error-Bag` | validation error を入れる bag 名 |
| `X-Inertia-Except-Once-Props` | クライアントが既に保持する once prop の cache key。名前は紛らわしいが「送らなくてよい key」 |
| `X-Inertia-Infinite-Scroll-Merge-Intent` | `append` または `prepend`。scroll prop の merge 方向 |
| `Purpose` | prefetch では `prefetch` |
| `X-Socket-Id` | live props 使用時の websocket connection id (任意) |

comma 区切り値は trim し、空要素を捨てる。

### 2.2 通常応答と Inertia 応答

handler は component 名と props から page object を作る。

- `X-Inertia` がない request には root HTML を返す。root HTML には後述する `<script type="application/json" data-page="...">` と mount element を含める。
- `X-Inertia` がある request には status 200、body に page object JSON、`Content-Type: application/json`、`X-Inertia: true` を返す。
- middleware を通るすべての response に `Vary: X-Inertia` を足す。既に同じ値がある場合は重複させない。

### 2.3 asset version

version は文字列。`Middleware.Version(r)` があればそれを使い、なければ asset manifest hash などアプリケーションが決める値を使う。比較は完全一致。

`X-Inertia` かつ `GET` で、request の `X-Inertia-Version` が現在の version と違うときは handler を実行せず、

- status `409 Conflict`
- `X-Inertia-Location: <現在の絶対URL>`
- `X-Inertia-Version: <現在のversion>`

を返す。session があるなら flash data を reflash し、フルリロード後の page render まで残す。

`GET` 以外では version mismatch をこの方法では処理しない。

### 2.4 リダイレクト

Inertia visit に対する response を middleware が後処理する。

1. `PUT`・`PATCH`・`DELETE`・`QUERY` visit で status `302 Found` なら `303 See Other` に変える。XHR/fetch が redirect 先を `GET` で取得するため。
2. redirect (`300 <= status < 400`) の `Location` に `#` が含まれ、かつ prefetch でない場合は、通常の redirect を返さず次に変換する。
   - status `409 Conflict`
   - body なし
   - `X-Inertia-Redirect: <fragmentを含むLocation>`
   - cookies は元の redirect response から引き継ぐ
3. 外部 URL やフルリロードさせたい URL には helper `Location(url)` を用意する。Inertia visit では `409` + `X-Inertia-Location: url`、通常 request では `302` + `Location: url`。

`X-Inertia-Redirect` は「クライアント内で再度 GET visit し、fragment を保持する」ための内部応答、`X-Inertia-Location` は「ブラウザ全体を遷移させる」ための応答。

## 3. page object

JSON の top-level は次の形。Go の `encoding/json` では required/optional を型で厳密にせず、空値は `omitempty` で落とす。

```json
{
  "component": "Users/Show",
  "props": {},
  "url": "/users/1?page=2",
  "version": "manifest-hash",
  "sharedProps": ["auth", "errors"],
  "mergeProps": ["users.data"],
  "prependProps": ["messages.items"],
  "deepMergeProps": ["settings"],
  "matchPropsOn": ["users.data.id"],
  "deferredProps": {"default": ["activity"], "reports": ["sales", "visits"]},
  "rescuedProps": ["activity"],
  "onceProps": {"billing.plans": {"prop": "plans", "expiresAt": 1780000000000}},
  "scrollProps": {"users": {"pageName": "page", "previousPage": 1, "nextPage": 3, "currentPage": 2, "reset": false}},
  "liveProps": {"orders": {"listeners": [{"channel": {"name": "orders", "type": "private"}, "events": ["OrderUpdated"]}], "throttle": 1000}},
  "flash": {"toast": "Saved"},
  "preserveBigIntegers": true,
  "clearHistory": true,
  "encryptHistory": true,
  "preserveFragment": true
}
```

必須は `component`, `props`, `url`, `version`。他は省略可。`flash`・`rescuedProps` はクライアント側が欠けていれば `{}`・`[]` に正規化する。`url` は `r.URL.RequestURI()` 相当で、fragment は含まれない (ブラウザは fragment を送らない)。

`onceProps` の key は cache key、値の `prop` は実際の prop path。`expiresAt` は Unix milliseconds。期限なしでも参照実装は `null` を出す。

## 4. Go API 設計

`net/http` だけで実装する場合の最小 API を次に定める。型名・関数名は例だが、責務分割と direct-write 型 `http.Handler` 互換の構造はこの仕様に従う。

```go
type Props map[string]any
type PropFunc func(context.Context) (any, error)

type Engine struct {
    RootID             string // default "app"
    RootTemplate       *template.Template
    RootTemplateName   string
    Share              func(*http.Request) (Props, error)
    Version            func(*http.Request) string
    ErrorPage          string
    EncryptHistory     bool
    AllErrors          bool
    PreserveBigIntegers bool
    Session            func(*http.Request) Session // nil 可
    SSR                *SSROptions                 // nil なら CSR
}

func (e *Engine) Middleware(next http.Handler) http.Handler
func (e *Engine) Render(w http.ResponseWriter, r *http.Request, component string, props Props) error
func (e *Engine) Location(w http.ResponseWriter, r *http.Request, url string)
func Share(r *http.Request, key string, value any)
func EncryptHistory(r *http.Request, enabled ...bool)
func PreserveBigIntegers(r *http.Request, enabled ...bool)
func ClearHistory(r *http.Request)
func PreserveFragment(r *http.Request)
func Flash(r *http.Request, key string, value any)
```

`Render` は `net/http` 流に直接書く形でよいが、middleware が status/body を後処理する必要があるため、middleware 内では response を capture する writer に一旦書かせる。Inertia route group 限定で使うなら、ページ応答を buffering するコストは許容できる。streaming response を扱う route にはこの middleware を付けない。

`Session` の最小 interface:

```go
type Session interface {
    Get(key string) (any, bool)
    Put(key string, value any)
    Pull(key string) (any, bool)
    Forget(key string)
    KeepFlash(key string)
    Reflash()
    Flash(key string, value any)
    ErrorBags() map[string]map[string][]string // bag -> field -> messages
}
```

session 自体の実装 (signed cookie、server-side store、保存期限) は Inertia の責務外。nil の場合、flash/clearHistory/preserveFragment/error bag は空として扱う。

## 5. middleware の処理手順

擬似コード:

```text
handle(w, r):
    visit = r.Header["X-Inertia"] が存在
    version = engine.Version(r)
    if visit && r.Method == GET && r.Header["X-Inertia-Version"] != version:
        session.Reflash()
        write 409 + X-Inertia-Location(absoluteURL(r)) + X-Inertia-Version(version)
        return

    shared = {"errors": Always(lazyValidationErrors)}
    shared += engine.Share(r)             // page props ではなく全ページ共通
    shared["head"] = lazyHead             // head を使う場合だけ

    state = {shared, version, rootID, encrypt, bigInts, viewData: {}}
    r = r.WithContext(context.WithValue(..., state))

    captured = captureResponse(next, r)
    if errorPage 対象:
        captured = renderErrorPageInstead(r, captured) // 失敗したら元応答を使う

    captured.Header に Vary: X-Inertia を追加

    if captured が redirect && 未描画 flash がある:
        session.KeepFlash(flashKey)       // redirect 連鎖で消えないようにする

    if visit:
        captured = adaptRedirectForVisit(r, captured)

    copy captured to w
```

capture は status・header・body を保持する。`http.Hijacker`・`http.Flusher`・`http.Pusher` が必要な route は対象外。通常の Inertia page render ではこれで十分。

## 6. props の表現

素の値は eager prop。遅延評価が必要な値は `PropFunc` または `*Prop` で包む。

```text
loadEager      通常 visit で評価。partial reload で要求されたときだけ評価
loadAlways     partial reload でも要求されていなくても必ず評価
loadOptional   通常 visit では省く。partial reload で要求されたときだけ評価
loadDeferred   通常 visit では省き、deferredProps metadata に載せる
```

コンストラクタ相当:

- `Always(value)` — partial reload に常に含める
- `Lazy(fn)` — 必要になるまで評価しない
- `Optional(fn)` — 初回・通常 visit では送らない
- `Defer(fn, group = "default")` — 初回 render 後に別 request で取らせる
- `Merge(value)` / `Prepend()` / `AppendAt(path)` / `PrependAt(path)` / `DeepMerge()` / `MatchOn(fields...)`
- `Once(value)` / `As(cacheKey)` / `For(ttl)` / `Until(time)` / `Fresh(condition...)`
- `Scroll(value)` / `Wrapper(key = "data")`
- `Live(value, listeners...)` / `Throttle(ms)`
- `Rescue()` — deferred prop の評価失敗を報告し、prop を省略する

Go では generics constructor が `func(context.Context) (T, error)` を `PropFunc` に包む。任意の関数型も reflection で受けられるが、signature は正確に `context.Context` 1 引数、`(T, error)` 2 返値、non-variadic に限定する。

key に `.` を含められる (`"auth.can"`)。resolve 前に sorted key order で nested object へ展開する。`auth` が func や `*Prop` で、`auth.can` が別途ある場合は、func の評価結果の map に `can` を merge する。handler props は shared props を同名で上書きするが、dotted key は展開後に深く結合される。

## 7. prop resolution

### 7.1 partial reload の判定

`X-Inertia-Partial-Component` が render する component と一致したときだけ partial reload。一致しない場合は full visit としてすべて解決する。

```text
within(path, candidates):
    candidate == path または path が candidate + "." で始まるものがある

wants(path):
    leads = only の中に path + "." で始まる候補がある
    return (only が空 || within(path, only) || leads) && !within(path, except)

asksFor(path):
    return (only が空 || within(path, only)) && !within(path, except)
```

`wants` は値を評価するかの判定で、子 (`filters.role`) だけが要求されたとき親 (`filters`) も評価対象にする。`asksFor` は merge metadata を載せるかの判定で、親が子の要求だけで対象になることはない。

client は `reset` を `only` に連結して `X-Inertia-Partial-Data` に入れる。server は `X-Inertia-Reset` も別途保持し、merge metadata の抑制と scroll reset に使う。

### 7.2 resolve algorithm

擬似コード:

```text
resolve(shared, pageProps):
    sharedProps metadata = shared key の先頭 segment を sort 一意化
    all = clone(shared); overlay pageProps
    return resolveMap(unpackDotted(all), prefix="", parentResolved=false)

resolveMap(map, prefix, parentResolved):
    for key in sorted(keys):
        path = prefix == "" ? key : prefix + "." + key
        prop = asProp(rawValue)
        validate live/merge/throttle combination

        if partial reload && prop.load != Always && !parentResolved && !wants(path):
            continue

        if full visit && shouldSkipOnFullVisit(prop, path):
            continue                          // metadata は skip 内で集める

        value = prop.value
        if value is func:
            value, err = value(ctx)
            if err != nil:
                if !prop.rescue: return err
                report(err); rescuedProps += path; continue

        if value is *Prop:                  // func が Prop を返した場合
            value = resolve that prop at same path

        if prop.scroll:
            value は ScrollMetadata() を返す interface を実装していること
            scrollProps[path] = metadata(current, previous, next, pageName, reset=path in X-Inertia-Reset)

        collect merge/once/live metadata
        if value が map[string]any または Props:
            childWasLiteralMap = rawValue も map だったか
            result[key] = resolveMap(value, path, parentResolved || !childWasLiteralMap)
        else:
            result[key] = value
```

`parentResolved` の意味は重要。literal map の中は partial filter を再帰適用するが、func が返した map は「親を要求したのでまとめて解決された値」として子要素を個別フィルタしない。

### 7.3 full visit での省略

- `Optional`・`Defer` は full visit で値を送らない。
- `Defer` は `deferredProps[group] += path`。
- once prop で、request の `X-Inertia-Except-Once-Props` が cache key (`As` があればそれ、なければ prop path) を含み、`Fresh` でなければ値を送らない。
- 省略した場合でも merge/once/live metadata は必要なものを集める。

### 7.4 metadata の集め方

partial reload では、merge/once metadata は `asksFor(path)` の prop だけに載せる。live metadata は、`asksFor` の propに加えて `Always` propと func 解決済みの子孫にも載せる (listener が値と一緒に変わりうるため)。

- merge 系は `X-Inertia-Reset` に path が含まれると出力しない。
- `Scroll` は intent header が `prepend` なら `prependProps += path + "." + wrapper`、それ以外は `mergeProps += path + "." + wrapper`。wrapper default は `data`。
- `DeepMerge` は `deepMergeProps += path`。
- `AppendAt("data")` は `mergeProps += path + ".data"`、`PrependAt` は prepend 側。
- `MatchOn("id")` は `matchPropsOn += path + ".id"`。
- `Once` は `onceProps[cacheKey] = {prop: path, expiresAt: ms または null}`。`For` は現在時刻+TTL、`Until` は固定時刻。後に呼んだ方が上書きする。
- `Live` は `liveProps[path] = {listeners, throttle}`。live prop は merge/scroll と併用できない。`Throttle` 単独もエラー。
- `Rescue` 発生時は `rescuedProps += path`。

## 8. root HTML

CSR の body は正確に次の構造を持つ。

```html
<script data-page="app" type="application/json">{"component":"Dashboard", ...}</script><div id="app"></div>
```

`app` は `RootID` と一致させる。JSON は HTML escape して script end tag や文字参照に潰されないようにする。Go 標準 `encoding/json` の HTML escaping (`<`, `>`, `&`) を必ず有効にする。root template へ渡すデータは次。

```go
type Root struct {
    Component string
    Props     map[string]any
    URL       string
    Version   string
    Head      template.HTML
    Body      template.HTML
    SSR       bool
    Data      map[string]any // ViewData。client props には入れない
}
```

SSR を使う場合は page object JSON を SSR server に `POST /render` し、200 で `{head: []string, body: string}` を受け取る。成功時 body は

```html
<script data-page="app" type="application/json">...</script><div data-server-rendered="true" id="app">...rendered html...</div>
```

とし、SSR 由来 head のうち server head と `data-inertia` key が重複しないものだけを root head に追加する。SSR server が落ちている・5 秒で応答しない・非 200・JSON parse 失敗の場合は CSR に fallback し、request は失敗させない。

## 9. flash, errors, history flags

session key は参照実装と同じ論理名を使う。

- `inertia.flash_data`
- `inertia.clear_history`
- `inertia.preserve_fragment`

### flash

`Flash(r,key,value)` は value を個別に JSON encode して保存する。こうすると number が decode 時に float64 へ丸まらない。page render 時に `flash` へ入れ、session から消す。redirect 中は消えないよう keep する。client は history state に flash を保存しないので、back/forward で再生されない。

### validation errors

shared prop `errors` は常に lazy evaluation かつ `Always` にする。default bag は通常 `{field: firstMessage}`。`AllErrors` なら `{field: []messages}`。`X-Inertia-Error-Bag: createPost` がある場合、default bag は `{createPost: {field: ...}}` に入れ替える。named bag は `{bagName: {field: ...}}` として返す。

### history flags

- `ClearHistory(r)` は次に render される page object で `clearHistory: true` にし、session から pull する。redirect を跨いで保持する。
- `PreserveFragment(r)` は `preserveFragment: true`。client は redirect 前の URL fragment を destination に付ける。
- `EncryptHistory` は middleware 全体または page 単位で `encryptHistory`。
- `PreserveBigIntegers` は `preserveBigIntegers` と整数 encoding を切り替える。

## 10. BigInt

JavaScript の安全整数は `-(2^53-1)` から `2^53-1` まで。`PreserveBigIntegers` 有効時、この範囲外の整数だけを次の marker object に変換する。

```json
{"$bigint": "900719925474099988"}
```

props と flash の両方に適用し、page object では `preserveBigIntegers: true` を出す。判定は Go の型ではなく encoded JSON の numeric token に対して行う。token が符号と decimal digits だけで構成され、絶対値が safe range を超えるなら変換する。小数点・指数表記を含む numeric token、既に JSON string になった値は対象外。標準ライブラリでは marshal 前に値を再帰 walk して marker map に置き換えるか、JSON token stream を書き換える。アプリが故意に `$bigint` object を送った場合との衝突を避けるため、client はこのフラグがある page だけ revive する。

## 11. error page

`ErrorPage` が設定されている場合、400 以上の response を component で描き直せる。props は

```json
{"error": {"status": 403, "message": "..."}}
```

を shared props に merge したもの。`error.status` と `error.message` に nested 化するので、shared props の top-level `status`/`message` を壊さない。JSON を期待する request、debug mode の 5xx、error page render 自体の失敗では通常の error response を使う。

net/http 実装では error の原因を型で統一できないため、`ErrorMessage func(error) string` または status から message を引く hook を用意する。middleware capture した status/body からの変換とし、application error handler の責務と分ける。

## 12. scroll props と live props

`Scroll` は server side pagination value に次の interface を要求する。

```go
type ScrollMetadata struct {
    PageName     string
    PreviousPage any
    NextPage     any
    CurrentPage  any
}
type Scroller interface { ScrollMetadata() ScrollMetadata }
```

値は通常通り JSON encode し、items は default では `data` field に入っている前提。違う場合は `Wrapper("items")`。

`Live` の wire format は channel name/type と event names、任意 throttle milliseconds。server は subscription 自体を行わない。websocket/broadcast 層は別コンポーネントで、net/http だけでは実装しない。ただし page object metadata までは正確に出せること。

## 13. 実装時の non-goal と注意

- route 解決・DI・ORM・validation は実装しない。props 解決と HTTP protocol に集中する。
- `net/http` だけに依存してよいのはあくまで Inertia 層。session 実装に暗号化が必要なら標準 `crypto/*` を使う。
- response capture は WebSocket/SSE と相性が悪い。Inertia page route に限定する。
- props の map iteration は deterministic にする。`encoding/json` は map key を sort するが、評価順も sorted key order にすると副作用の順が安定する。
- `head` prop は server が特別扱いする場合、アプリ props が `head` または `head.*` を使うのを禁止する。client の server head と衝突するため。

## 14. 最小受け入れテスト

1. `X-Inertia` なしで root HTML、`script[data-page][type=application/json]` と mount div がある。
2. `X-Inertia` ありで `application/json`、`X-Inertia: true`、`Vary: X-Inertia`。
3. version mismatch GET で 409 + `X-Inertia-Location`。
4. PUT/PATCH/DELETE/QUERY の Inertia redirect 303 変換 (POST は変換しない)。
5. fragment 付き redirect が 409 + `X-Inertia-Redirect`、prefetch では変換しない。
6. partial component 不一致では full props、一致では only/except/reset が効く。
7. nested only (`filters.role`) が親 object の他 key を落とす。func 返り値 map はまとめて保持される。
8. optional/defer/always/once/rescue の値と metadata が正しい。
9. merge/prepend/deep merge/matchOn/scroll metadata が reset と intent header で変わる。
10. flash が redirect 後 1 度だけ出て、history に残らない前提を壊さない。
11. error bag headerで default errors が bag に入る。
12. root HTML の JSON が `</script>` を breakout しない。
13. BigInt marker が safe range 内の整数には出ない。
14. SSR failure で CSR fallback する。
