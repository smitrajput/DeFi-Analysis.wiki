# Portis Wallet

You can check the faqs [here](https://portis.io/faq). 

## Important Features : 
- Use Gas Station Network (EIP-1613) to fund the transaction fees for users. Helps in the onboarding process. 
- "Trust the app" feature - performs all the non-payable transactions(basically transaction fees) in the background without manual confirmation. It also adds a limit if $1/hour to prevent large unexpected loss.
- Add debit card for US users and credit card for other users to enable direct buying of cryptocurrency from the wallet. No kyc required. Can also use cards to pay for exact amount of transaction fees required in a txn. 
- supports multiple blockchains
- non-custodial. data remains encrypted on the device. 

## Doubts 
- How does recovery work exactly? the private key may not leave the device, agreed. But nowhere its mentioned that the password never leaves the device. Also, if I lose my device, I can log into another device using my password and the wallet is restored. How is that possible? does password contain enough information to recover the wallet? If yes, cant they replicate the wallet themselves, given they probably know the password already? Find out. 


# Argent wallet 

faqs [here](https://www.argent.xyz/faq/)

Important features - 
- non-custodial 
- Store, send and save; borrow, earn interest and invest. Enjoy decentralized apps in just a few taps - including MakerDAO, Compound, Set Protocol, Uniswap, Pool Together, and more. Made it as easy as using Whatsapp interacting with these protocols. 
- sets up time limits for every action to increase security - recovery takes 36 hours, adding guardians take 24 hours, unlocking takes 5 days, etc. 
- [**Imp**] Can lock your wallet - If you lose your phone, or if you are worried someone knows the pin, you can lock the wallet using a guardian(can be a person or a device). No one can transact or change guardian during this period.
    - you can also lock it using argent guard through a website. If this is used, cant unlock it before 5 days,
      it is possible that the person might have access to your email too.
    - details about guardians - [here](https://support.argent.xyz/hc/en-us/articles/360022631992-About-Guardians)
- can set up trusted contacts - can be used while recovery
- Recovery - Easily recover access using your trusted contacts, hardware wallets (Ledger and Trezor), or even a MetaMask account. You'll never need a seed phrase again. 
- Details about recovery - [here](https://support.argent.xyz/hc/en-us/articles/360022631412-About-wallet-recovery)
    - we need signatures from a majority of guardians to approve the recovery. 
    - As the private key is stored securely in the device itself, and no seed phrase is stored, it cant be recovered on a new device, even with the help of guardians. But in this case, we don't need to recover the private key at all; the wallet is a smart contract wallet, and your guardians can testify for a new private key on a new device, and now you can use that to recover all your funds. Check [here](https://support.argent.xyz/hc/en-us/articles/360022518172-Why-don-t-I-need-a-seed-phrase-) for more information.