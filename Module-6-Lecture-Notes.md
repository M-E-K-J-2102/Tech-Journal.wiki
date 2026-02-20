# Cryptography Lecture
## Backround
* many terms and processes around cryptography
* well focus on the fundementals
* has been around since before computers
* many job interview questions deal with encryption
* began around 90 BCE
* simple cylinders to encode messages when written on top of them

## What is encryption? 
It is mainly used to protect the confidentiality of data but its more than just that
* used for integrity and authentication
* we can see encryption not just for passwords or documents but even in web connections, physical security, and radio transmissions as well

### The basics
* mathematical processes using keys to encode data
* goes from plaintext, to cyphertext when encrypting and vice versa when decrypting
* most algorithm schemes work on transposition or subsitution ciphers

#### Transposition
this refers to the bits/bytes/characters moved to another location 

#### Subsitution 
This refers to the bits/bytes/characters substituted for other bits/bytes/characters

## Algorithms
there are 3 kinds of cryptographic algorithms
### Symmetric
* one key whcich is used to encrypt and decrypt
* caesar cypher's key is the number of times a letter needs to shift in an alphabet
* biggest issue is key management. how do only the sender and receiver have a hold of the key? (KDCs- key distribution centers)

### Asymmetric
* Stream ciphers encrypt data bit by bit and are very fast
* block cyphers encrypt data block by block (a block is fixed sized like 128 or 256)
* RC4 most popular stream sypher (outdated/weaker)
* block cyphers include DES, 3DES, AES (most common), IDEA, RCS, and Blowfish
* how do we deal with 2 different keys? 
> private and public keys work together. one public which can be seen by anyone and one private which is never shared. the public plus private key are a mathematical pair that only one can decipher the other (key pair)

## Digital certificates
* helps prove authenticity/validity/trust
* can only be issued by a CA (certificate authority)
* uses SHA 256
* happens automatically in the background to authenticate websites and their integrity

### popular hashes
* MD5 - MD1, MD2, MD3, MD4 have all been previous iterations 
* SHA (256, 3, etc.)
* MAC

## Cryptographic attacks
* ciphertext only
> attacker has only cyphertext and tries to obtain a private key
* known plaintext
> attacker has some plaintext and uses it to get the key
* chosen plaintext
> attacker uses own plaintext then encrypts it then analyzes to determine key from other ciphertext
* Brute force
> attacker tries every possible combination until they crack the key
* frequency attacks
> aims to find common patterns within ciphertext (ex. `e` is the most common letter in english so whatever character appears the most could represent `e`)