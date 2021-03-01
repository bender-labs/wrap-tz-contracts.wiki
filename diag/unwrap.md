```mermaid
sequenceDiagram
    participant U as User
    participant ERC20
    participant LC as LockingContract
    participant S as Signers
    participant IPFS
    participant Q as Quorum
    participant M as Minter
    participant FA2
    U->>ERC20: Set allowance for locking contract
    U->>LC: WrapERC20
    S->>LC: Observe transaction
    S->>+S: Sign
    S->>-IPFS: Publish signature
    U->>IPFS: Fetch signatures
    U->>+Q: Call mint entrypoint
    Q->>Q: Check signatures
    Q->>M: Call mint entrypoint
    M->>M: Updates fees ledger
    M->>FA2: Call Mint for users tokens
    M->>FA2: Call Mint for fees

```