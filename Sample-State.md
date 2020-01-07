```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "satoshi_nakamoto",
        portfolioIds: [18,19,20]
      },
      2: {
        id: 2,
        username: "david_chaum",
        portfolioId: [29]
      }
    },
    cryptos: {
      1: {
        id: 1,
        symbol: "BTC",
        name: "Bitcoin",
        price: 7,196.72
      },
      2: {
        id: 2,
        symbol: "ETH",
        name: "Ethereum",
        price: 130.08
      },
      3: {
        id: 3,
        symbol: "BCH",
        name: "Bitcoin Cash",
        price: 204.80
      }
    },
    portfolios: {
      18: {
        id: 18,
        cryptoId: 1,
        units: 5.09
      },
      19: {
        id: 19,
        cryptoId: 2,
        units: 51.53
      },
      20: {
        id: 20,
        cryptoId: 3,
        units: 20.48
      }
    },
    transactions: {
      1: {
        userId: 1,
        cryptoId: 1,
        units: 5.5,
        price: 191.39,
        transactionType: 'buy'
      }
    },
    watchlistMembership: {
      1: {
        userId: 1,
        watchlistIds: [5,9]
      }
    },
    watchlistLists: {
      5: {
        watchlistId: 5,
        cryptoIds: [1,2,3]
      },
      9: {
        watchlistId: 9,
        cryptoIds: [11,22,33]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    order: ["Insufficient funds"],
  },
  session: { currentUserId: 25 }
}
```