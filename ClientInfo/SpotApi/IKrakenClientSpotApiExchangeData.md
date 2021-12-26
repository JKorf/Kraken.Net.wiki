### IKrakenClientSpotApiExchangeData
`KrakenClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*Kraken exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAssetsAsync</b>  

[https://docs.kraken.com/rest/#operation/getAssetInfo](https://docs.kraken.com/rest/#operation/getAssetInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenAssetInfo>>> GetAssetsAsync([Optional] IEnumerable<string>? assets, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`assets`|Filter list for specific assets|
|`ct`|Cancellation token|

*Get a list of assets and info about them*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://docs.kraken.com/rest/#operation/getOHLCData](https://docs.kraken.com/rest/#operation/getOHLCData)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenKlinesResult>> GetKlinesAsync(string symbol, KlineInterval interval, [Optional] DateTime? since, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get data for|
|`interval`|The interval of the klines|
|`since`|Return klines since a specific time|
|`ct`|Cancellation token|

*Gets kline data for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://docs.kraken.com/rest/#operation/getOrderBook](https://docs.kraken.com/rest/#operation/getOrderBook)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenOrderBook>> GetOrderBookAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get the book for|
|`limit`|Limit to book to the best x bids/asks|
|`ct`|Cancellation token|

*Get the order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetRecentSpreadAsync</b>  

[https://docs.kraken.com/rest/#operation/getRecentSpreads](https://docs.kraken.com/rest/#operation/getRecentSpreads)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenSpreadsResult>> GetRecentSpreadAsync(string symbol, [Optional] DateTime? since, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get spread data for|
|`since`|Return spread data since a specific time|
|`ct`|Cancellation token|

*Get spread data for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://docs.kraken.com/rest/#operation/getServerTime](https://docs.kraken.com/rest/#operation/getServerTime)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the server time*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradableAssetPairs](https://docs.kraken.com/rest/#operation/getTradableAssetPairs)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenSymbol>>> GetSymbolsAsync([Optional] IEnumerable<string>? symbols, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|Filter list for specific symbols|
|`ct`|Cancellation token|

*Get a list of symbols and info about them*  

</p>
</details>

***

<details>
<summary>
<b>GetSystemStatusAsync</b>  

[https://docs.kraken.com/rest/#operation/getSystemStatus](https://docs.kraken.com/rest/#operation/getSystemStatus)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenSystemStatus>> GetSystemStatusAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Get the system status*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://docs.kraken.com/rest/#operation/getTickerInformation](https://docs.kraken.com/rest/#operation/getTickerInformation)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenRestTick>>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get tickers for|
|`ct`|Cancellation token|

*Get tickers for symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://docs.kraken.com/rest/#operation/getTickerInformation](https://docs.kraken.com/rest/#operation/getTickerInformation)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenRestTick>>> GetTickersAsync(IEnumerable<string> symbols, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|Symbols to get tickers for|
|`ct`|Cancellation token|

*Get tickers for symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://docs.kraken.com/rest/#operation/getRecentTrades](https://docs.kraken.com/rest/#operation/getRecentTrades)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenTradesResult>> GetTradeHistoryAsync(string symbol, [Optional] DateTime? since, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to get trades for|
|`since`|Return trades since a specific time|
|`ct`|Cancellation token|

*Get a list of recent trades for a symbol*  

</p>
</details>
