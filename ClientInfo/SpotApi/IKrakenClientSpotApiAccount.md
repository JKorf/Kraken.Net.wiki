### IKrakenClientSpotApiAccount
`KrakenClient > SpotApi > Account`  
*[generated documentation]*  
*Kraken account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>GetAvailableBalancesAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradeBalance](https://docs.kraken.com/rest/#operation/getTradeBalance)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenBalanceAvailable>>> GetAvailableBalancesAsync([Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get balances including quantity in holding*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://docs.kraken.com/rest/#operation/getAccountBalance](https://docs.kraken.com/rest/#operation/getAccountBalance)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, decimal>>> GetBalancesAsync([Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get balances*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressesAsync</b>  

[https://docs.kraken.com/rest/#operation/getDepositAddresses](https://docs.kraken.com/rest/#operation/getDepositAddresses)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KrakenDepositAddress>>> GetDepositAddressesAsync(string asset, string depositMethod, bool generateNew, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset to get the deposit address for|
|`depositMethod`|The method of deposit|
|`generateNew`|Whether to generate a new address|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get deposit addresses for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositMethodsAsync</b>  

[https://docs.kraken.com/rest/#operation/getDepositMethods](https://docs.kraken.com/rest/#operation/getDepositMethods)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KrakenDepositMethod>>> GetDepositMethodsAsync(string asset, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to get methods for|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get deposit methods*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositStatusAsync</b>  

[https://docs.kraken.com/rest/#operation/getStatusRecentDeposits](https://docs.kraken.com/rest/#operation/getStatusRecentDeposits)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<KrakenDepositStatus>>> GetDepositStatusAsync(string asset, string depositMethod, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset to get deposit info for|
|`depositMethod`|The deposit method|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get status of deposits for an asset*  

</p>
</details>

***

<details>
<summary>
<b>GetLedgerInfoAsync</b>  

[https://docs.kraken.com/rest/#operation/getLedgers](https://docs.kraken.com/rest/#operation/getLedgers)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenLedgerPage>> GetLedgerInfoAsync([Optional] IEnumerable<string>? assets, [Optional] IEnumerable<LedgerEntryType>? entryTypes, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] int? resultOffset, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`assets`|Filter list by asset names|
|`entryTypes`|Filter list by entry types|
|`startTime`|Return data after this time|
|`endTime`|Return data before this time|
|`resultOffset`|Offset the results by|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get ledger entries info*  

</p>
</details>

***

<details>
<summary>
<b>GetLedgersEntryAsync</b>  

[https://docs.kraken.com/rest/#operation/getLedgersInfo](https://docs.kraken.com/rest/#operation/getLedgersInfo)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenLedgerEntry>>> GetLedgersEntryAsync([Optional] IEnumerable<string>? ledgerIds, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ledgerIds`|The ids to get info for|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get info on specific ledger entries*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenPositionsAsync</b>  

[https://docs.kraken.com/rest/#operation/getOpenPositions](https://docs.kraken.com/rest/#operation/getOpenPositions)  
</summary>
<p>

```C#  
Task<WebCallResult<Dictionary<string, KrakenPosition>>> GetOpenPositionsAsync([Optional] IEnumerable<string>? transactionIds, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`transactionIds`|Filter by transaction ids|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get a list of open positions*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeBalanceAsync</b>  

</summary>
<p>

```C#  
Task<WebCallResult<KrakenTradeBalance>> GetTradeBalanceAsync([Optional] string? baseAsset, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`baseAsset`|Base asset to get trade balance for|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get trade balance*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeVolumeAsync</b>  

[https://docs.kraken.com/rest/#operation/getTradeVolume](https://docs.kraken.com/rest/#operation/getTradeVolume)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenTradeVolume>> GetTradeVolumeAsync([Optional] IEnumerable<string>? symbols, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbols`|Symbols to get data for|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Get trade volume*  

</p>
</details>

***

<details>
<summary>
<b>GetWebsocketTokenAsync</b>  

[https://docs.kraken.com/rest/#operation/getWebsocketsToken](https://docs.kraken.com/rest/#operation/getWebsocketsToken)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenWebSocketToken>> GetWebsocketTokenAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`||

*Get the token to connect to the private websocket streams*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawInfoAsync</b>  

[https://docs.kraken.com/rest/#operation/getWithdrawalInformation](https://docs.kraken.com/rest/#operation/getWithdrawalInformation)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenWithdrawInfo>> GetWithdrawInfoAsync(string asset, string key, decimal quantity, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset|
|`key`|The withdrawal key name|
|`quantity`|The quantity to withdraw|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Retrieve fee information about potential withdrawals for a particular asset, key and amount.*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://docs.kraken.com/rest/#operation/withdrawFunds](https://docs.kraken.com/rest/#operation/withdrawFunds)  
</summary>
<p>

```C#  
Task<WebCallResult<KrakenWithdraw>> WithdrawAsync(string asset, string key, decimal quantity, [Optional] string? twoFactorPassword, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|The asset being withdrawn|
|`key`|The withdrawal key name, as set up on your account|
|`quantity`|The quantity to withdraw, including fees|
|`twoFactorPassword`|Password or authentication app code if enabled|
|`ct`|Cancellation token|

*Withdraw funds*  

</p>
</details>
