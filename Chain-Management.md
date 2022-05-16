The `Eth::Chain` module provides some convenience for management of various chains and replay protection (EIP-155).

```ruby
chain_id = Eth::Chain::OPTIMISM
# => 10
```

For Ethereum testnets, please consider `Eth::GOERLI` ([Goerli Testnet](https://goerli.net)) or `Eth::SEPOLIA` ([Sepolia Testnet](https://sepolia.dev)).

Most functionality is mainly for internal use only, but check out the [API documentation](https://q9f.github.io/eth.rb/Eth/Chain.html) for a full overview.