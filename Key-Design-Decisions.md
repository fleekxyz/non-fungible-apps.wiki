### Basic Structure

The contract will contain a mapping that would serve as the main collection of sites.  These sites would be a struct and have its own schema and functionality to represent and in the future automate infrastructure from on-chain contracts. We hope this structure in the future becomes an ERC standard for how to describe infrastructure on chain.  In addition to that, the contract will implement ERC721 where we would have a token for each site that is created in the sites database.

### Factory and singleton vs Collection

At first, we were discussing whether or not the contracts should be singletons that are linked via some router or if we should make a single contract instance that will hold a collection of all the sites.  The decision was to start a collection due to the following benefits:
* upgradeability (via proxy)
* simpler code
* close integration with ERC721

TODO: consider security of metatransactions and if that gives more merit to singleton

### Access Control

Since ERC721 covers the access control in terms of owning a token. We will extend the OpenZeppelin `AccessControl` module to give our sites database row-level security with both owner and controller roles.

### How do we link tokens and Sites objects?

Do we attach the properties of sites to the NFT itself and update the existing mapping or use a new mapping? Do we use structs?

```
   mapping(uint256 => uint256) public tokenIdToLevels;

   struct Site { 
      address owner;
      address controller;
      string contentId; //ipfs hash example)
      string ENS;
      string sourceCodeUrl; // maybe we break into another struct
   }

   uint[] SitesIndex;
   mapping(uint => Site) SitesMap;

   function geSitefromToken(uint256 tokenId) public view returns (site memory) {
    Site site = SitesMap[tokenId];
    return site;
   }
```

For this, we landed at using a mapping similar to above and using the same ID as the NFT for the sites database. We then use the properties on the struct to dynamically generate the URI based on the ERC721.

### Library

Should we use library? If so when? https://www.geeksforgeeks.org/solidity-libraries/

This could be a consideration after POC once we have an initial codebase, to see if there are any libraries that we can package stateless, reused code into.

### Proxy 

This can be used update the contracts functionality.  This is something we are postponing for now because we can add a proxy in front of our sites contract at any point. And we can discuss upgradeability closer to deploying to mainnet.

TODO: research Dalton idea: take gnosis approach

### Token

Thanks to input from this Discord conversation: https://discord.com/channels/888907382816636939/888907383496118330/1045816944999276637, some of the tokenomics was discussed. 

* Allowlists - no allow lists for now.  For now the contract owner will mint, but in the future we can see other parties having permission to mint.
* Distribution - for the POC we are not focusing on the minting cost, transfer fees, or supply.  We would like to establish value for the underlying sites contracts and have further clarity on how this would be rolled out and integrated before we set those.
* Blacklisting - We may also consider blacklisting in the future.  We don't have any blacklistees ATM but would definitely like to have the mechanism to add any if we need to later for whatever reason.

### Metadata

Traditionally art NFTs use a JSON file that has the content hash.  Another approach we saw on Alchemy docs, was to use the base64 data.

```
   function getTokenURI(uint256 tokenId) public returns (string memory){
    Site site = getSitefromToken(tokenId);
    bytes memory dataURI = abi.encodePacked(
        '{',
            '"owner": "Owner: ', site.owner, '",',
            '"controller": "Controller: ', site.controller, '",',
            '"contact": "Content: ', site.contentId, '",',
        '}'
    );
    return string(
        abi.encodePacked(
            "data:application/json;base64,",
            Base64.encode(dataURI)
        )
    );
```

using this, we will dynamically generate the URI so that the ERC721 compatible metadata could be displayed for various presentation layers like wallets and marketplaces.