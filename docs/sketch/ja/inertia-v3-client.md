# Inertia v3 クライアントサイド実装仕様 (framework-independent JS)

2026-12-14。対象は Inertia v3 互換クライアントを、React/Vue/Svelte などの UI framework に依存しない JavaScript で実装すること。参照実装は `inertiajs/inertia` `3.x` (`1144406ab22cefe4145530aabd1154a915c8518a`, `@inertiajs/core` 3.11.0)、特に `packages/core/src`。サーバー側 wire format は `laravel/go-framework` `0.x` (`30fc230a60f7c3db7cef75092b979404a664e66a`) の `inertia` package と `laravel/rust-framework` `1.x` (`52348ff3c66c20aed8e082886511d9b6e456c10f`, `inertia-laravel-rust` crate 0.1.1) を突き合わせる。v2 以前の仕様は使わない。

## 1. 実装の責務と依存

クライアント実装が担うのは次の 6 つ。

1. root HTML に埋め込まれた page object を読み、最初の component を mount/hydrate する。
2. imperative visit / link click / form submit を XHR で送り、返ってきた page object で画面を差し替える。
3. browser history・scroll・remembered state・必要なら暗号化を管理する。
4. partial reload response を既存 props に merge する。
5. deferred props・once props・prefetch cache・instant visit・client-side visit を管理する。
6. flash/errors/events/head/progress をアプリケーションへ伝える。

依存してよいのは browser 標準 API。HTTP には `XMLHttpRequest` を使う。`fetch` では upload progress を広く観測できないため、互換実装のデフォルトにはしない。UI component は opaque な `unknown` として扱い、描画だけを利用側 callback に任せる。

ここで規定するのは core client と protocol に必要な DOM helper。React/Vue/Svelte adapter の `useForm`・persistent layout などの状態管理 API は framework 依存の薄い adapter 層なので本書の必須範囲外とする。ただし HTML form の送信・deferred/visibility helper など DOMだけで実現できるものは framework-independent API として規定する。

## 2. public architecture

最小 API は router instance、app bootstrap、component resolver、component swapper の 4 点。

```ts
type Component = unknown

type Page = {
  component: string
  props: Record<string, any>
  url: string
  version: string | null
  sharedProps?: string[]
  mergeProps?: string[]
  prependProps?: string[]
  deepMergeProps?: string[]
  matchPropsOn?: string[]
  deferredProps?: Record<string, string[]>
  initialDeferredProps?: Record<string, string[]>
  rescuedProps: string[]
  onceProps?: Record<string, { prop: string, expiresAt?: number | null }>
  scrollProps?: Record<string, ScrollProp>
  liveProps?: Record<string, LiveProp>
  flash: Record<string, any>
  clearHistory?: boolean
  preserveFragment?: boolean
  encryptHistory?: boolean
  preserveBigIntegers?: boolean
  rememberedState?: Record<string, any>
  queryMethodData?: Record<string, any>
}

createInertiaApp({
  id = 'app',
  page,                         // 省略時は DOM から読む
  resolve: (name, page) => Component | Promise<Component>,
  swap: ({component, page, preserveState, initialRender}) => Promise<void>,
  title,
  serverHead,
  progress,
  http,
  live,
})
```

`swap` が framework adapter の責務。core は `component` の中身を知らない。SSR では `render(page)` が `{head: string[], body: string}` を返す。

router の surface:

```text
visit(href, options)
get/post/put/patch/delete/query(url, data?, options?)
reload(options?)
prefetch(href, options?, prefetchOptions?)
getCached/getPrefetching/flush/flushAll/flushByCacheTags
remember(data, key='default') / restore(key='default')
push/replace(clientSidePageParams)
replaceProp/appendToProp/prependToProp
flash(keyOrData, value?)
clearHistory() / decryptHistory()
poll(interval, requestOptions?, pollOptions?)
on(eventName, callback)
optimistic(callback)
```

singleton でも instance でもよいが、1 ページ内で current page・history・prefetch cache・request stream は一貫して共有する。router とは別に、DOM helper として `interceptLinks`・`submitForm`・`whenVisible`・`deferredState` を公開すると adapterなしでも利用できる。

## 3. bootstrap と root HTML

root HTML の CSR 形は次。

```html
<script data-page="app" type="application/json">{"component":"Dashboard", ...}</script><div id="app"></div>
```

bootstrap は `document.querySelector('script[data-page="<id>"][type="application/json"]')` の `textContent` を JSON parse する。`preserveBigIntegers: true` の page では、任意 object に文字列 key `$bigint` があれば `BigInt(value)` へ再帰的に revive する。フラグがない page では revive しない。

mount element `document.getElementById(id)` が `data-server-rendered` を持てば hydrate、なければ新規 mount として `swap` を呼ぶ。component resolve と history decrypt は並行してよい。

最初の page は `flash ?? {}`、`rescuedProps ?? []` に正規化する。initial render 後、URL hash を page.url に補い、deferred props があれば load する。

## 4. visit の構築

### 4.1 method と data

method は lowercase 内部表現: `get`, `post`, `put`, `patch`, `delete`, `query`。XHR 送信時は uppercase。

default options:

```js
{
  method: 'get', data: {}, replace: false,
  preserveScroll: false, preserveState: false,
  only: [], except: [], reset: [], headers: {}, errorBag: '',
  forceFormData: false, queryStringArrayFormat: 'brackets',
  async: false, showProgress: true, prefetch: false, fresh: false,
  preserveUrl: false, preserveErrors: false,
  invalidateCacheTags: [], viewTransition: false,
  component: null, pageProps: null, cached: false,
}
```

helper の default だけが違う。

- `post/put/patch/delete/query` は `preserveState: true` が default。
- `reload` は現在 URL、`preserveScroll: true`、`preserveState: true`、`async: true`、`Cache-Control: no-cache`。
- page が QUERY visit で render されていて `queryMethodData` を持つ場合、reload は同じ body を merge して `method: 'query'` で送る。明示 method または FormData data がある場合はこの継承をしない。

`visit` 開始前に global config の `visitOptions(href, options)` を適用してよい。user options と configured options は top-level `undefined` を除いて merge する。

### 4.2 URL query と body

- GET で data が plain object なら query string に merge し、body data は空にする。既存 query は parse して保持し、data が同名 key を上書きする。
- GET 以外、および `query` method は data を body に残す。
- data に File/Blob がある、または `forceFormData` なら object を `FormData` へ変換する。
- object body は JSON stringify し `Content-Type: application/json`。FormData には `Content-Type` を自分で設定しない (browser が boundary を付ける)。
- BigInt を含む body では、各 BigInt を decimal digits の JSON string に変換する (`123n` -> `"123"`)。これは form data/query string と同じ表現で、server 側では通常の numeric input として扱う。

query string format:

```text
{user:{name:"A"}}       -> user[name]=A
{tags:["a","b"]}        -> tags[]=a&tags[]=b       (brackets)
                        -> tags[0]=a&tags[1]=b     (indices)
null                    -> key=
undefined               -> key 自体を省略
```

`+` は space として decode し、`__proto__` segment は捨てる。既存 URL に indexed array (`foo[0]`) がある場合は indices format を維持する。相対 URL・hash-only URL・protocol-relative URL の再構成は `mergeDataIntoQueryString` と同じであること。

FormData conversion:

```text
array  -> 添字付き key (default config では indices)
object -> parent[key]
Date   -> ISO string
File   -> filename 付き
Blob   -> blob
bool   -> '1' / '0'
number/bigint -> decimal digits
null/undefined -> ''
```

### 4.3 request headers

基本:

```text
Accept: text/html, application/xhtml+xml
X-Requested-With: XMLHttpRequest
X-Inertia: true
```

追加:

- current page に truthy な `version` があれば `X-Inertia-Version`。
- `only.length || except.length || reset.length` なら `X-Inertia-Partial-Component: <current component>`。
- `only.concat(reset)` があれば `X-Inertia-Partial-Data` を comma join。
- `except` があれば `X-Inertia-Partial-Except`。
- `reset` があれば `X-Inertia-Reset`。
- `errorBag` があれば `X-Inertia-Error-Bag`。
- prefetch では `Purpose: prefetch`。
- once props registry のうち、値が存在し `expiresAt` がないか未来の keyを `X-Inertia-Except-Once-Props` に comma join。
- live transport の socket id resolver がある場合、same-origin request に `X-Socket-Id` (既存 header を上書きしない)。
- same-origin かつ cookie `XSRF-TOKEN` がある場合、default で `X-XSRF-TOKEN`。cookie/header 名は HTTP client options で変えられる。

merge 順は user-supplied headers を先に置き、partial/error bag headers、最後に `Accept`・`X-Requested-With`・`X-Inertia`・`X-Inertia-Version`・`X-Inertia-Except-Once-Props` を上書き適用する。つまりこれらの protocol headers は visit 毎の headers では上書きできない。

## 5. request stream と cancellation

sync visit (`async: false`) と async visit (`async: true`) を分ける。

- sync stream は最大 1 件・interruptible。新しい sync visit を始める前に、実行中 sync request を `interrupted` として abort する。
- async stream は無制限並列・non-interruptible。deferred props、polling、infinite scroll、background reload に使う。
- cancellation token callback を呼び出し側へ先に渡す。response 到達後は cancel できない。
- cancel は `AbortController.abort()` し、visit を `cancelled` または `interrupted` に mark して finish event を一度だけ出す。
- page を実際に離れたときだけ、旧 URL の async partial/deferred/poll request を cancel する。prefetch、optimistic request、別ページ宛 background visit は残す。
- popstate では prefetch 以外を cancel し、復元中の history page を response が上書きしないようにする。

`before` callback または `inertia:before` event が `false`/preventDefault なら request を送らない。

## 6. HTTP response handling

response は queue に入れ、page update を 1 件ずつ直列化する。

### 6.1 Inertia response 判定

`X-Inertia` response header があるものだけを page response として扱う。ない場合:

1. status 409 + `X-Inertia-Redirect` なら、その URL を GET visit し直す。method/data は空。
2. status 409 + `X-Inertia-Location` なら full browser navigation。同一 URL なら `location.reload()`、違えば `location.href`。遷移前に sessionStorage `inertiaLocationVisit` へ `{preserveScroll}` を保存する。
3. それ以外は HTTP exception。`inertia:httpException` が cancel されなければ、HTML response を sandboxed iframe 入り modal dialog に表示する。JSON object なら「valid Inertia response ではない」旨のメッセージに変換する。

409 location で response version が current version と違う場合は version change。`location` event でキャンセルできる。async background request の version change では即時 full reload せず、次の user-initiated visit に委ねる。

### 6.2 Inertia response

status 400 以上でも `X-Inertia` があれば page として処理する。先に `onHttpException`/`inertia:httpException` を発火し、preventDefault または `false` で中断できる。中断しなければ error page component を通常通り描画する。

page JSON を parse し、`flash ?? {}`、`rescuedProps ?? []` にする。その後:

1. partial merge を適用する。
2. once props cache を response に注入する。
3. optimistic update の baseline を守る。
4. 同じ component で deep equal の prop は既存 object identity を再利用する。
5. `preserveState` かつ同じ component なら history の remembered state を page に入れる。
6. URL を決定し、`beforeUpdate` callback/event を発火する。
7. current page を commit する。
8. flash/errors/success を通知する。

async response は stale 判定を行う。originating component が response component と違えば redirect なので適用する。同じ component でも、ユーザーが別 component または別 path へ移動済みなら破棄する。path 比較は query/hash を除く。

### 6.3 URL と fragment

response page.url は次の規則で決める。

- `preserveUrl` なら現在 page.url を維持する。
- `preserveFragment: true` なら、request 開始時 URL の hash を response URL に付ける。
- それ以外で request URL と response URL が hash 以外同じなら、request の hashを引き継ぐ。
- async reload 中に client-side visit などで query string が進み、response が現在 path に着地する場合は、古い query へ戻さず現在 URL を保つ。

QUERY page の場合、redirect や validation error を除き、request body data を `page.queryMethodData` に保存する。`preserveUrl` の infinite scroll reload では既存 queryMethodData を保持する。

## 7. partial response merge

partial response (`only/except/reset` のどれか) で、response component と current component が同じときだけ merge する。server metadata:

- `mergeProps`: append
- `prependProps`: prepend
- `deepMergeProps`: recursive merge
- `matchPropsOn`: array item identity

手順:

1. merge/prepend 対象 path について、incoming が array なら既存 array と結合、object なら shallow merge する。
2. deep merge 対象は object を再帰 merge し、array は merge/match ルールで結合、scalar は source で置き換える。
3. `matchPropsOn` の entry は `users.data.id` のような形。merge 対象 path (`users.data`) と末尾を除く path が一致したとき、末尾 (`id`) を array item の identity key に使う。
4. identity keyがある場合、append では既存 item を新 item で置き換え、まだない itemだけ後ろに足す。prepend では新 items を前に置き、それらと同じ keyの旧 item を除く。keyを持たない item は常に追加する。
5. dotted only/except の top-level key については、response の partial object と current objectを object 同士で deep merge し、未要求の兄弟 key を残す。
6. 最後に `pageResponse.props = {...currentProps, ...pageResponse.props}`。これで server が返さなかった props を残す。
7. `preserveErrors` が true、現在 errors が非空、response errors が空なら現在 errors を残す。
8. `scrollProps`・`liveProps`・`onceProps` は current と response を shallow merge し、response 側を優先する。
9. deferred props request では flash を現在のもので保持する。通常 partial reload では server の flash を使う (空なら消える)。
10. `initialDeferredProps` は current にあれば保持する。
11. `rescuedProps` は、今回の reload で対象 prop を要求した古い entry を消し、新しい response entries を足した set。

merge の path は dot notation。`get/set` は object key と array index を扱えること。

## 8. page commit と browser history

`setPage` の commit 手順:

1. component を resolve する。resolve 中により新しい page が来た、または visit cancelled なら破棄する。
2. `clearHistory` なら sessionStorage の history key/iv を消し、prefetch cache を全消去する。
3. `replace` か、target URL が現在 URLと hash 以外同じなら `history.replaceState`、それ以外は `history.pushState`。
4. history に入れる page は `flash: {}` にする。back/forward で flash を再生しないため。
5. `preserveUrl` なら history entry を更新しない。
6. `swap({component,page,preserveState,initialRender})` を呼ぶ。`viewTransition` が有効で `document.startViewTransition` があり tab が hidden でなければ transition 内で呼ぶ。同じ component で errors がある場合は transitionしない。
7. `preserveScroll` なら `[scroll-region]` の scrollTop/Left を復元し、なければ document と regions を reset する。
8. deferred props があれば group 毎に reload を始める。
9. push だった場合 `inertia:navigate` `{type:'visit'}` を出す。

`history.state` shape:

```js
{
  page: Page | ArrayBuffer,       // encryptHistory なら ArrayBuffer
  scrollRegions: [{top,left}],
  documentScrollPosition: {top,left}
}
```

`window.history.scrollRestoration = 'manual'` にする。push/replace は queue で直列化する。iOS Chrome では次 tick に遅らせる。quota exceeded で push できなければ full page navigation に fallback する。replace の quota error は reload せず log に留める。throttle SecurityError は log に留める。

`remember(data,key)` は current page clone の `rememberedState[key]` を更新し、replaceState する。reload navigation では remembered state を消す。`preserveState` の意味そのもの (component state を残すか) は adapter が解釈する。

## 9. initial visit, popstate, scroll

初回起動は navigation type で分岐する。

- `back_forward` かつ history entry がある: decrypt し、version が current page と同じならそれを `preserveScroll/preserveState` で復元。違えば通常初期化。decrypt 失敗時は missing history として current URL を replace visit し直す。
- sessionStorage に `inertiaLocationVisit` がある: full reload 後処理。hash を page.url に足し、保存されていた preserveScroll と remembered state/scroll位置を復元して initial render。
- それ以外: hash を page.url に足し initial render。reload なら scroll restore、通常なら hash anchor へ scroll。

popstate:

1. state が null なら current page URL に hashだけ反映し replaceState、scroll reset。
2. state.page がなければ missing history。
3. decrypt し、version mismatch/decrypt error なら missing history。
4. 成功時は `setQuietly` で画面を置き換え、scroll restore、`inertia:navigate` `{type:'history'}`。
5. その page の `initialDeferredProps ?? deferredProps` のうち、props にないものだけ group 単位で再取得する。

scroll の保存は 100ms debounce。`[scroll-region]` は index 順に保存する。hash anchor は render 完了後 `setTimeout` で `scrollIntoView` し、要素がなければ top へ。

## 10. deferred props と once props

### deferred props

server page metadata `deferredProps` は `{group: [propPath]}`。page render 後、group 毎に次の reload を送る。

```text
reload({ only: props, deferredProps: true, preserveErrors: true })
```

reload は async、same URL、`preserveScroll/State` true。2 つの group は 2 本の request。page を離れたら cancel。component resolve がまだでも、pending deferred props を current page に紐付け、render 後に発火する。popstate で戻った page に deferred prop が欠けていれば再取得する。`initialDeferredProps` は、partial response で deferred metadata が消えても back/forward 用に保持する。

framework-independent な表示 helper は 2 つ用意できる。

- `deferredState(page, data)`: `data` の prop pathがすべて `undefined` 以外で、どれも `page.rescuedProps` に含まれなければ ready。いずれかが rescuedなら rescue fallback、未解決なら通常 fallbackを選べるように `{ready,rescued,reloading}` を返す。`reloading` は same URL・preserveState・対象 propを含む partial reloadの start/finishを追跡する。fetch の開始自体は上記の automatic reload が行うため、この helperは requestを送らない。
- `whenVisible(element, {data, params, buffer = 0, always = false})`: `IntersectionObserver` で要素を監視し、見えたら `router.reload` する。`rootMargin` は `"${buffer}px"`。`preserveErrors: true` を defaultにし、その他の reload optionsは `params` で上書きできるが、`data` があるときの `only` は `params.only` より優先する。最初からすべての `data` が定義済みなら loaded。`always: false` では 1 回の finish後に observerを外し、`always: true` では visibleのたびに再取得する。in-flight中は重複送信しない。callbackには `fetching` 状態を渡し、利用側が fallback/spinnerを制御できるようにする。

### once props

server metadata `onceProps` は `{cacheKey: {prop, expiresAt}}`。client は current page 上に registry を保持する。

- 値があり未期限切れの cache key を `X-Inertia-Except-Once-Props` に入れる。
- response が同じ cache keyを持ち、prop値を省略している場合、現在 page の値を response props の `prop` path にコピーする。`expiresAt` も既存値を引き継ぐ。
- cache は server の cache key 単位で共有される。違う prop名でも `As` alias が同じなら同じ値を使う。
- prefetch cache の有効期限は、cacheFor より短い once prop TTL があればそちらに短縮する。
- page が更新されたら、cached prefetch response にも once props を強制的に再注入し、まだ未解決の deferred props だけを残す。

## 11. prefetch

prefetch は GET/QUERY のみ。GET かつ現在 URL と query まで同じなら送らない。`async: true`、`showProgress: false`、`Purpose: prefetch`。

cache key は method/url/data/only/except/headers などの request 内容。比較では id、callback、progress、replace、preserve 系、async、viewTransition、optimistic、component/pageProps、`Purpose` header を除外する。

`cacheFor` は number または `'30s'` `'5m'` `'1h'` `'1d'`。配列 `[stale, expires]` を許す。scalar は stale=expires。

- in-flight が同じなら新規 request を送らない。
- fresh でなく、unexpired cached があり staleTimestamp が未来なら再 prefetch しない。
- response が来たら cached entry にし、expires 後に削除する timer を張る。
- expires 0 は single-use。visit がそれを使った時点で消す。
- visit が cached/in-flight prefetch を使う場合、callbacks を実際の visit に差し替えて response を再処理する。
- 通常の非 prefetch response が届いたら、同じ URL の cached responseは古いので flush する。
- `invalidateCacheTags` は success 後に tag一致 cacheを消す。

## 12. instant visit, client-side visit, optimistic update

### instant visit

`visit(..., {component, pageProps})` のとき、server response を待たず target component に一旦差し替える。

placeholder page:

- component は指定値、url は visit URL、version/encryptHistory/sharedProps は current から継承。
- props は `pageProps` object、または callback。callback には current props と shared propsを渡す。`pageProps` が null なら `sharedProps` に載っている top-level propsだけを引き継ぐ。
- errors は空、flash は空、rescuedProps は空、rememberedState は空。
- once props は現在値と矛盾しない限り値と registryを引き継ぐ。
- placeholder commit 後、実 request は `preserveScroll/State: true, replace: true, viewTransition: false` で送る。

### client-side visit

`push`/`replace` は server に行かず page object を作って commit する。props 関数には current props と once props 値を渡す。default では flash は空、`preserveFlash` なら維持。component または path が変わるとき `queryMethodData` を消す。commit 後に `clientVisit` event、flash/error/success callbacksを評価する。

`replaceProp` は dot path の値を置き換え、object identity を可能な限り保つ。append/prepend helper は現在値が array でなければ単一要素 array として扱う。

### optimistic update

`optimistic(callback)` は次回 visit または explicit `optimistic` option に一度だけ適用し、async を default にする。

1. callback が返した partial propsのうち、実際に変わる top-level keyを特定する。
2. 変更前の値を baseline に保存し、画面だけ先に更新する。
3. success ならその optimistic id を confirmed にする。
4. error/cancel/finish で success していなければ、baseline から残っている optimistic callbacksを順に replay する。
5. response 処理時、pending/confirmed newer optimistic がある keyは server 値で baselineだけ更新し、画面値は optimistic 側を維持する。
6. すべて終わったら baseline/registryを消す。

## 13. flash, errors, events

flash は server page の top-level `flash`。空でなく、deferred props request でなければ `inertia:flash` と `onFlash` を出す。history へは保存しない。client-side `router.flash()` は current page.flash に merge し、必要なら event を出す。

errors は `props.errors`。空でなければ `error` event/callback。`errorBag` 指定時は `errors[errorBag] ?? {}` だけを渡す。errors がなければ success。deferred/infinite scroll など `preserveErrors` の background request では、response errors が空でも既存 errors を残す。

DOM event は `document` に `inertia:<name>` の `CustomEvent` として出す。`before`・`httpException`・`networkError`・`location`・`live` は cancelable。主な順序:

```text
before -> start -> progress* -> beforeUpdate -> navigate/clientVisit
       -> flash? -> error|success -> finish
prefetching -> prefetched
```

`finish` は completed/cancelled/interrupted 状態を持つ visit で一度だけ出る。

## 14. history encryption

`encryptHistory` page は history.state.page を AES-GCM で暗号化する。

- key は AES-GCM 256bit、extractable。raw key bytes arrayを sessionStorage `historyKey` に保存する。
- IV は 12 bytes。entry 毎に新規 random IVを使い、先頭 12 bytesに置き、残りを ciphertext にする。
- plaintext は page JSON。BigInt を含む場合は `$bigint` markerで encodeし、parse時に reviveする。
- 過去の shared-IV 形式を示す `historyIv` が残っていれば key/iv を両方消して作り直す。
- decrypt keyがない、tag mismatch、旧形式なら失敗として missing history扱いにする。
- `clearHistory` は server flag または `router.clearHistory()` で keyを消す。古い encrypted entriesは復号できずfull reloadへ誘導される。
- `window.crypto.subtle` がない非 TLS環境では暗号化できない。参照実装は警告して平文を返す経路があるが、互換実装では fail closed にするか明示的な開発用 fallbackにする。

## 15. head, progress, link helper

### head

server head を使う場合、server は strings arrayを prop (default `head`) に入れる。`serverHead: true` なら `props.head`、string ならその prop、function なら pageから解決する。

各 element string には `data-inertia` keyが必要。なければ positional key `server-head-<index>` を最初の tagに挿入する。DOM 更新時:

1. `<template>` で要素化する。`<script>` は clone では実行されないため新しい script elementを作り属性と本文をコピーする。
2. document.head の `data-inertia` を持つ既存要素を keyで対応付け、無ければ remove、異なれば replace、残った新規要素を append する。
3. source に title がある場合、管理外の `<title>` を消す。
4. client providers の elementsと server headを連結し、`data-inertia` keyで dedupe する。title callbackを title textへ適用する。

### progress

default delay 250ms。`start` event 後に delay timerを作り、`finish` までに responseが終われば barを出さない。upload progress は最大 90% まで反映する。finish時、completed なら done、interrupted なら reset、cancelled なら remove。`showProgress:false` または prefetch では隠す。

### link helper

framework 非依存の click interceptor を用意する場合:

- intercept するのは left clickかつ alt/ctrl/meta/shiftなし、targetが空または `_self`、defaultPreventedでない、contentEditable内でない場合。
- keyboard では Enter、buttonなら Spaceも遷移とみなす。
- GET 以外は HTML linkではなく button相当として扱う。
- hover prefetch は 75ms delay。click prefetch は mousedown/key downで送り、cache defaultは single-use。mount/hover prefetchの cache defaultは 30秒。

### form helper

`useForm` のような framework state は持たなくても、HTML form を次の手順で router visit に変換する `submitForm(form, options?, submitter?)` は用意する。

1. submit eventを cancel し、`new FormData(form, submitter)` で入力を取る。submitter を渡せない古い browser では `new FormData(form)` に落とす。
2. size 0 かつ name が空の File input placeholder は捨てる。
3. keyを object化する。`.` は bracket notation に変換し、`\.` は literal dot、`user[name]` はそのまま扱う。`tags[]` は array push、連続した numeric key (`0..n`) を持つ objectは arrayに変換する。mixed numeric/string keyは objectのままにする。array記法を使わない重複 scalar keyは後の値が勝つ。
4. method は explicit options、URL-method pair、form の `method` の順で lowercaseに解決する。GETでは dataを query stringへ mergeし、GET以外では bodyへ残す。以後の encodingは §4.2 と同じにする。
5. submitter の `formtarget="_blank"` かつ GET の場合だけ、Inertia visitにせず `window.open(url, '_blank')` で終える。
6. `transform(data)` optionがあれば submit直前に一度だけ適用し、visit options (`headers`, `errorBag`, `showProgress`, `invalidateCacheTags`, `component`, `optimistic`, callbacks) をそのまま routerへ渡す。
7. validation errorは特別扱いしない。serverが redirect backして返した page propsの `errors` を通常の error propagationで画面に出す。

dirty tracking・reset・default値・client-side validation/precognitionは adapter層の責務とし、core form helperには入れない。resetを提供するなら初期 `FormData` を保存し、named fieldだけ初期値へ戻すこと。

## 16. polling, infinite scroll, live props

### polling

`poll(interval)` は interval 毎に `reload({poll:true,preserveErrors:true,async:true})` を実行し、`{start,stop,destroy}` を返す。requestOptionsは object または呼ぶたびに objectを返す function。default は `mode: 'overlap'`・background `'throttle'`・autoStart true。`cancel` mode では前回 request が in-flight なら cancel してから次を出す。`rest` mode では固定 interval timer ではなく、前回終了後に次の interval を schedule する。hidden tab で `throttle` の場合は 10 tick に 1 回だけ実行し、`pause` なら timer を止めて visible 復帰時に残り時間から再開する。`continue` は cadence を変えない。実装は visit lifecycle と cancel tokenを共有する。component unmount相当では `destroy` して registryから外す。

### infinite scroll

server scroll metadata:

```js
{pageName, previousPage, nextPage, currentPage, reset}
```

next/previous load は現在 URLに `data[pageName] = pageIdentifier` を足し、`only` に prop名を足した async reload。`preserveUrl: true`、`preserveErrors: true`、header:

```text
X-Inertia-Infinite-Scroll-Merge-Intent: append|prepend
```

response の merge metadataが items arrayを append/prepend する。state `{previousPage,nextPage,lastLoadedPage,requestCount}` は `remember('inertia:infinite-scroll-data:<prop>')` に保存する。response metadata の `reset` が trueなら stateを初期化する。QUERY page では既存 queryMethodDataと page identifierが mergeされて送られる。

DOM helperを実装する場合は data request だけでなく次の 4系統を組み合わせる。

1. trigger: items containerの先頭/末尾 trigger要素を `IntersectionObserver` で監視する。observer rootは最も近い scrollable parent、rootMarginは `max(1,buffer)px`。`manual` modeでは observerを外し、`fetchNext`/`fetchPrevious` だけを公開する。`manualAfter` を使う場合は requestCountがその回数へ達した後に manual へ切り替える。`onlyNext`/`onlyPrevious` は対応する triggerとfetchを無効化する。
2. page tagging: serverから追加された direct childには `data-infinite-scroll-page`、userが直接追加した要素には `data-infinite-scroll-ignore` を付ける。pageごとの child index rangeを `remember('inertia:infinite-scroll-elements:<prop>')` に保存し、back/forwardではその rangeから tagを復元する。MutationObserverで手動追加要素を監視し、server merge前にignore済みにする。
3. URL synchronization: `preserveUrl` でない限り、viewport内で最も要素数の多い pageを 250ms debounceで計算し、page query paramを書き換える。page `1` では paramを消す。URL更新は `router.replace({preserveScroll:true,preserveState:true})` で、全 instance共通の queueに入れる。
4. scroll preservation: prependによって見えている内容が押し下げられる方向のfetchでは、更新前に最初に見えている itemと container 相対位置を記録し、success後に差分だけ scroll位置を補正する。通常 modeでは `fetchPrevious`、reverse modeでは `fetchNext` に適用する。DOM更新反映待ちのため最大10 frameまで再計測する。

in-flight中は追加fetchを送らず、次に読む page identifierが nullなら送らない。unmount/flush時は observer・remember listener・in-flight cancel・URL syncを止める。response後に triggerを2 frame後へ再評価し、まだ viewport内なら次を auto-loadできるようにする。

### live props

live props の page metadata は transport 非依存。

```js
{
  listeners: [{channel: {name, type, params?}, events: [...]}],
  throttle?: ms
}
```

clientは `LiveTransport` または `LiveChannelTransport` を注入する。channel typeは `public`・`private`・`presence`・`encrypted-private` を少なくとも区別し、未知 typeは transportへそのまま渡す。channel nameへの prefix付与と認可は transport側。page更新毎に desired subscriptionsを diff し、subscribeしてから不要 subscriptionを外す。event到着時は対応 propsをまとめ、default 1秒・prop毎 throttleで partial reload する。短いバーストは 32ms の collect windowで1 requestにまとめる。hidden tabでは pauseし、visible復帰と reconnectで dirty propsを refreshする。payloadの `__inertia.props` に値が同封されていれば、許可された propだけ reloadせず直接書き込む。`__inertia.socketId` が自分と同じイベントは無視する。live propsは merge propsと併用できない。

event対象でも、page propsに値があるか、そのpropの reloadがin-flightなものだけを更新対象にする。optional live propを一度もloadしていない場合は eventだけで勝手にfetchしない。`inertia:live` eventがcancelされた場合はそのbroadcastを無視する。payload値の直接書込みも 32ms で batch化し、1回の `router.replace({preserveScroll:true,preserveState:true,preserveFlash:true})` にまとめる。nested propは ancestorを先に書き、object identityを保つ。payload値が来ても、そのpropの reloadが既にin-flightなら古い値で直接上書きせず、in-flight完了後の後続refresh対象に残す。channel transportがevent名をpayloadに載せない設計なら、`__inertia.event` または transport固有の `eventName` callbackで解決する。

## 17. SSR helper

SSR serverを実装する場合の HTTP contract:

- `POST /render`: bodyは page object JSON。render callbackが返した `{head,body}` を JSONで返す。 malformed bodyは 400。
- `GET /health`: `{status:'OK',timestamp}`。
- `/shutdown` は processを止めてよい。
- response `Server: Inertia.js SSR`。

SSR body helperは page JSONを `/` と `<`を escapeして script tagへ入れ、`<div data-server-rendered="true" id="...">html</div>` を返す。server側は 5秒 timeout、非200/通信失敗/parse失敗/JSON `null` でCSR fallbackする。Vite dev serverを使う integrationでは `/__inertia_ssr`、production SSR serverでは `/render` を endpointにしてよい。

## 18. events と error handling の詳細

network errorは `onNetworkError` または cancelable `inertia:networkError` で処理する。cancelled errorは再 throwしない。HTTP status >=400 は `HttpResponseError` として response handlingに渡す。response parseが JSONに失敗した場合は stringのまま non-Inertia error表示に回す。

global events:

```text
before, start, progress, finish, cancel, beforeUpdate, navigate,
clientVisit, success, error, httpException, networkError,
prefetching, prefetched, flash, location, live
```

adapter・DevTools・テストはこれらを使い、page objectを直接盗み見ない。

## 19. 最小受け入れテスト

1. `script[data-page]` から初期 pageを読み、CSR mountとSSR hydrateを分ける。
2. GET dataがqueryへ、POST dataがJSON bodyへ、filesがFormDataへ変換される。
3. headers: X-Inertia/version/partial/reset/errorBag/once/prefetch/XSRF。
4. 409 location/redirectの2種を区別する。fragmentを保持する。
5. sync visitが前のsync visitをinterruptし、async visitは並行する。
6. non-Inertia responseがmodal/exceptionになり、Inertia error pageは描画される。
7. partial responseで未返送propsを残し、merge/prepend/deepMerge/matchOnが正確。
8. once propsが省略応答で値を引き継ぎ、期限切れではheaderへ出さない。
9. deferred propsがgroup毎にreloadされ、back/forwardで欠損分だけ再取得される。
10. flashが1度だけeventになり、history restoreで再生されない。
11. push/replace state、scroll regions、document scroll、remembered stateが復元される。
12. encrypted historyがround-tripし、clearHistory後はmissing historyになる。
13. prefetch cacheがhit/single-use/tag invalidation/once TTLで期待通り。
14. instant visitがplaceholderを先に表示し、server pageでreplaceする。
15. QUERY pageのreloadが同じbodyを送る。
16. infinite scrollがintent headerとmerge directionを正しく出す。
17. live propsがsubscription diffとthrottled partial reloadを行う。
18. form helperが `FormData` keyの nesting/array/file placeholderを正しく object化し、GET query mergeと `_blank` GETを区別する。
19. `whenVisible` が初回loaded判定、buffer、in-flight抑止、always:falseのobserver解除を行う。
20. `deferredState` が rescued propを未解決と区別し、対象partial reload中だけreloadingになる。
