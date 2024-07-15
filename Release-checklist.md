Please run through this checklist every time when we are releasing new build.
## Vault management
### Create vault
- [ ] Create a 2/2 vault
- [ ] App go to vault detail screen , and correctly open newly created vault
- [ ] Default chain has been added correct  (BTC,ETH,BSC,THORChain,Solana)
- [ ] Add one UTXO chain , make sure address show up correctly
- [ ] Add one EVM chain , make sure chain added and address show up correctly
- [ ] Add one Cosmos chain, make sure chain added and address show up correctly
- [ ] Select ETH and add USDT , USDC token , make sure token get added to chain view
### Vault settings
- [ ] Click Vault setting, make sure Vault setting screen open correct
- [ ] Click Vault Detail , make sure Vault detail show up correctly
- [ ] Click Backup , provide a password, make sure we can backup vault
- [ ] Click Backup , Skip password, make sure the backup file is created 
- [ ] Click Rename , make sure vault name can be renamed
- [ ] Click Reshare , make sure you can grow 2/2 vault into a 2/3 vault
- [ ] Click Reshare, make sure you can shrink 2/3 vault into 2/2
- [ ] Click delete, make sure you can delete vault
- [ ] Import the Vault backup created before.
- [ ] Import an already existing vault, make sure the vault can't be imported   
***

## Sending
### UTXO chain (LTC/DOGE)
- [ ] Send out some LTC/DOGE , make sure fee is correct , and transaction get send and broadcast
### EVM (ETH)
-[ ] Send out some ETH , make sure fee is correct , and transaction signed and broadcasted
- [ ] Send out some USDC, make sure fee is correct , and transaction signed and broadcasted
### Cosmos(THORChain)
 - [ ] Send out some RUNE , make sure fee is correct , and transaction signed and broadcasted
***
## Swap
- [ ] Swap some RUNE to DOGE/LTC , make sure fee is correct , transaction signed and broadcasted
- [ ] Swap some token to RUNE , make sure fee is correct, transaction is signed and broadcasted
- [ ] Swap some ERC20 to RUNE , make sure quote is correct, transaction is signed and broadcasted
- [ ] Swap between ERC20(USDC <-> USDT), make sure quote is correct , and transaction signed and broadcasted
***
## Cross device interaction
- [ ] Make sure you can create a vault with both IOS device and Android device
- [ ] Initiate a send from Android device , and pair with IOS device to send
- [ ] Initiate a send from IOS device , and pair with Android device
- [ ] Initiate a swap from android device, and pair with IOS device to swap
- [ ] Initiate a swap from IOS device , and pair with android device to finish the swap
- [ ] Export a vault from IOS device , and import to android device
- [ ] Export a vault from android device , and import to IOS device

