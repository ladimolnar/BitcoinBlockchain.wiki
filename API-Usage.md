There are only two operations that you need to do when using the BitcoinBlockchain library.

1. Create a new BlockchainParser instance by using one of its three constructors. 
2. Invoke BlockchainParser’s method ParseBlockchain. This will return an IEnumerable of “block” instances. Each of these instances will contain data in POCO classes that you can consume. 

Here are three usage scenarios that correspond to the three available constructors of class BlockchainParser.


