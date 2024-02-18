The recent boom in of digital art traded as NFTs created an entirely new type of market for the artists. The vast majority of digital art NFT trades are dominated by only a few marketplaces at the time of this writing (e.g. [OpenSea](https://opensea.io/)), radically splitting the digital art with an ownership tracked in the blockchain world from the rest of the art created, published or presented by the rest of the art community.

Some of the overarching goals of this project in the blockchain/NFT domain is to unify an environment, in which it would be possible to combine an artist's non-web3 collection with a web3 NFT collection in a way that would at the first look be seamless for both the artist and the digital gallery visitor. 

Further extensions of the functionality could include minting an NFT for a physical or digital art to allow transparent change of art ownership in case of an art sale.

# Functionality
Integration of the site with the web3/NFT/blockchain world requires both front and back-end functionality integration.

## Front-end integration
Artists and galleries must be able to;
1. connect a wallet to their already existing account, or
2. use the wallet as an already existing account

To this end it is necessary to structure the `Artist` and `Gallery` identities in a way that would allow both anonymous web3 wallet based authentication, as well, as pairing a non-anonymous `OAuth` based login with the web3 wallet connection.

## Back-end integration
For any connected wallet the back-end will need to perform at least:
1. chain indexing to extract all NFTs associated with the connected wallet on connected chains
2. caching of on-chain, external or IPFS-based NFT art content
3. rendering the NFT related digital art in a form usable and presentable by the fronted gallery display
4. for simplification a single non-web3 identity can only be mapped to a single web3 wallet

# Prototype
The NFT feature implementation is split into 2 general stages:

## Stage 1
Corresponds to the integration of the wallet into the E.V.A Gallery ecosystem in the front-end and loading, caching and integrating the NFT digital art wallet collection in the back-end.

Once completed, any artist or gallery will be able to connect/login using a web3 wallet and create gallery displays and exhibits using either the pure NFT collection or a mixture of NFT and non-NFT art.

## Stage 2
NFT minting for existing non-tokenized art will allow the artists to transition from the physical art world into the fully digital web3 world. In this stage the goal will be to:
1. integrate an external marketplace to facilitate token minting, or
2. prepare the infrastructure allowing secure NFT minting.
    - to aid in the process of easing the artists and galleries into the web3 environment, a temporary functionality of creating a custodial wallet in the artist/gallery's name and delegating the ownership of the minted NFT to it, with the eventual transfer of the wallet's collection to the user's wallet once available (aka. the ***withdraw*** operation).