```js
{
  entities: {
     watchedAssets: {
      "NFLX": {
          id: 2,
          tickerSymbol: "NFLX",
          companyName: "Netflix",
          Price: 503.97,
          percentChange: 2.77,
      },
      "AMD": {
          id: 13,
          tickerSymbol: "AMD",
          companyName: "AMD",
          Price: 92.60,
          percentChange: 0.06,
      },
      "BA": {
          id: 35,
          tickerSymbol: "BA",
          companyName: "Boeing",
          Price: 217.00,
          percentChange: 3.06,
      }
    },
    ownedAssets: {
       "AAPL": {
           id: 6,
           tickerSymbol: "AAPL",
           companyName: "Apple",
           Price: 123.00,
           percentChange: 3.29,
           quantity: 10
      },
        "TLSA": {
           id: 12,
           tickerSymbol: "TLSA",
           companyName: "Tesla",
           Price: 582.32,
           percentChange: 2.58,
           quantity: 7
      }
    },
    user: { 
         1: {
            username: "rex",
            buyingPower: 99999,
            stockId: 2, 6, 12, 13, 35
         }  
    },
     news: {
      {
        highline: "CDC panel says health",
        source: "CNBC",
        datetime: "120120"
        url:"CNBC.com"
        imgUrl: "http:\\..." (img_url)
      }
     }
  },
  session: {
    user: {
      id: 1
    }
  },
  errors: {
    session: [
              "Incorrect username or password",
              "Password is too short"
    ],
    users: ["not enough buying power"]
  }
}
```