# bfx-facs-lru

LRU cache facility for `bfx-svc-boot-js` workers. It keeps an in-memory cache from the [lru](https://github.com/chriso/lru) package that drops the least recently used entry when it is full.

## Install

```sh
npm install @bitfinex/bfx-facs-lru
```

## Usage

Register the facility in the worker's `init()` and use it after the facilities have started. The sample shows only the parts of a worker class that use the facility:

```js
const WrkBase = require('@bitfinex/bfx-wrk-base')
const async = require('async')

class MyWorker extends WrkBase {
  init () {
    super.init()

    this.setInitFacs([
      ['fac', '@bitfinex/bfx-facs-lru', 'price', 'price', { max: 500, maxAge: 60 * 1000 }, 0]
    ])
  }

  _start (cb) {
    async.series([
      next => { super._start(next) },
      next => {
        this.lru_price.set('btc', 65000)
        console.log(this.lru_price.get('btc'))
        next()
      }
    ], cb)
  }
}
```

The facility is available on the worker as `lru_<label>`, where the label is the fourth item of the `setInitFacs` entry. Each registered label is a separate cache. The cache is created when the facility starts and cleared when it stops.

### Facility options

Passed as the options object in `setInitFacs`. The facility has no config file.

| Option | Default | Description |
|---|---|---|
| `max` | `1000` | How many entries the cache holds. |
| `maxAge` | `0` | Lifetime of an entry in ms, counted from its last `set`. `0` means entries do not expire. |

## Methods

| Method | Description |
|---|---|
| `set(k, v)` | Stores `v` under `k`, marks the key as most recently used and returns `v`. |
| `get(k)` | Returns the value of `k` and marks the key as most recently used. Returns `undefined` when the key is missing or expired. |
| `peek(k)` | Same as `get`, but does not mark the key as most recently used. |
| `remove(k)` | Removes `k` and returns its value, `undefined` when the key is missing. |
| `clear()` | Removes all entries. |

Keys are stored as strings, so `1` and `'1'` are the same key. An expired entry is removed when it is read with `get` or `peek`, not by a timer.

The `lru` instance itself is available as `cache` on the facility, for its `length` and `keys` properties and its `evict` event.
