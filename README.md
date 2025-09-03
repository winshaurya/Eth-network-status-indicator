<h1 align="center" markdown="1">Eth-network-status-indicator</h1>
<p align="center" markdown="1">
  <!-- Add your own badge for Eth-network-status-indicator here -->
  </a>
  <>
  </a>
</p>
<p align="center">
<img
  src="https://user-images.githubusercontent.com/4658359/30234946-21873ec8-94c8-11e7-88ee-296b098a49f8.gif"
/></p>

This project is now maintained by **winshaurya**.
A MetaMask inspired component to show users the status of their network connectivity.

Repository: [Eth-network-status-indicator](https://github.com/winshaurya/Eth-network-status-indicator)

## Installation
Using npm:  
`$ npm install --save Eth-network-status-indicator web3@^0.x.x babel-polyfill`  

Using yarn:  
`$ yarn add Eth-network-status-indicator web3@^0.x.x babel-polyfill`

## Usage
```javascript
import 'babel-polyfill'
import React from 'react'
import NetworkStatus from 'Eth-network-status-indicator'

const MyApp = () => (
  <div>
    <NetworkStatus />
  </div>
)

export default MyApp
```

If you're already managing state and wish to explicitly pass a network id, try out the stateless version:
```javascript
import React from 'react'
import NetworkStatus from 'Eth-network-status-indicator/stateless'

const MyApp = () => (
  <div>
    <NetworkStatus
      networkId='1' // 1, 3, 4, 42, null, 'not-listening', or 'account-not-unlocked'
      address='0xe80C8E9ecB8e0F8CF75f4C5D1c15A065575a1cb9' // optional
    />
  </div>
)

export default MyApp
```

## Demo
To run the demo app locally, clone this repo and run:
```
$ cd ../Eth-network-status-indicator
$ npm install
$ npm run demo
```
Then visit [localhost:3000](http://localhost:3000) in your browser.

## Contributing
To contribute effectively, follow these steps:
1. Create a feature branch: `git checkout -b my-new-feature`
2. Commit your changes: `git commit -m 'add some feature'`
3. Push to the branch: `git push origin my-new-feature`
4. Submit a pull request!

## Inspiration
* [MetaMask](https://github.com/MetaMask/metamask-extension) - User interface
* [react-web3](https://github.com/coopermaruyama/react-web3) - User experience
* [DAO1901](https://github.com/asseth/dao1901) - State management using Redux Sagas
