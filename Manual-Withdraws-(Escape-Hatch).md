## Manual Withdraws

## Preface

Manual withdraws should only be used as a **last resort** to retrieve funds from the smart contract in the event that Switcheo is [FUBAR](https://en.wikipedia.org/wiki/List_of_military_slang_terms#FUBAR). It is not for the faint hearted and requires expertise in understanding how to create, form and broadcast a NEO transaction.

With the advent of V2 contract the order books are now managed in an off-chain service. This off-chain service helps us to verify that the transaction that are queued to be broadcasted can be broadcasted perfectly onto the blockchain at a future time.

To provide instantaneous and prevent our off-chain service from having inaccurate contract balances, we implemented a buffer time (currently set to 7 days) before any announced actions can be done.

This means you will need to wait for the buffer time to be up before you can manually withdraw your contract balance. However, it does **NOT** mean that the Switcheo Team will at any point have custody of any funds and all funds are ultimately secured by the blockchain.

## Overview

### Manual withdraws

1. Announce a withdrawal by calling the smart contract operation: ```announceWithdraw```
    - Transaction Type: Invocation
    - Operation: announceWithdraw
    - Parameters (In order):
      - originator: Script Hash of your address
      - assetID: Script Hash of the asset ID you wish to withdraw
      - amountToWithdraw: the amount to withdraw (multiplied by decimal)
2. Wait for the buffer time
3. Perform Step 1 of the withdrawal to reserve UTXO for withdrawing by calling the smart contract operation: ```withdraw```
    - System Assets:
      - Transaction Type: Invocation
      - Operation: withdraw
      - Parameters: - None -
      - Attributes:
        - 0x20: ```<withdrawer's script hash>``` // user as additional witness
        - 0XA1: 0x50 // withdraw flag
        - 0XA3: ```<asset's script hash>```
        - 0xA4: ```<withdrawer's script hash>```
      - Witnesses needed (signatures):
        - withdrawer
    - NEP-5 Assets:
      - Transaction Type: Invocation
      - Operation: withdraw
      - Parameters: - None -
      - Attributes:
        - 0x20: ```<switcheo contract's script hash>``` // contract as additional witness
        - 0XA1: 0x50 // withdraw flag
        - 0XA2: ```<asset's script hash>```
        - 0xA4: ```<withdrawer's script hash>```
      - Witnesses needed (signatures):
        - withdrawer
        - contract:
          - ```{ invocationScript: '0000', verificationScript: '' }```
4. Perform Step 2 of the withdrawal to flush the reserved UTXO by calling the same smart contract operation this time with different attributes: ```withdraw```
    - System Assets:
      - Transaction Type: Invocation
      - Operation: withdraw
      - Parameters: - None -
      - Attributes:
        - 0x20: ```<switcheo contract's script hash>``` // contract as additional witness
        - 0XA1: 0x51 // complete withdraw flag
        - 0XA3: ```<asset's script hash>```
        - 0xA4: ```<withdrawer's script hash>```
      - Witnesses needed (signatures):
        - withdrawer
        - contract:
          - ```{ invocationScript: '0000', verificationScript: '' }```
    - NEP-5 Assets:
      - Transaction Type: Invocation
      - Operation: withdraw
      - Parameters: - None -
      - Attributes:
        - 0x20: ```<switcheo contract's script hash>``` // contract as additional witness
        - 0XA1: 0x51 // complete withdraw flag
        - 0XA2: ```<asset's script hash>```
        - 0xA4: ```<withdrawer's script hash>```
      - Witnesses needed (signatures):
        - withdrawer
        - contract:
          - ```{ invocationScript: '0000', verificationScript: '' }```
    - New style NEP-5 Assets:
      - Transaction Type: Invocation
      - Operation: withdraw
      - Parameters: - None -
      - Attributes:
        - 0XA1: 0x51 // complete withdraw flag
        - 0XA2: ```<asset's script hash>```
        - 0xA4: ```<withdrawer's script hash>```
      - Witnesses needed (signatures):
        - withdrawer

5. Funds that were in the contract balance should be in your wallet after the transactions persist

### Cancellation of existing offers

1. Find the offer hash of the offer you want to cancel
    - _Note: The smart contract only recognises offers (individual offers made by a maker) and do not have information on orders_
    - Find your offerhash via your transaction history which contains information of the offers you made on the blockchain via ```makeOffer```
2. Announce a cancellation of the offer by calling the smart contract operation: ```announceCancel```
    - Transaction Type: Invocation
    - Operation: announceCancel
    - Parameters (In order):
      - originator: ```<withdrawer's script hash>```
      - assetID: ```<asset's script hash>```
      - amountToWithdraw: the amount to withdraw (multiplied by decimal)
    - Attributes: - None -
1. Wait for the buffer time
2. Do a cancellation transaction to cancel offer by calling the smart contract operation: ```cancelOffer```
    - Transaction Type: Invocation
    - Operation: cancelOffer
    - Parameters:
      - offerHash: Offer Hash of your offer
    - Attributes:  - None -
3. Funds should appear in your contract balance and your can start  the withdrawal process by following the manual withdraw steps above
