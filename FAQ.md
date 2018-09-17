# Frequently Asked Question

## What is Ion?
Please see [here](https://github.com/clearmatics/ion/wiki).

## Can Ion Interoperate With Protocol XYZ?
Yes. Ion is a general interoperability framework designed to work agnostically towards the chain with which it is interoperating. However, for each protocol interoperated with a specific and appropriate implementation of the validation module must be written. This validation module must then update the Ion hub contract with the data required to perform a state transition proof.