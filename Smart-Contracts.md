# Ion Smart Contracts

## ECVerify.sol library

A safer `ecrecovery(bytes32 hash, bytes sig)` implementation.

## ERC223.sol interface

```
function balanceOf(address who) constant public returns (uint);
function transfer(address to, uint value) public;
function transfer(address to, uint value, bytes data) public;
event Transfer(address indexed from, address indexed to, uint value, bytes data);
```

## ERC223Compatible.sol interface

Interface from `ERC223ReceivingContract`, defines how `tokenFallback(address _from, uint _value, bytes _data)` should look in order to implement contracts that are able to receive tokens.

## Helpers.sol ?not used?

`keccak()` implementation... not used

## IonCompatible.sol interface

Implements `IonLinkInterface` and `IonCompatible`.
`IonCompatible` implements multiple events to be triggered  in order for Lithium to catch them.
`IonLinkInterface` interface

## IonLink.sol 

Maintains latest merkle root to be verified against a proof given to the withdraw function in ERC223.
`function Update( uint256 _new_block_root )`
`function Verify( uint256 block_id, uint256 leaf_hash, uint256[] proof )`

## IonLock.sol

Implements `ERC223ReceivingContract`
Allows withdraws through `Withdraw( uint256 _value, bytes32 _ref, uint256 _block_id, uint256[] _proof )`

## Merkle.sol 

Implements Merkle utils

## migrations.sol 

Truffle stuff

## SafeMath.sol 

Math helper

## Token.sol

Implements ERC223 token. Like USC Token
