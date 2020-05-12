# Chainlink

Decentralized oracles. Distributed off-chain data, on-chain.

## Key Use Cases
1. "Centralized oracles are (arbitrage) vulnerability". Avoiding this.
2. Market Prices Data, IoT events (??)
3. Traditional Payments Data: UPIs, bank accounts, paypal
4. Events on other blockchains
5. "Connect to Any External API", "Send Payments Anywhere" (from your smart contracts)

## How is off-chain data brougnt on-chain?
1. Client contract calls oracle contract with the request.
2. Oracle contract emits the request event
3. This event is subscribed by adapters (servers), which make the API call
4. API response is used as data field in a signature, which is signed by this server and broadcasted to blockchain
5. This sign is nothing but a 'fulfillReq' call on oracle contract. Hence data is received by client contract as this function's return value