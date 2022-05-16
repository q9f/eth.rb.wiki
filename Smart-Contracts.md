The `eth` gem allows for creating smart contracts from a file, from address and ABI, as well as from binary payload and ABI.

* From **file**: provide a Solidity code file and the library will compile it and provide an object with a name and ABI that can be easily deployed using a client.
* From **payload and ABI**: alternatively, if you have the binary payload and the ABI, a contract can be created that can be deployed too. Once deployed, it's possible to interact with the contract.
* From **address and ABI**: to interact with a public contract, e.g., the ENS registry, you will need the address and the ABI. It's possible to read the contract using a _call_ or to write the contract by using _transact_.