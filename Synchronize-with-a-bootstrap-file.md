Sometimes is it necessary and easy to resynchronize the blockchain source to your wallet using a physical file rather than the internet to download, this saves a lot of time and bandwidth (with an up to date bootstrap file) not having to deal with network bottlenecks and also assure you have an up to date version, and fast.

It is very easy to apply the bootstrap and update your wallet, just follow the steps from here:
1. Download the latest bootstrap file
1. Shutdown your QT or Daemon wallet
1. Navigate to the data directory
1. Copy the `bootstrap.dat` file into the data directory
1. Restart the wallet, it will then reindex the blockchain files
1. After fully synced you can restart the wallet and use in the normal way

Where is the data directory?
* For Windows OS: `C:\Users\YOURUSERNAME\AppData\Roaming\ScrivCore`<br/>
* For Linux OS: `/root/.scrivcore`<br/>
* For Mac OS: `Library/Application Support/ScrivCore`<br/>

### This article did not help? Reach us at [Discord](https://discord.io/scriv), [Telegram](https://t.me/scriv_network) or [Email](contact@scriv.network).