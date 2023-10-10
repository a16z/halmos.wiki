Welcome to the halmos wiki!

# internal-error

It seems you've encountered a halmos bug or limitation! Some options:

1. [search for existing issues](https://github.com/a16z/halmos/issues)
1. [ask about your issue on Telegram](https://t.me/+JYgxcLjBetxiZTkx)
1. [file a new issue](https://github.com/a16z/halmos/issues) (please provide as many details as possible)


# loop-bound

To avoid the [path explosion problem](https://en.wikipedia.org/wiki/Path_explosion), halmos performs bounded analysis. This message means that you have hit such a bound, and so the exploration of all possible paths has been cut short. 

Workarounds:
- you can try reducing the complexity of the code under test, in particular around looping and branching
- you can try increasing the loop bound with the `--loop` option (but results may take longer)


# unsupported-opcode

During execution, the EVM in Halmos encountered an opcode that it does not support yet. Some of these are already known, see the [existing issue](https://github.com/a16z/halmos/issues/129). 

Please consider implementing the missing opcode and opening a pull request, adding a new opcode is typically a good first issue to tackle!


# counterexample-invalid

As a first step you can try again with adding the --print-potential-counterexample option, as suggested in the message. this will reveal the hidden counterexample, but please note that it may not be valid.

If the counterexample doesn't make sense, you can try again with the `--solver-subprocess` option (but without `--solver-parallel`). This may take a long time, but should produce valid output.

--

Extra context: halmos employs SMT solvers to search for counterexamples. But if the bytecode includes nonlinear arithmetic (i.e., division, multiplication, modulo), the SMT solvers might become very slow, even if they are not relevant to assertions. To mitigate this, the nonlinear arithmetic reasoning is disabled by default, but this can sometimes result in generating invalid counterexamples.

Adding the `--solver-subprocess` option re-enables the nonlinear arithmetic reasoning, which might be able to produce a valid counterexample, if any. Not that due to the limitations of SMT solvers, it may not finish in a reasonable amount of time in some cases.


# counterexample-unknown

This is typically caused by a timeout in the assertion solver. Here are some potential things you can try to fix this:

- try to reduce the complexity of the test function (for instance by removing irrelevant code)
- increase the assertion solver timeout, or disable the timeout entirely with `--solver-timeout-assertion 0`


# library-placeholder

Halmos tried to load bytecode that contains library placeholders. This typically happens when you use public library functions in a Solidity source file, resulting in unlinked bytecode that will perform a `DELEGATECALL` at an address that is as yet undetermined because the placeholder has not been replaced by a concrete address.

See:
- [known issue #73](https://github.com/a16z/halmos/issues/73)
- [Solidity docs](https://docs.soliditylang.org/en/latest/contracts.html#libraries)

As a workaround, it is suggested to avoid using public library functions (change the visibility to `internal` or copy the function in your own contract if possible)
