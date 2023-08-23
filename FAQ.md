### Does Halmos provide support for mainnet forking?

The mental model of symbolic testing is to ensure that a given contract behaves as expected against all possible inputs and external contracts' states. To achieve this, external contracts need be mocked to represent their arbitrary storage states. This is why we haven't yet prioritized the mainnet forking feature. That said, we've noticed that some external storage slots need to be specified to match the current value from the mainnet. We plan to support additional cheatcodes to allow for that.

Please feel free to share examples that illustrate the use cases you have in mind, as it will greatly help us in developing the cheatcodes for mainnet forking.