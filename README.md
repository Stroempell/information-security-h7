# information-security-h7
## Subtask read and summarize - Scheiner 2015: Applied Cryptography
### 2.3 One-Way Functions
- easy to encrypt, very difficult to decrypt
  - like breaking a plate
- no proof of existence
- what's the point if decrypting is difficult
- trapdoor one-way functions: same as normal one-way functions, but easy to decrypt if you know the secret
  - like dissasembling a watch; difficult to put together without instructions

### 2.4 One-Way Hash Functions
- synonyms: 
    - compression function
    - contraction function
    - message digest
    - fingerprint
    - cryptographic checksum
    - message integrity check (MIC)
    - manipulation detection code (MDC)
- central to modern cryptography
- hash function => takes variable-length input string (= pre-image) and converts to fixed-length output string (= hash value)
- example: function XOR pre-image => hash value corresponds to multiple pre-images => no certainty, but likely the same
- one-way hash functions: easy to compute hash value from pre-image, hard to generate pre-image from hash value. (not the same as above)
- good one-way hash = collision free -> hard to generate 2 pre-images from same hash value
- hash function = public; secrecy in difficulty
- use: check if someone has a file -> ask to send hash code
- mac = message authentication code
    - aka data authentication code (DAC)
    - one-way hash function + secret key
    - theory of one-way hash is the same, but can only check hash if you have the key


## a) Install Hashcat
First, I updated apt-get and installed hashid, hashcat and wget. I already had wget, so only the two former were installed.  
![alt text](image.png)  

Then I installed and extracted the password file:  
![alt text](image-1.png)  

After, I analysed the hash:  
![alt text](image-2.png)  

Then I cracked the hash:  
![alt text](image-3.png)  

## b) Crack new hash
I executed the same command as before with the new hash.  
![alt text](image-5.png)   
![alt text](image-4.png)  
The hash means disobey.

## References
- Karvinen 2025: https://terokarvinen.com/information-security/
- Schneier 2015: Applied Cryptography: https://learning.oreilly.com/library/view/applied-cryptography-protocols/9781119096726/10_chap02.html#chap02-sec005
- Karvinen 2022: Cracking Passwords with Hashcat: https://terokarvinen.com/2022/cracking-passwords-with-hashcat/


