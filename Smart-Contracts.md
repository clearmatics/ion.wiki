# Ion Smart Contracts

## [ECVerify.sol](../../blob/default-branch/contracts/ERC223Compatible.sol) library

A safer `ecrecovery(bytes32 hash, bytes sig)` implementation.

## [ERC223.sol](../../blob/default-branch/contracts/ERC223.sol) interface

Describes the [ERC20 Token standard](https://theethereum.wiki/w/index.php/ERC20_Token_Standard).

## [ERC223Compatible.sol](../../blob/default-branch/contracts/ERC223Compatible.sol) interface

Describes the `ERC223ReceivingContract` interface, defines how `tokenFallback(address _from, uint _value, bytes _data)` should look in order to implement contracts that are able to receive tokens.

## [Helpers.sol](../../blob/default-branch/contracts/Helpers.sol) ?not used?

`keccak()` implementation... not used

## [IonCompatible.sol](../../blob/default-branch/contracts/IonCompatible.sol) interface

Implements `IonLinkInterface` and `IonCompatible`.
`IonCompatible` implements multiple events to be triggered  in order for Lithium to catch them.
`IonLinkInterface` interface

## [IonLink.sol](../../blob/default-branch/contracts/IonLink.sol)

Maintains latest merkle root to be verified against a proof given to the withdraw function in ERC223.
`function Update( uint256 _new_block_root )`
`function Verify( uint256 block_id, uint256 leaf_hash, uint256[] proof )`

## [IonLock.sol](../../blob/default-branch/contracts/IonLock.sol)

Implements `ERC223ReceivingContract`
Allows withdraws through `Withdraw( uint256 _value, bytes32 _ref, uint256 _block_id, uint256[] _proof )`

## [Merkle.sol](../../blob/default-branch/contracts/Merkle.sol)

Implements Merkle utils

## [migrations.sol](../../blob/default-branch/contracts/migrations.sol) 

Truffle stuff

## [SafeMath.sol](../../blob/default-branch/contracts/SafeMath.sol) 

Math helper

## [Token.sol](../../blob/default-branch/contracts/Token.sol) 

Implements ERC223 token. Like USC Token
