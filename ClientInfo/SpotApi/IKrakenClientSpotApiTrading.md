### IKrakenClientSpotApiTrading
`KrakenClient > SpotApi > Trading`  
*[generated documentation]*  
*Kraken trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://docs.kraken.com/rest/#operation/cancelOrder](https://docs.kraken.com/rest/#operation/cancelOrder)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenCancelResult>> CancelOrderAsync(string orderId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to cancel|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Cancel an order*  

</p>
</details>

***

<details>
<summary>
<b>GetClosedOrdersAsync</b>  

[https://docs.kraken.com/rest/#operation/getClosedOrders](https://docs.kraken.com/rest/#operation/getClosedOrders)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenClosedOrdersPage>> GetClosedOrdersAsync([Optional] uint? clientOrderId, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? resultOffset, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|Filter by client order id|
|`startTime`|Return data after this time|
|`endTime`|Return data before this time|
|`resultOffset`|Offset the results by|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get a list of closed orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://docs.kraken.com/rest/#operation/getOpenOrders](https://docs.kraken.com/rest/#operation/getOpenOrders)  
</summary>
<p>

```C#  
Task<WebCallResult<OpenOrdersPage>> GetOpenOrdersAsync([Optional] uint? clientOrderId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|Filter by client order id|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get a list of open orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://docs.kraken.com/rest/#operation/getOrdersInfo](https://docs.kraken.com/rest/#operation/getOrdersInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenOrder>>> GetOrderAsync([Optional] string? orderId, [Optional] uint? clientOrderId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|Get order by its order id|
|`clientOrderId`|Get orders by clientOrderId|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get info on specific order*  

</p>
</details>

***

<details>
<summary>
<b>GetOrdersAsync</b>  

[https://docs.kraken.com/rest/#operation/getOrdersInfo](https://docs.kraken.com/rest/#operation/getOrdersInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenOrder>>> GetOrdersAsync([Optional] IEnumerable<string>? orderIds, [Optional] uint? clientOrderId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderIds`|Get orders by their order ids|
|`clientOrderId`|Get orders by clientOrderId|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get info on specific orders*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradeDetailsAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradesInfo](https://docs.kraken.com/rest/#operation/getTradesInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenUserTrade>>> GetUserTradeDetailsAsync(string tradeId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tradeId`|The trade to get info on|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get info on specific trades*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradeDetailsAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradesInfo](https://docs.kraken.com/rest/#operation/getTradesInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenUserTrade>>> GetUserTradeDetailsAsync(IEnumerable<string> tradeIds, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`tradeIds`|The trades to get info on|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get info on specific trades*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradeHistory](https://docs.kraken.com/rest/#operation/getTradeHistory)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenUserTradesPage>> GetUserTradesAsync([Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? resultOffset, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`startTime`|Return data after this time|
|`endTime`|Return data before this time|
|`resultOffset`|Offset the results by|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get trade history*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://docs.kraken.com/rest/#operation/addOrder](https://docs.kraken.com/rest/#operation/addOrder)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenPlacedOrder>> PlaceOrderAsync(string symbol, OrderSide side, OrderType type, decimal quantity, [Optional] decimal? price, [Optional] decimal? secondaryPrice, [Optional] decimal? leverage, [Optional] DateTime? startTime, [Optional] DateTime? expireTime, [Optional] bool? validateOnly, [Optional] uint? clientOrderId, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol the order is on|
|`side`|The side of the order|
|`type`|The type of the order|
|`quantity`|The quantity of the order|
|`price`|Price of the order: Limit=limit price, StopLoss=stop loss price, TakeProfit=take profit price, StopLossProfit=stop loss price, StopLossProfitLimit=stop loss price, StopLossLimit=stop loss trigger price, TakeProfitLimit=take profit trigger price, TrailingStop=trailing stop offset, TrailingStopLimit=trailing stop offset, StopLossAndLimit=stop loss price, |
|`secondaryPrice`|Secondary price of an order: StopLossProfit/StopLossProfitLimit=take profit price, StopLossLimit/TakeProfitLimit=triggered limit price, TrailingStopLimit=triggered limit offset, StopLossAndLimit=limit price|
|`leverage`|Desired leverage|
|`startTime`|Scheduled start time|
|`expireTime`|Expiration time|
|`validateOnly`|Only validate inputs, don't actually place the order|
|`clientOrderId`|A client id to reference the order by|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Place a new order*  

</p>
</details>
