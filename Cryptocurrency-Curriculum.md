## Intended Audience

techies with general programming knowledge, wishing to learn the core ideas of cryptocurrency and how to develop for these platforms

## Economics Track

* Basic concepts and functions of money
  * Store of value, medium of exchange, unit of accounting
  * Fungibility

## Technology Track

### Intro to cryptography
* Public key crypto basics
* Hash functions
* Cryptographic proofs

### Blockchain basics
* Proof of work mining
* Basic blockchain structure
  * interactive visualization 
  * see https://anders.com/blockchain/
  * https://youtu.be/_160oMzblY8
  * Merkle trees
* Basic concepts
  * Fungibility and privacy
  * Hard forks and soft forks

### How Bitcoin works
* Proof of work mining
* [Design choices](https://bitcoinmagazine.com/articles/satoshis-genius-unexpected-ways-in-which-bitcoin-dodged-some-cryptographic-bullet-1382996984/)
* Payment scripts
* Ecosystem - users, miners, exchanges

### Intro to Ethereum programming

* See Hungarian presentation by Phraktle: https://youtu.be/B-pZotb2zCo

* deterministic code
  * given the same inputs / state, calls must yield identical results
  * no (truly) random numbers
  * no external calls (to other services or libraries)
  * no dependence on architecture (floating point was omitted)

* Ethereum Virtual Machine (EVM)
  * 256 bits
  * stack based
  * memory (transient)
  * storage (on blockchain)
  * no garbage collection / memory management
  * some cryptographic opcodes (e.g. hashing)

* execution cost (gas) tracking
  * every operation (instructions, memory/storage ops) has a well-defined cost
  * gas limit (for bounded execution)

* contract
  * contracts receive (and return) an opaque data blob

* calling conventions (ABI) [TODO check if this is defined by EVM or Solidity]
  * how parameters and return values are serialized to binary
  * defines method dispatch table

* contract lifecycle
  * deploy code
  * it’s immutable (though you can call various addresses)
  * [TODO check how exactly deployment works]

* Contract structure
  * functions
  * default fallback function
  * constructors
  * read-only (constant) methods (eth node can evaluate it locally) 
  * vs. transactions

* instance state
  * slots allocated on storage

* Data structures
  * struct
  * mapping
  * array

* Control flow
  * Throw/require/assert

* Calling other contracts
  * just an address + interface definition

* Checks-Effects-Interactions

### Advanced topics

Oracles

Concurrency
* the blockchain forces a serialized order of transactions
* while miners may execute them in a different order, the network converges on a single version of the truth (consensus)
* code may only depend on state/transactions that happened before [TODO check that’s the same within the block]

Other resources
A video that does a good job at giving a high-level overview the bitcoin system without dumbing it down too much : https://www.youtube.com/watch?v=Lx9zgZCMqXE
The author has a more complete blockchain tech course available, but it’s behind a paywall.

Crowdsourced ether reading list: https://github.com/Scanate/EthList

## Other major altcoins
* Litecoin
* Monero
  * Use cases
  * Intro to zero knowledge proofs
* Dash
  * Centralized masternode structure
* Decred
  * PoW/Proof of stake system, governance
* STEEM
* StorJ/SIA
  * 'resource bond' concept