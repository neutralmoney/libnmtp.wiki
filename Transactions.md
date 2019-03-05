This is an overview of simple transactions in an NMTP based network. To understand how transactions work, one must understand what a transaction is. Transactions are a request to transfer funds from one entity to another. In NMTP, this is done by propagating a request to your connected nodes. The transaction contains these fields:

- Sending address
- Receiving address
- Amount being sent
- Signature from sending address
- Transaction counter

When the transaction is received and determined to be valid, a new block is added to each user's account chain that adds/subtracts the balance with the amount being sent. The counter a nonce value that increments after every transaction is made, it must be greater than the previous nonce for the transaction to be valid. This is so transactions cannot be replayed arbitrarily. 