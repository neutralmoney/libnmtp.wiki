Here are some of the prominent attack vectors in NMTP

#### Sybil Attack

A sybil attack on the network is useless because the validator nodes only have affect on consensus when given nodes choose to trust them. So spawning 100K nodes does nothing to the networks safety.

##### Severity: None

#### Eclipse Attack

In any decentralized network eclipse attacks are always somewhat of a threat. Though this is mitigated fairly well because of the random peering to untrusted nodes. 

##### Severity: Low

#### Denial-Of-Service/Spamming

There are two attack vectors for spamming with NMTP. One is transaction spamming. This is mitigated because NMTP uses a small proof of work to slow transaction rates down. The other spamming attack is by flooding nodes with pending transactions, this is mitigates by nodes individually choosing how long they want to store pending transactions and proof of work to stop egregious flooding. 

##### Severity: Medium

#### Bootstrap Poisoning  

If successful this attack is extremely severe. Though for this attack to be carried out, a majority of your trusted nodes must be malicious. A malicious nodes can poison the global state response to provide a false ledger. 

#### Severity: High