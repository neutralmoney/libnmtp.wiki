The account is the digital representation of a user on the NTMP network. An account is composed of at most four traits, an address, an alias, a transaction counter, and a balance. 

__Address:__ The address is the unique identifier for the given account. It is composed of a public key. This public key is then prepended with "n" to signify that this address is for the NMTP network. After that, the address is hashed and appended with a CRC32 checksum to prevent misspellings of the address. This deters common mistakes of sending tokens to the wrong account. 

__Alias:__ The alias of a user is an optional feature that allows for a user to have a human-readable unique identifier. This alias is composed of an arbitrary string and a pseudo-random base36 (0-9, A-Z) ID. This arbitrary string can be anything, many choose to have it be their name or business. The ID is what provides the globally unique feature of an alias. Many users are able to have the name as "John", though what separates them from each other is their ID. The minimum size of the ID is six characters. 

__Transaction Counter:__ To prevent relay based double spending attacks (see: Attack Vectors), a transaction counter is required. A transaction counter is a value that increments with every transaction an account makes. This protects the network from such attacks because nodes will not accept transactions with counters that are less then or equal to the one stored locally. 

__Balance:__ The balance is a 128-bit unsigned integer. Though we scale it down so that it provides divisibility without having to deal with floating-point arithmetic. One token is 10^24. 
