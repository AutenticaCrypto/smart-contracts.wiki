# Autentica Market (_AUTMKT_)

Autentica Market (_AUTMKT_) is an ERC-721 smart contract that enables anyone to mint NFTs through our [Marketplace](https://www.autentica.market). In addition to the ERC-721 standard, our smart contract also enables creators to receive royalties for each subsequent sale by implementing a proprietary solution which is described in the [IERC721Autentica](https://github.com/AutenticaCrypto/smart-contracts/blob/main/contracts/IERC721Autentica.sol) interface but also the [ERC-2981](https://eips.ethereum.org/EIPS/eip-2981) standard to ensure that creators are compensated for every sale, regardless of whether that sale occurs on the same platform where the NFT was originally created or on a different platform entirely that also supports that standard.

Minting NFTs can be a problem for many artists because of the technical aspects or because of the high costs associated to this process, and for this our Autentica Market (_AUTMKT_) smart contract enables creators that use our [Marketplace](https://www.autentica.market) to have someone else cover the minting process and pay for the gas fees associated to it. What this means is that a creator can choose to have an investor to mint the NFT on his behalf and also cover the associated gas fees, while the the newly created NFT is owned by the creator. This solution is implemented on both the [Autentica Marketplace](https://www.autentica.market) and the smart contract.

## Technical

The smart contract inherits [OpenZeppelin Contracts](https://openzeppelin.com/contracts/)'s `Context`, `ERC721URIStorage`, `ERC721Enumerable`, and `AccessControl` abstract contracts and implements the `IERC2981` and `IERC721Autentica` interfaces.

### Types

In order to support rolyaties and keep references to the investors that handled the NFT minting process on behalf of other creators we defined the following structure called `TokenDetails`
```solidity
struct TokenDetails {
    /// Address of the wallet that created the token.
    address creator;
    /// Address of the wallet who paid for gas fees.
    address investor;
    /// The value ranges between 0 and 100 multiplied by (10 ** DECIMALS).
    uint256 royaltyFee;
    /// The value ranges between 0 and 100 multiplied by (10 ** DECIMALS).
    uint256 investorFee;
}
```
This structure enables us to determine who created the token, who minted it (the creator or an investor), the royalty fee, and if the royalty fee should be shared with an investor if the token was not minted by the creator.

### Storage

The additional storage that this smart contracts uses on top of the `ERC721URIStorage`, `ERC721Enumerable` and `AccessControl` is the address of the NFT Marketplace smart contract which handles the trading part and a mapping from token ID to the `TokenDetails` structure which contains information like the creator and investor address, royalty fee and the investor fee.

### Source Code

The source code for the token can be found in the [AutenticaERC721.sol](https://github.com/AutenticaCrypto/smart-contracts/blob/main/contracts/AutenticaERC721.sol) file located in the `contracts` folder within this repository.

### Deployments

|  Network  | Address |
| --------- | ------- |
| Ethereum (Rinkeby) | [0x7E7821ef6C1D635f4E7f9Bc0964207CB0F10F45f](https://rinkeby.etherscan.io/address/0x7E7821ef6C1D635f4E7f9Bc0964207CB0F10F45f) |
| Binance Smart Chain (testnet)  | [0x289a01be6A52B664D1C2EDEBB19F6C6419fb8229](https://testnet.bscscan.com/address/0x289a01be6A52B664D1C2EDEBB19F6C6419fb8229) |