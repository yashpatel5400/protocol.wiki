# Overview
Here is documented the suite of tools and procedures we followed in doing testing. Of course, as with many first experiences, the testing was quite illuminating to some developers of the team in seeing how testing in Solidity typically works, seeing as this was their first major project on the platform. In that line, this wiki page serves the dual purpose of documenting the testing procedures we followed and explaining how the testing suites are intended to be used, with the latter largely aimed at new Solidity developers. The two sections have been separated, so as to allow people familiar with the standard testing infrastructure tools to simply read up on what specifically we implemented.

# General Solidity Testing
Note: "I" here refers to a developer on the SafeContract team who was quite new as a Solidity developer. This does not represent all or even most of the team.

As a relatively new Solidity developer, I had some misconceptions regarding both the deployment of contracts and the interactions there between. Testing largely shed light on all of these, on which I elaborate further below.

## Contract Deployment
My first issues came in just getting the contracts deployed. Getting the contracts deployed is typically as simple as just calling "truffle deploy" with some blockchain network to deploy to running on localhost port 8545 (i.e. geth testnet or testrpc). It only got complicated because the Balances contract in its deployment requires arguments to actually deploy. Of course, in the final deployment, we wouldn't be deploying the balances separately -- these are instead created programmatically in the "deployVault" function. The main gap in my understanding came from the fact I didn't connect "new Balances" as being the same as deploying the Balances contract. 

This misunderstanding also cropped up in the fact that, if trying to call "RewardDAO.deployed()" multiple times, the objects would all be pointing to the same object (i.e. any call to RewardDAO.deployed() pointed to the same address). I originally _thought_ that each call to  .deployed() spawned a new contract and deployed that. However, the address being the same makes complete sense in knowing that .deployed() simply returns the actual contract that was deployed by the truffle deployment script.

_Takeaway:_ "new XYZ" and "deploy XYZ" are equivalent, and XYZ.deployed() points to the original contract that was deployed

## Contract Sender
This was quite a simple issue, but definitely important in the context of doing money transfer. I didn't quite know what "msg.sender" referred to and whether it stayed static within a single call. For example, let's say we have the following code:

```
contract DumbCoin {
    ...
    function transfer(address _otherDumbCoin) public {
        OtherDumbCoin odc = OtherDumbCoin(_otherDumbCoin);
        odc.testcall();
    }
}

contract OtherDumbCoin {
    ...
    function testcall() public {
        **whoAmI**(msg.sender);
    }
}
```

It was clear that calling the testcall() from the truffle console terminal would make the context of msg.sender whichever account is pointed to by web3.eth.coinbase. However, it wasn't clear whether it was still that if we called transfer() from the DumbCoin contract. From testing, I realized that was not the case and that it was instead the address of the DumbCoin contract.

_Takeaway:_ Calling a function from within a contract changes the msg.sender address to correspond to the address of that calling contract

## "invalid opcode"
This was a relatively quick-to-realize misunderstanding. Whenever truffle encounters a thrown error within the code, it seems to error out with the message "invalid opcode." This seems quite misleading, since it almost seems as though the EVM is actually not able to parse the contract code. After realizing this simply indicates a thrown exception, debugging became much easier.

_Takeaway:_ The truffle "invalid opcode" simply indicates an error being thrown

## Bancor Tokens (ERC20 Wrappers)
One of my largely misunderstandings was that the ERC20 tokens themselves were transferring _ether_ in their implementations of transfer and transferFrom. Instead, it seems like that is **not** that case and that, instead, these functions change the internal state of what is maintained in ERC20 contract "records." In other words, the contract for your ERC20 token of interest will still hold on to the actual _ether_ in doing its transfer and transferFrom calls. **But**, the record of wrapper tokens associated with your account will change, so that when you do the call to .withdraw, which transfers **actual _ether_**, you get the appropriate amount of ether. Let's take an example:

Using the same DumbCoin contract from above and now supposing it's an ERC20 token, there are records that maintain how many coins are associated to your account. We'll denote your account as 0xDEADBEEF. Then, internally, the records may look something like:

{
    0x00001111: 3, 
    ...
    0xDEADBEEF: 0,
    ... 
}

If you call .transfer(5, "0x00001111"), it would do _nothing_, since the records associated with your account indicate 0 tokens in the records. However, if we are calling _from_ 0xDEADBEEF with dumbCoin.deposit( { value: 50 } ), we have given the contract 50 (ignore units for now -- assume wei) of actual **value,** and the internal records would update to show this:

{
    0x00001111: 3, 
    ...
    0xDEADBEEF: 50,
    ... 
}

_Now_, if we call transfer(5), **no actual ether is transferred.** ONLY the internal representation of the records is modified to be:


{
    0x00001111: 8, 
    ...
    0xDEADBEEF: 45,
    ... 
}

In doing the withdrawal, when **actual ether is transferred,** we get the appropriate amount based on the internal representation.

_Takeaway:_ transfer/transferFrom change the internal state rather than actually shuffling around ether

# Specific SafeContract Testing
Here we describe what exactly our testing suite represented. This will likely expand in the future as manual testing becomes less and less feasible. However, the tight feedback loop with manual testing is quite crucial when it comes to iterating quickly for initial development.

## testrpc
Useful for fast iterating -- there is one account that is associated with your web3.eth.coinbase, which is essentially the messaage sender from the truffle console context. Thus, testing on this platform mostly arose in the form of running testrpc, deploying the contract, and then doing manual checks in the truffle console using the test/test.js script lines written.