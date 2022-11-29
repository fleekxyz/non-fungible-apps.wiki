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
- ens integrated later maybe for verify

No verification for POC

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
    - update attributes
    - view
    - link to open the site
    - display properly in opensea
- admin commands