
### Factory and singleton vs Collection
Winner: collection

### Row-level Security
create custom role in AccesssControl module from zeppelin

### Library

Should we use library? If so when?

https://www.geeksforgeeks.org/solidity-libraries/

### Proxy 

Use to be able to update logic.  Don't need to figure it out now, can release now and add proxy later or suggest users of contracts to make a proxy for it.

Dalton idea: take gnosis approach

### Prices and Supply

Main fields:
- Price to mint
- Price to sell
- Max supply

approach for now: keep variable and not fixed

### Metadata

Traditionally art NFTs use a JSON file that has the content hash.  Another approach I saw on Alchemy docs, was to use the base64 data.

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