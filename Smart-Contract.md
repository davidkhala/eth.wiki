All smart contracts have an address

# Contract Application Binary Interface (ABI)
The Contract Application Binary Interface (ABI) is the standard way to interact with contracts in the Ethereum ecosystem, both from outside the blockchain and for contract-to-contract interaction. 
- The API spec for an ETH contract
- equivalent to chaindode metadata in Hyperledger Fabric
- This specification does not address contracts whose interface is dynamic or otherwise known only at run-time.
- Data is encoded according to its type, as described in this specification. The encoding is not self describing and thus requires a schema in order to decode.



## Language
### [Vyper](https://github.com/vyperlang/vyper)
- Vyper code looks and feels like Python

### Yul
Yul excels at optimizing smart contracts and reducing gas costs
- Built to translate straightforwardly to bytecode
- Aka. JULIA, IULIA

