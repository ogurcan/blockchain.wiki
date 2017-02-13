# ==What is Ethereum?==

Ethereum is a  decentralized platform that runs [[smart contract]]s: applications that run exactly as programmed without any possibility of downtime, censorship, fraud or third party interference. 

Ethereum is a public blockchain with an associated cryptocurrency called <tt>ether</tt>, like [http://coinmarketcap.com/currencies/views/all/ hundreds] which came before it. Unlike other blockchains, Ethereum enables anybody to create a [[smart contract]] inside the blockchain. A contract is a computer program with an associated miniature database, which can only be modified by the program that owns it. If a blockchain user wants to change a database, they must send a digitally signed message to its contract. The code in the contract examines this message to decide whether and how to react.

[https://www.ethereum.org/ Ethereum] is a decentralized platform that runs [[smart contract]]s: applications that run exactly as programmed without any possibility of downtime, censorship, fraud or third party interference.

# ==Ethereum Wallet==

[[EthereumWallet|Ethereum Wallet]]  is a gateway to decentralized applications on the Ethereum [[blockchain]]. It allows you to hold and secure ether and other crypto-assets built on Ethereum, as well as write, deploy and use [[smart contract]]s.

==Examples==

Before starting using Ethereum, make sure that your computer has at 4 GB of RAM relatively fast CPU since the [[Directed Acyclic Graph|Directed Acyclic Graph (DAG)]] is very large (around 3 GB). It is especially important to know this, if you are using a Virtual Machine.

===Interacting with Ethereum===

There are several clients for intereacting Ethereum: [https://github.com/ethereum/cpp-ethereum/ cpp-ethereum], [https://github.com/ethereum/go-ethereum go-ethereum], [https://github.com/ethereum/ethereumj ethereumj] etc (for a full list [http://www.ethdocs.org/en/latest/ethereum-clients/choosing-a-client.html click here]). '''cpp-ethereum''' is a client written C++, '''ethereumj''' is in Java and '''go-ethereum''' in JavaScript. 

In this tutorial, we focus on '''go-ethereum''' ('''geth''') since it is one of the leading implementations for the moment. '''go-ethereum''' implements a javascript runtime environment ([https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console JSRE]) that can be used in either interactive (console) or non-interactive (script) mode.

* '''Interactive Examples''': Before you begin, make sure that the Go implementation '''geth''' is installed as described [https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum here]. Also for working with contracts, make sure that the Solidity compiler is installed as described [https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial#install-solc-on-ubuntu here]. After having installed geth and Solidity, create a directory for putting alll the following examples and name it '''ethereum_test_networks'''.
** [https://github.com/chafey/ethereum-private-network Interacting with a Private Network]: The objective of example is to show how you can interact and use a private network using the Go implementation geth. In this example private network, there is one single node which has several accounts inside. You will learn how to check balances of the accounts, how to make transactions and how to execute contracts. The instructions in the example is given for Mac OS X but it also been tested for Ubuntu and it works fine.
** [[Setting Up a Local Private Test Network with One Node]]: The objective of this example is to show how to set up a private local network. We will first create a network with one node which has several accounts and show how to make transactions and execute contracts between the accounts of a single node (just like in the first example). We will than set up a second node and show how to make transactions and execute contracts between the accounts of different nodes located in the same machine.
** [[Using Ethereum Test Network through Ethereum Wallet]]: The objective of this example is to show how to connect to the test network of Ethereum and set up a private local network for testing scenarios using [[geth]].

* '''Non-Interactive Examples'''

===Developing DAPPS===


==See Also==
* [http://www.ethdocs.org/en/latest/ Ethereum Homestead Documentation]. Ethereum documentation is a bit sparse and some of them are out of date or incomplete. Homestead is the most stable and reliable documentation according to the developers of Ethereum.
