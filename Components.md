This page is our old "registry". If you want to add your component to our new [~~registry~~ crawler](https://github.com/componentjs/guide/blob/master/changelogs/1.0.0.md#registry-crawler), available via `component-search(1)` and http://component.github.io please visit [our crawler app](http://component-crawler.herokuapp.com/) and type in your username at the bottom or use the CLI: `component crawl <user>`

The eventual goal of components is that you use only the pieces that you need, not large libraries like jQuery or underscore, these should be application-level dependencies, if used at all. However if you must use them for now, design your APIs in such a way that these are merely implementation details, for example `$(selector).mylibrary(options)` is _not_ a good choice, so that they can be phased out. Try your best to create components _everyone_ may use, _then_ create `backbone-<name>` based on that code when possible, otherwise the community will remain fragmented.

If you would like to help maintain any [component/*](https://github.com/component) components, please ping [@jongleberry](https://twitter.com/jongleberry)!

* [AJAX](#ajax)
* [WebSocket](#websocket)
* [Server Sent Events](#sse)
* [Routing](#routing)
* [CQRS](#cqrs)
* [Huskies](#huskies)
* [Access Control](#access-control)
* [Data Modelling](#data-modelling)
* [Data Structures](#data-structures)
* [Algorithms](#algorithms)
* [Browser Storage](#browser-storage)
* [Dependency Injection](#dependency-injection)
* [UI Elements](#ui-elements)
* [DOM Interaction](#dom-interaction)
* [Conversion Utilities](#conversion-utilities)
* [Control Flow](#control-flow)
* [Async Utilities](#async-utilities)
* [Function Utilities](#function-utilities)
* [Date Utilities](#date-utilities)
* [Array Utilities](#array-utilities)
* [String Utilities](#string-utilities)
* [Number Utilities](#number-utilities)
* [Math Utilities](#math-utilities)
* [Object Utilities](#object-utilities)
* [Database Utilities](#database-utilities)
* [Debugging Utilities](#debugging-utilities)
* [Performance Utilities](#performance-utilities)
* [Canvas](#canvas)
* [WebGL](#webgl)
* [SVG](#svg)
* [Shims](#shims)
* [Testing](#testing)
* [Styling](#styling)
* [CSS Resets](#css-resets)
* [Templating](#templating)
* [Audio](#audio)
* [Feature Detection](#feature-detection)
* [Video](#video)
* [Other](#other)
* [Crypto](#crypto)
* [MVC](#mvc)
* [Backbone](#backbone)
* [Ember](#ember)
* [Ractive](#ractive)
* [Foundation](#foundation)
* [Pure CSS](#purecss)
* [SUIT](#suit)
* [Gaming](#gaming)
* [CSS Animations](#css-animations)
* [Colors](#colors)
* [Fonts](#fonts)
* [Themes](#themes)
* [AngularJS](#angularjs)
* [Localization](#localization)
* [Web APIs](#web-api)
* [Chrome APIs](#chrome-api)
* [CSS](#CSS)
* [WebRTC](#WEBRTC)

<a name="wiki-ajax"></a>
## [AJAX](#ajax)

* [learnboost/jsonp](https://github.com/learnboost/jsonp) – super simple JSONP client
* [ForbesLindesay/ajax](https://github.com/ForbesLindesay/ajax) – jQuery style ajax in a component form without the huge dependencies
* [jakutis/httpinvoke](https://github.com/jakutis/httpinvoke) - supports promises, binary files and progress events, a wide range of browser versions, nicely treats HTTP status codes
* [tj/superagent](https://github.com/tj/superagent) – simple fluent HTTP client
* [Swatinem/superagent-queue](https://github.com/Swatinem/superagent-queue) – Multiple concurrent queues for superagent
* [ForbesLindesay/submit](https://github.com/ForbesLindesay/submit) – submit a multi-part form and get progress events
* [component/s3](https://github.com/component/s3) – upload files to s3 from the client
* [component/upload](https://github.com/component/upload) – upload file as multi-part form
* [ForbesLindesay/imgur](https://github.com/ForbesLindesay/imgur) – imgur image uploading api
* [yields/xhr](https://github.com/yields/xhr) – Get XMLHttpRequest with fallback to ActiveXObject
* [code42day/jsonp](https://github.com/code42day/jsonp) – fluent API for JSONP requests
* [pazguille/CORS](https://github.com/pazguille/CORS) – Simple and tiny CORS component
* [matthewp/xhrerror](https://github.com/matthewp/xhrerror) – A generic Error object for use when performing HTTP requests
* [matthewp/xhr](https://github.com/matthewp/xhr) – A tiny and minimal function for HTTP requests
* [kaerus-component/ajax](https://github.com/kaerus-component/ajax) – Promised Ajax
* [enyo/dropzone](https://github.com/enyo/dropzone) – Easy to use drag'n'drop library for file uploads with image previews
* [jofan/get-file](https://github.com/jofan/get-file) – Get file locally or on server. Good for when developing iOS web content stored locally
* [yields/download](https://github.com/yields/download) – Download a file with `xhr`. let's you implement [https://mega.co.nz](https://mega.co.nz) style downloads.
* [bencevans/jquery-pjax](https://github.com/bencevans/jquery-pjax) - Component bundled jQuery PJAX plugin
* [jasonkuhrt/uri-monitor](https://github.com/jasonkuhrt/uri-monitor) - Monitor a URI's connectivity
* [Wizcorp/cachepuncher](https://github.com/Wizcorp/cachepuncher) - Punch browser caching straight in the cache!
* [eivindfjeldstad/iframe-multipart](https://github.com/eivindfjeldstad/iframe-multipart) - Multipart transport for old browsers.
* [rangermauve/xhr-promise](https://github.com/RangerMauve/xhr-promise) - Wrapper for [matthewp/xhr](https://github.com/matthewp/xhr) that uses promises instead of callbacks.
* [rangermauve/jsonp-promise](https://github.com/RangerMauve/jsonp-promise) - Wrapper for [learnboost/jsonp](https://github.com/learnboost/jsonp) that returns a promise instead of a callback.
* [rangermauve/json-xhr](https://github.com/RangerMauve/json-xhr) Promise-based library for working with JSON HTTP APIs
* [ericgj/d3-upload](https://github.com/ericgj/d3-upload) Async multi file upload UI, backend-agnostic (depends on d3)

<a name="wiki-websocket"></a>
## [WebSocket](#websocket)

* [juliangruber/shoe](https://github.com/juliangruber/shoe) – streaming sockjs for node and the browser
* [matthewmueller/io](https://github.com/matthewmueller/io) – event-emitter built on top of engine.io
* [wearefractal/holla](https://github.com/wearefractal/holla) – WebRTC master library
* [wearefractal/vein](https://github.com/wearefractal/vein) – RPC over WebSockets
* [wearefractal/pulsar](https://github.com/wearefractal/pulsar) – PubSub over WebSockets
* [stagas/websocket](https://github.com/stagas/websocket) - Thin layer on top of WebSockets with reconnection.
* [fisch42/xbmc-client](https://github.com/fisch42/xbmc-client) - XBMC Client using WebSockets
* [jprichardson/jsock](https://github.com/jprichardson/jsock) - easy JSON over WebSockets
* [manuelstofer/websocket-multiplexer](https://github.com/manuelstofer/websocket-multiplexer) - Multiple channels over a single WebSocket.

<a name="sse"></a>
## [Server Sent Events](#sse)

* [rangermauve/sse](https://github.com/RangerMauve/sse) - SSE library with EventEmitter API wrapping over EventSource

<a name="wiki-routing"></a>
## [Routing](#routing)

* [component/link-delegate](https://github.com/component/link-delegate) – anchor tag click delegation / negotiation for client-side routing
* [component/path-to-regexp](https://github.com/component/path-to-regexp) – turn an Express-style path string such as `/user/:name` into a regular expression
* [tj/page.js](https://github.com/tj/page.js) – tiny Express inspired router
* [btknorr/davis.js](https://github.com/btknorr/davis.js) – a small JavaScript library using HTML5 history.pushState that allows simple Sinatra style routing for your JavaScript apps
* [microjs/path](https://github.com/microjs/path) – Simple, lightweight routing for web browsers
* [ramitos/match-route](https://github.com/ramitos/match-route) – Match a request against a object of routes
* [mrmarbles/stringrouter](https://github.com/mrmarbles/stringrouter) – Lightweight string router ideal for restful web service URL and variable binding
* [anthonyshort/static-router](https://github.com/anthonyshort/static-router) – Router for simple sites that want Sinatra-style routes but don't need pushState.
* [kaerus-component/hash](https://github.com/kaerus-component/hash) – Window location hash navigation
* [component/route](https://github.com/component/route) – `Route` implementation for client-side routers
* [component/router](https://github.com/component/router) – simple client-side router
* [pazguille/route66](https://github.com/pazguille/route66) – Simple and tiny hash router library for web browsers.
* [yields/unserialize](https://github.com/yields/unserialize) – Unserialize a json string currectly.
* [tower/client-router](https://github.com/tower/client-router) – simple client-side router
* [ianstormtaylor/history](https://github.com/ianstormtaylor/history) — A nicer wrapper around the browser's History API. Push, replace, back, forward, etc.
* [ianstormtaylor/router](https://github.com/ianstormtaylor/router) — A nice, simple client-side router.
* [bodokaiser/router](https://github.com/bodokaiser/router) - A simple hash-based client-side router with common API.
* [pazguille/path](https://github.com/pazguille/path) - Simple routing library using HTML5 history.pushState or hashbang for web browsers.

<a name="cqrs"></a>
## [CQRS DDD Domain](#cqrs)
* [brighthas/jsdm](https://github.com/brighthas/jsdm) – Domain development , DDD-CRS framework.
* [brighthas/jsdm.proxy](https://github.com/brighthas/jsdm.proxy) – jsdm proxy access server domain for component/component framework.

<a name="huskies"></a>
## [Huskies](#huskies)
* [huskies/huskies](https://github.com/huskies/huskies) – method or function processor before execution
* [huskies/lock](https://github.com/huskies/lock) - Lock method according to options, is huskies framework's middle
* [huskies/strict](https://github.com/huskies/strict) - strict method ,convert and validate arguments, is huskies middleware.

<a name="access-control"></a>
## [Access Control](#access-control)
* [bloodhound/context-access](https://github.com/bloodhound/context-access) Powerful access control with a dead simple API.

<a name="data-modelling"></a>
## [Data Modelling](#data-modelling)
* [bredele/datastore](https://github.com/bredele/datastore) – A pluggable and adaptive interface to store your data
* [bredele/sleek](https://github.com/bredele/sleek) – An elegant data store decorator
* [component/collection](https://github.com/component/collection) – enumerable data models
* [component/model](https://github.com/component/model) – tiny, flexible, extensibly data models
* [component/model-timestamps](https://github.com/component/model-timestamps) – `created_at` / `updated_at` for model
* [weepy/attr](https://github.com/weepy/attr) – evented attributes with automatic dependencies
* [MatthewMueller/model-slug](https://github.com/MatthewMueller/model-slug) – automatic `slug` generation for `component/model`
* [ericgj/model-queries](https://github.com/ericgj/model-queries) - Custom collection endpoints for `component/model`
* [ericgj/model-undoable](https://github.com/ericgj/model-undoable) - Undo/redo behavior for `component/model`
* [timoxley/react](https://github.com/timoxley/react) – Fire `change` events whenever objects change. Instantly make any object compatible with `component/reactive`
* [Nami-Doc/reactive-watchers](https://github.com/Nami-Doc/reactive-watchers) Reactive+Model(la) functions generators to use on your reactive `input`s
* [js-coder/Strukt](https://github.com/js-coder/Strukt) – Minimalistic Ruby inspired Structs for JavaScript
* [wearefractal/mixer](https://github.com/wearefractal/mixer) – A simple observable model that fits the Stapes and Backbone API
* [wizcorp/node-tomes.js](https://github.com/Wizcorp/node-tomes) – Evented, storage agnostic, data API
* [pluma/obs](https://github.com/pluma/obs) – observables and computed observables
* [pluma/obs-model](https://github.com/pluma/obs-model) – easily extensible observable models
* [fynyky/reactor.js](https://github.com/fynyky/reactor.js) – Functional reactive programming library
* [mattly/behold](https://github.com/mattly/behold) - Simple observer / reactive library using ES5
* [tower/resource](https://github.com/tower/resource) - super tiny data models
* [segmentio/model-memoize](https://github.com/segmentio/model-memoize) — Memoizes the model objects returned from the server to reduce outbound requests and speed up initial page loading.
* [segmentio/model-defaults](https://github.com/segmentio/model-defaults) — Lets a model specify default attribute values.
* [maiah/modelfire](https://github.com/maiah/modelfire) — Model with [Firebase](http://www.firebase.com) data source.
* [mikanda/schema-validate](https://github.com/mikanda/schema-validate) — Validate your model with json-schemas.
* [mikanda/form-validate](https://github.com/mikanda/form-validate) — Extends schema-validate to give reasonable error messages.
* [bmcmahen/session-variables](https://github.com/bmcmahen/session-variables) - Meteor style Session variables saved in local-storage for persistent application states.
* [ianstormtaylor/get](https://github.com/ianstormtaylor/get) - Get a property from a model or object.
* [ianstormtaylor/set](https://github.com/ianstormtaylor/set) - Set a property on a model or object.
* [scttnlsn/observable](https://github.com/scttnlsn/observable) - Add observable attributes to an object
* [scttnlsn/listable](https://github.com/scttnlsn/listable) - Add an ordered list of items to on object
* [treygriffith/model-setters](https://github.com/treygriffith/model-setters) - Create custom getters and setters for Model attributes.
* [wejendorp/model-dirty](https://github.com/wejendorp/model-dirty) - Make model send only dirty fields on save/update.
* [btd/moco](https://github.com/btd/moco) - Small idiomatic model and collection for modern browsers.
* [ericgj/json-schema-suite](https://github.com/ericgj/json-schema-suite) - JSON (Hyper)-Schema tools suite
* [ericgj/json-schema-agent](https://github.com/ericgj/json-schema-agent) - JSON (Hyper)-Schema http agent
* [ericgj/json-schema-valid](https://github.com/ericgj/json-schema-valid) - JSON Schema validator (v4)
* [ericgj/json-schema-core](https://github.com/ericgj/json-schema-core) - JSON Schema core data structures
* [ericgj/json-schema-hyper](https://github.com/ericgj/json-schema-hyper) - JSON Schema hypermedia data structures
* [ericgj/json-schema-uri](https://github.com/ericgj/json-schema-uri) - JSON Schema URI parsing
* [pgherveou/modelfactory](https://github.com/pgherveou/modelfactory) - Data models with schema definition, and event propagation inspired by Mongoose & Backbone.js
* [yuehu/password-strength](https://github.com/yuehu/password-strength) - Check it the given password is strong enough.
* [yuehu/valid-email](https://github.com/yuehu/valid-email) - Validate email address, with hint powered by Mailgun.
* [ripplejs/model](https://github.com/ripplejs/model) - A simple model for managing view state and watching keypaths
* [trevorgerhardt/model-query](https://github.com/trevorgerhardt/model-query) — Pass params to [superagent](https://github.com/tj/superagent)'s `query` when requesting a collection.
* [Jody-Geers/simple-store](https://github.com/Jody-Geers/simple-store) — Small extendable template for a client side store.

<a name="data-structures"></a>
## [Data Structures](#data-structures)

* [bemson/genData](https://github.com/bemson/genData) - An iteration utility with a rich callback environment.
* [bemson/panzer](https://github.com/bemson/panzer) - A comprehensive node-tree solution, for smart data.
* [brighthas/tree-node](https://github.com/brighthas/tree-node) – Tree Node link HTML Node.
* [component/set](https://github.com/component/set) – create sets
* [matthewmueller/frequency-list](https://github.com/matthewmueller/frequency-list) – create frequency lists
* [publicclass/stash](https://github.com/publicclass/stash) – a dense stash of values
* [matthewmueller/index](https://github.com/MatthewMueller/index) – create a simple index for fuzzy search
* [janogonzalez/stackjs](https://github.com/janogonzalez/stackjs) – a simple stack data structure
* [janogonzalez/queuejs](https://github.com/janogonzalez/queuejs) – a simple queue data structure
* [janogonzalez/priorityqueuejs](https://github.com/janogonzalez/priorityqueuejs) – a simple priority queue data structure
* [janogonzalez/ringbufferjs](https://github.com/janogonzalez/ringbufferjs) – a simple ring buffer data structure
* [philbooth/safemap.js](https://github.com/philbooth/safemap.js) – a tiny, safe, ES3-compliant map/dictionary implementation in JavaScript
* [codeactual/lru-list](https://github.com/codeactual/lru-list) - storage-agnostic LRU list with async/multi-key operations
* [jwerle/bitflag](https://github.com/jwerle/bitflag) - Manage bit flags
* [wryk/set](https://github.com/wryk/set) - es6 like set data structure
* [wryk/map](https://github.com/wryk/map) - es6 like map data structure
* [wryk/hash](https://github.com/wryk/hash) - es6 like map data structure with only string-based keys
* [smagch/simple-lru](https://github.com/smagch/simple-lru) - minimal LRU cache implementation
* [wooorm/linked-list](https://github.com/wooorm/linked-list) - minimalistic linked lists
* [eldargab/heap](https://github.com/eldargab/heap) - Binary heap data structure

<a name="wiki-algorithms"></a>
## [Algorithms](#algorithms)

* [viatropos/hanser-ring-finder](https://github.com/HydraJS/HydraJS) - Find ring structures in molecular graphs. Fast implementation of the Hanser ring-finding algorithm.

<a name="browser-storage"></a>
## [Browser Storage](#browser-storage)

* [wejendorp/local-collection](https://github.com/wejendorp/local-collection) - localStorage powered collections for component/model.
* [wejendorp/local-collection-sync](https://github.com/wejendorp/local-collection-sync) - sync local-collection to server.
* [marcuswestin/store.js](https://github.com/marcuswestin/store.js) – localStorage wrapper for all browsers without using cookies or flash
* [nbubna/store](https://github.com/nbubna/store) - A better way to use localStorage and sessionStorage (JSON, namespacing, extensions, etc)
* [js-coder/loStorage.js](https://github.com/js-coder/loStorage.js) – Client-side storage the way it should be: Store arrays, plain objects and primitives using localStorage
* [yields/store](https://github.com/yields/store) – minimal store inspired by [component/cookie](https://github.com/component/cookie)
* [pgherveou/store](https://github.com/pgherveou/store) – simple localstorage api
* [ask11/indexed](https://github.com/ask11/indexed) - nice high-level wrapper around IndexedDB API with downgrade to localStorage (IndexedDB with fun)
* [ask11/storage](https://github.com/ask11/storage) - asynchronous browser storage with multiple back-ends (IndexedDB, WebSQL, localStorage)
* [semfact/dexdis](https://github.com/semfact/dexdis) - the simplest way to use IndexedDB in the browser with a redis inspired interface
* [yields/dex](https://github.com/yields/dex) - Lightweight IndexedDB Wrapper
* [yields/idb-request](https://github.com/yields/idb-request) - IDBRequest wrapper that allows node style callbacks
* [staygrimm/modella-pouchdb](https://github.com/staygrimm/modella-pouchdb) - PouchDB storage for modella models

<a name="dependency-injection"></a>
## [Dependency Injection](#dependency-injection)

* [eldargab/easy-app](https://github.com/eldargab/easy-app) – simple and powerful container for applications

<a name="wiki-ui"></a>
## [UI Elements](#ui)
* [rangermauve/highlight](https://github.com/RangerMauve/highlight) - Highlights an element by blurring surroundings
* [brighthas/line-number](https://github.com/brighthas/line-number) - html's code tag convert to have line number table tag.
* [brighthas/editor](https://github.com/brighthas/editor) – HTML5 simple editor , graffiti / bold / image
* [brighthas/graffiti](https://github.com/brighthas/graffiti) – HTML5 graffiti component.
* [cayasso/list](https://github.com/cayasso/list) – HTML lists and tables super flexible, searchable, sortable and filterable.
* [cayasso/lungo](https://github.com/cayasso/lungo) – [Lungo.JS](http://lungo.tapquo.com/) as web component.
* [cayasso/pull-to-refresh](https://github.com/cayasso/pull-to-refresh) - Pull to refresh for iOS.
* [jakiestfu/Snap.js](https://github.com/jakiestfu/Snap.js) – A Library for creating beautiful mobile shelfs in Javascript.
* [brighthas/tree](https://github.com/brighthas/tree) – tree ui , extends brighthas/tree-data.
* [component/selectable](https://github.com/component/selectable) – make DOM elements selectable
* [component/flipbox](https://github.com/component/flipbox) – double-sided flip box using css transformations
* [monstercat/zoom](https://github.com/monstercat/zoom) – pure css hover zoom
* [component/autosuggest](https://github.com/component/autosuggest) – autosuggest values for text inputs
* [component/top](https://github.com/component/top) – transient back to top link shown on scroll
* [component/swipe](https://github.com/component/swipe) – swipe component with touch support (image carousels etc)
* [component/scroll-to](https://github.com/component/scroll-to) – smooth scrolling built with Tween and requestAnimationFrame
* [component/ease](https://github.com/component/ease) – easing functions
* [component/tween](https://github.com/component/tween) – motion tween engine using "ease"
* [component/popup](https://github.com/component/popup) – component to create a native popup window via window.open()
* [component/progress](https://github.com/component/progress) – a circular progress indicator using canvas
* [jb55/progress](https://github.com/jb55/progress) – unstyled bootstrap-like progress bars
* [component/progress-notification](https://github.com/component/progress-notification) – a progress notification (upload progress for ex)
* [component/spin](https://github.com/component/spin) – higher level spinner api, auto-positioning and scaling to target element
* [godmodelabs/spinner](https://github.com/godmodelabs/spinner) – a flexible spinner using canvas
* [esundahl/spin.js](https://github.com/esundahl/spin.js) – An animated CSS3 loading spinner with VML fallback for IE
* [cristiandouce/loading-lock](https://github.com/cristiandouce/loading-lock) – A loading Lock component with spinner.
* [component/calendar](https://github.com/component/calendar) – flexible calendar ui component
* [component/color-picker](https://github.com/component/color-picker) – simple colour picker component
* [component/confirmation-popover](https://github.com/component/confirmation-popover) – a popover for inline confirmation
* [component/prompt-popover](https://github.com/component/prompt-popover) – a popover for inline prompts
* [component/confirmation-notification](https://github.com/component/confirmation-notification) – a confirmation notification (accepting friend request for ex)
* [joshrtay/confirmation-notification](https://github.com/component/confirmation-notification) – a confirmation notification with html messages
* [component/dialog](https://github.com/component/dialog) – a generic dialog with optional overlay, close, modal etc
* [component/tip](https://github.com/component/tip) – tool-tip component, inspired by tipsy
* [component/pager](https://github.com/component/pager) – pagination ui component
* [component/popover](https://github.com/component/popover) – popover component built on top of tip
* [component/notification](https://github.com/component/notification) – growl-style notifications
* [component/pillbox](https://github.com/component/pillbox) – tokenized or "tag" input
* [redbadger/pillbox](https://github.com/redbadger/pillbox) – tokenized or "tag" input with autocomplete
* [component/dropdown](https://github.com/component/dropdown) – drop-down menu component with structural styling
* [component/menu](https://github.com/component/menu) – generic menu component (context menu, autocomplete, etc)
* [brighthas/menu](https://github.com/brighthas/menu) – html5 menu component
* [segmentio/menu](https://github.com/segmentio/menu) — A menu UI element, with items that can be selected.
* [colinf/listbox-menu](https://github.com/colinf/listbox-menu) – a listbox menu component built on top of component/menu
* [component/datepicker](https://github.com/component/datepicker) – Datepicker ui component built on component/calendar
* [redbadger/datepicker](https://github.com/redbadger/datepicker) – More complete Datepicker UI  forked from component/datepicker
* [colinf/datepicker](https://github.com/colinf/datepicker) – a date picker component built on top of component/calendar and popover
* [component/counter](https://github.com/component/counter) – a counter, great for displaying number of downloads etc
* [component/grow](https://github.com/component/grow) – grow text areas as the user types
* [matthewmueller/grow](https://github.com/matthewmueller/grow) – grow textareas. Will work with any input, including long lines that don't have spaces
* [yields/grow-width](https://github.com/yields/grow-width) - similiar to matt's "grow", but grows input width.
* [yields/measure-string](https://github.com/yields/measure-string) - measure string width.
* [component/overlay](https://github.com/component/overlay) – page overlay, perfect for putting behind a dialog
* [timoxley/overlay](https://github.com/timoxley/overlay) – element overlay, perfect for highlighting an element
* [component/confirmation](https://github.com/component/confirmation) – a confirmation dialog
* [component/more](https://github.com/component/more) – expand and collapse lists
* [component/dropload](https://github.com/component/dropload) – drag and drop uploading of files
* [component/drop](https://github.com/component/drop) – drag and drop uploading with a single drop event
* [component/drop-anywhere](https://github.com/component/drop-anywhere) – drag and drop files anywhere in the document to upload
* [adamsanderson/inline-edit](https://github.com/adamsanderson/inline-edit) – simple inline editing
* [adamsanderson/placeholder](https://github.com/adamsanderson/placeholder) – css image placeholders, great for mockups
* [retrofox/buttonset](https://github.com/RetroFOX/buttonset) – buttonset menu component
* [ForbesLindesay/booting-sub-nav](https://github.com/ForbesLindesay/booting-sub-nav) – make nav-bar stick to top when you scroll down
* [juliangruber/sorta](https://github.com/juliangruber/sorta) – preserve the ordering of html elements in the browser as updates stream in
* [ForbesLindesay/sorter](https://github.com/ForbesLindesay/sorter) – A simple up down ui-element for indicating sort direction in column headings
* [necolas/suit-button](https://github.com/necolas/suit-button) – a CSS template for UI buttons
* [tomerdmnt/tag-input](https://github.com/tomerdmnt/tag-input) – an Evernote like tags input
* [tomerdmnt/carousel](https://github.com/tomerdmnt/carousel) – Simple carousel component
* [tomerdmnt/carousel-slide](https://github.com/tomerdmnt/carousel-slide) – Slide transition for tomerdmnt/carousel component
* [tomerdmnt/offcanvas](https://github.com/tomerdmnt/offcanvas) – OffCanvas component as [described here](http://jasonweaver.name/lab/offcanvas/)
* [matthewmueller/list](https://github.com/MatthewMueller/list) – Generic list component, based off of [component/menu](https://github.com/component/menu)
* [matthewmueller/list.css](https://github.com/MatthewMueller/list.css) – Focused, flexible CSS for creating lists, forms, etc
* [cbou/jquery-mobile](https://github.com/cbou/jquery-mobile) – jQuery Mobile Framework
* [danzajdband/vanilla-masonry](https://github.com/danzajdband/vanilla-masonry) – Masonry layouts without any framework
* [jonathanong/horizontal-grid-packing](https://github.com/jonathanong/horizontal-grid-packing) - Pack grid elements horizontally
* [retrofox/datatable](https://github.com/RetroFOX/datatable) – Data table UI component
* [ericgj/data-table](https://github.com/ericgj/data-table) - Minimalist data table view
* [ForbesLindesay/clock](https://github.com/ForbesLindesay/clock) – Display the time anywhere on your web-page
* [btknorr/bootbox](https://github.com/btknorr/bootbox) – Twitter Bootstrap powered alert, confirm and flexible dialog boxes
* [matthewmueller/autocomplete](https://github.com/matthewmueller/autocomplete) – Flexible autocomplete component
* [jonathanong/autocomplete](https://github.com/jonathanong/autocomplete) - Mobile-first autocomplete implementation
* [jonathanong/textcomplete](https://github.com/jonathanong/textcomplete) - Mobile-first textcomplete for #hashtags and @mention completions
* [richthegeek/select2](https://github.com/richthegeek/select2) – The Select2 plugin ([port of ivaynberg's repo](http://ivaynberg.github.com/select2/))
* [pazguille/editable](https://github.com/pazguille/editable) – Simple and tiny in-place Editor
* [ericgj/editable-model](https://github.com/ericgj/editable-model) - Simple in-place editing integrated with component/model
* [ericgj/multi-view](https://github.com/ericgj/multi-view) - Lets you define multiple reactive views and easily transition between them
* [shaunxcode/marquee](https://github.com/shaunxcode/marquee) – Marquee tool for selecting dom elements
* [shaunxcode/draggable](https://github.com/shaunxcode/draggable) – Draggable element
* [shaunxcode/resizable](https://github.com/shaunxcode/resizable) – Resizable element
* [matthewmueller/brewster-form](https://github.com/matthewmueller/brewster-form) – Text input form based on the brewster iPhone app
* [matthewmueller/input-group.css](https://github.com/MatthewMueller/input-group.css) – Create custom radio and checkbox inputs
* [ramitos/carousel](https://github.com/ramitos/carousel) – image carousel
* [ramitos/dots](https://github.com/ramitos/dots) – loading animation with dots
* [ramitos/rating](https://github.com/ramitos/rating) – rating widget
* [monstercat/rating](https://github.com/monstercat/rating) – rating widget with svg stars
* [code42day/rating](https://github.com/code42day/rating) – stars based on numeric rating (read-only)
* [lauramelos/isotope](https://github.com/lauramelos/isotope) – An exquisite jQuery plugin for magical
layouts
* [zhang-ning/thubnail-3d](https://github.com/zhang-ning/thumbnail-3d) - image thumbnail with 3d effect
* [bestander/tween.js](https://github.com/bestander/tween.js) – Super simple, fast and easy to use tweening engine which incorporates optimised Robert Penner's equations
* [pinkTurtle/skrollr](https://github.com/pinkTurtle/skrollr) – Stand-alone parallax scrolling library with zero dependencies
* [vicapow/digital-clock](https://github.com/vicapow/digital-clock) – a simple retro digital clock
* [vastandendless/gplus-widget](https://github.com/vastandendless/gplus-widget) – google+ widget similar to Twitter's
* [stagas/infinite-carousel](https://github.com/stagas/infinite-carousel) – Infinite carousel / slider
* [anthonyshort/calendar](https://github.com/anthonyshort/calendar) – Calendar with no template. Bring your own and just add some class hooks
* [jkroso/satellite](https://github.com/jkroso/satellite) – Position one thing around another
* [jkroso/contextmenu](https://github.com/jkroso/contextmenu) – An OTT contextmenu
* [jsantell/dial](https://github.com/jsantell/dial) – A UI dial/knob
* [jsantell/button](https://github.com/jsantell/button) – A UI on/off button
* [silvinci/infinite](https://github.com/silvinci/infinite) – make an element/page infinitely scrollable
* [stagas/tabify](https://github.com/stagas/tabify) – Convert a list to tabs
* [fredsterss/tabify](https://github.com/fredsterss/tabify) - Convert a list to tabs (works in IE, no DOM config required)
* [educabilia/gmap](https://github.com/educabilia/gmap) – Friendlier Google Maps
* [eldargab/google-maps](https://github.com/eldargab/google-maps) – Load google maps from JavaScript
* [juliangruber/supersize](https://github.com/juliangruber/supersize) – make text as big as possible in its parent element
* [brighthas/textarea-indent](https://github.com/brighthas/textarea-indent) – html textarea tag auto indentation
* [component/textarea-caret-position](https://github.com/component/textarea-caret-position) - get the `top` and `left` position of a textarea's caret
* [stagas/schedule](https://github.com/stagas/schedule) – A multi-layered weekly-view type schedule calendar
* [ui-component/resizable](https://github.com/ui-component/resizable) – make any dom element resizable.
* [ui-component/draggable](https://github.com/ui-component/draggable) – make any dom element draggable.
* [yields/crop](https://github.com/yields/crop) – Image cropper.
* [nickjackson/forms](https://github.com/nickjackson/forms) – create forms dynamically by providing a JSON schema
* [component-formjs/formjs](https://github.com/component-formjs/formjs) – create forms by providing a JSON specification, similar to the Drupal form API
* [code42day/clock](https://github.com/code42day/clock) – simple hh:mm panel to be used as timepicker
* [code42day/timepicker](https://github.com/code42day/timepicker) – hh:mm timepicker in a popover
* [stagas/lorem](https://github.com/stagas/lorem) – Lorem ipsum text and image placeholders
* [stagas/gallery](https://github.com/stagas/gallery) – The UI piece for a potential gallery image selector/uploader
* [charlottegore/easing](https://github.com/charlottegore/easing) – Cubic Bezier based easing module, compatible with CSS3 cubic-bezier curves
* [stagas/menu](https://github.com/stagas/menu) – Fork of component/menu with added features
* [stagas/dropdown](https://github.com/stagas/dropdown) – A minimal dropdown with UX details
* [nrako/toc](https://github.com/nrako/toc) – Table of content UI component
* [stagas/autocomplete](https://github.com/stagas/autocomplete) – Dropdown autocomplete for input elements
* [stagas/remote-pager](https://github.com/stagas/remote-pager) – Remote resource pager (or generic async pagination)
* [jofan/draggy](https://github.com/jofan/Draggy) – Make elements draggable using CSS3 for moving them, great for creating sliders
* [HubSpot/messenger](https://github.com/HubSpot/messenger) – Show messages in your app
* [bmcmahen/cast](https://github.com/bmcmahen/cast) – Create animated, grid-based layouts.
* [bmcmahen/dropdown](https://github.com/bmcmahen/dropdown) – Bootstrap-inspired, vanilla javascript dropdown.
* [bmcmahen/confirmation](https://github.com/bmcmahen/confirmation) – UI-kit inspired confirmation dialog, in pure javascript
* [kaerus-component/menu](https://github.com/kaerus-component/menu) – Nested menu
* [xufeng123/api-stability-indicator](https://github.com/xufeng123/api-stability-indicator) – API Stability Indicator
* [enricomarino/deck](https://github.com/enricomarino/deck) – Deck component
* [eugenicsarchivesca/horizontal-accordion](https://github.com/eugenicsarchivesca/horizontal-accordion) – A simple, vanilla javascript, horizontal accordion / pamphlet.
* [ericgj/accordion](https://github.com/ericgj/accordion) – Simple vertical accordion
* [ericgj/accordion-tree](https://github.com/ericgj/accordion-tree) – No-frills "Tree View" component
* [kaerus-component/carousel](https://github.com/kaerus-component/carousel) – Carousel
* [kaerus-component/slideshow](https://github.com/kaerus-component/slideshow) - Slideshow
* [Ensighten/jqueryp](https://github.com/Ensighten/jqueryp) – Quickly create new jQuery plugins and chain together jQuery plugin requires
* [rabidmachine9/tagcloud](https://github.com/rabidmachine9/tagcloud) – A tagcloud component
* [yields/sidebar](https://github.com/yields/sidebar) – Sidebar implementation inspired by OSX notification center.
* [yields/colorpicker](https://github.com/yields/colorpicker) – minimal colorpicker, inspired by [http://color.hailpixel.com/](http://color.hailpixel.com/).
* [yields/editable](https://github.com/yields/editable) – an attempt to fix `contenteditable`.
* [yields/redact-popover](https://github.com/yields/redact-popover) - medium inspired editor popover.
* [eivindfjeldstad/combobox](https://github.com/eivindfjeldstad/combobox) A lightweight select box replacement.
* [yields/sortable](https://github.com/yields/sortable) - Sortable, built on top of drag and drop API.
* [yields/sortable-table](https://github.com/yields/sortable-table) - Sortable Table.
* [chemzqm/notice](https://github.com/chemzqm/notice) - Lightweight notice component with multiply messages and touch support.
* [chemzqm/pull-to-refresh](https://github.com/chemzqm/pull-to-refresh) - Lightweight pull-to-refresh component works on Android and IOS.
* [chemzqm/movearound](https://github.com/chemzqm/movearound) - Drag and drop element in multiple containers, with dom change support.
* [chemzqm/editable](https://github.com/chemzqm/editable) - Simple inline editing with key bindings.
* [chemzqm/list](https://github.com/chemzqm/list) - list view component for model add, remove, filter, sort, reactive etc.
* [chemzqm/tabs](https://github.com/chemzqm/tabs) - Dynamic tabs component with add, remove and order support.
* [chemzqm/tree](https://github.com/chemzqm/tree) - Lightweight tree component, with dynamic node, event and D&D support.
* [chemzqm/affix](https://github.com/chemzqm/affix) - Fix an element in the viewport but not overlap the header and footer.
* [chemzqm/pen](https://github.com/chemzqm/pen) - HTML live editing with markdown support, a fork of [sofish/pen](https://github.com/sofish/pen)
* [chemzqm/iscroll](https://github.com/chemzqm/iscroll) - Enabled element bounce scrolling for android 2.x+.(build with high performance components).
* [jofan/imgAreaSelect](https://github.com/jofan/imgAreaSelect) - Drag and select area on top of DOM element.
* [yields/cycle](https://github.com/yields/cycle) - modern selectbox.
* [matthewmueller/clock](https://github.com/MatthewMueller/clock) - swiss railway inspired clock
* [niclashoyer/drawer](https://github.com/niclashoyer/drawer) - Drawer navigation component. Supports vertical or horizontal drawers.
* [sunliwen/highlightable](https://github.com/sunliwen/highlightable) - jQuery plugin for making text highlightable.
* [segmentio/iphone-5-template](https://github.com/segmentio/iphone-5-template) - An HTML template for easily adding an iPhone rendering to your site, which you can then fill with your own content.
* [jonykrause/fluid-slider](https://github.com/jonykrause/fluid-slider) - Percentage-based Slider component built on top of [Swipe](https://github.com/component/swipe). Useful for rwd projects because of configurable breakpoints/slides.
* [JayceTDE/calendar](https://github.com/JayceTDE/calendar) - Simple calendar that only depends on [component/emitter](https://github.com/component/emitter) & [component/in-groups-of](https://github.com/component/in-groups-of)
* [eldargab/persona-buttons](http://github.com/eldargab/persona-buttons) - Branding Mozilla Persona CSS buttons
* [yields/search](https://github.com/yields/search) - connect input to nodelists for search.
* [ericgj/carousel](https://github.com/ericgj/carousel) - Another lightweight carousel/slideshow component
* [segmentio/toggle](https://github.com/segmentio/toggle) — A toggle UI element.
* [twolfson/trunkata](https://github.com/twolfson/trunkata) - Truncation utility which preserves HTML content and can truncate by lines.
* [yields/paper-stack](https://github.com/yields/paper-stack) - Paper stack effect.
* [lepture/color-picker](https://github.com/lepture/color-picker) - Choose a color like GitHub issue label.
* [rstacruz/nprogress](https://github.com/rstacruz/nprogress) - Slim page-wide progress bars for AJAX apps.
* [audreyr/rotatingnav](https://github.com/audreyr/rotatingnav) - A nav menu that rotates through infinite links, allowing for more nav menu links than can normally fit.
* [ghinda/css-toggle-switch](https://github.com/ghinda/css-toggle-switch) - Accessible, CSS-only toggle switches with full keyboard access and mobile support, using standard form controls.
* [gregwym/choosable](https://github.com/gregwym/choosable) – make DOM elements choosable.
* [pazguille/flipload](https://github.com/pazguille/flipload) – Flipping elements and show a loading indicator easily.
* [segmentio/form](https://github.com/segmentio/form) - Dynamically generate a form by adding fields from a schema.
* [segmentio/modal](https://github.com/segmentio/modal) - A simple modal UI component.
* [segmentio/overlay](https://github.com/segmentio/overlay) - A simple overlay UI component.
* [segmentio/sheet](https://github.com/segmentio/sheet) - A special modal that slides out from the right or left side of the screen.
* [audreyr/topbar](https://github.com/audreyr/topbar) - A top bar for notifications. Dismiss it by clicking the x.
* [yields/select](https://github.com/yields/select) - modern `<select>`
* [yields/select-reflect](https://github.com/yields/select-reflect) - reflect `<select>` with [Select](https://github.com/yields/select) instance.
* [hkjels/input-search](https://github.com/hkjels/input-search) - A clever, animated, search input-field.
* [alexmingoia/reactive-table](https://github.com/alexmingoia/reactive-table) - Create a reactive table from a given collection and view. Each row in the table is created by applying the view to each model, and then passing that to reactive.
* [bmcmahen/image-zoom](https://github.com/bmcmahen/image-zoom) - iOS, Medium.com style thumbnail to full-screen image zoomer.
* [auchenberg/slotcount.js](https://github.com/auchenberg/slotcount.js) - Simple slot machine-like counter, inspired by Google Plus.
* [lsvx/hide-bars](https://github.com/lsvx/hide-bars) - Hide the horizontal and vertical scrollbars on any element.
* [Swatinem/scrollbars](https://github.com/Swatinem/scrollbars) - An efficient overflow area with custom scrollbars.
* [pazguille/scrolling](https://github.com/pazguille/scrolling) - Decouple the scroll event from the callback functions.
* [ilsken/scrollspy](https://github.com/ilsken/scrollspy) - Trigger events when an element is at a certain offset on the screen
* [bmcmahen/multiple-choice](https://github.com/bmcmahen/multiple-choice) - Generate multiple-choice forms.
* [bmcmahen/popup-video](https://github.com/bmcmahen/popup-video) - Display information at particular points during video playback.
* [bmcmahen/magazine](https://github.com/bmcmahen/magazine) - create horizontal, swipe-able, magazine style layouts, with plugin support.
* [bmcmahen/modal](https://github.com/bmcmahen/modal) - Bootstrap inspired modal-dialogue.
* [yields/delegate-events](https://github.com/yields/delegate-events) - delegate events from emitter `a` to `b`
* [knicklabs/lorem-ipsum.js](https://github.com/knicklabs/lorem-ipsum.js) - Generate lorem ipsum placeholder text.
* [pgherveou/touchscaler](https://github.com/pgherveou/touchscaler) - load and scale picture on touch device.
* [component/tap-event](https://github.com/component/tap-event) - convert a `click` event listener to a `tap` one
- [component/clickable](https://github.com/component/clickable) - check whether a `click` or `touchstart` event is considered "clickable"
* [redbadger/word-counter](https://github.com/redbadger/word-counter) - watch a text field and live update word count
* [javve/list.js](https://github.com/javve/list.js) - The perfect library for adding search, sort, filters & flexibility to tables, lists, or anything
* [ramitos/midway](https://github.com/ramitos/midway) - Automatically center responsive elements (converted to component from [brandonjacoby/Midway.js](https://github.com/brandonjacoby/Midway.js))
* [zhaoda/spa](https://github.com/zhaoda/spa) - A webapp framework for routing control and view transitions
* [abpetkov/switchery](https://github.com/abpetkov/switchery) - turning your default HTML checkboxes into beautiful iOS 7 style switches
* [code42day/pager](https://github.com/code42day/pager) - minimal pager with optional numbers or symbols
* [eternicode/bootstrap-datepicker](https://github.com/eternicode/bootstrap-datepicker) – Bootstrap Datepicker
* [amasad/console](https://github.com/amasad/console) - textarea-based browser console, similar to Chrome dev tools console
* [chrisbuttery/gcse](https://github.com/chrisbuttery/gcse) - Google Custom Search Element tag.
* [lepture/ed](https://github.com/lepture/ed) - A wysiwgy editor without configuration.
* [yuehu/switch](https://github.com/yuehu/switch) - A switch UI for checkbox.
* [tanem/tweening-counter](https://github.com/tanem/tweening-counter) - A counter that uses a timing function to move towards it's destination.
* [tanem/funnel](https://github.com/tanem/funnel) - Track progress through a series of steps.
* [tanem/skyline](https://github.com/tanem/skyline) - A bar graph that displays information in real time using canvas.
* [monkeecreate/jquery.simpleWeather](https://github.com/monkeecreate/jquery.simpleWeather) - A simple jQuery plugin to display the weather information for any location.
* [dbushell/Pikaday](https://github.com/dbushell/Pikaday) - A refreshing JavaScript Datepicker — lightweight, no dependencies, modular CSS
* [nolimits4web/Swiper](https://github.com/nolimits4web/Swiper) - Mobile touch slider and framework with hardware accelerated transitions
http://www.idangero.us/sliders/swiper/
* [sloria/AreYouSure.js](https://github.com/sloria/AreYouSure.js) - Inline confirmation dialogs.
* [abpetkov/powerange](https://github.com/abpetkov/powerange) - iOS 7 style range slider
* [jsor/jcarousel](https://github.com/jsor/jcarousel) - jCarousel is a jQuery plugin for controlling a list of items in horizontal or vertical order. It provides a full-featured and flexible toolset for navigating any HTML based content in a carousel-like fashion.
* [code42day/tour](https://github.com/code42day/tour) - data driven feature tour based on popover
* [jacoborus/nanobar](https://github.com/jacoborus/nanobar) - Very lightweight js progress bars. No jQuery

<a name="wiki-dom-interaction"></a>
## [DOM Interaction](#dom-interaction)
* [brighthas/bootstrap](https://github.com/brighthas/bootstrap) – bootstrap 3
* [brighthas/cp-attr](https://github.com/brighthas/cp-attr) – copy a html element attrs to another.
* [brighthas/insertAtCursor](https://github.com/brighthas/insertAtCursor) – insert content at cursor for textarea or editable's dom.
* [cayasso/quojs](https://github.com/cayasso/quojs) – [QuoJS](http://quojs.tapquo.com) as web component. Simplifies HTML document traversing, event handling, and Ajax interactions for rapid mobile web development.
* [component/onload](https://github.com/component/onload) – DOM element onload transitions (fade in images etc)
* [markgandolfo/el.js](https://github.com/markgandolfo/el.js) – Create dom elements, quickly and easily
* [component/inputarea](https://github.com/component/inputarea) – hybrid single-line / multi-line input
* [component/sort](https://github.com/component/sort) – sort dom elements
* [jb55/tablesort](https://github.com/jb55/tablesort) – sortable tables using component/sort
* [jb55/hide](https://github.com/jb55/hide) – hide an element `display: none`
* [jb55/show](https://github.com/jb55/show) – show an element `display: block`
* [jb55/visible](https://github.com/jb55/visible) – make an element visible `visibility: visible`
* [jb55/invisible](https://github.com/jb55/invisible) – make an element invisible `visibility: hidden`
* [component/css](https://github.com/component/css) – element css manipulation helper
* [component/filter](https://github.com/component/filter) – dynamic dom filtering via callback (inline search, etc)
* [nbubna/trigger](https://github.com/nbubna/trigger) - Rich, declarative custom events for your elements
* [nbubna/HTML](https://github.com/nbubna/HTML) - Lightweight, intuitive, powerful DOM traversal and manipulation.
* [esha/domx](https://github.com/esha/domx) - manipulate, traverse, and extend the DOM
* [esha/Vista](https://github.com/esha/vista) - declarative, automatic, location-based control of element display
* [bredele/sewer](https://github.com/component/event) – Cross browser and device event binding with automatic touch mapping, delegation, chaining and filtering.
* [component/event](https://github.com/component/event) – low-level event binding
* [component/events](https://github.com/component/events) – high level event binding built on `event-manager`
* [component/delegate](https://github.com/component/delegate) – low-level event delegation
* [jonathanong/eevee](https://github.com/jonathanong/eevee) - event handling and delegation for modern browsers
* [ftlabs/dom-delegate](https://github.com/ftlabs/dom-delegate) – low-level DOM event delegation
* [component/delegates](https://github.com/component/delegates) – high level event binding built on `event-manager`
* [component/event-manager](https://github.com/component/event-manager) – abstract high level event subscription mechanism
* [javve/events](https://github.com/javve/events) – bind event to a collection of elements
* [treygriffith/events](https://github.com/treygriffith/events) - Manage event binding / unbinding to allow for unbinding from all events, or all events of type. Built on `component/event`.
* [component/dom](https://github.com/component/dom) – jQuery inspired DOM traversal / manipulation component
* [ask11/dom4](https://github.com/ask11/dom4) - DOM Level 4 manipulation methods: append, prepend, before, after, replace, remove
* [component/matches-selector](https://github.com/component/matches-selector) – Check if an element matches a given selector
* [ericclemmons/unique-selector](https://github.com/ericclemmons/unique-selector) – Given a DOM node, return a unique CSS selector matching only that element
* [timoxley/css-path](https://github.com/timoxley/css-path) – Get CSS path to an element.
* [component/domify](https://github.com/component/domify) – turn HTML into DOM elements
* [microjs/DOMinate](https://github.com/microjs/DOMinate) – parse json to create DOM elements
* [component/escape-html](https://github.com/component/escape-html) – escape HTML entities in a string
* [component/classes](https://github.com/component/classes) – cross-browser element class manipulation (add, remove, toggle, etc)
* [component/zest](https://github.com/component/zest) – a fast, lightweight, and extensible CSS selector engine
* [component/query](https://github.com/component/query) – unified dom query interface with fallback support
* [component/query-zest](https://github.com/component/query-zest) – zest support for `query`
* [jamischarles/query-qwery](https://github.com/jamischarles/query-qwery) – qwery support for `query`
* [components/jquery](https://github.com/components/jquery) – the jQuery you already know
* [components/zepto](https://github.com/components/zepto) – the smaller webkit-only jQuery
* [component/removed](https://github.com/component/removed) – invoke a callback when the element is removed from the dom
* [component/inserted](https://github.com/component/inserted) – invoke a callback when the element is inserted into the dom
* [component/within-document](https://github.com/component/within-document) – check if an element is within the document
* [anchorjs/dom](https://github.com/anchorjs/dom) – DOM traversal, manipulation, and more
* [anchorjs/selector](https://github.com/anchorjs/selector) – DOM query using CSS selectors
* [discore/closest](https://github.com/discore/closest) – given an element, finds the nearest ancestor that matches a given selector. Synonymous to jQuery's `$.fn.closest` and `$.fn.parents` methods
* [adamsanderson/trigger-event](https://github.com/adamsanderson/trigger-event) – trigger native DOM events
* [componitable/editable](https://github.com/componitable/editable) – provides an API for developing in-line editing controls (click to edit, blur to save)
* [timoxley/xpath](https://github.com/timoxley/xpath) – generate xpaths from dom elements
* [timoxley/xpath2css](https://github.com/timoxley/xpath2css) – convert simple xpaths to css selectors
* [tmcw/happen](https://github.com/tmcw/happen) – native browser mouse and key events with optional jQuery bindings
* [tomerdmnt/offset](https://github.com/tomerdmnt/offset) – get element's offset in the document
* [timoxley/offset](https://github.com/timoxley/offset) – Get offset of an element within the viewport
* [anthonyshort/offset](https://github.com/anthonyshort/offset) – Another way to get the offset of an element on the page
* [rvagg/traversty](https://github.com/rvagg/traversty) – comprehensive DOM collection management and traversal with a jQuery inspired interface
* [yields/data](https://github.com/yields/data) – attach data to elements, think `$.data()`
* [shaunxcode/elements-overlap](https://github.com/shaunxcode/elements-overlap) – determine if two dom elements overlap
* [ForbesLindesay/to-element-array](https://github.com/ForbesLindesay/to-element-array) – Turn a query-string, element, or collection of elements into a real array
* [timoxley/element-collection](https://github.com/timoxley/element-collection) – Simple Enumerable DOM Element Collection
* [shaunxcode/bounding-dimensions](https://github.com/shaunxcode/bounding-dimensions) – get bounding dimensions for elements
* [ramitos/iseventsupported](https://github.com/ramitos/iseventsupported) – detect event support in browsers ([kangax/iseventsupported](https://github.com/kangax/iseventsupported) fork)
* [ramitos/mousewheel](https://github.com/ramitos/mousewheel) – cross-browser `wheel` event handling based on [Mozilla wheel shim](https://developer.mozilla.org/en-US/docs/Mozilla_event_reference/wheel#Listening_to_this_event_across_browser)
* [ramitos/wheel](https://github.com/ramitos/wheel)  - builds on  top of [ramitos/mousewheel](https://github.com/ramitos/mousewheel) to normalize mousewheel delta values based on [brandonaaron/jquery-mousewheel](https://github.com/brandonaaron/jquery-mousewheel)
* [richthegeek/jquery-mousewheel](https://github.com/richthegeek/jquery-mousewheel) – A jQuery plugin that adds cross-browser mouse wheel support.
* [matthewmueller/helix](https://github.com/matthewmueller/helix) – jQuery-like DOM manipulation. Tiny (1kb)
* [ramitos/resize](https://github.com/ramitos/resize) – resize event for any DOM element with polling
* [matthewmueller/json-to-dom](https://github.com/matthewmueller/json-to-dom) – fill in DOM nodes with JSON
* [ramitos/resizable-textarea](https://github.com/ramitos/resizable-textarea) – make a textarea auto resizable
* [creationix/dombuilder](https://github.com/creationix/dombuilder) – an easy dombuilder using json-ml style syntax
* [javve/get-by-class](https://github.com/javve/get-by-class) – cross browser implementation of getElementsByClassName
* [javve/get-attribute](https://github.com/javve/get-attribute) – cross browser and convenient implementation of getAttribute
* [component/value](https://github.com/component/value) – get/set form field values
* [nickjackson/val](https://github.com/nickjackson/val) – get/set element value - inspired by jQuery .val()
* [matthewmueller/end-of](http://github.com/matthewmueller/end-of) – Check to see if you're at the end of an input element or textarea. Useful for "drifting" textareas
* [nathan7/microdata](https://github.com/nathan7/microdata) – a component for extracting HTML5 microdata in the browser
* [matthewmueller/switcher](http://github.com/matthewmueller/switcher) – Switch between elements using a class. Ensures that you can only select one element at a time
* [matthewp/text](http://github.com/matthewp/text) – Cross browser DOM inner text manipulation.
* [matthewp/attr](http://github.com/matthewp/attr) – Cross browser DOM attribute manipulation.
* [code42day/dataset](https://github.com/code42day/dataset) – Cross browser DOM dataset manipulation.
* [anthonyshort/waypoints](https://github.com/anthonyshort/waypoints) – Fire methods when points on the page are reached. Useful for adding animations when scrolling down the page
* [jb55/domready](https://github.com/jb55/domready) – Lets you know when the dom is ready
* [enyo/domready](https://github.com/enyo/domready) - A domready component.
* [jamischarles/node-ready](https://github.com/jamischarles/node-ready) – Fires callback when a specified node is ready in the DOM for access.
* [jkroso/position](https://github.com/jkroso/position) – provides useful information when working with positioned elements
* [jkroso/dom-event](https://github.com/jkroso/dom-event) – helper for creating dom event objects
* [jsantell/rotate](https://github.com/jsantell/rotate) – helper for CSS3 rotations
* [ecarter/css-emitter](https://github.com/ecarter/css-emitter) – Lets you know when css `transition` & `animation` events end
* [fat/bean](https://github.com/fat/bean) – An events API for JavaScript
* [yields/wrap](https://github.com/yields/wrap) – wrap an element.
* [timoxley/wrap-text](https://github.com/timoxley/wrap-text) – wrap text nodes.
* [yields/before](https://github.com/yields/before) – insert before element.
* [ecarter/dragdrop](https://github.com/ecarter/dragdrop) – dead simple drag and drop event handling
* [manuelstofer/pflock](https://github.com/manuelstofer/pflock) – two way data bindings
* [ianstormtaylor/animate](https://github.com/ianstormtaylor/animate) – easily apply animate.css animations to elements via Javascript.
* [bmcmahen/animate-css](https://github.com/bmcmahen/animate-css) - apply css animations to an element & callback when the animation completes (immediately, if animations not supported).
* [pazguille/horwheel](https://github.com/pazguille/horwheel) – Scroll horizontally with mouse wheel.
* [adamsanderson/wysiwyg](https://github.com/adamsanderson/wysiwyg) – Want to roll your own WYSIWYG editor? This will help you get started.
* [adamsanderson/caret](https://github.com/adamsanderson/caret) – Observe and manipulate the text caret, useful when working with `contenteditable` elements.
* [jkroso/dom-emitter](https://github.com/jkroso/dom-emitter) – manage the events of a DOM element
* [kaerus-component/event](https://github.com/kaerus-component/event) – Dom events
* [jkroso/computed-style](https://github.com/jkroso/computed-style) – cross browser getComputedStyle
* [ftlabs/ftscroller](https://github.com/ftlabs/ftscroller) – cross-browser Javascript/CSS library to allow touch, mouse or scrollwheel scrolling within specified elements, with pagination, snapping and bouncing support
* [richthegeek/antiscroll](https://github.com/richthegeek/antiscroll) – OS X Lion style cross-browser native scrolling on the web that gets out of the way.
* [code42day/antiscroll](https://github.com/code42day/antiscroll) – yet another fork of [antiscroll](https://github.com/learnboost/antiscroll): no jQuery needed, depends on other components only
* [stagas/dom-lite](https://github.com/stagas/dom-lite) – Not fancy dom helper utils
* [stagas/binder](https://github.com/stagas/binder) – High level common api for event/delegate.
* [segmentio/on-body](https://github.com/segmentio/on-body) – calls back after document.body exists.
* [kaerus-component/script](https://github.com/kaerus-component/script) – Script injection
* [timoxley/script-loader](https://github.com/timoxley/script-loader) – simple on-demand script loader
* [eldargab/load-script](https://github.com/eldargab/load-script) – cross browser load script function
* [component/load-script](https://github.com/component/load-script) - script loading without the complexity of callbacks
* [code42day/load](https://github.com/code42day/load) - basic script loader
* [matthewmueller/remember](https://github.com/matthewmueller/remember) – Use localstorage to remember input values. Supports textareas and inputs including radio buttons and checkboxes.
* [puckey/dot-dev](https://github.com/puckey/dot-dev) – Tells you whether the document is being served from a .dev domain.
* [puckey/is-retina](https://github.com/puckey/is-retina) – Detects whether the device has a retina display.
* [puckey/toggle](https://github.com/puckey/toggle) – Display or hide an element.
* [enricomarino/swipe](https://github.com/enricomarino/swipe) – Swipe component with touch support.
* [twolfson/computedStyle](https://github.com/twolfson/computedStyle) – Cross-browser currentStyle/getComputedStyle implementation with unit tests and JS and CSS property name support.
* [mikanda/maximize](https://github.com/mikanda/maximize) – Dynamic cross browser maximizer for any DOM element.
* [mikanda/window-size](https://github.com/mikanda/window-size) – Get the window size as an object.
* [yields/scrolltop](https://github.com/yields/scrolltop) – get the window's scrolltop value.
* [pgherveou/prefix](https://github.com/pgherveou/prefix) – get prefixed style property
* [pgherveou/transitionend](https://github.com/pgherveou/transitionend) – get transitionend event name
* [yields/empty](https://github.com/yields/empty) - empty an element.
* [pazguille/is-near](https://github.com/pazguille/is-near) - Calculates if the mouse position is near to a given element.
* [yields/indexof](https://github.com/yields/indexof) - element indexof.
* [JayceTDE/mouse-inout](https://github.com/JayceTDE/mouse-inout) - mouseenter and mouseleave event binding
* [JayceTDE/dom-contains](https://github.com/JayceTDE/dom-contains) - Check if a DOM element is a child of another DOM element
* [JayceTDE/pend](https://github.com/JayceTDE/pend) - Append and prepend DOM elements
* [JayceTDE/serialize](https://github.com/JayceTDE/serialize) - Serialize forms into JSON object
* [JayceTDE/form-disable](https://github.com/JayceTDE/form-disable) - Disable and enable all input inside a form
* [JayceTDE/text-dimensions](https://github.com/JayceTDE/text-dimensions) - Get width and height of a string of text
* [jofan/touchy](https://github.com/jofan/Touchy) - custom events for touch and mouse devices
* [smagch/autosize](https://github.com/smagch/autosize) - jQuery plugin for dynamic textarea sizing. Fork of [jackmoore/autosize](https://github.com/jackmoore/autosize)
* [bmcmahen/append](https://github.com/bmcmahen/append) - append text, html string, or element to the DOM.
* [bmcmahen/html](https://github.com/bmcmahen/html) - replace the html content of an element with text, html string, or element.
* [restorando/cornelius](https://github.com/restorando/cornelius) - Draw beautiful Cohort Charts
* [rreverser/knockout](https://github.com/rreverser/knockout) - Knockout.js component version
* [yields/editable-placeholder](https://github.com/yields/editable-placeholder) - Editable placeholder a la medium.com
* [yields/direction](https://github.com/yields/direction) - automatically adjust input direction based on user language.
* [yields/submittable](https://github.com/yields/submittable) - check if a form element should be sent.
* [yields/serialize](https://github.com/yields/serialize) - form to url encoded string.
* [mathiasbynens/he](https://github.com/mathiasbynens/he) - Robust HTML entity encoder/decoder.
* [intesso/print-html](https://github.com/intesso/print-html) - prints the actual html document
* [twolfson/css-controls](https://github.com/twolfson/css-controls) - Cross-browser stylesheet creation and css rule creation/deletion (includes IE6 support)
* [yields/traverse](https://github.com/yields/traverse) - low level traverse function, inspired by $.dir.
* [jwerle/domstream](https://github.com/jwerle/domstream) - turn DOM element events into streams
* [jwerle/node-stream](https://github.com/jwerle/node-stream) - DOM Nodes as streams
* [jwerle/console-stream](https://github.com/jwerle/console-stream) - Stream interface around console methods
* [jwerle/worker-stream](https://github.com/jwerle/worker-stream) - Stream interface for web workers
* [enricomarino/element](https://github.com/enricomarino/element) - Element component
* [enricomarino/element-classlist](https://github.com/enricomarino/element-classlist) - classlist, plugin for element
* [enricomarino/element-clone](https://github.com/enricomarino/element-clone) - clone, plugin for element
* [enricomarino/element-create](https://github.com/enricomarino/element-create) - create, plugin for element
* [enricomarino/element-dataset](https://github.com/enricomarino/element-dataset) - dataset, plugin for element
* [enricomarino/element-delegate](https://github.com/enricomarino/element-delegate) - event delegate, plugin for element
* [enricomarino/element-display](https://github.com/enricomarino/element-display) - display, plugin for element
* [enricomarino/element-event](https://github.com/enricomarino/element-event) - event, plugin for element
* [enricomarino/element-insert](https://github.com/enricomarino/element-insert) - insert, plugin for element
* [enricomarino/element-match](https://github.com/enricomarino/element-match) - match selector, plugin for element
* [enricomarino/element-offset](https://github.com/enricomarino/element-offset) - offset, plugin for element
* [enricomarino/element-query](https://github.com/enricomarino/element-query) - query selector, plugin for element
* [enricomarino/element-sort](https://github.com/enricomarino/element-sort) - sort, plugin for element
* [enricomarino/element-style](https://github.com/enricomarino/element-style) - style, plugin for element
* [enricomarino/element-text](https://github.com/enricomarino/element-text) - text, plugin for element
* [enricomarino/element-traverse](https://github.com/enricomarino/element-traverse) - traverse, plugin for element
* [enricomarino/element-type](https://github.com/enricomarino/element-type) - type, plugin for element
* [enricomarino/element-value](https://github.com/enricomarino/element-value) - get/set input values, plugin for element
* [stephenmathieson/konami-code](https://github.com/stephenmathieson/konami-code) - Execute a callback when the Konami Code is entered
* [twolfson/line-height](https://github.com/twolfson/line-height) - Calculate line-height of an HTML element (IE6 compatible)
* [jwerle/dom-observer](https://github.com/jwerle/dom-observer) - Observes a DOM Element property for changes with diff support. Uses https://github.com/dominictarr/xdiff for diff output.
* [pazguille/sticky](https://github.com/pazguille/sticky) - Stick elements to the top of the viewport when the user scrolls down.
* [segmentio/validate-form](https://github.com/segmentio/validate-form) - Easily validate a form against a set of rules.
* [ianstormtaylor/next-sibling](https://github.com/ianstormtaylor/next-sibling) - Get the next sibling of an element.
* [ianstormtaylor/previous-sibling](https://github.com/ianstormtaylor/previous-sibling) - Get the previous sibling of an element.
* [ianstormtaylor/loading](https://github.com/ianstormtaylor/loading) - Easily toggle a loading classes on an element.
* [lepture/sanitize](https://github.com/lepture/sanitize) - Sanitize html for safety and pretty.
* [stephenmathieson/rndid](https://github.com/stephenmathieson/rndid) - generate a guaranteed unique id
* [stephenmathieson/normalize](https://github.com/stephenmathieson/normalize) - Event normalization
* [juliangruber/container-el](https://github.com/juliangruber/container-el) – A container element.
* [component/in-viewport](https://github.com/component/in-viewport) - Check if an element is inside the viewport.
* [jkroso/flowtype](//github.com/jkroso/flowtype) - keep font-size in proportion with its containers size
* [jkroso/top-most](//github.com/jkroso/top-most) - respond to the top most visible DOM element in a collection
* [jkroso/presenter](//github.com/jkroso/presenter) - a "view" class, as in MVC view, with a nice sub-class factory API
* [ianstormtaylor/redraw](https://github.com/ianstormtaylor/redraw) - Force a redraw on an element.
* [segmentio/on-escape](https://github.com/segmentio/on-escape) -Simply attach an escape key handler.
* [segmentio/on-enter](https://github.com/segmentio/on-enter) -Simply attach an enter key handler.
* [cristiandouce/replace-with](https://github.com/cristiandouce/replace-with) - Document `replaceWith()` utility.
* [anthonyshort/dom-walk](https://github.com/anthonyshort/dom-walk) - Walk down a DOM tree
* [yields/visit-nodes](https://github.com/yields/visit-nodes) - Visit all nodes within `node`.
* [cristiandouce/sizzle](https://github.com/cristiandouce/sizzle) - A sizzlin' hot selector engine by jquery team.
* [cristiandouce/query](https://github.com/cristiandouce/query) - X-Browser DOM element query supported by jquery/sizzle.
* [stephenmathieson/is-focusable](https://github.com/stephenmathieson/is-focusable) - Check if a new can receive focus
* [stephenmathieson/next-tabbable-element](https://github.com/stephenmathieson/next-tabbable-element) - Get the next element in the tab order
* [code42day/hilo](https://github.com/code42day/hilo) - Add CSS classes depending on scroll position
* [yields/merge-attrs](https://github.com/yields/merge-attrs) - merge / carry over attributes from one element to another.
* [yields/carry](https://github.com/yields/carry) - carry over attributes and classes from one element to another.
* [ianstormtaylor/on-load](https://github.com/ianstormtaylor/on-load) - Callback when the document has loaded.
* [ianstormtaylor/parent](https://github.com/ianstormtaylor/parent) - Get the parent of an element.
* [jb55/parents](https://github.com/jb55/parents) - Get all parents of an element.
* [segmentio/submit-form](https://github.com/segmentio/submit-form) - Submit a form programmatically and trigger its submit handlers, which the native .submit() doesn't do.
* [bmcmahen/video-emitter](https://github.com/bmcmahen/video-emitter) - Emit an event when video playback reaches a specified point.
* [jasonkuhrt/force-redraw](https://github.com/jasonkuhrt/force-redraw) - Force the browser to repaint an element
* [yields/on-select](https://github.com/yields/on-select) - Invoke a callback when the user selects some text.
* [ramitos/detach](https://github.com/ramitos/detach) - detach element from DOM (from on [cowboy/ba-detach.js](https://gist.github.com/cowboy/938767))
* [ramitos/children](https://github.com/ramitos/children) - get the children of an element (inspired by jQuery)
* [ramitos/siblings](https://github.com/ramitos/siblings) - get the siblings of an element (fork of [regular/siblings](https://github.com/regular/siblings))
* [yields/to-element](https://github.com/yields/to-element) - get a node from value
* [maxhoffmann/bindings](https://github.com/maxhoffmann/bindings) - a minimal binding library for the DOM
* [juliangruber/command-click](https://github.com/juliangruber/command-click) - Make links in a text command-click-able.
* [code42day/el](https://github.com/code42day/el) - create HTML from jade like expressions
* [abpetkov/transitionize](https://github.com/abpetkov/transitionize) - Create CSS3 transitions dynamically with JavaScript
* [kupriyanenko/jbone](https://github.com/kupriyanenko/jbone) - Library for DOM manipulation. Replacement jQuery for Backbone in browsers (2.5kb gzipped)
* [eivindfjeldstad/insert](https://github.com/eivindfjeldstad/insert) - easy element insertion (before/after/prepend/append).
* [airportyh/hyperscript](https://github.com/airportyh/hyperscript) - Simple DOM builder.
* [ripplejs/map-attributes](https://github.com/ripplejs/map-attributes) - Map on a nodes attributes
* [airportyh/on-mouse-left-window](https://github.com/airportyh/on-mouse-left-window) - Event handler for when the user's mouse has left the window.
* [kmalakoff/knockback](https://github.com/kmalakoff/knockback) - Knockback.js provides Knockout.js magic for Backbone.js Models and Collections.
* [nk-components/dom-transform](https://github.com/nk-components/dom-transform) - Applies CSS transform properties on an element.
* [pushchris/textarea-height](https://github.com/pushchris/textarea-height) – Be updated of textarea height change
* [ramitos/dimensions](https://github.com/ramitos/dimensions) – jquery based dimensions getters and setters (innerHeight, innerWidth, height, width, outerHeight and outerWidth)
* [poying/inline-css](https://github.com/poying/inline-style) - handle inline-style
* [airportyh/bug](https://github.com/airportyh/bug) - A tiny Javascript library that conviniently handles event binding between objects. It works with the event apis for DOM elements, Node style event emitters api (on/removeListener), and the jQuery/Backbone style on/off api.
* [component/mutation-observer](https://github.com/component/mutation-observer) – expose the `MutationObserver` constructor without testing for prefixes

<a name="wiki-conversion-utilities"></a>
## [Conversion Utilities](#conversion-utilities)

* [guille/ms.js](https://github.com/guille/ms.js) – `ms(5000) => "5 seconds"` & `m('1 minute') => 60000`
* [tj/bytes.js](https://github.com/tj/bytes.js) – `bytes('1kb') => 1024` & `bytes(1073741824 ) => "1gb"`
* [juliangruber/span](https://github.com/juliangruber/span) – `span(266400000) => "3d 2h"` & `span('3days 2 h') => 266400000`
* [timoxley/keycode](https://github.com/timoxley/keycode) – `keycode(13) => "Enter"` & `keycode('Esc') => 27`
* [andrewrk/diacritics](https://github.com/andrewrk/diacritics) – `removeDiacritics("Iлｔèｒｎåｔïｏｎɑｌíƶａｔï߀ԉ") => "internationalization"`
* [juliangruber/ts](https://github.com/juliangruber/ts) – `ts(1352700000) => 'Mon Nov 12 2012 07:00:00 GMT+0100 (CET) (6h 45m 24s ago)'`
* [mattcg/har-to-curl](https://github.com/mattcg/har-to-curl) – convert a HAR (HTTP Archive) object to a cURL command
* [philbooth/css-time.js](https://github.com/philbooth/css-time.js) – converts milliseconds to and from CSS time
* [cristiandouce/csv](https://github.com/cristiandouce/csv) – Comma-separated values component.
* [yields/parse-attrs](https://github.com/yields/parse-attrs) - `tabindex="1" disabled` > `{ tabindex: "1", disabled: "" }`
* [yields/hms](https://github.com/yields/hms) - `hms(2400000) => [0, 40, 0, h: 0, m: 40, s: 0]`.
* [stagas/stringify-attrs](https://github.com/stagas/stringify-attrs) - Html attributes serializer.
* [jwerle/to-csv](https://github.com/jwerle/to-csv) - Convert objects to CSV format
* [sindresorhus/srcset](https://github.com/sindresorhus/srcset) - Parse and stringify the HTML `<img>` srcset attribute
* [yields/approximate-time](https://github.com/yields/approximate-time) - `time(+new Date * 8.64e+7 * 7); // => "a week"`
* [yields/ago](https://github.com/yields/ago) - `ago(Date(now - 1e3)) => "a second ago"`.
* [yields/within](https://github.com/yields/within) - `within(+new Date + 8.64e+7 * 7); // => "in a week"`
* [lvivier/meters](https://github.com/lvivier/meters) - Converts string distances to meters
* [njpatel/react](https://github.com/njpatel/react) - React.js (http://facebook.github.io/react/)
* [njpatel/react-with-addons](https://github.com/njpatel/react-with-addons) - React.js (http://facebook.github.io/react/) compiled -with-addons.
* [juliangruber/prefixed](https://github.com/juliangruber/prefixed) - CSS vendor prefix helpers
* [sindresorhus/pretty-bytes](https://github.com/sindresorhus/pretty-bytes) - Convert bytes to a human readable string: `1337` → `1.34 kB`
* [bengourley/slugg](https://github.com/bengourley/slugg) – Make strings url safe
* [wooorm/gemoji](https://github.com/wooorm/gemoji) – Simple mapping to and from gemoji and their short codes: "cat" to "🐱", "🐶" to "dog", and "\uD83D\uDCA9" to poop.
* [tetsuo/mengene](https://github.com/tetsuo/mengene) - mangle/unmangle property names.

<a name="wiki-control-flow"></a>
## [Control Flow](#control-flow)

* [bredele/post](https://github.com/bredele/post) – Emitter-like component that enables safe cross origin communication.
* [bemson/salt](https://github.com/bemson/salt) - State And Logic Traversal, for today's infinite-application.
* [component/queue](https://github.com/component/queue) – job (function) queue with concurrency and timeout support
* [hij1nx/EventEmitter2](https://github.com/hij1nx/EventEmitter2) - A nodejs event emitter implementation with namespaces, wildcards, TTL, works in the browser
* [esha/Eventi](https://github.com/esha/Eventi) - Feature-packed declarative event firing/handling (for DOM or pure JS)
* [component/emitter](https://github.com/component/emitter) – an event emitter, similar to the one built into node
* [bredele/emitter-queue](https://github.com/bredele/emitter-queue) - a plugin for Emitter-like objects to queue events
* [anthonyshort/emitter-manager](https://github.com/anthonyshort/emitter-manager) - makes it easier to remove events from groups of emitters, useful for collections of emitters
* [eldargab/hooks-emitter](https://github.com/eldargab/hooks-emitter) – an event emitter, but for hooks.
* [js-coder/observable](https://github.com/js-coder/observable) – an event system for JavaScript libraries
* [matthewmueller/æmitter](https://github.com/MatthewMueller/aemitter) – asynchronous event emitter.
* [component/bus](https://github.com/component/bus) – application-wide event bus component (a singleton `Emitter`)
* [juliangruber/stream](https://github.com/juliangruber/stream) – the stream module from node core, using `Emitter`
* [juliangruber/fwd](https://github.com/juliangruber/fwd) – Forward one (emitter|stream)'s events to another. Filter with rules and functions on-the-fly
* [juliangruber/streamback](https://github.com/juliangruber/streamback) – Turn repeatedly called callbacks into streams. Pass a stream back!
* [juliangruber/events](https://github.com/juliangruber/events) – node's events module as a wrapper around `component/emitter`
* [juliangruber/through](https://github.com/juliangruber/through) – simple way to create a ReadableWritable stream that works
* [juliangruber/duplexer](https://github.com/juliangruber/duplexer) – Creates a duplex stream
* [juliangruber/min-wait](https://github.com/juliangruber/min-wait) – Through stream that buffers data for at least x milliseconds
* [henriknorberg/domnode-dom](https://github.com/henriknorberg/domnode-dom) – Turns DOM elements into streams
* [godmodelabs/tee](https://github.com/godmodelabs/tee) – tee(1) for javascript
* [matthewmueller/events](http://github.com/matthewmueller/events) – Stand-alone event bindings, based on how Backbone's views handle events
* [jamischarles/custom-evt-manager](https://github.com/jamischarles/custom-evt-manager) – wrapper for gorillatron/mediator that binds ONE single mediator object to a global window object for easy cross component custom events
* [gorillatron/mediator](https://github.com/gorillatron/mediator) – mediator that does namespaced pub-sub. For loosely coupled communication between modules/widgets
* [DmitryBaranovskiy/eve](https://github.com/DmitryBaranovskiy/eve) – Powerful pub-sub eventing supporting wildcard patterns and priority-ordered event handlers
* [then/promise](https://github.com/then/promise) – A bare bones promise implementation to build off
* [then/is-promise](https://github.com/then/is-promise) – A simple function to test whether a variable represents a promise (promises/A+ compliant)
* [techjacker/q](https://github.com/techjacker/q) – Up to date fork of q
* [microjs/q](https://github.com/microjs/q) – A heavyweight promise implementation, perfect for serious async work
* [bredele/promise](https://github.com/bredele/promise) - Promise A+ implementation based on Emitter
* [bredele/mood](https://github.com/bredele/mood) - Give some mood to your code with a finite state machine based on Emitter
* [bredele/doors](https://github.com/bredele/doors) — asynchronous operation with the door design pattern
* [jkroso/result](//github.com/jkroso/result) – A class for reifying results
* [jkroso/resultify](//github.com/jkroso/resultify) - teach a node API about results
* [pazguille/jvent](https://github.com/pazguille/jvent) – Event Emitter Class for the browser based on NodeJS EventEmitter
* [superjoe30/throttled](https://github.com/superjoe30/throttled) – create functions which only run once per event loop
* [component/rect](https://github.com/component/rect) – abstract `Rect` prototype for canvas, dom selection rects, etc
* [mattcg/tiny-deferred](https://github.com/mattcg/tiny-deferred) – a tiny deferred object constructor
* [eldargab/make-flow](https://github.com/eldargab/make-flow) – Make style control flow
* [compositejs/eventemitter](https://github.com/compositejs/eventemitter) – API compatible port of Node.js' EventEmitter to the browser.
* [compositejs/stream](https://github.com/compositejs/stream.git) – API compatible port of Node.js' Stream to the browser.
* [compositejs/detect](https://github.com/compositejs/detect.git) – Detect your environment: Node.js, Browser, and CommonJS.
* [RobertWHurst/LucidJS](https://github.com/RobertWHurst/LucidJS) – Chainable event emitter library.
* [marcelklehr/intervarl](https://github.com/marcelklehr/intervarl) – Variable intervals. (dynamically change the interval period)
* [kaerus-component/emitter](https://github.com/kaerus-component/emitter) – Event emitter
* [kaerus-component/promise](https://github.com/kaerus-component/promise) – A+/Promises
* [kaerus-component/statemachine](https://github.com/kaerus-component/statemachine) – Statemachine
* [pazguille/mediumjs](https://github.com/pazguille/mediumjs) – A small library that implements the Mediator Pattern.
* [juliangruber/periodic](https://github.com/juliangruber/periodic) – Reliable periodic events.
* [juliangruber/encounter](https://github.com/juliangruber/encounter) – Flexible reliable counting.
* [pluma/sublish](https://github.com/pluma/sublish) – Minimalist publish/subscribe
* [bergie/noflo](https://github.com/bergie/noflo) – Flow-based programming framework
* [ericgj/bus](https://github.com/ericgj/bus) – A simple, declarative event bus for typical cases
* [smagch/sprite](https://github.com/smagch/sprite) - Event bubble up, mixining emitter and enumerable
* [itsjoesullivan/event](https://github.com/itsjoesullivan/event) - Basic events: "on", "trigger"
* [stagas/promisify](https://github.com/stagas/promisify) - Convert a callback based api to promises.
* [stagas/vomit](https://github.com/stagas/vomit) - Magic scoped promisifier for imperative control flow.
* [Wizcorp/locks](https://github.com/Wizcorp/locks) - Mutex locks, Read/Write locks, Condition variables and Semaphores for JavaScript
* [stagas/tree-emit](https://github.com/stagas/tree-emit) - Emit events to every listener in object tree.
* [kaerus-component/uP](https://github.com/kaerus-component/uP) – A+ compliant micro Promise
* [scttnlsn/listenable](https://github.com/scttnlsn/listenable) - Add event handler tracking to an object
* [philbooth/trier.js](https://github.com/philbooth/trier.js) – Because everyone loves a trier! Conditional and repeated function invocation.
* [wilsonpage/fastdom](http://github.com/wilsonpage/fastdom) - Eliminates 'Layout Thrashing' by batching DOM read/write operations.
* [segmentio/ware](https://github.com/segmentio/ware) - Easily create your own middleware layer.
* [jasonkuhrt/maybe](https://github.com/jasonkuhrt/maybe) - Correct implementation of the Maybe monad in JavaScript
* [postal.js](https://github.com/postaljs/postal.js) - JavaScript messaging/eventing library loosely based on AMQP concepts.
* [machina.js](https://github.com/ifandelse/machina.js) - JavaScript finite state machine utility library, very loosely inspired by Erlang gen_fsm behaviors.
* [ericgj/d3-dispatch](https://github.com/ericgj/d3-dispatch) - d3's dispatch (event emitter). Defers to d3.dispatch if available.

<a name="wiki-async-utilities"></a>
## [Async utilities](#async-utilities)
* [paulmillr/async-each](https://github.com/paulmillr/async-each) — No-bullshit, ultra-simple, 35-lines-of-code async parallel forEach + map function.
* [jb55/async-series](https://github.com/jb55/async-series) — Ultra small async-series implementation
* [jb55/async-each-series](https://github.com/jb55/async-each-series) — Apply an async function to each Array element in series
* [component/array-parallel](https://github.com/component/array-parallel) – Call an array of asynchronous functions in parallel
* [component/array-series](https://github.com/component/array-series) – Call an array of asynchronous functions in series
* [eldargab/async-reduce](https://github.com/eldargab/async-reduce) - `reduce` function for async reductions on arrays with concurrency support as well
* [es128/async-waterfall](https://github.com/es128/async-waterfall) — Simple, isolated async waterfall. The results of each task are passed in to the next one.
* [chemzqm/parallel](https://github.com/chemzqm/parallel) - A simple way for management of parallel async/sync callbacks, works on both nodejs and browser.
* [chemzqm/serial](https://github.com/chemzqm/serial) - A simple way for management of serial async/sync callbacks, works on both nodejs and browser.
* [stagas/async-map](https://github.com/stagas/async-map) - Asynchronous map.
* [ianstormtaylor/parallel](https://github.com/ianstormtaylor/parallel) - A simple API for running async functions in parallel.
* [ramitos/map-series](https://github.com/ramitos/map-series) - iterate asynchronously in series through an array.
* [sindresorhus/each-async](https://github.com/sindresorhus/each-async) - Async parallel iterator
* [juliangruber/async-debounce](https://github.com/juliangruber/async-debounce) - Debounce asynchronous functions

<a name="wiki-function-utilities"></a>
## [Function Utilities](#function-utilities)
* [leecrossley/functional-js](https://github.com/leecrossley/functional-js) — A functional JavaScript library that facilitates currying and point-free programming.
* [bredele/many](https://github.com/bredele/many) – A utility to call a function once or many times according to the first argument.
* [bredele/deus](https://github.com/bredele/deus) – A utility to mess with a function's arguments without changing its implementation.
* [lodash/lodash](https://github.com/lodash/lodash) – A utility library delivering consistency, customization, performance, & extras
* [jashkenas/underscore](https://github.com/jashkenas/underscore) — A utility function library.
* [brighthas/strict-method](https://github.com/brighthas/strict-method) – create strict method.
* [gorillatron/funcmatch](https://github.com/gorillatron/funcmatch) – Pattern matching. Create typed functions.
* [jb55/ap](https://github.com/jb55/ap) – apply function, otherwise return value
* [component/once](https://github.com/component/once) – make a function callback only once, otherwise noop
* [component/to-function](https://github.com/component/to-function) – convert various inputs to a callback function
* [manuelstofer/foreach](https://github.com/manuelstofer/foreach) – foreach component + npm
* [paulmillr/async-each](https://github.com/paulmillr/async-each) — No-bullshit, ultra-simple, 35-lines-of-code async parallel forEach function.
* [component/bind](https://github.com/component/bind) – function binding like `Function#bind`
* [segmentio/bind-all](https://github.com/segmentio/bind-all) — Component for binding singletons from objects
* [component/throttle](https://github.com/component/throttle) – throttle a function
* [component/debounce](https://github.com/component/debounce) - debounce a function
* [component/per-frame](https://github.com/component/per-frame) - throttle a function once per animation frame
* [jakutis/esdash](https://github.com/jakutis/esdash) - Functional programming helper library that is aware of (does not duplicate) the latest ECMAScript features, which are polyfillable in all ECMA-262 (even oldest browsers)
* [timoxley/get](https://github.com/timoxley/get) – use map/reduce/etc with properties without anonymous function wrappers
* [bredele/mapify](https://github.com/bredele/mapify) – Wrap around array map and turns any function into a map
* [bredele/filterify](https://github.com/bredele/filterify) – Wrap around array filter and turns any function into a filter
* [ForbesLindesay/curry](https://github.com/ForbesLindesay/curry) – Curry a function in JavaScript
* [ForbesLindesay/to-bool-function](https://github.com/ForbesLindesay/to-bool-function) – Convert things to functions for use in some/filter/every etc
* [timoxley/next-tick](https://github.com/timoxley/next-tick) – faster setTimeout(fn, 0)
* [timoxley/async-compose](https://github.com/timoxley/async-compose) – compose async function chains
* [cvdlab/f](https://github.com/cvdlab/f) – JavaScript functional library
* [shannonmoeller/func.js](https://github.com/shannonmoeller/func.js) – A better JavaScript constructor pattern
* [gjohnson/pluck](https://github.com/gjohnson/pluck) – composes a function to pluck property values from arrays or objects
* [hughsk/shuffler](https://github.com/hughsk/shuffler) – swaps around the order of a function's arguments by index
* [silvinci/sanitize-arguments](https://github.com/silvinci/sanitize-arguments) – Sanitize and order a function's arguments
* [stagas/interval](https://github.com/stagas/interval) – Function interval decorator
* [raganwald/YouAreDaChef](https://github.com/raganwald/YouAreDaChef) – powerful method combinations
* [segmentio/after](https://github.com/segmentio/after) – call a function after n times, just like in underscore.
* [code42day/limiter](https://github.com/code42day/limiter) – limit the rate of function calls to one per period
* [brighthas/jsdi](https://github.com/brighthas/jsdi) – DI - Dependency Injection , Inversion of Control - IoC , for JS.
* [nathan7/fcomp](https://github.com/nathan7/fcomp) – Function composition.
* [nathan7/memoize](https://github.com/nathan7/memoize) – underscore's memoize.
* [rowanmanning/asynchronize](https://github.com/rowanmanning/asynchronize) – Make synchronous functions look asynchronous.
* [pluma/par](https://github.com/pluma/par) – Partial function application (sometimes mislabelled "currying").
* [yields/delay](https://github.com/yields/delay) – returns a delayed `fn` with `ms`, Useful for ajax keyup search.
* [jb55/function-name](https://github.com/jb55/function-name) - Cross browser function names
* [stagas/fan](https://github.com/stagas/fan) - Extracts argument names from a function.
* [stagas/injectable](https://github.com/stagas/injectable) - Inject dependencies to functions.
* [stagas/along](https://github.com/stagas/along) - Functional `with`.
* [jkroso/graph](https://github.com/jkroso/graph) - declarative function composition
* [eldargab/async-memo](https://github.com/eldargab/async-memo) - `memoize` function but without arguments support
* [segmentio/memoize-async](https://github.com/segmentio/memoize-async) - memoizes an async function
* [kewah/delay](https://github.com/kewah/delay) – Delay a function call (partial application)
* [scttnlsn/advice](https://github.com/scttnlsn/advice) - Augment an object by adding functionality before, after or around a method
* [ianstormtaylor/bind](https://github.com/ianstormtaylor/bind) - A clear API for function binding helpers.
* [sindresorhus/function-name](https://github.com/sindresorhus/function-name) - Get the name of a named function
* [sindresorhus/onetime](https://github.com/sindresorhus/onetime) - Only call a function once
* [nk-components/request-interval](https://github.com/nk-components/request-interval) - Like setInterval() but with requestAnimationFrame()
* [nk-components/request-timeout](https://github.com/nk-components/request-timeout) - Like setTimeout() but with requestAnimationFrame()
* [lepture/format](https://github.com/lepture/format) - An easy way for formatting in content editable.
* [lepture/caret](https://github.com/lepture/caret) - Manipulate caret, selection and range.
* [yuehu/on-stop](https://github.com/yuehu/on-stop) - Execute function on stop typing.
* [chrissrogers/noop](https://github.com/chrissrogers/noop) - A function that will do nothing.
* [sindresorhus/fn-args](https://github.com/sindresorhus/fn-args) - Get the arguments of a function
* [gamtiq/eva](https://github.com/gamtiq/eva) - Functions to create functions and evaluate expressions.

<a name="wiki-date-utilities"></a>
## [Date Utilities](#date-utilities)

* [samsonjs/strftime](https://github.com/samsonjs/strftime) – c-style strftime date formatting utility
* [component/date-range](https://github.com/component/date-range) – normalized object representation of a date range
* [component/relative-date](https://github.com/component/relative-date) – relative date in words
* [chemzqm/moment-range](https://github.com/chemzqm/moment-range) - date range utility with moment
* [jonathanong/relative-date](https://github.com/jonathanong/relative-date) - relative date in words with better estimation and includes the "ago" part. fork of [azer/relative-date](https://github.com/azer/relative-date).
* [moment/moment](https://github.com/moment/moment) - Parse, validate, manipulate, and display dates in javascript.
* [component/moment](https://github.com/component/moment) – parse, manipulate, and display dates
* [colinf/datecalc](https://github.com/colinf/datecalc) – date calculation utility (age, daysInMonth)
* [DamonOehlman/timelord](https://github.com/DamonOehlman/timelord) – JS duration functions and parser, focused on ISO8601 format
* [philbooth/vagueTime.js](https://github.com/philbooth/vagueTime.js) – formats precise time differences as a vague time, e.g. '3 months ago', 'just now' or 'in 2 hours'
* [philbooth/vagueDate.js](https://github.com/philbooth/vagueDate.js) – formats precise time differences as a vague date, e.g. 'yesterday', 'today' or 'next week'
* [juliangruber/intervals](https://github.com/juliangruber/intervals) – common intervals
* [segmentio/new-date](https://github.com/segmentio/new-date) – creates a new Date, but accepts a few more input types than normal, like Unix timestamps.
* [jkroso/now](https://github.com/jkroso/now) - x-browser `performance.now()`
* [jprichardson/ymd](https://github.com/jprichardson/ymd) - returns `YYYY-MM-dd` from Date object.
* [segmentio/convert-dates](https://github.com/segmentio/convert-dates) - Convert all Date instances in an object.
* [segmentio/isodate-traverse](https://github.com/segmentio/isodate-traverse) - Traverse an object, converting all ISO strings to real Dates.
* [segmentio/to-unix-timestamp](https://github.com/segmentio/to-unix-timestamp) - Convert a date to a Unix timestamp.
* [gamtiq/duratiform](https://github.com/gamtiq/duratiform) – Utility to separate into parts and to format time duration in milliseconds.
* [anthonyshort/date-suffix](https://github.com/anthonyshort/date-suffix) – Give it a date and it will return the suffixed version of the date. eg. 1st, 2nd, 3rd etc.
* [anthonyshort/date-month](https://github.com/anthonyshort/date-month) – Get month formats from a date object. eg. January, Jan, etc.

<a name="wiki-array-utilities"></a>
## [Array Utilities](#array-utilities)

* [bredele/sweep](https://github.com/bredele/sweep) - spread operator
* [javascript/sorted-array](https://github.com/javascript/sorted-array) - An implementation of John von Neumann's sorted arrays in JavaScript. Implements insertion sort and binary search for fast insertion and deletion.
* [jb55/last](https://github.com/jb55/last) - return the last element of an array
* [jb55/pickrand](https://github.com/jb55/pickrand) - pick a random element
* [component/enumerable](https://github.com/component/enumerable) – enumerable mixin
* [component/range](https://github.com/component/range) – return a range of integers
* [js-coder/range.js](https://github.com/js-coder/range.js) – integer, decimal and letter ranges
* [component/select](https://github.com/component/select) – array filtering
* [component/map](https://github.com/component/map) – array mapping
* [component/sum](https://github.com/component/sum) – sum utility
* [component/min](https://github.com/component/min) – min value utility
* [component/max](https://github.com/component/max) – max value utility
* [component/mean](https://github.com/component/mean) – mean value utility
* [component/variance](https://github.com/component/variance) – variance utility
* [component/standard-deviation](https://github.com/component/standard-deviation) – standard deviation utility
* [component/find](https://github.com/component/find) – find the first matching value
* [component/in-groups-of](https://github.com/component/in-groups-of) – return an array in groups of N
* [component/group-by](https://github.com/component/group-by) – group an array by prop or function
* [retrofox/to-object](https://github.com/retrofox/to-object) – convert to object
* [yields/uniq](https://github.com/yields/uniq) – produce duplicate free array from array
* [timoxley/to-array](https://github.com/timoxley/to-array)  – convert an array-like (e.g. arguments) to an array
* [yields/take](https://github.com/yields/take) – `take([1, 2, 3], 2)` > `[1, 2]`
* [jb55/take-until](https://github.com/jb55/take-until) – `takeUntil([1, 2, 3], function(x){ return x === 3; })` > `[1, 2]`
* [redventures/reduce](https://github.com/redventures/reduce) – array reduce
* [Nami-Doc/contains](https://github.com/Nami-Doc/contains) – checks whether an element is in an array
* [Nami-Doc/unique](https://github.com/Nami-Doc/unique) – filters an array by uniqueness
* [matthewmueller/array](https://github.com/matthewmueller/array) – a more vocal array
* [yields/some](https://github.com/yields/some) – Array some utility
* [yields/every](https://github.com/yields/every) – Array every utility
* [yields/isArray](https://github.com/yields/isArray) – isArray
* [ForbesLindesay/queue](https://github.com/ForbesLindesay/queue) – A queue built from two stacks
* [microjs/bitarray](https://github.com/microjs/bitarray) – A simple bit array/bit field library in pure JavaScript
* [retrofox/cloner](https://github.com/retrofox/cloner) – Clone an array/object
* [aheckmann/sliced](https://github.com/aheckmann/sliced) – A faster alternative to `[].slice.call(arguments)`
* [jkroso/winner](https://github.com/jkroso/winner) – Describe judging criteria and get back a winner
* [hkjels/object-to-array](https://github.com/hkjels/object-to-array) – Return an array from an array-like object
* [charlottegore/binary-search](https://github.com/CharlotteGore/binary-search) – Searches large sorted for values or insertion points.
* [reinpk/zeroes](https://github.com/reinpk/zeroes) – Creates arrays full of zeroes with arbitrary dimensions.
* [kewah/for-each](https://github.com/kewah/for-each) – Iterates an array.
* [javve/natural-sort](https://github.com/javve/natural-sort) – Natural sort algorithm with unicode support.
* [juliangruber/intersect](https://github.com/juliangruber/intersect) – Find the intersection of two arrays.
* [esundahl/flatten](https://github.com/esundahl/flatten) – Flattens a nested array.
* [pazguille/shuffle-array](https://github.com/pazguille/shuffle-array) – Randomize the order of the elements in a given array.
* [marcusandre/unite](https://github.com/marcusandre/unite) – Easily merge arrays into one.
* [helplet/array-range](https://github.com/helplet/array-range) – Python-like range(from, to, steps) to fill arrays.
* [jprichardson/rr](https://github.com/jprichardson/rr) - iterate an array round robin
* [yields/reduce](https://github.com/yields/reduce) - reduce arrays, objects and strings.
* [bmcmahen/cycle](https://github.com/bmcmahen/cycle) - Cycle through an array to select only a particular index and a specified number of neighbours.
* [sindresorhus/negative-array](https://github.com/sindresorhus/negative-array) - Negative array index support using ES6 Proxy. `var a=[1,2,3]; a[-1] //=> 3`
* [wilmoore/to-array.js](https://github.com/wilmoore/to-array.js) - Converts primitives and objects (plain or array-like) to a sensible array representation for Node.js and the browser.
* [wilmoore/sum.js](https://github.com/wilmoore/sum.js) - Sum a list of number literals, nested object property values, or values returned from a custom function for Node.js and the browser.
* [ripplejs/array-observer](https://github.com/ripplejs/array-observer) - Watch an array for changes and emit events
* [sindresorhus/array-shuffle](https://github.com/sindresorhus/array-shuffle) - Randomize the order of items in an array
* [staygrimm/sort-by](https://github.com/staygrimm/sort-by) - Easily generate comparator functions for the native Array.sort() method. Allows for sorting by multiple properties.

<a name="wiki-string-utilities"></a>
## [String Utilities](#string-utilities)
* [brighthas/baseurl](https://github.com/brighthas/baseurl) – get resoure base url for component
* [component/join](https://github.com/component/join) – join a list in a human readable way (`red, green and blue` etc)
* [component/pad](https://github.com/component/pad) – string padding utility, left / right / center
* [component/url](https://github.com/component/url) – url parser
* [ianstormtaylor/email](https://github.com/ianstormtaylor/email) — email parser
* [component/querystring](https://github.com/component/querystring) – simple key / value pair query-string parser and formatter
* [tj/node-querystring](https://github.com/tj/node-querystring) – more advanced nested query-string parser and formatter
* [anchorjs/querystring](https://github.com/anchorjs/querystring) – utilities for dealing with query strings
* [sindresorhus/query-string](https://github.com/sindresorhus/query-string) - parse and stringify URL query strings
* [retrofox/deromanize](https://github.com/retrofox/deromanize) – convert a roman number string to a number
* [component/trim](https://github.com/component/trim) – string trimming utilities
* [jprichardson/string.js](https://github.com/jprichardson/string.js) – string library to strip tags, escape HTML, and decode HTML entities
* [cristiandouce/tags-free](https://github.com/cristiandouce/tags-free) – Strips tags from raw html strings.
* [component/truncate](https://github.com/component/truncate) – string truncation utility
* [timoxley/diff](https://github.com/timoxley/diff) – string diff + patch/apply
* [component/directionality](https://github.com/component/directionality) – RTL and LTR language detection
* [retrofox/standarize](https://github.com/retrofox/standarize) – string standarize utility
* [retrofox/namize](https://github.com/retrofox/namize) – string namize utility
* [heavyk/format](https://github.com/heavyk/format) – printf-like formatting for JavaScript
* [DamonOehlman/wildcard](https://github.com/DamonOehlman/wildcard) – wildcard string matching helper
* [DamonOehlman/formatter](https://github.com/DamonOehlman/formatter) – Simple String Variable Replacement Formatter
* [yields/wordwrap](https://github.com/yields/wordwrap) – Word wrap utility
* [yields/capitalize](https://github.com/yields/capitalize) – Capitalize
* [nbubna/Case](https://github.com/nbubna/Case) - Identify, flip or convert string case (camel, snake, squish, upper, lower, title, capital, sentence). easy to extend with custom case conversions.
* [jb55/base64](https://github.com/jb55/base64) – window.{btoa,atob} compatible base64 encode/decode
* [ForbesLindesay/base64](https://github.com/ForbesLindesay/base64) – base64 encode/decode
* [jb55/utf8](https://github.com/jb55/utf8) – Base64 encoded utf8 strings
* [ForbesLindesay/utf8-encode](https://github.com/ForbesLindesay/utf8-encode) – Encode strings in UTF8
* [ForbesLindesay/utf8-decode](https://github.com/ForbesLindesay/utf8-decode) – Decode strings from UTF8
* [ForbesLindesay/base64-encode](https://github.com/ForbesLindesay/base64-encode) – base-64 encode strings
* [ForbesLindesay/base64-decode](https://github.com/ForbesLindesay/base64-decode) – decode base-64 strings
* [jjclark1982/markdown](https://github.com/jjclark1982/markdown) – Markdown parser
* [timoxley/sift](https://github.com/timoxley/sift) – fast string distance (SIFT) algorithm
* [danzajdband/tokenizer](https://github.com/danzajdband/tokenizer) – Base tokenizer
* [danzajdband/aggressive-tokenizer](https://github.com/danzajdband/aggressive-tokenizer) – Aggressive tokenizer
* [danzajdband/regexp-tokenizer](https://github.com/danzajdband/regexp-tokenizer) – Regexp tokenizer
* [yields/slug](https://github.com/yields/slug) – slug generator
* [pid/speakingurl](https://github.com/pid/speakingurl) – slug generator with a lot of configurable options
* [chieffancypants/excerpt](https://github.com/chieffancypants/excerpt) – Extract an excerpt of text that matches a given string
* [ramitos/sgen](https://github.com/ramitos/sgen) – random string generator
* [ramitos/tld.js](https://github.com/ramitos/tld.js) – get the tld from an url
* [ramitos/domain.js](https://github.com/ramitos/domain.js) – get the domain from an url
* [ramitos/subdomain.js](https://github.com/ramitos/subdomain.js) – get the subdomain from an url
* [publicclass/range](https://github.com/publicclass/range) – parse a range from a string (ex. "0...10")
* [retrofox/remove](https://github.com/retrofox/remove) – remove items from array
* [hughsk/special-html](https://github.com/hughsk/special-html) – converts special UTF-8 characters in a string to their HTML escape code equivalents
* [matthewmueller/increment](https://github.com/matthewmueller/increment) – increment strings. good for keeping slugs unique.
* [brighthas/jade](https://github.com/brighthas/jade) – visionmedia's jade, for browser.
* [anthonyshort/event-splitter](https://github.com/anthonyshort/event-splitter) – Split events strings like Backbone does, eg. 'click .foo > ul'
* [marcelklehr/diff_match_patch](https://github.com/marcelklehr/diff_match_patch) – The famous [Diff, Match and Patch library](https://code.google.com/p/google-diff-match-patch/) for Plain Text by Neil Fraser, even supports fuzzy patch!
* [KenanY/levenshtein](https://github.com/KenanY/levenshtein) – Levenshtein string difference.
* [kaerus-component/urlparser](https://github.com/kaerus-component/urlparser) – Url to object and back
* [kaerus-component/base64](https://github.com/kaerus-component/base64) – Base64 encoder/decoder with URL support.
* [Nami-Doc/to-camel-case](https://github.com/Nami-Doc/to-camel-case) – Convert string to camel case.
* [juliangruber/browser-split](https://github.com/juliangruber/browser-split) – Cross browser String#split implementation.
* [TooTallNate/spotify-uri](https://github.com/TooTallNate/spotify-uri) – Parse the various Spotify URI formats into Objects
* [mathiasbynens/jsesc](https://github.com/mathiasbynens/jsesc) – A JavaScript library for escaping JavaScript strings while generating the shortest possible valid ASCII-only output
* [mathiasbynens/cssesc](https://github.com/mathiasbynens/cssesc) – A JavaScript library for escaping text for use in CSS string literals or identifiers while generating the shortest possible valid ASCII-only output
* [mathiasbynens/rot](https://github.com/mathiasbynens/rot) – Perform simple rotational letter substitution (such as ROT-13) in JavaScript
* [mathiasbynens/bacon-cipher](https://github.com/mathiasbynens/bacon-cipher) – A robust JavaScript implementation of Bacon’s cipher, a.k.a. the Baconian cipher
* [mathiasbynens/quoted-printable](https://github.com/mathiasbynens/quoted-printable) – A robust JavaScript implementation of the `Quoted-Printable` content transfer encoding as defined by RFC 2045, using UTF-8 for any non-ASCII symbols
* [mathiasbynens/swapcase](https://github.com/mathiasbynens/swapcase) – A letter case swapper with full Unicode support, i.e. based on the official Unicode case folding mappings
* [chenglou/phone-parser](https://github.com/chenglou/phone-parser) – Parse the phone input into an output format of your choice. Good for formatting a user input.
* [mathiasbynens/regenerate](https://github.com/mathiasbynens/regenerate) – Easily generate JavaScript-compatible regular expressions based on a given set of Unicode symbols or code points.
* [mathiasbynens/esrever](https://github.com/mathiasbynens/esrever) – Esrever is a Unicode-aware string reverser written in JavaScript. It allows you to easily reverse any string of Unicode symbols, while handling combining marks and astral symbols just fine.
* [bestiejs/punycode.js](https://github.com/bestiejs/punycode.js) – A robust Punycode converter that fully complies to RFC 3492 and RFC 5891, and works on nearly all JavaScript platforms.
* [mathiasbynens/utf8.js](https://github.com/mathiasbynens/utf8.js) – A well-tested UTF-8 encoder/decoder in JavaScript.
* [mathiasbynens/wtf-8](https://github.com/mathiasbynens/wtf-8) – A well-tested WTF-8 encoder/decoder in JavaScript.
* [mathiasbynens/ibm866](https://github.com/mathiasbynens/ibm866) – A robust JavaScript implementation of the ibm866 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-10](https://github.com/mathiasbynens/iso-8859-10) – A robust JavaScript implementation of the iso-8859-10 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-13](https://github.com/mathiasbynens/iso-8859-13) – A robust JavaScript implementation of the iso-8859-13 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-14](https://github.com/mathiasbynens/iso-8859-14) – A robust JavaScript implementation of the iso-8859-14 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-15](https://github.com/mathiasbynens/iso-8859-15) – A robust JavaScript implementation of the iso-8859-15 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-16](https://github.com/mathiasbynens/iso-8859-16) – A robust JavaScript implementation of the iso-8859-16 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-2](https://github.com/mathiasbynens/iso-8859-2) – A robust JavaScript implementation of the iso-8859-2 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-3](https://github.com/mathiasbynens/iso-8859-3) – A robust JavaScript implementation of the iso-8859-3 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-4](https://github.com/mathiasbynens/iso-8859-4) – A robust JavaScript implementation of the iso-8859-4 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-5](https://github.com/mathiasbynens/iso-8859-5) – A robust JavaScript implementation of the iso-8859-5 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-6](https://github.com/mathiasbynens/iso-8859-6) – A robust JavaScript implementation of the iso-8859-6 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-7](https://github.com/mathiasbynens/iso-8859-7) – A robust JavaScript implementation of the iso-8859-7 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-8](https://github.com/mathiasbynens/iso-8859-8) – A robust JavaScript implementation of the iso-8859-8 character encoding as defined by the Encoding Standard
* [mathiasbynens/iso-8859-8-i](https://github.com/mathiasbynens/iso-8859-8-i) – A robust JavaScript implementation of the iso-8859-8-i character encoding as defined by the Encoding Standard
* [mathiasbynens/koi8-r](https://github.com/mathiasbynens/koi8-r) – A robust JavaScript implementation of the koi8-r character encoding as defined by the Encoding Standard
* [mathiasbynens/koi8-u](https://github.com/mathiasbynens/koi8-u) – A robust JavaScript implementation of the koi8-u character encoding as defined by the Encoding Standard
* [mathiasbynens/macintosh](https://github.com/mathiasbynens/macintosh) – A robust JavaScript implementation of the macintosh character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1250](https://github.com/mathiasbynens/windows-1250) – A robust JavaScript implementation of the windows-1250 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1251](https://github.com/mathiasbynens/windows-1251) – A robust JavaScript implementation of the windows-1251 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1252](https://github.com/mathiasbynens/windows-1252) – A robust JavaScript implementation of the windows-1252 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1253](https://github.com/mathiasbynens/windows-1253) – A robust JavaScript implementation of the windows-1253 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1254](https://github.com/mathiasbynens/windows-1254) – A robust JavaScript implementation of the windows-1254 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1255](https://github.com/mathiasbynens/windows-1255) – A robust JavaScript implementation of the windows-1255 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1256](https://github.com/mathiasbynens/windows-1256) – A robust JavaScript implementation of the windows-1256 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1257](https://github.com/mathiasbynens/windows-1257) – A robust JavaScript implementation of the windows-1257 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-1258](https://github.com/mathiasbynens/windows-1258) – A robust JavaScript implementation of the windows-1258 character encoding as defined by the Encoding Standard
* [mathiasbynens/windows-874](https://github.com/mathiasbynens/windows-874) – A robust JavaScript implementation of the windows-874 character encoding as defined by the Encoding Standard
* [mathiasbynens/x-mac-cyrillic](https://github.com/mathiasbynens/x-mac-cyrillic) – A robust JavaScript implementation of the x-mac-cyrillic character encoding as defined by the Encoding Standard
* [mathiasbynens/strip-combining-marks](https://github.com/mathiasbynens/strip-combining-marks) – Easily remove Unicode combining marks from strings.
* [eldargab/translit](https://github.com/eldargab/translit) - Text transliteration util
* [eldargab/print.js](https://github.com/eldargab/print.js) - Format function for printing html, urls, etc
* [segmentio/top-domain](https://github.com/segmentio/top-domain) — Finds the "top" domain for a given URL.
* [ianstormtaylor/closest-match](https://github.com/ianstormtaylor/closest-match) — Find the closest match for a string from an array of matches, using string distance.
* [ianstormtaylor/correct-email](https://github.com/ianstormtaylor/correct-email) — Correct common misspellings in an email address, based on Kicksend's Mailcheck library.
* [jwerle/sregex](https://github.com/jwerle/sregex) - simple string regular expression that exposes matches in defined variables
* [ianstormtaylor/case](https://github.com/ianstormtaylor/case) - Simple case detection and conversion for strings.
* [ianstormtaylor/to-no-case](https://github.com/ianstormtaylor/to-no-case) - Remove an existing case from a string.
* [ianstormtaylor/to-camel-case](https://github.com/ianstormtaylor/to-camel-case) - Convert a string to camel-case.
* [ianstormtaylor/to-capital-case](https://github.com/ianstormtaylor/to-capital-case) - Convert a string to capital-case.
* [ianstormtaylor/to-constant-case](https://github.com/ianstormtaylor/to-constant-case) - Convert a string to constant-case.
* [ianstormtaylor/to-dot-case](https://github.com/ianstormtaylor/to-dot-case) - Convert a string to dot-case.
* [ianstormtaylor/to-lower-case](https://github.com/ianstormtaylor/to-lower-case) - Convert a string to lower-case.
* [ianstormtaylor/to-sentence-case](https://github.com/ianstormtaylor/to-sentence-case) - Convert a string to sentence-case.
* [ianstormtaylor/to-slug-case](https://github.com/ianstormtaylor/to-slug-case) - Convert a string to slug-case.
* [ianstormtaylor/to-snake-case](https://github.com/ianstormtaylor/to-snake-case) - Convert a string to casnakeel-case.
* [ianstormtaylor/to-space-case](https://github.com/ianstormtaylor/to-space-case) - Convert a string to space-case.
* [ianstormtaylor/to-title-case](https://github.com/ianstormtaylor/to-title-case) - Convert a string to title-case.
* [ianstormtaylor/to-upper-case](https://github.com/ianstormtaylor/to-upper-case) - Convert a string to upper-case.
* [ianstormtaylor/to-inverse-case](https://github.com/ianstormtaylor/to-inverse-case) - Inverse the case of a string.
* [sindresorhus/slash](https://github.com/sindresorhus/slash) - Convert Windows backslash paths to slash paths
* [rabidmachine9/reverse-regex](https://github.com/rabidmachine9/reverse-regex) - Produce valid strings from regex
* [segmentio/is-hsl-color](https://github.com/segmentio/is-hsl-color) - Loosely check whether a string is an HSL(A) color string.
* [segmentio/is-rbg-color](https://github.com/segmentio/is-rbg-color) - Loosely check whether a string is an RGB(A) color string.
* [segmentio/is-hex-color](https://github.com/segmentio/is-hex-color) - Check whether a string is a hex color.
* [oncletom/tld](https://github.com/oncletom/tld.js) - JavaScript API to work against complex domain names, subdomains and URIs.
* [wilmoore/brackets2dots.js](https://github.com/wilmoore/brackets2dots.js) - Convert string with bracket notation to dot property notation for Node.js and the browser.
* [wilmoore/dotsplit.js](https://github.com/wilmoore/dotsplit.js) - Transform dot (`.`) delimited strings to array of strings for Node.js and the browser.
* [javve/to-string](https://github.com/javve/to-string) - A minimal Javascript component for converting anything to a string.
* [juliangruber/find-urls](https://github.com/juliangruber/find-urls) - Find all urls in a string
* [sindresorhus/to-single-quotes](https://github.com/sindresorhus/to-single-quotes) - Convert matching double-quotes to single-quotes: `I "love" unicorns` => `I 'love' unicorns`
* [sindresorhus/to-double-quotes](https://github.com/sindresorhus/to-double-quotes) - Convert matching single-quotes to double-quotes: `I 'love' unicorns` => `I "love" unicorns`
* [segmentio/substitute](https://github.com/segmentio/substitute) - `('name: :name', { name: 'john' }) // => "name: john"`
* [sindresorhus/get-urls](https://github.com/sindresorhus/get-urls) - Get all urls in a string
* [ripplejs/interpolate](https://github.com/ripplejs/interpolate) - Interpolate a string using data, params, filters
* [ripplejs/expression](https://github.com/ripplejs/expression) - Run JS expressions and pass in context
* [sindresorhus/multiline](https://github.com/sindresorhus/multiline) - Multiline strings in JavaScript
* [sindresorhus/strip-indent](https://github.com/sindresorhus/strip-indent) - Strip leading whitespace from every line in a string
* [sindresorhus/string-length](https://github.com/sindresorhus/string-length) - Get the real length of a string by correctly counting astral symbols
* [sk7/startswith](https://github.com/sk7/startswith) - Check if string starts with a certain string, optionally ignoring case
* [sk7/endswith](https://github.com/sk7/endswith) - Check if string ends with a certain string, optionally ignoring case
* [wooorm/direction](https://github.com/wooorm/direction) – RTL, LTR, and neutral language detection
* [wooorm/stemmer](https://github.com/wooorm/stemmer) – The Porter Stemmer algorithm
* [wooorm/metaphone](https://github.com/wooorm/metaphone) – The Metaphone algorithm (by Lawrence Philips)
* [wooorm/double-metaphone](https://github.com/wooorm/double-metaphone) – The Double Metaphone algorithm (by Lawrence Philips)
* [wooorm/dice-coefficient](https://github.com/wooorm/dice-coefficient) – Sørensen–Dice coefficient (string difference) algorithm.

<a name="wiki-number-utilities"></a>
## [Number Utilities](#number-utilities)

* [component/humanize-number](https://github.com/component/humanize-number) – humanize numbers (`1000 -> 1,000`)
* [jb55/humanize-string](https://github.com/jb55/humanize-string) – humanize strings (`camelCase -> Camel case`)
* [componitable/format-number](https://github.com/componitable/format-number) – format numbers as strings with ',' separators and currency etc
* [danzajdband/random](https://github.com/danzajdband/random) – generate random numbers
* [ForbesLindesay/seed-random](https://github.com/ForbesLindesay/seed-random) – generate random numbers with a seed
* [retrofox/romanize](https://github.com/retrofox/romanize) – convert a number to a roman number string
* [tmcw/simple-statistics](https://github.com/tmcw/simple-statistics) – descriptive statistics for the browser
* [KenanY/prime](https://github.com/KenanY/prime) – Primality test
* [adamwdraper/Numeral-js](https://github.com/adamwdraper/Numeral-js) – Library for formatting and manipulating numbers
* [puckey/pad-number](https://github.com/puckey/pad-number) – convert a number to a string with n leading zeroes.
* [KenanY/isInteger](https://github.com/KenanY/isInteger) – Check if a number is an integer
* [nmussy/readint](https://github.com/nmussy/readint) – Localized written number parsing
* [marcusandre/zeroize](https://github.com/marcusandre/zeroize) – Prepend numbers with a leading-zero
* [helplet/number-range](https://github.com/helplet/number-range) – Make sure a number is in range
* [jprichardson/stochasm](https://github.com/jprichardson/stochasm) - Generate stochastic (random) functions governed by the normal distribution.
* [hkjels/fibonacci](https://github.com/hkjels/fibonacci) - Generate first nth integers of the Fibonacci sequence
* [hkjels/is-fibonacci](https://github.com/hkjels/is-fibonacci) - Fibonacci number validation
* [sindresorhus/unique-random](https://github.com/sindresorhus/unique-random) - Generate random numbers that are consecutively unique
* [ramitos/abbr_number](https://github.com/ramitos/abbr_number) - abbreviate a number (ex 1000 == '1k') (based on [Numeral.js](https://github.com/adamwdraper/Numeral-js))
* [gamtiq/numgen](https://github.com/gamtiq/numgen) - Creates objects that generate number sequences
* [anthonyshort/number-price](https://github.com/anthonyshort/number-price) - Takes a number and returns a short or long format price eg. 1.5 ->
* [bmcustodio/pretty-exponential](https://github.com/bmcustodio/pretty-exponential) - [`Number.prototype.toExponential`](http://goo.gl/pcx1Tl) made beautiful: `-1.243e+21` ⇒ `-1.243×10²¹`.
* [sindresorhus/parse-ms](https://github.com/sindresorhus/parse-ms) - Parse milliseconds into an object
* [sindresorhus/pretty-ms](https://github.com/sindresorhus/pretty-ms) - Convert milliseconds to a human readable string: `1337000000` ➔ `15d 11h 23m 20s`

<a name="wiki-object-utilities"></a>
## [Object Utilities](#object-utilities)

* [anchorjs/class](https://github.com/anchorjs/class) – provides object-oriented programming techniques
* [yields/merge](https://github.com/yields/merge) – merge two objects
* [component/merge-descriptors](https://github.com/component/merge-descriptors) - merge two objects using their descriptors
* [gorillatron/extend](https://github.com/gorillatron/extend) – extending/merging objects
* [component/object](https://github.com/component/object) – object utilities (keys, values, etc)
* [component/clone](https://github.com/component/clone) – object clone utility
* [logicalparadox/goodwin](https://github.com/logicalparadox/goodwin) – deep object inspection and modification given a stringed path
* [avetisk/defaults](https://github.com/avetisk/defaults) – merge properties of an object to another if they're undefined
* [brynbellomy/watch](https://github.com/brynbellomy/watch) – Object.watch polyfill for binding callbacks to changes on objects
* [yields/opts](https://github.com/yields/opts) – a tiny function to create "options" objects for libs that don't use [Configurable](https://github.com/tj/configurable.js)
* [techjacker/isfunction](https://github.com/techjacker/isfunction) – check if variable is a function
* [matthewmueller/isObject](https://github.com/matthewmueller/isObject) – check if variable is an object
* [eldargab/reuse.js](https://github.com/eldargab/reuse.js) – Utility for mixing, extending and configuring objects
* [pazguille/oops.js](https://github.com/pazguille/oops.js) – Oops! JS is an Object Oriented JavaScript Library
* [shannonmoeller/copier.js](https://github.com/shannonmoeller/copier.js) – Copies the enumerable properties of one or more objects to a target object
* [matthewp/keys](https://github.com/matthewp/keys) – Cross-browser Object.keys
* [jkroso/equals](https://github.com/jkroso/equals) – Check if two values are deeply equivalent
* [matthewp/is](https://github.com/matthewp/is) – Egal function, based on ES6 Object.is
* [kenkouot/namespacer](https://github.com/kenkouot/namespacer) – convenience utility for namespace applications
* [segmentio/extend](https://github.com/segmentio/extend) – extend, just like in [underscore](http://underscorejs.org/).
* [segmentio/alias](https://github.com/segmentio/alias) – change an objects keys to new keys.
* [wilmoore/selectn](https://github.com/wilmoore/selectn) – Select n-levels deep into an object by providing a dot/bracket-notation query string.
* [kewah/for-in](https://github.com/kewah/for-in) – Iterates an object.
* [nathan7/camelize](https://github.com/nathan7/camelize) – Convert object keys to camel-case.
* [nathan7/snakeize](https://github.com/nathan7/snakeize) – Convert object keys from camel-case to underscore-style (snake case).
* [manuelstofer/json-pointer](https://github.com/manuelstofer/json-pointer) – Some utilities for JSON pointers described by RFC 6901
* [pluma/mixed](https://github.com/pluma/mixed) – Turn any constructor into a mixin.
* [simov/deep-copy](https://github.com/simov/deep-copy) – Deep copy any object or array.
* [pluma/assimilate](https://github.com/pluma/assimilate) – Extend / merge objects, deep or shallow.
* [enricomarino/globalize](https://github.com/enricomarino/globalize) – Globalize object properties.
* [timoxley/setter](https://github.com/timoxley/setter) – Create setter functions from paths ala to-function
* [gamtiq/basespace](https://github.com/gamtiq/basespace) – Functions to create namespaces inside objects.
* [kewah/mixin](https://github.com/kewah/mixin) – ES5 compatible mixin.
* [gamtiq/mixing](https://github.com/gamtiq/mixing) – Functions to mix objects.
* [stagas/traverse-object](https://github.com/stagas/traverse-object) - Breadth & depth first object traversal.
* [jwerle/draft](https://github.com/jwerle/draft) - Give your objects and models schemas
* [wryk/properties](https://github.com/wryk/properties) - Defines new or modifies existing properties on an object with descriptor and configured descriptor property
* [eldargab/json-stable-stringify](https://github.com/eldargab/json-stable-stringify) - deterministic JSON.stringify() to get deterministic hashes from stringified results
* [basicdays/clone](https://github.com/basicdays/clone) - Copies an object into a new one.
* [ianstormtaylor/map](https://github.com/ianstormtaylor/map) - Map an array or object.
* [ianstormtaylor/reduce](https://github.com/ianstormtaylor/reduce) - Reduce an array or object.
* [segmentio/obj-case](https://github.com/segmentio/obj-case) - Work with objects of different cased keys.
* [eivindfjeldstad/dot](https://github.com/eivindfjeldstad/dot) - Get and set nested object properties with a string path
* [lisandropodesta/type-tool](https://github.com/lisandropodesta/type-tool) – Flexible type checking
* [cristiandouce/merge-util](https://github.com/cristiandouce/merge-util) – Deep merge object utility
* [yeoman/stringify-object](https://github.com/yeoman/stringify-object) - Stringify an object/array like JSON.stringify just without all the double-quotes
* [sindresorhus/object-values](https://github.com/sindresorhus/object-values) - Get the values of an object
* [ripplejs/path-observer](https://github.com/ripplejs/path-observer) - Watch an objects keypath for changes and emit events
* [ripplejs/keypath](https://github.com/ripplejs/keypath) - Get a value from an object using a keypath eg. 'foo.bar.baz'
* [mikeric/sightglass](https://github.com/mikeric/sightglass) - Observable keypath engine.
* [bredele/wedge](https://github.com/bredele/wedge) – Slice utility for objects and arrays
* [airportyh/getprop](https://github.com/airportyh/getprop) - Property getter for objects which supports nesting i.e. x.y.z
* [ericgj/d3-rebind](https://github.com/ericgj/d3-rebind) - d3's [rebind](https://github.com/mbostock/d3/wiki/Internals#rebind), used for delegation. Defers to d3.rebind if available.
* [tetsuo/mengene](https://github.com/tetsuo/mengene) - mangle/unmangle property names.

<a name="wiki-math-utilities"></a>
## [Math Utilities](#math-utilities)

* [josdejong/mathjs](https://github.com/josdejong/mathjs) – An extensive math library for JavaScript and Node.js
* [DamonOehlman/isomath](https://github.com/DamonOehlman/isomath) – Isometric Math Helpers
* [component/ellipse](https://github.com/component/ellipse) – Generates an array of the coordinate points into the given area along ellipse
* [cvdlab/simplexn](https://github.com/cvdlab/simplexn) – dimension-independent geometric kernel based on simplicial complex
* [cvdlab/plasm](https://github.com/cvdlab/plasm) – JavaScript Programming Language for Solid Modeling
* [cvdlab/plasm-fun](https://github.com/cvdlab/plasm-fun) – JavaScript functional PLaSM
* [KenanY/gcd](https://github.com/KenanY/gcd) – Greatest common denominator
* [KenanY/lcm](https://github.com/KenanY/lcm) – Least common multiple
* [pazguille/euclidean](https://github.com/pazguille/euclidean) – Calculates the distance between two points.
* [bmcmahen/linear-conversion](https://github.com/bmcmahen/linear-conversion) - Simple linear conversions from one number range to another.
* [the-swerve/linear-partitioning](https://github.com/the-swerve/linear-partitioning) - Linear bin-packing algorithm
* [KenanY/factorial](https://github.com/KenanY/factorial) – Get factorial of a number
* [jprichardson/least-squares](https://github.com/jprichardson/least-squares) - linear least squares regression analysis
* [bmcmahen/scale-to-bounds](https://github.com/bmcmahen/scale-to-bounds) - scale to maximum dimensions while maintaining the original aspect ratio.
* [math-utils/cumulative-moving-average](https://github.com/math-utils/cumulative-moving-average)
* [math-utils/wilson-score](https://github.com/math-utils/wilson-score) - better than just averages
* [math-utils/area-polygon](https://github.com/math-utils/area-polygon) - calculate the area of a simple 2D polygon given its vertices
* [wilmoore/sum.js](https://github.com/wilmoore/sum.js) - Sum a list of number literals, nested object property values, or values returned from a custom function for Node.js and the browser.
* [abpetkov/percentage-calc](https://github.com/abpetkov/percentage-calc) - Make percentage calculations with ease
* [xcoderzach/touch-velocity](https://github.com/xcoderzach/touch-velocity) - Calculate the velocity of things
* [abpetkov/closest-num](https://github.com/abpetkov/closest-num) - Find the closest number in an array
* [llinares/angle-convert](https://github.com/llinares/angle-convert) - Convert radians to degrees and back.
* [llinares/isometric-convert](https://github.com/llinares/isometric-convert) - Convert isometric to cartesian coordinates and back.
* [pygy/underscoreDeepExtend](https://github.com/pygy/underscoreDeepExtend) - A "deep extend" implementation for underscore, lodash and friends.


<a name="database-utilities"></a>
## [Database Utilities](#database-utilities)

* [iwillwen/mindb](https://github.com/iwillwen/mindb) - Database on JavaScript
* [kaerus-component/arango](https://github.com/kaerus-component/arango) – ArangoDB ODM client
* [triAGENS/ArangoDB-JavaScript](https://github.com/triAGENS/ArangoDB-JavaScript) – ArangoDB Javascript/NodeJS Client
* [manuelstofer/qry](https://github.com/manuelstofer/qry) – Creates match functions from MongoDB query objects.
* [lvivier/firebase](https://github.com/lvivier/firebase) - Loads Firebase client asynchronously as a component

<a name="debugging-utilities"></a>
## [Debugging Utilities](#debugging-utilities)

* [mperdeck/jsnlog.js](https://github.com/mperdeck/jsnlog.js) – Tiny JavaScript logging library, simple and well documented. Lots of options to filter logging data. Sends log data to the server using AJAX.
* [tj/debug](https://github.com/tj/debug) – conditional debugging instrumentation
* [component/dev](https://github.com/component/dev) – associate objects to DOM elements in development for web inspector inspection
* [juliangruber/stream-debug](https://github.com/juliangruber/stream-debug) – Debug streams.
* [philbooth/get-off-my-log](https://github.com/philbooth/get-off-my-log) – JavaScript logging library for node and browser.
* [ddo/dlog](https://github.com/ddo/dlog) – a Simple & Beautiful Logging for Browser.

<a name="performance-utilities"></a>
## [Performance Utilities](#performance-utilities)

* [component/trace](https://github.com/component/trace) – client-side tracing for performance analysis in production
* [component/network](https://github.com/component/network) – measure network latency to make dynamic adjustments to the content served
* [whirlibulf/stats.js](https://github.com/whirlibulf/stats.js) - mrdoob's stats.js as a component
* [lsvx/postpone](https://github.com/lsvx/postpone) - postpone the loading of resources that are not visible on screen

<a name="wiki-webgl"></a>
## [WebGL](#webgl)

* [cvdlab/three](https://github.com/cvdlab/three) – Three.js component
* [cvdlab/three-detector](https://github.com/cvdlab/three-detector) – Three.js detector component
* [cvdlab/three-stats](https://github.com/cvdlab/three-stats) – Three.js stats component
* [cvdlab/three-trackball](https://github.com/cvdlab/three-trackball) – Three.js trackball component
* [enricomarino/webgl-context](https://github.com/enricomarino/webgl-context) – WebGL Context component
* [enricomarino/webgl-attribute](https://github.com/enricomarino/webgl-attribute) – WebGL Attribute component
* [enricomarino/webgl-uniform](https://github.com/enricomarino/webgl-uniform) – WebGL Uniform component
* [enricomarino/webgl-shader](https://github.com/enricomarino/webgl-shader) – WebGL Shader component
* [enricomarino/webgl-program](https://github.com/enricomarino/webgl-program) – WebGL Program component
* [enricomarino/webgl-model](https://github.com/enricomarino/webgl-model) – WebGL Model component


<a name="wiki-canvas"></a>
## [Canvas](#canvas)

* [brighthas/window2canvas](https://github.com/brighthas/window2canvas) - window mouse position transform to canvas position.
* [component/flip](https://github.com/component/flip) – flip helper
* [component/rotate](https://github.com/component/rotate) – rotation helper with origin support, expressed in rad or deg
* [component/pipe](https://github.com/component/pipe) – draw a pipe between two points
* [tj/histogram](https://github.com/tj/histogram) – generate histograms from arbitrary data
* [component/histogram](https://github.com/component/histogram) – generate photo histograms with canvas
* [component/chart](https://github.com/component/chart) – charting library
* [component/rounded-rect](https://github.com/component/rounded-rect) – rounded rectangles
* [component/sparkline](https://github.com/component/sparkline) – tiny spark line graphs
* [component/pie](https://github.com/component/pie) – pie charts
* [component/piecon](https://github.com/component/piecon) – pie charts for favicons
* [component/noticon](https://github.com/component/noticon) – favicon notification bubbles
* [component/sketch](https://github.com/component/sketch) – turn a canvas into a sketch pad
* [component/convolve](https://github.com/component/convolve) – canvas convolution filter (sharpen, blur, emboss etc)
* [danzajdband/zelig](https://github.com/danzajdband/zelig) – classic convolution filters on top of component/convolve
* [graphicsjs/draw-circle](https://github.com/graphicsjs/draw-circle) – draw circle on canvas
* [graphicsjs/draw-rect](https://github.com/graphicsjs/draw-rect) – draw rectangle on canvas
* [graphicsjs/draw-round-rect](https://github.com/graphicsjs/draw-round-rect) – draw rounded rectangle on canvas
* [graphicsjs/draw-ellipse](https://github.com/graphicsjs/draw-ellipse) – draw ellipse on canvas
* [component/focus](https://github.com/component/focus) – image focal point detection
* [component/style](https://github.com/component/style) – style canvas renders using CSS
* [Swatinem/style-canvas](https://github.com/Swatinem/style-canvas) – style canvas renders using CSS with common SVG properties
* [microjs/simplify](https://github.com/microjs/simplify) – polyline simplification utility
* [microjs/simplify-2D](https://github.com/microjs/simplify-2D) – 2D polyline simplification utility
* [microjs/simplify-3D](https://github.com/microjs/simplify-3D) – 3D polyline simplification utility
* [component/simplify](https://github.com/component/simplify) – path simplification utility
* [component/autoscale-canvas](https://github.com/component/autoscale-canvas) – retina-enable an HTML canvas according to `devicePixelRatio`
* [timoxley/canvas-noise](https://github.com/timoxley/canvas-noise) – generate noise
* [bencevans/canvas-battery](https://github.com/bencevans/canvas-battery) – Battery Charge Gauge
* [hughsk/opaque](https://github.com/hughsk/opaque) – detect if an image/canvas element contains any transparent pixels
* [charlottegore/bezier](https://github.com/charlottegore/bezier) – Bezier Curve generator, including renderToCanvas()
* [scottcorbett/histogram](https://github.com/scottcorbett/histogram) – Create image histograms from DOM imgs or canvas objects
* [scottcorbett/photopop](https://github.com/scottcorbett/photopop) – Extensible image editing component.
* [weiyongqing123/createjs](https://github.com/weiyongqing123/createjs) – createjs component,include EASELJS TWEENJS SOUNDJS PRELOADJS.
* [bmcmahen/canvas-text-wrap](https://github.com/bmcmahen/canvas-text-wrap) - Text wrapping for canvas.
* [code42day/plumper](https://github.com/code42day/plumper) - make your polylines look fat using routeboxer
* [lisandropodesta/polygons](https://github.com/lisandropodesta/polygons) – Polygons painting
* [lisandropodesta/canvas-tool](https://github.com/lisandropodesta/canvas-tool) – Canvas helper and primitives serializer
* [staygrimm/image2canvas](https://github.com/staygrimm/image2canvas) – Convert an image element to a canvas element

<a name="svg"></a>
## [SVG](#svg)

* [wout/svg.js](https://github.com/wout/svg.js) - A lightweight library for manipulating and animating SVG.
* [matthewmueller/svg](https://github.com/MatthewMueller/svg) – low-level svg helper
* [matthewmueller/time-series](https://github.com/MatthewMueller/time-series) – simple streaming time series with svg
* [jprichardson/d3-tooltip](https://github.com/jprichardson/d3-tooltip) - a d3 tooltip
* [jprichardson/d3-dragrect](https://github.com/jprichardson/d3-dragrect) - a D3 behavior to create rectangles upon dragging
* [jprichardson/d3-chart](https://github.com/jprichardson/d3-chart) - a simple D3.js chart that supports scatter, bar, and line
* [jprichardson/d3-measure-text](https://github.com/jprichardson/d3-measure-text) - measure the the width and height of SVG text
* [yields/svg-create](https://github.com/yields/svg-create) - create svg elements.
* [amasad/timer](https://github.com/amasad/timer) - countdown timer.
* [ignacioola/pie](https://github.com/ignacioola/pie) - SVG pie chart.

<a name="wiki-shims"></a>
## [Shims](#shims)

* [paulmillr/es6-shim](https://github.com/paulmillr/es6-shim) – ECMAScript 6 (Harmony) compatibility shims for legacy JavaScript engines
* [paulmillr/Array.prototype.find](https://github.com/paulmillr/Array.prototype.find) – ECMAScript 6  `Array.prototype.find` polyfill.
* [paulmillr/Array.prototype.findIndex](https://github.com/paulmillr/Array.prototype.findIndex) – ECMAScript 6 `Array.prototype.findIndex` polyfill.
* [eriwen/smap.js](https://github.com/eriwen/smap.js) – A forward polyfill for ES6 Maps
* [eriwen/es6-map-shim](https://github.com/eriwen/es6-map-shim) – Destructive, slow ES6 Map shim that follows the very latest spec
* [paulmillr/console-polyfill](https://github.com/paulmillr/console-polyfill) – Shim for all browser console methods. Makes it safe to do `console.log()`s etc always
* [danmilon/object.keys-shim](https://github.com/danmilon/object.keys-shim) – Object.keys shim
* [enyo/functionbind](https://github.com/enyo/functionbind) – `myFunction.bind()` polyfill
* [anthonyshort/symbol](https://github.com/anthonyshort/symbol) – ES6 Symbol polyfill by [Andrea Giammarchi](http://webreflection.blogspot.com.au/2013/03/simulating-es6-symbols-in-es5.html)
* [mattcg/stopImmediatePropagation](https://github.com/mattcg/stopImmediatePropagation) – Event#stopImmediatePropagation polyfill for Android 2 browser and others
* [gamtiq/object-create-shim](https://github.com/gamtiq/object-create-shim) – Simple shim for ECMAScript 5 `Object.create`
* [gamtiq/isarray-shim](https://github.com/gamtiq/isarray-shim) – Shim for ECMAScript 5 `Array.isArray`
* [gamtiq/es5-micro-shim](https://github.com/gamtiq/es5-micro-shim) - Several shims for ECMAScript 5 functions
* [federicobond/small-datalist-polyfill](https://github.com/federicobond/small-datalist-polyfill) - HTML5 Datalist polyfill
* [gamtiq/array-indexof-shim](https://github.com/gamtiq/array-indexof-shim) – Shim for ECMAScript 5 `Array.prototype.indexOf`
* [fredsterss/swfobject](https://github.com/fredsterss/swfobject) - swfobject component.
* [timoxley/polyfill-webcomponents](https://github.com/timoxley/polyfill-webcomponents) - Custom Elements, ShadowDOM, Templates, Node binding, HTML Imports, etc for Evergreen Browsers.
* [code42day/es5-shim](https://github.com/code42day/es5-shim) - ECMAScript 5 compatibility shims for legacy JavaScript engines
* [sindresorhus/object-assign](https://github.com/sindresorhus/object-assign) - ES6 Object.assign() ponyfill

<a name="wiki-testing"></a>
## [Testing](#testing)

* [jb55/component-testling-ci-example](https://github.com/jb55/component-testling-ci-example) - test components across all browsers on `git push` with testling-ci
* [tj/mocha](https://github.com/tj/mocha) – mocha test framework
* [solid/client](https://github.com/solid/client) – Solid x-browser continuous integration client
* [chaijs/chai](https://github.com/chaijs/chai) - Chai assertion library
* [techjacker/expect.js](https://github.com/techjacker/expect.js) - expect.js assertion library
* [techjacker/Sinon.JS](https://github.com/techjacker/Sinon.JS) - Sinon.JS test spies, stubs and mocks
* [component/assert](https://github.com/component/assert) – C-style assertion library
* [timoxley/assert](https://github.com/timoxley/assert) – node-style assertion library
* [bestander/jasmine](https://github.com/bestander/jasmine/) – A JavaScript Testing Framework
* [xaethos/jasmine-let](https://github.com/xaethos/jasmine-let/) – Lazy variable evaluation for Jasmine specs, inspired by Rspec's let
* [philbooth/spooks.js](https://github.com/philbooth/spooks.js) – a small and simple library for creating unit test spies and mock objects
* [manuelstofer/component-travis-mocha-phantomjs-chai](https://github.com/manuelstofer/component-travis-mocha-phantomjs-chai) – Test setup for components with travis support
* [rowanmanning/proclaim](https://github.com/rowanmanning/proclaim) – A simple assertion library for server and client side JavaScript
* [ericgj/ministub](https://github.com/ericgj/ministub) – Simple test stub utility translated from Ruby's MiniTest
* [ericgj/minispy](https://github.com/ericgj/minispy) – Simple test spy utilities, framework agnostic. Inspection API similar to sinon.js
* [ericgj/realish](https://github.com/ericgj/realish) - Data faking/obfuscation library based on real data
* [geraintluff/tv4](https://github.com/geraintluff/tv4) - Validate objects using JSON Schema draft v4
* [ianstormtaylor/create-event](https://github.com/ianstormtaylor/create-event) — Create an event object cross browser.
* [ianstormtaylor/trigger-event](https://github.com/ianstormtaylor/trigger-event) — Programmatically trigger an event on an element cross browser.
* [jprichardson/terst](https://github.com/jprichardson/terst) - Testing component with a terse syntax.
* [segmentio/protocol](https://github.com/segmentio/protocol) - Testing component used to fake different protocols from the browser.
* [victorquinn/chancejs](https://github.com/victorquinn/chancejs) - Minimalist generator of random strings, numbers, and much more.
* [yields/coverage](https://github.com/yields/coverage) - code coverage on the client
* [yields/instrument](https://github.com/yields/instrument) - code coverage instrumentation on the client
* [wilmoore/sinon-browser-only](https://github.com/wilmoore/sinon-browser-only) - SinonJS browser build.

<a name="wiki-styling"></a>
## [Styling](#styling)

* [tj/styl](https://github.com/tj/styl) – css preprocessor built on rework
* [tj/rework](https://github.com/tj/rework) – css preprocessor
* [tj/rework-mixins](https://github.com/tj/rework-mixins) – rework mixins
- [rework-move-media](https://github.com/reworkcss/rework-move-media) - Aggregate media queries and move them to the end of the CSS file
- [rework-inherit](https://github.com/reworkcss/rework-inherit) - More robust rule extending
- [rework-variables](https://github.com/reworkcss/rework-variables) - Variable support using `$`s
- [autoprefixer](https://github.com/ai/autoprefixer) - Add only actual prefixes for selected browsers
* [microjs/css](https://github.com/microjs/css) – Edit css using JavaScript on the client
* [component/live-css](https://github.com/component/live-css) – see css changes as they happen in development
* [tj/css-parse](https://github.com/tj/css-parse) – css parser
* [tj/css-stringify](https://github.com/tj/css-stringify) – css compiler
* [tj/css](https://github.com/tj/css) – css parser / stringifier
* [mattcg/css3-translate](https://github.com/mattcg/css3-translate) – A tiny, functional CSS3 translation transforms API
* [DamonOehlman/stylar](https://github.com/DamonOehlman/stylar) – Cross browser CSS manipulation
* [DamonOehlman/ratchet](https://github.com/DamonOehlman/ratchet) – CSS3 Transforms Parser and Manipulator
* [DamonOehlman/bedazzle](https://github.com/DamonOehlman/bedazzle) – Manage elaborate CSS3 Transitions using JS
* [ForbesLindesay/comic-sans](https://github.com/ForbesLindesay/comic-sans) – Make all your pages Comic Sans... Inspired by http://youtu.be/OBibXwwLBts (P.S. intended as a joke)
* [brynbellomy/less.js](https://github.com/brynbellomy/less.js) – [cloudhead](https://github.com/cloudhead)'s [LESS.js](https://github.com/cloudhead/less.js) as a component
* [brynbellomy/foresight.js](https://github.com/brynbellomy/foresight.js) – [adamdbradley](https://github.com/adamdbradley)'s little library for "retina" and "non-retina" capability detection and automatic image replacement
* [jasonkuhrt/pin](https://github.com/jasonkuhrt/pin) – Class-based absolute positioning
* [jasonkuhrt/uncollapse](https://github.com/jasonkuhrt/uncollapse) – Class utility for undoing css margin collapsing
* [wilsonpage/sass-import-once](https://github.com/wilsonpage/sass-import-once) – Stops modules being @imported more than once, so that each module can state dependencies
* [enricomarino/foundation](https://github.com/enricomarino/foundation) – Zurb Foundation CSS framework component
* [yuanchuan/style](https://github.com/yuanchuan/style) – Create stylesheets dynamically in javascript
* [yields/skeleton](https://github.com/yields/skeleton) – skeleton's css.
* [yyolk/random-border-style](https://github.com/yyolk/random-border-style) – Return a random CSS `border-style`
* [premasagar/cleanslate](https://github.com/premasagar/cleanslate) – Extreme CSS reset stylesheet, for embedded apps
* [stagas/vendor](https://github.com/stagas/vendor) - Set a css style property with vendor prefixes.
* [jeffcarp/fungible](https://github.com/jeffcarp/fungible) - A simple collection of base CSS classes that let you scaffold HTML pages without writing CSS.
* [ianstormtaylor/css](https://github.com/ianstormtaylor/css) - Simple CSS manipulation.
* [johnalbin/zen-grids](https://github.com/JohnAlbin/zen-grids) - A Sass-based semantic grid system builder.
* [airportyh/barber](https://github.com/airportyh/barber) - Write CSS in JavaScript.
* [airportyh/set-styles](https://github.com/airportyh/set-styles) - Batch-set CSS properties on an element.

<a name="wiki-css-resets"></a>
## [CSS Resets](#css-resets)

* [necolas/normalize.css](https://github.com/necolas/normalize.css) – a modern, html5-ready alternative to css resets
* [johnalbin/normalize-scss](https://github.com/JohnAlbin/normalize-scss) – A Sass/Compass version of Necolas' amazing normalize.css.
* [enricomarino/css-reset](https://github.com/enricomarino/css-reset) – CSS reset component
* [ianstormtaylor/meyer-reset](https://github.com/ianstormtaylor/meyer-reset) – Eric Meyer's CSS reset.
* [ianstormtaylor/reset](https://github.com/ianstormtaylor/reset) – An opinionated CSS reset for web _apps_.
* [jonathanong/button-reset](https://github.com/jonathanong/button-reset) - reset button styles from default browser fugliness

<a name="wiki-templating"></a>
## [Templating](#templating)

* [cayasso/doT](https://github.com/cayasso/doT) – The fastest + concise javascript template engine for nodejs and browsers. Partials, custom delimiters and more.
* [component/reactive](https://github.com/component/reactive) – tiny reactive template engine
* [mikeric/rivets](https://github.com/mikeric/rivets) - Lightweight and powerful data binding + templating engine.
* [tj/minstache](https://github.com/tj/minstache) – minimal mustache templating
* [matthewmueller/hogan](https://github.com/MatthewMueller/hogan) – hogan.js as a component
* [btknorr/ejs](https://github.com/btknorr/ejs) – tj/ejs as a Component
* [colinf/distal](https://github.com/colinf/distal) – distal as a component
* [chjj/marked](https://github.com/chjj/marked) – fast markdown parser / compiler
* [microjs/plates](https://github.com/microjs/plates) – Light-weight, logic-less, DSL-free, templates for all javascript environments!
* [component/format-parser](https://github.com/component/format-parser) – declarative format string parser (`created_at | date:"%Y %M %d"` etc)
* [component/create-element](https://github.com/component/create-element) – Create HTML strings programatically
* [avanwago/stencil](https://github.com/avanwago/stencil) – async ejs style templating
* [manuelstofer/richardparker](https://github.com/manuelstofer/richardparker) – Simple template engine for two way bindings
* [simov/sr-json](https://github.com/simov/sr-json) – JSON parser, render and serializer.
* [simov/sr-pagination](https://github.com/simov/sr-pagination) – Simple pagination generator.
* [component/block](https://github.com/component/block) - Replace block-replace templating
* [tower/template](https://github.com/tower/template) - client-side reactive templates
* [ericgj/uritemplate](https://github.com/ericgj/uritemplate) - RFC6570 URI Templates
* [components/handlebars.js](https://github.com/components/handlebars.js) - Handlebars templates
* [scttnlsn/reactable](https://github.com/scttnlsn/reactable) - Add reactive element to an object
* [yuanchuan/tiny-template](https://github.com/yuanchuan/tiny-template) - A tiny template engine without using `eval` or `new Function`
* [tjb1982/hoquet](https://github.com/tjb1982/hoquet) - simple (client- and server-side) templating based on Clojure's hiccup
* [cristiandouce/render](https://github.com/cristiandouce/render) - Template render utility
* [ripplejs/ripple](https://github.com/ripplejs/ripple) - Minimal reactive views

<a name="wiki-audio"></a>
## [Audio](#audio)

* [component/audio](https://github.com/component/audio) – sleek radial audio player with radial progress
* [jsantell/allen](https://github.com/jsantell/allen) – Utilities for the Web Audio API
* [yields/canplaytype](https://github.com/yields/canplaytype) – Audio canplaytype douchebaggery removed
* [web-audio-components/delay](https://github.com/web-audio-components/delay) – A simple delay/echo effect module for the Web Audio API.
* [web-audio-components/overdrive](https://github.com/web-audio-components/overdrive) – An overdrive/distortion effect module for the Web Audio API.
* [web-audio-components/comb](https://github.com/web-audio-components/comb) – A lowpass comb filter effect module for the Web Audio API.
* [web-audio-components/filter](https://github.com/web-audio-components/filter) – A simplification of Web Audio filters.
* [web-audio-components/simple-reverb](https://github.com/web-audio-components/simple-reverb) – A simple reverb module for the Web Audio API.
* [web-audio-components/white-noise](https://github.com/web-audio-components/white-noise) – A simple white noise generator for the Web Audio API.
* [web-audio-components/pink-noise](https://github.com/web-audio-components/pink-noise) – A simple pink generator for the Web Audio API.
* [stagas/audio-process](https://github.com/stagas/audio-process) - WebAudio script process input node.
* [stagas/mod-parser](https://github.com/stagas/mod-parser) - Module (.mod) parser for JavaScript.
* [stagas/mod-player](https://github.com/stagas/mod-player) - Module (.mod) player for JavaScript.
* [sebpiq/WAAClock](https://github.com/sebpiq/WAAClock) - A comprehensive event scheduling tool for Web Audio API.
* [sebpiq/AudioParam](https://github.com/sebpiq/AudioParam) - Instantiate a real web audio API AudioParam.
* [amasad/howler.js](https://github.com/amasad/howler.js) - JavaScript audio library for the modern web.
* [juliangruber/analyzer](https://github.com/juliangruber/analyzer) - A WebAudio analyzer that does all the nasty plumbing for you.
* [juliangruber/audio-context](https://github.com/juliangruber/audio-context) - A WebAudio Context singleton
* [pazguille/musique](https://github.com/pazguille/musique) - A JavaScript Music Player API to create custom players.

<a name="wiki-video"></a>
## [Video](#video)

* [xufeng123/jekyll-video](https://github.com/xufeng123/jekyll-video) – Video support for jekyll template based web page
* [Contra/whammy](https://github.com/Contra/whammy) – Turn an array of data uris into a WebM video blob
* [wearefractal/recorder](https://github.com/wearefractal/recorder) – Record video tags and media streams
* [yields/video](https://github.com/yields/video) – video api.
* [gwintrob/background-video](https://github.com/gwintrob/background-video) – Add a video background to an element
* [fredsterss/embed-youtube](https://github.com/fredsterss/embed-youtube) - Embed a youtube video with js API support

<a name='feature-detection'></a>
## [Feature Detection](#feature-detection)

* [component-has/input-placeholder](https://github.com/component-has/input-placeholder) - `true` if input placeholder is supported by the browser.
* [component-has/textarea-placeholder](https://github.com/component-has/textarea-placeholder) - `true` if textarea placeholder is supported by the browser.
* [component-has/placeholder](https://github.com/component-has/placeholder) - `true` if placeholder attribute is supported in textarea and input elements.
* [jb55/has-webgl](https://github.com/jb55/has-webgl) – detects if the browser supports webgl
* [jb55/has-box-sizing](https://github.com/jb55/has-box-sizing) - detects if the browsers supports box-sizing
* [jb55/is-box-sizing-reliable](https://github.com/jb55/is-box-sizing-reliable) - checks to see if box-sizing is reliable
* [anthonyshort/has-transitions](https://github.com/anthonyshort/has-transitions) - Detect support for transitions
* [anthonyshort/has-animations](https://github.com/anthonyshort/has-animations) - Detect support for animations
* [component/has-canvas-jpeg](https://github.com/component/has-canvas-jpeg) – check if toDataURL() supports jpegs
* [component-has/canvas](https://github.com/component-has/canvas) - check if canvas is supported.
* [eivindfjeldstad/scrollbar-size](https://github.com/eivindfjeldstad/scrollbar-size) - Detect scrollbar size
* [yields/has-transitions](https://github.com/yields/has-transitions) - detect css3 transition support.
* [slajax/device](https://github.com/slajax/device) - Simple device detection (inspired by express-device)

<a name="wiki-other"></a>
## [Other](#other)
* [hemanth/is-keyword](https://github.com/hemanth/is-keyword) - Check if it's a ES keyword.
* [hemanth/audio-type](https://github.com/hemanth/audio-type) - Detect the audio type of a Buffer/Uint8Array.
* [hemanth/is-mp3](https://github.com/hemanth/is-mp3) - Detect if a given Buffer/Uint8Array is of MP3 type.
* [hemanth/is-ogg](https://github.com/hemanth/is-ogg) - Detect if a given Buffer/Uint8Array is of OGG type.
* [hemanth/is-flac](https://github.com/hemanth/is-flac) - Detect if a given Buffer/Uint8Array is of FLAC type.
* [hemanth/is-m4a](https://github.com/hemanth/is-m4a) - Detect if a given Buffer/Uint8Array is of M4A type.
* [deepak1556/is-mp4](https://github.com/deepak1556/is-mp4) - Check if a given Buffer/Uint8Array is of MP4 type.
* [bredele/wall](https://github.com/bredele/wall) - Express inspired client side web framework to create maintainable and scalable web applications.
* [davidjbradshaw/iframe-resizer](https://github.com/davidjbradshaw/iframe-resizer) - Keep iFrames sized to content (Same and cross domain).
* [davidjbradshaw/imagemap-resizer](https://github.com/davidjbradshaw/imagemap-resizer) - Keep imageMaps sized to images.
* [HydraJS/HydraJS](https://github.com/HydraJS/HydraJS) - Modular Architecture.
* [brighthas/browser-type](https://github.com/brighthas/browser-type) - get browser type and version
* [component/xhr-image](https://github.com/component/xhr-image) - XHR driven `Image` for progress events
* [component/object-url](https://github.com/component/object-url) - x-browser object url support
* [component/each](https://github.com/component/each) - iteration utility
* [bredele/looping](https://github.com/bredele/looping) - key-value iteration utility
* [component/timeout](https://github.com/component/timeout) - timeout function decorator
* [component/timers](https://github.com/component/timers) - timer management for large groups of associated timers
* [component/props](https://github.com/component/props) - parse immediate identifiers from a js expression string
* [aaditmshah/statemachines](https://github.com/aaditmshah/statemachines "aaditmshah/statemachines") - Deterministic and Nondeterministic Finite State Machines for JavaScript. The backend for my regex library.
* [debianw/x2js](https://github.com/debianw/x2js) - XML <=> JSon Javascript convert/mapping Library.
* [component/struct](https://github.com/component/struct) – C style structs for reading and writing to `Uint8Array`s
* [component/jpeg-size](https://github.com/component/jpeg-size) – read jpeg dimensions from a `Uint8Array`
* [component/png-size](https://github.com/component/png-size) – read png dimensions from a `Uint8Array`
* [component/image-size](https://github.com/component/image-size) - read jpeg/png dimensions from a file input
* [CamShaft/hash-file](https://github.com/CamShaft/hash-file) - MD5 a file using the FileReader api
* [component/normalized-upload](https://github.com/component/normalized-upload) – less painful upload item handling
* [component/worker](https://github.com/component/worker) – nicer web worker api
* [component/exif](https://github.com/component/exif) – EXIF image meta-data parser based on mattiasw/ExifReader
* [mattiasw/ExifReader](https://github.com/mattiasw/ExifReader) – EXIF image meta-data parser
* [chemzqm/xlsx.js](https://github.com/chemzqm/xlsx.js) – Generate xlsx file or parse xlsx file in base64 encoding
* [mattcg/exiflocation](https://github.com/mattcg/exiflocation) – Extract lat long data and build Google Maps URLs from EXIF data in images
* [marcelklehr/prism.io](https://github.com/marcelklehr/prism.io) – Share and edit documents in real-time. Lightweight and modular alternative to shareJS.
* [component/datauri-dimensions](https://github.com/component/datauri-dimensions) – get dimensions of a data uri image.
* [jDataView/jDataView](https://github.com/jDataView/jDataView) - DataView. Extended. Anywhere. A unique way to work with a binary file in JavaScript.
* [jDataView/jBinary](https://github.com/jDataView/jBinary) - High-level I/O for binary data. Allows to easily work with complicated binary structures and file formats.
* [viatropos/mol-parser](https://github.com/viatropos/mol-parser) – Chemical `.mol` file parser.
* [component/data-uri-to-u8](https://github.com/component/data-uri-to-u8) – get a `Uint8Array` from a data uri
* [component/data-uri-to-blob](https://github.com/component/data-uri-to-blob) – get a `Blob` from a data uri
* [component/fullscreen](https://github.com/component/fullscreen) – display document or element fullscreen
* [mafintosh/json-markup](https://github.com/mafintosh/json-markup) – Prettyprint JSON to HTML
* [component/user-agent-parser](https://github.com/component/user-agent-parser) – user-agent string parser
* [slifszyc/user-agent](https://github.com/slifszyc/user-agent) – simplified user-agent API for IE, Chrome, FF, Safari, Opera
* [component/os](https://github.com/component/os) – return the operating system name
* [component/title](https://github.com/component/title) – manipulate and reset the document title
* [javascript/augment](https://github.com/javascript/augment "augment") – The world's smallest and fastest classical JavaScript inheritance pattern
* [aaditmshah/clockwork](https://github.com/aaditmshah/clockwork "Clockwork") – An elegant, incremental framework which pushes the envelope of JavaScript technology behind a simple and coherent API. It allows programmers to write reusable, extensible and maintainable code using classical object oriented constructs
* [tmcw/coords](https://github.com/tmcw/coords) – parse and generate different geographic coordinate formats
* [aaditmshah/lexer](https://github.com/aaditmshah/lexer "Lexer") – An elegant armor-plated JavaScript lexer modelled after flex. Easily extensible to tailor to your need for perfection
* [component/keyname](https://github.com/component/keyname) – keyboard event key name map
* [component/vector](https://github.com/component/vector) – vector
* [component/mime](https://github.com/component/mime) – mime type lookup utility
* [component/preloader](https://github.com/component/preloader) – image preloader with progress events
* [component/path](https://github.com/component/path) – file path utilities (basename, dirname, extname)
* [component/cookie](https://github.com/component/cookie) – get, set and clear cookies on the client
* [component/clipboard](https://github.com/component/clipboard) – clipboard library
* [component/clipboard-dom](https://github.com/component/clipboard-dom) – make a `<button>` write to the system clipboard
* [component/inherit](https://github.com/component/inherit) – prototype inheritance utility
* [component/touchit](https://github.com/component/touchit) – multi-touch event simulation for your browser
* [component/type](https://github.com/component/type) – a less broken `typeof` (supports date, regexp, arguments and array)
* [philbooth/check-types.js](https://github.com/philbooth/check-types.js) – Check types and throw exceptions if they're wrong
* [manuelstofer/is](https://github.com/manuelstofer/is) – type checking functions (is.array, is.string, is.function etc)
* [airportyh/is-type](https://github.com/airportyh/is-type) - yet another type checking component. Based on the npm module `is-type`.
* [component/favicon](https://github.com/component/favicon) – dynamically change a favicon using a data uri string, typically from `canvas.toDataURL()`
* [component/states](https://github.com/component/states) – an object containing states
* [component/countries](https://github.com/component/countries) – an object containing countries
* [component/regexps](https://github.com/component/regexps) – a collection of regular expressions
* [component/history](https://github.com/component/history) – keep track of and cycle through capped history (chat messages, REPL command-lines etc)
* [juliangruber/history](https://github.com/juliangruber/history) - Browser-like history object
* [component/indexof](https://github.com/component/indexof) – find the index of an element in an array because ie-sucks
* [component/escape-regexp](https://github.com/component/escape-regexp) – escape regular expression special characters
* [component/thumb](https://github.com/component/thumb) – scale an image or data uri within the given dimensions
* [tj/batch](https://github.com/tj/batch) – async task batching with progress events and concurrency control
* [component/file](https://github.com/component/file) – file component wrapping the native File and FileReader objects with a higher level API
* [component/suggest-email](https://github.com/component/suggest-email) – email domain suggestion based on a substring
* [component/mousetrap](https://github.com/component/mousetrap) – handle keyboard events in JavaScript
* [solutionio/async](https://github.com/solutionio/async) – higher-order functions and common patterns for asynchronous code
* [solutionio/countdown](https://github.com/solutionio/countdown) – evented countdown timer
* [component/t](https://github.com/component/t) – translation of UI strings
* [component/json](https://github.com/component/json) – JSON parser / stringifier
* [ForbesLindesay/jssn](https://github.com/ForbesLindesay/jssn) – JSON style parser/stringifier with support for advanced data structures and circular refrences
* [component/gesture](https://github.com/component/gesture) – multi-touch gestures
* [component/hammer.js](https://github.com/component/hammer.js) – hammerjs gestures
* [component/raf](https://github.com/component/raf) – `requestAnimationFrame()` and fallback
* [kof/animationFrame](https://github.com/kof/animationFrame) – an even better requestAnimationFrame
* [component/stack](https://github.com/component/stack) – array of `CallSite` objects
* [anchorjs/xml](https://github.com/anchorjs/xml) – XML parsing and building
* [timoxley/element-selector](https://github.com/timoxley/element-selector) – select/highlight DOM elements with the mouse
* [timoxley/threejs](https://github.com/timoxley/threejs) – 3D Library
* [alexlawrence/typed](https://github.com/alexlawrence/typed) – Static typing
* [tj/configurable.js](https://github.com/tj/configurable.js) – configurable mixin (`.get()`, `.set()`, `.enable()` etc)
* [godmodelabs/statsc](https://github.com/godmodelabs/statsc) – Push stats to StatsD from the browser!
* [elving/wait](https://github.com/elving/wait) – Syntactic sugar for setTimeout and setInterval
* [DamonOehlman/geojs](https://github.com/DamonOehlman/geojs) – Simple Geospatial Types and Tools for Javascript
* [DamonOehlman/addressit](https://github.com/DamonOehlman/addressit) – Freeform Street Address Parser
* [DamonOehlman/unistroke](https://github.com/DamonOehlman/unistroke) – Algorithmically equivalent but more Javascripty version of the Washington  Unistroke Regognizer
* [DamonOehlman/matchme](https://github.com/DamonOehlman/matchme) – Simple Object Query Language
* [btknorr/bootstrap](https://github.com/btknorr/bootstrap) – Component version of the full twitter bootstrap framework
* [layerssss/todc-bootstrap](https://github.com/layerssss/todc-bootstrap) – Google-styled theme for Twitter Bootstrap.
* [CamShaft/bootstrap-reset](https://github.com/CamShaft/bootstrap-reset) – Bootstrap Reset Component
* [CamShaft/bootstrap-grid](https://github.com/CamShaft/bootstrap-grid) – Bootstrap Grid Component
* [CamShaft/bootstrap-type](https://github.com/CamShaft/bootstrap-type) – Bootstrap Type Component
* [CamShaft/bootstrap-forms](https://github.com/CamShaft/bootstrap-forms) – Bootstrap Forms Component
* [CamShaft/bootstrap-tables](https://github.com/CamShaft/bootstrap-tables) – Bootstrap Tables Component
* [CamShaft/bootstrap-sprites](https://github.com/CamShaft/bootstrap-sprites) – Bootstrap Sprites Component
* [CamShaft/bootstrap-dropdowns](https://github.com/CamShaft/bootstrap-dropdowns) – Bootstrap Dropdowns Component
* [CamShaft/bootstrap-buttons](https://github.com/CamShaft/bootstrap-buttons) – Bootstrap Buttons Component
* [jaredhanson/js-sasl](https://github.com/jaredhanson/js-sasl) – SASL mechanism factory
* [mbostock/d3](https://github.com/mbostock/d3) – A JavaScript visualization library for HTML and SVG
* [richthegeek/raphael](https://github.com/richthegeek/raphael) – Raphaël: Cross-browser vector graphics the easy way.
* [cristiandouce/rickshaw](https://github.com/cristiandouce/rickshaw) – JavaScript toolkit for creating interactive time series graphs.
* [timoxley/is-collection](https://github.com/timoxley/is-collection) – test whether an object is array-like, e.g arguments or NodeList
* [timoxley/scroll-position](https://github.com/timoxley/scroll-position) – trigger events when scrolling over specific dom elements
* [redventures/pixel](https://github.com/redventures/pixel) – Send "pixel" requests over scripts, images and iframes
* [carlmw/widget-init](http://github.com/carlmw/widget-init) – Initialise widgets through the DOM
* [topcoat/topcoat](https://github.com/topcoat/topcoat) – TopCoat theme
* [pazguille/viewport](https://github.com/pazguille/viewport/) – Gets the dimensions of the Viewport and beyond
* [bmcmahen/viewport](https://github.com/bmcmahen/viewport) - Simple cross-browser viewport dimensions.
* [gjohnson/uuid](https://github.com/gjohnson/uuid) – Generates a v4 uuid
* [matthewmueller/uid](https://github.com/matthewmueller/uid) – Generates a uid of any length
* [yields/visibility](https://github.com/yields/visibility) – Sane page visibility API
* [juliangruber/visible](https://github.com/juliangruber/visible) - Check if the page is currently visible
* [apily/request](https://github.com/apily/request) – HTTP request library
* [enyo/md5](https://github.com/enyo/md5) – MD5 algorithm written by Paul Johnston. (Also supports HMAC)
* [satazor/SparkMD5](https://github.com/satazor/SparkMD5) - Lightning fast normal and incremental md5 for javascript
* [ftlabs/fastclick](https://github.com/ftlabs/fastclick) – Polyfill to remove click delays on browsers with touch UIs
* [matthewmueller/typewriter](https://github.com/matthewmueller/typewriter) – Animated typing
* [eldargab/parse-fn-args](https://github.com/eldargab/parse-fn-args) – Parse function arguments
* [codedoc/redox](https://github.com/codedoc/redox) – JavaScript RegExp based Doc generator
* [uniba/sound-manager-2](https://github.com/uniba/sound-manager-2) – A JavaScript sound API
* [yields/hasflash](https://github.com/yields/hasflash) – Wether or not the browser has flash plugin enabled
* [cgarvis/validator](https://github.com/cgarvis/validator) – Lightweight validator utility
* [rowanmanning/chic](https://github.com/rowanmanning/chic) – simple class-like interface to prototypal inheritance
* [code42day/tweet-html](https://github.com/code42day/tweet-html) – reparse tweets returned by twitter API to HTML
* [code42day/twitter-timeline](https://github.com/code42day/twitter-timeline) – simple style-able twitter timeline
* [ForbesLindesay/is-browser](https://github.com/ForbesLindesay/is-browser) – Test whether you're a component in browser or a package in npm
* [matthewmueller/fullscreen](https://github.com/matthewmueller/fullscreen) – Faux fullscreen implementation. Cross-browser, faster, and less restrictive than actual API
* [matthewp/fs](https://github.com/matthewp/fs) – File system abstraction for the browser in the spirit of Node's [fs module](http://nodejs.org/api/fs.html).
* [code42day/ga](https://github.com/code42day/ga) – Google Analytics tracking snippet (ga.js)
* [code42day/ua](https://github.com/code42day/ua) – Google Universal Analytics tracking snippet (analytics.js)
* [code42day/cse](https://github.com/code42day/cse) – Google custom search engine snippet
* [code42day/disqus](https://github.com/code42day/disqus) – Disqus thread on your page
* [stagas/hover](https://github.com/stagas/hover) – Hover elements
* [stagas/mouseenter](https://github.com/stagas/mouseenter) – Bind to mouseenter events cross-browser
* [stagas/mouseleave](https://github.com/stagas/mouseleave) – Bind to mouseleave events cross-browser
* [stagas/within](https://github.com/stagas/within) – Check if an event came from within an element
* [airbnb/polyglot.js](https://github.com/airbnb/polyglot.js) – Give your JavaScript the ability to speak many languages.
* [yields/k](https://github.com/yields/k) – Keyboard event dispatcher.
* [yields/k-sequence](https://github.com/yields/k-sequence) - keyboard sequences.
* [yields/combo](https://github.com/yields/combo) - Gmail style keyboard combinations
* [yields/shortcuts](https://github.com/yields/shortcuts) - Keyboard event manager, maps keyboard shortcuts to methods.
* [yields/atkinson](https://github.com/yields/atkinson) – Atkinson can remember and restore form input data across requests.
* [timoxley/gif](https://github.com/timoxley/gif) – Gif Encoder. Extracted from jsgif.
* [timoxley/lzw](https://github.com/timoxley/lzw) – LZW Encoder. Extracted from jsgif.
* [timoxley/neuquant](https://github.com/timoxley/neuquant) – NeuQuant Neural-Net Quantization Algorithm. Extracted from jsgif.
* [timoxley/chrome-keyvalue](https://github.com/timoxley/chrome-keyvalue) _ key/value store on top of chrome.storage. For chrome extensions
* [wearefractal/singly](https://github.com/wearefractal/singly) – Sign in with any social network using singly
* [timoxley/persona](https://github.com/timoxley/persona) – Mozilla's Persona authentication buttons
* [danmilon/assurance](https://github.com/danmilon/assurance) – Validation & sanitization with a handsome API.
* [yields/status](https://github.com/yields/status) – Invoke a function when the user becomes "active" or "idle".
* [ignacioola/insights](https://github.com/ignacioola/insights) – Force graph component.
* [marcelklehr/toposort](https://github.com/marcelklehr/toposort) – Topologically sort directed acyclic graphs (such as dependency lists).
* [marcelklehr/changesets](https://github.com/marcelklehr/changesets) – The all-in-one changeset library for node.js including operational transformation!
* [marcelklehr/telepath](https://github.com/marcelklehr/telepath) - OT managing library. Sync documents across the world!
* [marcelklehr/browser-stream](https://github.com/marcelklehr/browser-stream) - Node.js streams in your broser, man!
* [yields/prevent](https://github.com/yields/prevent) – Cross-browser `.preventDefault()`.
* [bmcmahen/target](https://github.com/bmcmahen/target) - Cross-browser `e.target()`.
* [yields/stop](https://github.com/yields/stop) – Cross-browser `.stopPropagation()`.
* [yields/is-touch](https://github.com/yields/is-touch) – Check if touch is supported.
* [benatkin/codemirror](https://github.com/benatkin/codemirror) – a syntax highlighting editor for browsers
* [benatkin/codemirror-mode-javascript](https://github.com/benatkin/codemirror-mode-javascript) – a javascript mode for CodeMirror
* [benatkin/codemirror-mode-css](https://github.com/benatkin/codemirror-mode-css) – a CSS mode for CodeMirror
* [benatkin/codemirror-mode-xml](https://github.com/benatkin/codemirror-mode-xml) – an XML mode for CodeMirror
* [benatkin/codemirror-mode-htmlmixed](https://github.com/benatkin/codemirror-mode-htmlmixed) – an HTML mode for CodeMirror with support for highlighting inside style and script tags
* [stagas/select](https://github.com/stagas/select) – Cross-browser input selection range
* [segmentio/is-email](https://github.com/segmentio/is-email) – loosely validate an email address.
* [segmentio/is-url](https://github.com/segmentio/is-url) – loosely validate a URL.
* [segmentio/load-script](https://github.com/segmentio/load-script) – loads a Javascript file by appending a script tag to the DOM.
* [segmentio/load-script-once](https://github.com/segmentio/load-script-once) - Load a Javascript file asynchronously if it hasn't been loaded.
* [pazguille/selfstorage](https://github.com/pazguille/selfstorage) – Library for caching JavaScript resources in the localStorage.
* [segmentio/canonical](https://github.com/segmentio/canonical) – returns the canonical URL for the page.
* [kaerus-component/hawk](https://github.com/kaerus-component/hawk) – Hawk Authentication
* [segmentio/load-date](https://github.com/segmentio/load-date) – returns the Date the page started loading, with a "good enough" version for browsers without performance.timing.
* [rowanmanning/upcast](https://github.com/rowanmanning/upcast) – a low-level JavaScript type checking and casting library
* [segmentio/is-meta](https://github.com/segmentio/is-meta) – check whether a DOM click event would open a link in a new tab.
* [charlottegore/tick](https://github.com/CharlotteGore/tick) – a centralised, single animationFrame handler  with normalised outputs that can be paused and resumed
* [enricomarino/is](https://github.com/enricomarino/is) – The definitive type testing library
* [code42day/bounds](https://github.com/code42day/bounds) – mixin for checking if value is inside or outside of bounds
* [pazguille/camera-action](https://github.com/pazguille/camera-action) – Camera-action is a component to ease camera (getusermedia) management.
* [yields/load-image](https://github.com/yields/load-image) – load and create an image.
* [kaerus-component/tumblrPosts](https://github.com/kaerus-component/tumblrPosts) – Tumblr posts
* [juliangruber/offline](https://github.com/juliangruber/offline) – Check if offline.
* [juliangruber/jsp](https://github.com/juliangruber/jsp) – A nicer JSON.parse() with convenient error handling.
* [matthewmueller/qr-code](https://github.com/MatthewMueller/qr-code) - Easily create QR codes
* [component/github-buttons](https://github.com/component/github-buttons) - GitHub watch/follow/fork buttons
* [yields/scan-html](https://github.com/yields/scan-html) - tiny html lexer.
* [yields/dom](https://github.com/yields/dom) - create dom like structure from html string.
* [hugojosefson/update-bower-from-component](https://github.com/hugojosefson/update-bower-from-component) – Updates or creates `bower.json` based on `repo`, `version` and `main` in `component.json`.
* [danzajdband/latlng](https://github.com/danzajdband/latlng) – Geographical point data structure extracted from LeafletJS
* [juliangruber/wrap-map](https://github.com/juliangruber/wrap-map) - Wrap map from jquery.
* [brighthas/validator](https://github.com/brighthas/validator) - String validation and sanitization in JavaScript
* [jkroso/viewport](https://github.com/jkroso/viewport) - a minimal reification of the viewport
* [mathiasbynens/luamin](https://github.com/mathiasbynens/luamin) - A Lua minifier written in JavaScript.
* [mathiasbynens/brnfckr](https://github.com/mathiasbynens/brnfckr) - A brainfuck minifier written in JavaScript.
* [yields/placeholder](https://github.com/yields/placeholder) - input and textarea placeholder support for older browsers.
* [jprichardson/prevent-backspace](https://github.com/jprichardson/prevent-backspace) -  Prevents the backspace from navigating back in the browser.
* [gamtiq/return-function](https://github.com/gamtiq/return-function) - Set of functions that simply return a value.
* [pazguille/async-img](https://github.com/pazguille/async-img) - Asynchronous Image Loader.
* [oxyc/luaparse](https://github.com/oxyc/luaparse) - A Lua parser written in JavaScript.
* [gamtiq/extend](https://github.com/gamtiq/extend) - Make one class (constructor function) inherited from another.
* [rabidmachine9/prefetcher](https://github.com/rabidmachine9/prefetcher) - A javascript prefetchrer component
* [brighthas/json-to-html](https://github.com/brighthas/json-to-html) - Convert JSON Object to HTML.
* [yyx990803/speech](https://github.com/yyx990803/speech) - Wrapper for Chrome's speech recognition API.
* [yyx990803/workerify](https://github.com/yyx990803/workerify) - Super easy inline web worker.
* [yields/extensible](https://github.com/yields/extensible) - extensible constructors.
* [yields/uniq-selector](https://github.com/yields/uniq-selector) - get uniq css selector from an element.
* [pazguille/aload](https://github.com/pazguille/aload) - Loads images, scripts, styles, iframes, videos and audio asynchronously.
* [sindresorhus/detect-indent](https://github.com/sindresorhus/detect-indent) - Detect the indentation of code.
* [KenanY/champion](https://github.com/KenanY/champion) - Get a League of Legends champion from their key.
* [gamtiq/chronoman](https://github.com/gamtiq/chronoman) - Utility class to simplify use of timers created by setTimeout.
* [bmcmahen/hold](https://github.com/bmcmahen/hold) - Hold event for mouse and touch.
* [chrisbuttery/luhn](https://github.com/chrisbuttery/luhn) - Luhn modulus 10 credit card validation algorithm.
* [pazguille/ask](https://github.com/pazguille/ask) - A JavaScript library to ask basic questions.
* [ianstormtaylor/firepad](https://github.com/ianstormtaylor/firepad) - Firepad repackaged as a component.
* [code42day/furkot-trip](https://github.com/code42day/furkot-trip) – add stops to [Furkot](http://furkot.com) trips
* [KenanY/is-finite](https://github.com/KenanY/is-finite) – Check if finite.
* [KenanY/is-nan](https://github.com/KenanY/is-nan) – Check if `NaN`.
* [KenanY/is-number](https://github.com/KenanY/is-number) – Check if a number.
* [calvinmetcalf/catiline](https://github.com/calvinmetcalf/catiline) JavaScript library to take the pain out of web workers.
* [calvinmetcalf/setImmediate](https://github.com/calvinmetcalf/setImmediate) A cross-browser implementation of the new setImmediate API.
* [petrofeed/legit](https://github.com/petrofeed/legit) An easy to use validation library that works well with Backbone.js (although it doesn't require that you use Backbone).
* [gingkoapp/object-id](https://github.com/gingkoapp/object-id) Generates unique MongoDB's ObjectId
* [cristiandouce/timeago](https://github.com/critiandouce/timeago) Simple timeago component with moment.js i18n support
* [ianstormtaylor/mailto](https://github.com/ianstormtaylor/mailto) - Programmatically open the user's email client.
* [yields/lru-cache](https://github.com/yields/lru-cache) - lru cache.
* [segmentio/validator](https://github.com/segmentio/validator) - Validate a value against a set of rules.
* [lvivier/error](https://github.com/lvivier/error) - Custom error constructors.
* [bmcmahen/auto-save](https://github.com/bmcmahen/auto-save) - A simple timer wrapper that is useful for implementing delayed autosave in text-based web applications, like Google Docs.
* [lepture/semantic-ui](https://github.com/lepture/semantic-ui) - A component for Semantic-UI.
* [OptimusLime/cppnjs](https://github.com/OptimusLime/cppnjs) - A component for artificial neural networks.
* [OptimusLime/neatjs](https://github.com/OptimusLime/neatjs) - NeuroEvolution of Augmenting Topologies (NEAT) algorithm in component.
* [sindresorhus/strip-json-comments](https://github.com/sindresorhus/strip-json-comments) - Strip comments from JSON. Lets you use comments in your JSON files!
* [juliangruber/get-user-media](https://github.com/juliangruber/get-user-media) - Cross browser navigator.getUserMedia with a node api.
* [viatropos/print](https://github.com/viatropos/print) - Print HTML elements on a printer.
* [viatropos/share](https://github.com/viatropos/share) - Social Share component
* [sindresorhus/html-tags](https://github.com/sindresorhus/html-tags) - List of standard HTML tags
* [sindresorhus/is-html](https://github.com/sindresorhus/is-html) - Check if a string is HTML
* [sindresorhus/globals](https://github.com/sindresorhus/globals) - Global identifiers from different JavaScript environments
* [pazguille/voix](https://github.com/pazguille/voix) - A JavaScript library to add voice commands to your sites, apps or games.
* [juliangruber/key-pressed](https://github.com/juliangruber/key-pressed) - Check if one or more keys are currently pressed.
* [segmentio/sse](https://github.com/segmentio/sse) - A nice Server-Sent Events api
* [lepture/onepage](https://github.com/lepture/onepage) - Onepage scroll webpage in component.
* [lepture/gaussian-blur](https://github.com/lepture/gaussian-blur) - Gaussian blur effect for images.
* [sindresorhus/devtools-detect](https://github.com/sindresorhus/devtools-detect) - Detect if DevTools is open
* [ianstormtaylor/is-empty](https://github.com/ianstormtaylor/is-empty) - Check whether a value is empty.
* [dennistimmermann/block-ipsum](https://github.com/dennistimmermann/block-ipsum) - Insert placeholders for simple mockups instead of lorem ipsum.
* [pushchris/fountain](https://github.com/pushchris/fountain) – A JavaScript parser for the screenplay format Fountain
* [pushchris/isMobile](https://github.com/pushchris/is-mobile) – Return a boolean value determining if a device is mobile or not
* [pushchris/post](https://github.com/pushchris/post) – Non AJAX post
* [sindresorhus/clone-regexp](https://github.com/sindresorhus/clone-regexp) - Clone and modify a RegExp instance
* [sindresorhus/is-png](https://github.com/sindresorhus/is-png) - Check if a Buffer/Uint8Array is a PNG image
* [sindresorhus/is-jpg](https://github.com/sindresorhus/is-jpg) - Check if a Buffer/Uint8Array is a JPEG image
* [sindresorhus/is-gif](https://github.com/sindresorhus/is-gif) - Check if a Buffer/Uint8Array is a GIF image
* [sindresorhus/is-tif](https://github.com/sindresorhus/is-tif) - Check if a Buffer/Uint8Array is a TIFF image
* [sindresorhus/is-webp](https://github.com/sindresorhus/is-webp) - Check if a Buffer/Uint8Array is a WebP image
* [sindresorhus/is-bmp](https://github.com/sindresorhus/is-bmp) - Check if a Buffer/Uint8Array is a BMP image
* [sindresorhus/is-jxr](https://github.com/sindresorhus/is-jxr) - Check if a Buffer/Uint8Array is a JPEG XR image
* [sindresorhus/is-psd](https://github.com/sindresorhus/is-psd) - Check if a Buffer/Uint8Array is a PSD image
* [sindresorhus/image-type](https://github.com/sindresorhus/image-type) - Detect the image type of a Buffer/Uint8Array
* [sindresorhus/file-type](https://github.com/sindresorhus/file-type) - Detect the file type of a Buffer/Uint8Array
* [sindresorhus/is-epub](https://github.com/sindresorhus/is-epub) - Check if a Buffer/Uint8Array is EPUB
* [sindresorhus/multi-download](https://github.com/sindresorhus/multi-download) - Download multiple files at once
* [code42day/distance](https://github.com/code42day/distance) - Distance from a point to a line segment
* [code42day/geolocation](https://github.com/code42day/geolocation) - Flex API for HTML5 geolocation
* [furkot/busola](https://github.com/furkot/busola) - Guide device along polyline in response to position changes
* [ubergrape/HTML5-Desktop-Notifications](https://github.com/ubergrape/HTML5-Desktop-Notifications) - Desktop notifications for Chrome, Safari, Firefox and IE9+


<a name="wiki-crypto"></a>
## [Crypto](#crypto)
* [kaerus-component/sda](https://github.com/kaerus-component/sda) – Self decrypting archive
* [apily/sha1](https://github.com/apily/sha1) – SHA1 component
* [jprichardson/secure-random](https://github.com/jprichardson/secure-random) – Normalize behavior to create arrays of secure random numbers in Node.js or the browser.


<a name="wiki-mvc"></a>
## [MVC](#mvc)

* [apily/emitter](https://github.com/apily/emitter) – Event emitter component
* [apily/model](https://github.com/apily/model) – Model component
* [apily/collection](https://github.com/apily/collection) – Collection component
* [apily/model-sync](https://github.com/apily/model-sync) – Model sync component
* [apily/collection-sync](https://github.com/apily/collection-sync) – Collection sync component
* [apily/history](https://github.com/apily/history) – History component
* [apily/router](https://github.com/apily/router) – Router component
* [apily/route](https://github.com/apily/route) – Route component
* [apily/view](https://github.com/apily/view) – View component
* [apily/view-select](https://github.com/apily/view) – query selector plugin for view
* [apily/view-delegate](https://github.com/apily/view) – event delegate plugin for view
* [apily/viewmodel](https://github.com/apily/viewmodel) – ViewModel component
* [apily/viewcollection](https://github.com/apily/viewcollection) – ViewCollection component
* [apily/route-manager](https://github.com/apily/route-manager) – Route manager component
* [apily/event-manager](https://github.com/apily/event-manager) – Event manager
* [apily/delegate-manager](https://github.com/apily/delegate-manager) – Delegate manager
* [apily/selectors-map](https://github.com/apily/selectors-map) – Element selectors map
* [apily/guid](https://github.com/apily/guid) – Simple prefixed unique id generator component
* [BriteSnow/brite](https://github.com/BriteSnow/brite) - Simple but powerful DOM centric MVC (D-MVC) framework.
* [lhorie/mithril](https://github.com/lhorie/mithril) - A Javascript framework for building brilliant applications.
* [manuelstofer/koboldmaki](https://github.com/manuelstofer/koboldmaki) – Views inspired by backbone, built with components only.
* [esha/Eventi](https://github.com/esha/Eventi) - Feature-packed event library (for DOM or pure JS)
* [bpierre/webkit-svg-fixer](https://github.com/bpierre/webkit-svg-fixer) – Fix SVG images in WebKit browsers.
* [tower/tower](https://github.com/tower/tower) – Small components for building apps, manipulating data, and automating a distributed infrastructure.
* [segmentio/list](https://github.com/segmentio/list) — An abstraction for managing a list of views. Basically, List is to Collection as View is to Model.
* [mikanda/sync-model](https://github.com/mikanda/sync-model) — Synchronize a model with data from a DOM element.
* [yields/is-floating](https://github.com/yields/is-floating) - Check if element is floating.
* [yyx990803/vue](https://github.com/yyx990803/vue) - Intuitive MVVM for building interactive interfaces
* [ianstormtaylor/classes](https://github.com/ianstormtaylor/classes) - Quickly mixin class helper methods to a view.
* [scttnlsn/viewable](https://github.com/scttnlsn/viewable) - Add view methods to an object

<a name="wiki-backbone"></a>
## [Backbone](#backbone)
* [jashkenas/backbone](https://github.com/jashkenas/backbone) — Backbone.js
* [marionettejs/backbone.marionette](https://github.com/marionettejs/backbone.marionette) — Make your Backbone.js apps dance with a composite application architecture!
* [brighthas/backbone-view](https://github.com/brighthas/backbone-view) –  backbone's view (version 1.1.0)
* [brighthas/backbone-router](https://github.com/brighthas/backbone-router) –  backbone's router (version 1.1.0)
* [brighthas/backbone-history](https://github.com/brighthas/backbone-history) –  backbone's history (version 1.1.0)
* [brighthas/backbone-events](https://github.com/brighthas/backbone-events) –  backbone's events (version 1.1.0)
* [components/backbone](https://github.com/components/backbone) – Backbone.js – evented models
* [solutionio/backbone](https://github.com/solutionio/backbone) – Backbone.js – evented models (out-of-date)
* [timoxley/backbone-events](https://github.com/timoxley/backbone-events) – Backbone.Events component
* [timoxley/backbone-view](https://github.com/timoxley/backbone-view) – Backbone.View component
* [spini/backbone-router](https://github.com/spini/backbone-router) – Backbone.Router component
* [spini/backbone-history](https://github.com/spini/backbone-history) – Backbone.History component
* [chaplinjs/downloads](https://github.com/chaplinjs/downloads) — Chaplin, HTML5 application framework on top of Backbone.js.
* [manuelstofer/backbone-pflock](https://github.com/manuelstofer/backbone-pflock) –  Two way data bindings adapter for Pflock
* [smagch/backbone](https://github.com/smagch/backbone) - Backbone with no explicit dependencies specified.
* [sonicradish/backbone.marionette](https://github.com/sonicradish/backbone.marionette) - Backbone.Marionette component
* [vidigami/backbone-orm](https://vidigami/backbone-orm) — A polystore ORM for Node.js and the browser
* [marionettejs/backbone.syphon](https://github.com/marionettejs/backbone.syphon) — Serialize a Backbone.View in to a JavaScript object
* [darrrk/backbone.linear](https://github.com/darrrk/backbone.linear) - Easiest way to work with your Backbone.Model nested array-object attributes
* [strongview/backbone](/strongview/backbone) - A backbone fork that uses lodash instead of underscore.
* [strongview/backbone.native](/strongview/backbone.native) - A tiny drop in replacement for jQuery.
* [darrrk/backbone.wamp](https://github.com/darrrk/backbone.wamp) - WAMP protocol for Backbone Models and Collections (WebSocket)

<a name="wiki-ember"></a>
## [Ember](#ember)

* [jamesarosen/progressbars](https://github.com/jamesarosen/progressbars) – Twitter-Bootstrap-compatible progress bars for Ember.js
* [kelonye/ember](https://github.com/kelonye/ember) – Ember
* [kelonye/ember-data](https://github.com/kelonye/ember-data) – Ember data
* [kelonye/ember-validate](https://github.com/kelonye/ember-validate) – Ember validate
* [joinspoton/ember-calendar](https://github.com/joinspoton/ember-calendar) - ember-calendar

<a name="wiki-ractive"></a>
## [Ractive](#ractive)

* [rich-harris/ractive](https://github.com/rich-harris/ractive) – Next-generation DOM manipulation
* [staygrimm/ractive-adaptors-modella](https://github.com/staygrimm/ractive-adaptors-modella) – Ractive adaptor for wrapping Modella models

<a name="wiki-foundation"></a>
## [Foundation](#foundation)

* [jofan/foundation-global](https://github.com/jofan/foundation-global) – Global CSS component
* [jofan/foundation-grid](https://github.com/jofan/foundation-grid) – Grid CSS component
* [jofan/foundation-block-grid](https://github.com/jofan/foundation-block-grid) – Block grid CSS component
* [jofan/foundation-visibility](https://github.com/jofan/foundation-visibility) – Visibility CSS component
* [enricomarino/foundation](https://github.com/enricomarino/foundation) – Zurb Foundation CSS framework


<a name="wiki-purecss"></a>
## [Pure CSS](#purecss)

* [njpatel/pure](https://github.com/njpatel/pure) – Pure CSS component (all modules, responsive)
* [njpatel/pure-nr](https://github.com/njpatel/pure-nr) – Pure CSS component (all modules, non-responsive)
* [njpatel/pure-base](https://github.com/njpatel/pure-base) – Pure CSS Base Component (http://purecss.io/base)
* [njpatel/pure-buttons](https://github.com/njpatel/pure-buttons) – Pure CSS Buttons Component (http://purecss.io/buttons)
* [njpatel/pure-tables](https://github.com/njpatel/pure-tables) – Pure CSS Tables Component (http://purecss.io/tables)
* [njpatel/pure-grids](https://github.com/njpatel/pure-grids) – Pure CSS Grids Component (http://purecss.io/grids). This is the responsive version.
* [RangerMauve/pure-grids-responsive](https://github.com/RangerMauve/pure-grids-responsive) - Pure CSS Responsive-Grids Component(http://purecss.io/grids). Different from the Grid Component.
* [njpatel/pure-forms](https://github.com/njpatel/pure-forms) – Pure CSS Forms Component (http://purecss.io/forms). This is the responsive version.
* [njpatel/pure-menus](https://github.com/njpatel/pure-menus) – Pure CSS Menus Component (http://purecss.io/menus). This is the responsive version.
* [njpatel/pure-grids-nr](https://github.com/njpatel/pure-grids-nr) – Pure CSS Grids Component (http://purecss.io/grids). This is the non-responsive version.
* [njpatel/pure-forms-nr](https://github.com/njpatel/pure-forms-nr) – Pure CSS Forms Component (http://purecss.io/forms). This is the non-responsive version.
* [njpatel/pure-menus-nr](https://github.com/njpatel/pure-menus-nr) – Pure CSS Menus Component (http://purecss.io/menus). This is the non-responsive version.
* [amasad/bootstrap-css](https://github.com/amasad/bootstrap-css) Bootstrap - just the css.
* [jb55/label](https://github.com/jb55/label) Bootstrap labels

<a name="wiki-suit"></a>
## [SUIT](#suit)

* [suitcss/suit](https://github.com/suitcss/suit) – HTML/CSS framework for creating loosely coupled UI components
* [suitcss/base](https://github.com/suitcss/base) – SUIT base styles for web apps

### Utilities

* [suitcss/utils](https://github.com/suitcss/utils) – SUIT utility classes for common, reusable CSS traits
* [suitcss/utils-dimension](https://github.com/suitcss/utils-dimension) – SUIT utility classes for CSS dimension traits
* [suitcss/utils-display](https://github.com/suitcss/utils-display) – SUIT utility classes for CSS display traits
* [suitcss/utils-layout](https://github.com/suitcss/utils-layout) – SUIT utility classes for CSS layout traits
* [suitcss/utils-link](https://github.com/suitcss/utils-link) – SUIT utility classes for CSS link traits
* [suitcss/utils-offset](https://github.com/suitcss/utils-offset) – SUIT utility classes CSS offsetting elements
* [suitcss/utils-space](https://github.com/suitcss/utils-space) – SUIT utility classes for CSS spacing traits
* [suitcss/utils-state](https://github.com/suitcss/utils-state) – SUIT utility classes for global CSS states
* [suitcss/utils-text](https://github.com/suitcss/utils-text) – SUIT utility classes for CSS text traits

### Components

* [suitcss/arrange](https://github.com/suitcss/arrange) – SUIT utility classes for CSS text traits
* [suitcss/button](https://github.com/suitcss/button) – A SUIT component for buttons
* [suitcss/button-group](https://github.com/suitcss/button-group) – A SUIT component for button groups
* [suitcss/flex-embed](https://github.com/suitcss/flex-embed) – A SUIT component for intrinsic ratio embeds
* [suitcss/grid](https://github.com/suitcss/grid) – A SUIT component for CSS grids
* [suitcss/grid-layouts](https://github.com/suitcss/grid-layouts) – A SUIT grid modifier for responsive CSS grid layouts

<a name="wiki-gaming"></a>
## [Gaming](#gaming)

* [entity/manager](https://github.com/entity/manager) – Entity Component Systems manager
* [entity/entity](https://github.com/entity/entity) – Entity class
* [entity/vector](https://github.com/entity/vector) – Vector class/component
* [entity/rect](https://github.com/entity/rect) – Rectangle class/component
* [entity/position](https://github.com/entity/position) – Position component/system
* [entity/motion](https://github.com/entity/motion) – Motion component/system
* [entity/loop](https://github.com/entity/loop) – Loop system
* [entity/uid](https://github.com/entity/uid) – Generate unique id component
* [entity/mouse](https://github.com/entity/mouse) – Mouse component/system
* [entity/dom](https://github.com/entity/dom) – Dom renderer component/system
* [entity/log](https://github.com/entity/log) – Log system
* [entity/css-sprite](https://github.com/entity/css-sprite) – Css sprite component/system
* [entity/keyboard](https://github.com/entity/keyboard) – Keyboard system
* [entity/arrows](https://github.com/entity/arrows) – Arrows component/system
* [entity/directional](https://github.com/entity/directional) – Directional motion component/system
* [entity/smooth](https://github.com/entity/smooth) – Interpolate system
* [entity/tiles](https://github.com/entity/tiles) – Tiles system

* [whirlibulf/engine](https://github.com/whirlibulf/engine) - Entity-Component-System game engine

<a name="css-animations"></a>
## [CSS Animations](#css-animations)


* [queckezz/animation] (https://github.com/queckezz/animation) - Simple css3 animation utility which provides hooks when an animation starts, ends and when a cycle is done.
* [component/translate](https://github.com/component/translate) – Hardware accelerated translations with fallback support
* [mciparelli/animate](https://github.com/mciparelli/animate) – Component for handling CSS3 animations easily with Javascript
* [esundahl/animations](https://github.com/esundahl/animations) – Collection of CSS3 animations
* [esundahl/attention-seekers](https://github.com/esundahl/attention-seekers) – Attention seeking animations
* [esundahl/bouncing-entrances](https://github.com/esundahl/bouncing-entrances) – Bouncing entrance animations
* [esundahl/bouncing-exits](https://github.com/esundahl/bouncing-exits) – Bouncing exit animations
* [esundahl/fading-entrances](https://github.com/esundahl/fading-entrances) – Fading entrance animations
* [esundahl/fading-exits](https://github.com/esundahl/fading-exits) – Fading exit animations
* [esundahl/flippers](https://github.com/esundahl/flippers) – Flipper Animations
* [esundahl/light-speed](https://github.com/esundahl/light-speed) – Light speed animations
* [esundahl/rotating-entrances](https://github.com/esundahl/rotating-entrances) – Rotating entrance animations
* [esundahl/rotating-exits](https://github.com/esundahl/rotating-exits) – Rotating exit animations
* [esundahl/specials](https://github.com/esundahl/specials) – Special animations
* [esundahl/bounce](https://github.com/esundahl/bounce) – Bounce animation
* [esundahl/flash](https://github.com/esundahl/flash) – Flash animation
* [esundahl/pulse](https://github.com/esundahl/pulse) – Pulse animation
* [esundahl/shake](https://github.com/esundahl/shake) – Shake animation
* [esundahl/swing](https://github.com/esundahl/swing) – Swing animation
* [esundahl/tada](https://github.com/esundahl/tada) – Tada animation
* [esundahl/wiggle](https://github.com/esundahl/wiggle) – Wiggle animation
* [esundahl/wobble](https://github.com/esundahl/wobble) – Wobble animation
* [esundahl/bounce-in](https://github.com/esundahl/bounce-in) – Bounce-in animation
* [esundahl/bounce-in-down](https://github.com/esundahl/bounce-in-down) – Bounce-in-down animation
* [esundahl/bounce-in-left](https://github.com/esundahl/bounce-in-left) – Bounce-in-left animation
* [esundahl/bounce-in-right](https://github.com/esundahl/bounce-in-right) – Bounce-in-right animation
* [esundahl/bounce-in-up](https://github.com/esundahl/bounce-in-up) – Bounce-in-up animation
* [esundahl/bounce-out](https://github.com/esundahl/bounce-out) – Bounce-out animation
* [esundahl/bounce-out-down](https://github.com/esundahl/bounce-out-down) – Bounce-out-down animation
* [esundahl/bounce-out-left](https://github.com/esundahl/bounce-out-left) – Bounce-out-left animation
* [esundahl/bounce-out-right](https://github.com/esundahl/bounce-out-right) – Bounce-out-right animation
* [esundahl/bounce-out-up](https://github.com/esundahl/bounce-out-up) – Bounce-out-up animation
* [esundahl/fade-in](https://github.com/esundahl/fade-in) – Fade-in animation
* [esundahl/fade-in-down](https://github.com/esundahl/fade-in-down) – Fade-in-dowm animation
* [esundahl/fade-in-down-big](https://github.com/esundahl/fade-in-down-big) – Fade-in-down-big animation
* [esundahl/fade-in-left](https://github.com/esundahl/fade-in-left) – Fade-in-left animation
* [esundahl/fade-in-left-big](https://github.com/esundahl/fade-in-left-big) – Fade-in-left-big animation
* [esundahl/fade-in-right](https://github.com/esundahl/fade-in-right) – Fade-in-right animation
* [esundahl/fade-in-right-big](https://github.com/esundahl/fade-in-right-big) – Fade-in-right-big animation
* [esundahl/fade-in-up](https://github.com/esundahl/fade-in-up) – Fade-in-up animation
* [esundahl/fade-in-up-big](https://github.com/esundahl/fade-in-up-big) – Fade-in-up-big animation
* [esundahl/fade-out](https://github.com/esundahl/fade-out) – Fade-out animation
* [esundahl/fade-out-down](https://github.com/esundahl/fade-out-down) – Fade-out-down animation
* [esundahl/fade-out-down-big](https://github.com/esundahl/fade-out-down-big) – Fade-out-down-big animation
* [esundahl/fade-out-left](https://github.com/esundahl/fade-out-left) – Fade-out-left animation
* [esundahl/fade-out-left-big](https://github.com/esundahl/fade-out-left-big) – Fade-out-left-big animation
* [esundahl/fade-out-right](https://github.com/esundahl/fade-out-right) – Fade-out-right animation
* [esundahl/fade-out-right-big](https://github.com/esundahl/fade-out-right-big) – Fade-out-right-big animation
* [esundahl/fade-out-up](https://github.com/esundahl/fade-out-up) – Fade-out-up animation
* [esundahl/fade-out-up-big](https://github.com/esundahl/fade-out-up-big) – Fade-out-up-big animation
* [esundahl/flip](https://github.com/esundahl/flip) – Flip animation
* [esundahl/flip-in-x](https://github.com/esundahl/flip-in-x) – Flip-in-x animation
* [esundahl/flip-in-y](https://github.com/esundahl/flip-in-y) – Flip-in-y animation
* [esundahl/flip-out-x](https://github.com/esundahl/flip-out-x) – Flip-out-x animation
* [esundahl/flip-out-y](https://github.com/esundahl/flip-out-y) – Flip-out-y animation
* [esundahl/light-speed-in](https://github.com/esundahl/light-speed-in) – Light-speed-in animation
* [esundahl/light-speed-out](https://github.com/esundahl/light-speed-out) – Light-speed-out animation
* [esundahl/rotate-in](https://github.com/esundahl/rotate-in) – Rotate-in animation
* [esundahl/rotate-in-down-left](https://github.com/esundahl/rotate-in-down-left) – Rotate-in-down-left animation
* [esundahl/rotate-in-down-right](https://github.com/esundahl/rotate-in-down-right) – Rotate-in-down-right animation
* [esundahl/rotate-in-up-left](https://github.com/esundahl/rotate-in-up-left) – Rotate-in-up-left animation
* [esundahl/rotate-in-up-right](https://github.com/esundahl/rotate-in-up-right) – Rotate-in-up-right animation
* [esundahl/rotate-out](https://github.com/esundahl/rotate-out) – Rotate-out animation
* [esundahl/rotate-out-down-left](https://github.com/esundahl/rotate-out-down-left) – Rotate-out-down-left animation
* [esundahl/rotate-out-down-right](https://github.com/esundahl/rotate-out-down-right) – Rotate-out-down-right animation
* [esundahl/rotate-out-up-left](https://github.com/esundahl/rotate-out-up-left) – Rotate-out-up-left animation
* [esundahl/rotate-out-up-right](https://github.com/esundahl/rotate-out-up-right) – Rotate-out-up-right animation
* [esundahl/hinge](https://github.com/esundahl/hinge) – Hinge animation
* [esundahl/roll-in](https://github.com/esundahl/roll-in) – Roll-in animation
* [esundahl/roll-out](https://github.com/esundahl/roll-out) – Roll-out animation
* [yyolk/blink](https://github.com/yyolk/blinkftw) – [mrdoob/blinkftw](https://github.com/mrdoob/blinkftw) rolled into a component
* [kewah/css-animation-event-types](https://github.com/kewah/css-animation-event-types) – CSS animation event types detection (`start`, `iteration`, `end`)
* [anthonyshort/after-transition](https://github.com/anthonyshort/after-transition) - Fire a callback after a transition
* [chemzqm/textillate](https://github.com/chemzqm/textillate) - Textillate.js combines some awesome libraries to provide an easy-to-use plugin for applying CSS3 animations to any text.
* [tj/move.js](https://github.com/tj/move.js) - CSS3 JavaScript animation framework.
* [juliangruber/fade](https://github.com/juliangruber/fade) - Fade a HTML element using CSS transitions.

<a name="fonts"></a>
## [Fonts](#fonts)

* [esundahl/stately](https://github.com/esundahl/stately) – Stately is a symbol font that makes it easy to create a map of the United States using only HTML and CSS.
* [FortAwesome/Font-Awesome](https://github.com/FortAwesome/Font-Awesome) – The iconic font designed for Bootstrap
http://fontawesome.io
* [yields/alef](https://github.com/yields/alef) – Alef is an open source bilingual web-font
* [esundahl/museo](https://github.com/esundahl/museo) – Museo
* [esundahl/museo-sans](https://github.com/esundahl/museo-sans) – Museo Sans
* [esundahl/museo-slab](https://github.com/esundahl/museo-slab) – Museo
* [typefaces/source-sans](https://github.com/typefaces/source-sans) - Source Sans
* [typefaces/source-code](https://github.com/typefaces/source-code) - Source Code
* [typefaces/fira-sans](https://github.com/typefaces/fira-sans) - Fira Sans
* [typefaces/fira-mono](https://github.com/typefaces/fira-mono) - Fira Mono

<a name="colors"></a>
## [Colors](#colors)

* [jsantell/interpolate-color](https://github.com/jsantell/interpolate-color) - Simple HSL color interpolation
* [enricomarino/palette](https://github.com/enricomarino/palette) – Color set component.
* [yyolk/random-palette-color](https://github.com/yyolk/random-palette-color) – Return a random color from [palette](https://github.com/enricomarino/palette)
* [component/color](https://github.com/component/color) – RGBA / HSLA color manipulation
* [component/color-parser](https://github.com/component/color-parser) – Parse CSS color strings
* [matthewmueller/color](https://github.com/matthewmueller/color) – really basic color tinting
* [timoxley/colornames](https://github.com/timoxley/colornames) – map color names to HEX color values
* [timoxley/color-convert](https://github.com/timoxley/color-convert) – RGB, HSL & HSV color conversion
* [timoxley/colorspaces](https://github.com/timoxley/colorspaces) – CIELAB, CIELCH, sRGB, etc color conversion
* [jankuca/hsb2rgb](https://github.com/jankuca/hsb2rgb) – HSB (HSB) to RGB color converter
* [ramitos/hexrgb](https://github.com/ramitos/hexrgb) - convert a hex string to a rgb array and back
* [ramitos/luminosity](https://github.com/ramitos/luminosity) - color luminosity tools
* [bmcustodio/flat-ui-colors](https://github.com/bmcustodio/flat-ui-colors) - Flat UI's color palette in CSS/LESS/SASS.

<a name="wiki-themes"></a>
## [Themes](#themes)

### Aurora

 * [component/aurora](https://github.com/component/aurora) – Aurora bundle of all sub-themes
 * [component/aurora-tip](https://github.com/component/aurora-tip) – tooltip theme
 * [component/aurora-calendar](https://github.com/component/aurora-calendar) – calendar theme
 * [component/aurora-popover](https://github.com/component/aurora-popover) – popover theme

### Nightrider

 * [jb55/nightrider-tip](https://github.com/jb55/nightrider-tip) – tooltip theme

### Celtic

 * [colinf/celtic-calendar](https://github.com/colinf/celtic-calendar) – calendar theme

### Darktone

 * [colinf/darktone](https://github.com/colinf/darktone) – dark tone bundle of all individual component themes
 * [colinf/darktone-tip](https://github.com/colinf/darktone-tip) – dark tone tip theme
 * [colinf/darktone-popover](https://github.com/colinf/darktone-popover) – darktone popover theme
 * [colinf/darktone-calendar](https://github.com/colinf/darktone-calendar) – dark tone calendar theme

<a name="angularjs"></a>
## [AngularJS](#angularjs)

* [componentizr/angular.js](https://github.com/componentizr/angular.js) - Require angular.js as component (automatically kept up to date)
* [hugojosefson/require-all-for-angular-modules](https://github.com/hugojosefson/require-all-for-angular-modules) – Requires all `*-for-angular` modules, so we know they have all registered themselves to angular, without specifying each one separately.
* [hugojosefson/image-url-for-angular](https://github.com/hugojosefson/image-url-for-angular) – AngularJS directive for validating and figuring out width/height from an image url.
* [hugojosefson/apply-safely-for-angular](https://github.com/hugojosefson/apply-safely-for-angular) – Calls `fn` with or without `scope.$apply()`, depending on if current thread is already inside `$apply()`. For AngularJS.

* [angular-ui/ui-router](https://github.com/angular-ui/ui-router) – AngularJS module for routing and state management, by the AngularUI team (available as a Component as of 0.3.0)
[goinstant/go-angular](https://github.com/goinstant/goangular) - GoAngular is an open source integration of GoInstant with AngularJS. GoAngular is officially supported by GoInstant.


<a name="localization"></a>
## [Localization](#localization)

* [gettextlight.js](https://github.com/Wizcorp/gettextlight.js) GetText for Node.js and the browser.
* [brighthas/i18next](https://github.com/brighthas/i18next) internationalisation (i18n) with javascript the easy way (incl. jquery plugin)

<a name="web-api"></a>
## [Web APIs](#web-api)

* [viatropos/facebook-script](https://github.com/viatropos/facebook-script) Facebook script loader simplified.
* [tomerdmnt/chrome-oauth](https://github.com/tomerdmnt/chrome-oauth) oauth 1.0 component for chrome extensions, using [ohauth](https://github.com/tmcw/ohauth).
* [alexmingoia/mixpanel](https://github.com/alexmingoia/mixpanel-component) MixPanel integration library.
* [alexmingoia/olark](https://github.com/alexmingoia/olark-component) Olark integration library.
* [LearnBoost/gravatar-component](https://github.com/LearnBoost/gravatar-component) Generate client-side gravatars.
* [Bloodhound/intercom](https://github.com/bloodhound/intercom) Intercom.io library.

<a name="chrome-api"></a>
## [Chrome APIs](#chrome-api)

* [segmentio/chrome-events](https://github.com/segmentio/chrome-events) Tiny wrapper around chrome events, inspired by component/events
* [segmentio/chrome-store](https://github.com/segmentio/chrome-store) Fluent storage api for chrome.storage api.



<a name="CSS"></a>
## [CSS](#CSS)

* [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) - The minimal amount of CSS to replicate the GitHub Markdown style
* [Han.css](https://github.com/ethantw/Han) - The CSS typography framework optimised for Hanzi

<a name="WEBRTC"></a>
## [WebRTC](#WEBRTC)

* [peer](https://github.com/bredele/peer) - Composable and clean webrtc peer connection
* [video](https://github.com/bredele/video) - Attach video stream to a webrtc peer connection
* [channel](https://github.com/bredele/channel) - Send data through webrtc peer connection
* [hangout](https://github.com/bredele/hangout) - Plugin free video application
* [webrtcsupport](RangerMauve/webrtcsupport) - Browser module to detect support for WebRTC and extract proper constructors.
* [attachMediaStream](https://github.com/RangerMauve/attachMediaStream) - Simple abstraction for handling differences between browsers for attaching a media stream to a video element