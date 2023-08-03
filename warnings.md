Welcome to the halmos wiki!

# internal-error

It seems you've encountered a halmos bug or limitation! Some options:

1. [search for existing issues](https://github.com/a16z/halmos/issues)
1. [ask about your issue on Telegram](https://t.me/+JYgxcLjBetxiZTkx)
1. [file a new issue](https://github.com/a16z/halmos/issues) (please provide as many details as possible)


# unsupported-opcode

During execution, the EVM in Halmos encountered an opcode that it does not support yet. Some of these are already known, see the [existing issue](https://github.com/a16z/halmos/issues/129). 

Please consider implementing the missing opcode and opening a pull request, adding a new opcode is typically a good first issue to tackle!


# counterexample-invalid

TBD

# counterexample-unknown

TBD

# library-placeholder

Halmos tried to load bytecode that contains library placeholders. This typically happens when you use public library functions in a Solidity source file, resulting in unlinked bytecode that will perform a `DELEGATECALL` at an address that is as yet undetermined because the placeholder has not been replaced by a concrete address.

See:
- [known issue #73](https://github.com/a16z/halmos/issues/73)
- [Solidity docs](https://docs.soliditylang.org/en/latest/contracts.html#libraries)

As a workaround, it is suggested to avoid using public library functions (change the visibility to `internal` or copy the function in your own contract if possible)
