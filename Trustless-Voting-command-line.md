
trusted-voting-mgr init {contract} {voting-id}

- {contract} hex-encoded eth address
- {voting-id} unique voting identifier in contract


trusted-voting-mgr register {contract} {voting-id} {mgr-addr} {sender} {signature}

- {mgr-addr} - addr returned from {init}
- {sender} - voter address
- {signature} - hex encoded signature for register request signed by {sender}

----

`trusted-voting-mgr` `start` {contract} {voting-id} {mgr-addr}

**starts voting**

returns signed declaration.

---
`trusted-voting-mgr` `vote` {contract} {voting-id} {mgr-addr} {sender} {voters} {encrypted-vote}

- {voters} number of voters commitet to blockchain
- {encrypted-vote} encrypted vote with shared secret between {mgr-addr} & {sender}. 



