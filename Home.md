node-trade-opskins-manager is a node.js module for managing Trade Offers within the Opskins ExpressTrade platform.

When you require() the module, the TradeOpskinsManager class is returned.

# Example

```javascript
const options = {
  "uid": "2522259", 
  "pollInterval": 10000, 
  "cancelTime": 3 * 60 * 1000,
  "apiKey": '67ce5505a1bdcb6cddc3de5216604c', 
  "sharedSecret": 'VMLDSWDJKWUHDLA5D'
};

const TradeOpskinsManager = require('trade-opskins-manager');
const manager = new TradeOpskinsManager(options);

// show your inventory in console or error if something wrong
manager.getInventory({"app_id": 1}).then(console.log).catch(console.error);
```
For more examples visit this [link](https://github.com/darkwar123/node-trade-opskins-manager/tree/master/examples).