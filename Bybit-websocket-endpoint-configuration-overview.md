## Predefined and supported settings of [`BybitWebSocketApiManager()`](https://unicorn-bybit-websocket-api.docs.lucit.tech/unicorn_bybit_websocket_api.html#unicorn_bybit_websocket_api.manager.BybitWebSocketApiManager)

| Exchange string | Exchange url | Args limits | Supported |
| -------- | --------------- | ------------------ | --------- |
| bybit.com | wss://stream.bybit.com and wss://stream.bytick.com | 21,000 characters | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-bybit-websocket-api/master/images/misc/ok-icon.png) |
| bybit.com-testnet | wss://stream-testnet.bybit.com and wss://stream-testnet.bytick.com | bybit.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-bybit-websocket-api/master/images/misc/ok-icon.png) |

## Override connection settings of [`BybitWebSocketApiManager()`](https://unicorn-bybit-websocket-api.docs.lucit.tech/unicorn_bybit_websocket_api.html#unicorn_bybit_websocket_api.manager.BybitWebSocketApiManager)
### Parameter list
- `websocket_base_uri`
- `api_version`
- `args_limit`
- `max_subscriptions_per_stream_spot`
- `max_subscriptions_per_stream_linear`
- `max_subscriptions_per_stream_inverse`
- `max_subscriptions_per_stream_option`