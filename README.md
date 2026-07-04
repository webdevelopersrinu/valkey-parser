# valkey-parser

A high performance Javascript parser for the Valkey wire protocol (RESP).

This is a Valkey-native port of [`redis-parser`](https://github.com/NodeRedis/node-redis-parser) — same proven, battle-tested parser, with no Redis naming. It uses [`valkey-errors`](https://www.npmjs.com/package/valkey-errors) instead of `redis-errors`.

Since Valkey speaks the exact same RESP protocol as Redis, the parsing logic is unchanged.

## Install

```bash
npm install valkey-parser
```

## Usage

```js
const Parser = require('valkey-parser')

const parser = new Parser({
  returnReply (reply) { /* ... */ },
  returnError (err) { /* ... */ },
  returnFatalError (err) { /* ... */ },
  returnBuffers: false, // optional
  stringNumbers: false  // optional
})

parser.execute(Buffer.from('+OK\r\n'))
```

## Options

| Option             | Description                                                                 |
| ------------------ | --------------------------------------------------------------------------- |
| `returnReply`      | *(required)* Called with a parsed reply.                                    |
| `returnError`      | *(required)* Called with a returned `ReplyError`.                           |
| `returnFatalError` | *(optional)* Called on a fatal protocol error. Defaults to `returnError`.   |
| `returnBuffers`    | *(optional)* Return buffers instead of strings. Default `false`.            |
| `stringNumbers`    | *(optional)* Return numbers as strings (for numbers > 2^53). Default `false`. |

## License

[MIT](LICENSE) — a fork of `node-redis-parser` (© 2015 NodeRedis).
