Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer` in main.
*  `/` (unauthenticated)
   * splash

*  `/` (authenticated)
   * `MainChart`
   * `WatchList`
   * `TransactionHistory`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/cryptos/:cryptoId`
  * `CryptoShow`