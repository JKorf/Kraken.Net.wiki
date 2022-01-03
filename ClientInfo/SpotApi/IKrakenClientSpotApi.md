*[generated documentation]*  
`KrakenClient > SpotApi `  
*Spot API endpoints*
  
***
*Get the ISpotClient for this client. This is a common interface which allows for some basic operations without knowing any details of the exchange.*  
**ISpotClient ComonSpotClient { get; }**  
***
*Endpoints related to account settings, info or actions*  
**[IKrakenClientSpotApiAccount](https://github.com/JKorf/Kraken.Net/wiki/IKrakenClientSpotApiAccount) Account { get; }**  
***
*Endpoints related to retrieving market and system data*  
**[IKrakenClientSpotApiExchangeData](https://github.com/JKorf/Kraken.Net/wiki/IKrakenClientSpotApiExchangeData) ExchangeData { get; }**  
***
*Endpoints related to orders and trades*  
**[IKrakenClientSpotApiTrading](https://github.com/JKorf/Kraken.Net/wiki/IKrakenClientSpotApiTrading) Trading { get; }**  
