### IKrakenSocketClientSpotStreams
`KrakenClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Spot streams*
  

***

<details>
<summary>
<b>CancelAllOrdersAfterAsync</b>  

[https://docs.kraken.com/websockets/#message-cancelAllOrdersAfter](https://docs.kraken.com/websockets/#message-cancelAllOrdersAfter)  
</summary>
<p>

```C#  
Task<CallResult<KrakenStreamCancelAfterResult>> CancelAllOrdersAfterAsync(string websocketToken, TimeSpan timeout);  
```  

|Parameter|Description|
|---|---|
|`websocketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`timeout`||

*Cancel all open orders after the timeout*  

</p>
</details>

***

<details>
<summary>
<b>CancelAllOrdersAsync</b>  

[https://docs.kraken.com/websockets/#message-cancelAll](https://docs.kraken.com/websockets/#message-cancelAll)  
</summary>
<p>

```C#  
Task<CallResult<KrakenStreamCancelAllResult>> CancelAllOrdersAsync(string websocketToken);  
```  

|Parameter|Description|
|---|---|
|`websocketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|

*Cancel all open orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://docs.kraken.com/websockets/#message-cancelOrder](https://docs.kraken.com/websockets/#message-cancelOrder)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrderAsync(string websocketToken, string orderId);  
```  

|Parameter|Description|
|---|---|
|`websocketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`orderId`|Id of the order to cancel|

*Cancel an order*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersAsync</b>  

[https://docs.kraken.com/websockets/#message-cancelOrder](https://docs.kraken.com/websockets/#message-cancelOrder)  
</summary>
<p>

```C#  
Task<CallResult<bool>> CancelOrdersAsync(string websocketToken, IEnumerable<string> orderIds);  
```  

|Parameter|Description|
|---|---|
|`websocketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`orderIds`|Id of the orders to cancel|

*Cancel multiple orders*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://docs.kraken.com/websockets/#message-addOrder](https://docs.kraken.com/websockets/#message-addOrder)  
</summary>
<p>

```C#  
Task<CallResult<KrakenStreamPlacedOrder>> PlaceOrderAsync(string websocketToken, string symbol, OrderType type, OrderSide side, decimal quantity, [Optional] uint? clientOrderId, [Optional] decimal? price, [Optional] decimal? secondaryPrice, [Optional] decimal? leverage, [Optional] DateTime? startTime, [Optional] DateTime? expireTime, [Optional] bool? validateOnly, [Optional] OrderType? closeOrderType, [Optional] decimal? closePrice, [Optional] decimal? secondaryClosePrice);  
```  

|Parameter|Description|
|---|---|
|`websocketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`symbol`|The symbol the order is on|
|`type`|The type of the order|
|`side`|The side of the order|
|`quantity`|The quantity of the order|
|`clientOrderId`|A client id to reference the order by|
|`price`|Price of the order: Limit=limit price, StopLoss=stop loss price, TakeProfit=take profit price, StopLossProfit=stop loss price, StopLossProfitLimit=stop loss price, StopLossLimit=stop loss trigger price, TakeProfitLimit=take profit trigger price, TrailingStop=trailing stop offset, TrailingStopLimit=trailing stop offset, StopLossAndLimit=stop loss price, |
|`secondaryPrice`|Secondary price of an order: StopLossProfit/StopLossProfitLimit=take profit price, StopLossLimit/TakeProfitLimit=triggered limit price, TrailingStopLimit=triggered limit offset, StopLossAndLimit=limit price|
|`leverage`|Desired leverage|
|`startTime`|Scheduled start time|
|`expireTime`|Expiration time|
|`validateOnly`|Only validate inputs, don't actually place the order|
|`closeOrderType`|Close order type|
|`closePrice`|Close order price|
|`secondaryClosePrice`|Close order secondary price|

*Place a new order*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-ohlc](https://docs.kraken.com/websockets/#message-ohlc)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval interval, Action<DataEvent<KrakenStreamKline>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`interval`|Kline interval|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to kline updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-book](https://docs.kraken.com/websockets/#message-book)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookUpdatesAsync(string symbol, int depth, Action<DataEvent<KrakenStreamOrderBook>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`depth`|Depth of the initial order book snapshot. 10, 25, 100, 500 or 1000|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to depth updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-openOrders](https://docs.kraken.com/websockets/#message-openOrders)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync(string socketToken, Action<DataEvent<KrakenStreamOrder>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`socketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to open order updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSpreadUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-spread](https://docs.kraken.com/websockets/#message-spread)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSpreadUpdatesAsync(string symbol, Action<DataEvent<KrakenStreamSpread>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to spread updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSystemStatusUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-systemStatus](https://docs.kraken.com/websockets/#message-systemStatus)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSystemStatusUpdatesAsync(Action<DataEvent<KrakenStreamSystemStatus>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to system status updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-ticker](https://docs.kraken.com/websockets/#message-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<KrakenStreamTick>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to ticker updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-ticker](https://docs.kraken.com/websockets/#message-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(IEnumerable<string> symbols, Action<DataEvent<KrakenStreamTick>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|Symbols to subscribe to|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to ticker updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-trade](https://docs.kraken.com/websockets/#message-trade)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<IEnumerable<KrakenTrade>>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to trade updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToUserTradeUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-ownTrades](https://docs.kraken.com/websockets/#message-ownTrades)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToUserTradeUpdatesAsync(string socketToken, Action<DataEvent<KrakenStreamUserTrade>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`socketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to own trade updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToUserTradeUpdatesAsync</b>  

[https://docs.kraken.com/websockets/#message-ownTrades](https://docs.kraken.com/websockets/#message-ownTrades)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToUserTradeUpdatesAsync(string socketToken, bool snapshot, Action<DataEvent<KrakenStreamUserTrade>> handler, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`socketToken`|The socket token as retrieved by the GetWebsocketTokenAsync method in the KrakenClient|
|`snapshot`|Whether or not to receive a snapshot of the data upon subscribing|
|`handler`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to own trade updates*  

</p>
</details>
