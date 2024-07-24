## Predefined and supported settings of [`BybitWebSocketApiManager()`](https://unicorn-bybit-websocket-api.docs.lucit.tech/unicorn_bybit_websocket_api.html#unicorn_bybit_websocket_api.manager.BybitWebSocketApiManager)

| Exchange string | Exchange url | Args limits | Supported |
| -------- | --------------- | ------------------ | --------- |
| bybit.com | wss://stream.bybit.com | 21,000 characters | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-bybit-websocket-api/master/images/misc/ok-icon.png) |
| bybit.com-testnet | wss://stream-testnet.bybit.com | bybit.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-bybit-websocket-api/master/images/misc/ok-icon.png) |

## Override connection settings of [`BybitWebSocketApiManager()`](https://unicorn-bybit-websocket-api.docs.lucit.tech/unicorn_bybit_websocket_api.html#unicorn_bybit_websocket_api.manager.BybitWebSocketApiManager)
### Parameter list
- `websocket_base_uri`
- `max_subscriptions_per_stream`
- `restful_base_uri`
- `restful_path_userdata`
- `exchange_type`