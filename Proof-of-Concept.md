Simple end to end flow:

- use npm commands to mint
- this would call a service, that has the owner/minter role
    - has to have dnslink added with ipns or ipfs
    - input wallet address for owner and controller (future: need signature to confirm ownership)
    - some sort of rate limiting: we mint but one root domain can only mint 1 per week
- mint contract and assign owner
    - owner
    - controller
    - site content hash
    - ens
    - git repo + commit hash
- view it in opensea
