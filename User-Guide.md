# Introduction
IOTAcooler is a cold storage and spending wallet for the IOTA cryptocurrency. A wallet is called cold when the keys, required to spend funds, are kept offline for security reasons. All major attack vectors against cryptocurrency involve an active connection the internet. Common threats are malware that infect devices to steal private keys (seeds) and phishing attacks. The best way to protect against common threats is to simply lock away (disconnect) the wallet keys by separating the signing process (making a transaction) from the online device running the main wallet software. IOTAcooler achieves this by using IOTA multisig addresses that require two signing seeds to make a transaction, of which one seed, called `offline signing seed`, is never exposed to the internet, thus stealing funds becomes very very difficult without physical access to the offline device. Physical security is much easier to handle, especially when additional measures, like storing the seeds encrypted inside a password manager, are taken.

Please read the [introduction and security tips](https://github.com/joshirio/iota-cooler/wiki/Generating-IOTA-Seeds-Securely#introduction-and-security-tips) wiki page for additional security considerations.

## Device Roles
There are two roles a device can play in IOTAcooler. For testing purposes, it is possible to change the active role on the current device, see [testing IOTAcooler on the same device](https://github.com/joshirio/iota-cooler/wiki/Testing-IOTAcooler-on-the-same-device).
### Online Signing Device
### Offline Signing Device