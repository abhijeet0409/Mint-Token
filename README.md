# CustomToken (CST)

An ERC-20 example with zero decimals, built on OpenZeppelin Contracts.
The contract owner registers recipients and mints tokens to registered addresses.
The custom `transferTokens` and `burnTokens` methods are for use by the holder.
Use the standard ERC-20 `approve` and `transferFrom` methods for delegated transfers.
The standard inherited ERC-20 transfer methods do not enforce the optional
registration convention of the custom helpers.

## Compile locally

Use Node.js 20 or newer:

```sh
npm ci
npm run build
```

The compiler writes contract ABIs and bytecode to the ignored `build/` directory.
This is a compile-only check. Nothing is deployed or transacted on a blockchain.
The example is not audited and should not be used with real assets.

## License

[MIT](LICENSE)
