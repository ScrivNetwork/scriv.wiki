Sometimes is it necessary and easy to resynchronize the blockchain source to your wallet using a physical file rather than the internet to download, this saves a lot of time and bandwidth (with an up to date snapshot file) not having to deal with network bottlenecks and also assure you have an up to date version, and fast.

It is very easy to apply the snapshot and update your wallet, just follow the steps from here:
1. Download the latest snapshot file
1. Shutdown your QT or Daemon wallet
1. Navigate to the data directory
1. Copy `blocks` and `chainstate` folders into the data directory
1. Restart the wallet
1. After fully synced you can use in the normal way

Where is the data directory?
* For Windows OS: `C:\Users\YOURUSERNAME\AppData\Roaming\ScrivCore`<br/>
* For Linux OS: `/root/.scrivcore`<br/>
* For Mac OS: `Library/Application Support/ScrivCore`<br/>

Where to get the snapshot?
The fresh snapshot is included in every new release: [Scriv Releases](https://github.com/ScrivNetwork/scriv/releases/).