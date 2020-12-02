```js
{
  entities: {
     watchedAssets: {
      1: {
          id: 52,
          tickerSymbol: "NFLX",
          companyName: "Netflix",
          Price: 503.97,
          percentChange: 2.77,
          holdingId: 3
      },
      2: {
          id: 53,
          tickerSymbol: "AMD",
          companyName: "AMD",
          Price: 92.60,
          percentChange: 0.06,
          holdingId: 1
      },
      3: {
          id: 35,
          tickerSymbol: "BA",
          companyName: "Boeing",
          Price: 217.00,
          percentChange: 3.06,
          holidngId: 3
      }
    },
    ownedAssets: {
       2: {
           id: 12,
           tickerSymbol: "AAPL",
           companyName: "Apple",
           Price: 123.00,
           percentChange: 3.29,
           holdingId: 2,
           quantity: 10
      },
        4: {
           id: 6,
           tickerSymbol: "TLSA",
           companyName: "Tesla",
           Price: 582.32,
           percentChange: 2.58,
           holdingId: 4,
           quantity: 7
      }  
    },
     users: {
      1: {
        id: 1,
        username: "Rex",       
      }
     }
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
  ui: {
    loading: true/false,
    modal: true/false
  },
  session: {
    user: {
      id: 1,
      username: "Rex",
      buyingPower: 99999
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