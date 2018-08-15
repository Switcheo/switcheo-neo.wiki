### WIP: This guide is WIP and will be updated with code examples on how to achieve this.  

Manual withdraws should only be used as a **last resort** to retrieve funds from the smart contract in the event that the Switcheo is [FUBAR](https://en.wikipedia.org/wiki/List_of_military_slang_terms#FUBAR). It is not for the faint hearted and requires expertise in understanding how to create, form and broadcast a NEO transaction.

With the advent of V2 contract the order books are now managed in an off-chain service. This off-chain service helps you to verify that the transaction you are about to broadcast can be broadcasted perfectly onto the blockchain at a future time.

To prevent the off-chain service from having inaccurate contract balances when other clients are trying out our manual withdraws, we implemented a buffer time of 7 days before any announced actions can be done.

_Note: This means you will need to wait a minimum of **7 days** before you can manually withdraw your contract balance. We do need to implement this restriction in the smart contract for the contract to work nicely with our off-chain service to provide instantaneous transactions. However, it does NOT mean that the Switcheo Team will at any point have custody of your funds._

**Here is an overview of manual withdraws:**
1. Announce a withdrawal by calling the smart contract
2. Wait 7 days
3. Do Step 1 withdrawal transaction to reserve UTXO for withdrawing
4. Do Step 2 withdrawal transaction to withdraw from contract
5. Funds that were in the contract balance should be in your wallet

**Cancellation of existing offers**
1. Find the offer hash of the offer you want to cancel
   _- Note: The smart contract only recognises offers (individual offers made by a maker) and do not have information on orders_
2. Announce a cancellation of the order by calling the smart contract
3. Wait 7 days
4. Do a cancellation transaction to cancel offer and restore funds to contract balance to withdraw
5. Start withdrawal by following the manual withdraw steps above