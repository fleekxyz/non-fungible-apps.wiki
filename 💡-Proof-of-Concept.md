Mainly the concept approached with this initiative will be proven through:

### **Basic contracts structure:**

The first goal is create a contract extended from [ERC721](https://eips.ethereum.org/EIPS/eip-721) to store metadata about the static sites minted and bind them together with their URI (e.g. IPFS hash) and the application building history. The contract should be able to:

- Mint sites
- Upgrade sites
- Store site metadata fields
- Store site repository and building history
- Access levels for collection owner/controllers and token owner/controllers
- Any other function extended from ERC721
- All tokens be correctly presentable on [OpenSea](https://opensea.io/) and others marketplaces

### **Minimal UI**

It is going to be provided a minimal user interface for interacting with the created sites contract. The UI should have:

- Site minting
- Site updating
- Site preview and link

Also is important that the collection were able to be shown on [OpenSea](https://opensea.io/).

## Current Milestones

### Milestone 0

* First draft of contracts
* Compiling and deploying the contracts on mumbai
* Documentation and Wiki
* Demo: review of contract code, build, compile and interact

### Milestone 0.5
* Open source

### Milestone 1

* Contract improvements
* Minimal UI
* Testing in JS
* Demo: UI of mint, list, view , visit

## Background 

Purpose of the POC:
- should it be integrated for next milestone?
 J: no
 V: no

- What is final product?
  - crud on sites
  - trades on it (this is for later) 

Other decisions:
Separate UI
- Tailwind
- Minimal UI
- Create should be included
- We don't have to own it, or verify
- ENS integrated later maybe for verify

No verifications for POC

Simple end to end flow:

- create contracts
    - basic structure
    - fields
        - owner
        - controller
        - site content hash
        - ens
        - git repo + commit hash
    - access control
    - create
        - input wallet address for owner and controller (future: need signature to confirm ownership)
    - update attributes
    - proper uri surfacing of content link
- ui
    - create
    - list
    - view
    - link to open the site
- admin commands (deploy, mint)