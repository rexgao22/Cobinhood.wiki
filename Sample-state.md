```js
{
  entities: {
     watchedAssets: {
      1: {
          id: 1,
          tickerSymbol: "NFLX",
          companyName: "Netflix",
          Price: 503.97,
          percentChange: 2.77,
          ownerId: 3
      },
      2: {
          id: 2,
          tickerSymbol: "AMD",
          companyName: "AMD",
          Price: 92.60,
          percentChange: 0.06,
          ownerId: 1
      },
      3: {
          id: 3,
          tickerSymbol: "BA",
          companyName: "Boeing",
          Price: 217.00,
          percentChange: 3.06,
          ownerId: 3
      }
    },
    ownedAssets: {
       12: {
           id: 12,
           tickerSymbol: "AAPL",
           companyName: "Apple",
           Price: 123.00,
           percentChange: 3.29,
           ownerId: 3,
           quantity: 10
      },
        6: {
           id: 6,
           tickerSymbol: "TLSA",
           companyName: "Tesla",
           Price: 582.32,
           percentChange: 2.58,
           ownerId: 3,
           quantity: 7
      }  
    },
    news: {
      {
        highline: "...",
        source: "NYTimes",
        url: "nytimes.com",
        image: "image_url",
        datetime: "123455"
      }
    }
  },
  session: {
    user: {
      id: 1,
      username: "jfrag1",
      buyingPower: 1000000
    }
  },
  errors: {
    session: [
      "Incorrect username or password",
      "Password is too short"
    ],
    purchase: ["You don't have enough buying power for that"]
  }
}
```