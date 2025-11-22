# BCHBlaze2025 - Eternal Cash

EternalCash is a perpetuity contract that supports BCH's cashtokens.

## Chipnet Example

The service can be seen running on this [contract](https://chipnet.chaingraph.cash/address/bchtest:rw5lkgygt2dzftxytcdqzhwjp7sf9qnr2svs66zrd2zsgk344x9wcg5gpyhdz)

## Business Opportunities

There is an opportunity to execute user perpetuity contracts and collect the fees. 
Hosting and driving users to the perpetuity contract website could be additional revenue streams in the form of advertising and funneling users to additional services.

### Needed Enhancements

1. Implement a timelock (able to exhaustively run, used for testing only)
1. API and background service to complete the executor SAAS
1. UI/UX Design Improvements

### Potential Enhancements

1. Adjustable payout rate
1. Adjustable fee rate or fixed
1. Use BCH to pay executor instead of cashtokens

## Dependencies

Node v22.17.0
Yarn v1.22.22

## How to Run

1. After cloning this repo, open a command line and navigate to the clone directory
1. Run `yarn build` 

### Run Client

1. `cd ./client`
1. `yarn start`
1. The client by default binds to http://localhost:3000
