[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
Preserving the CIA Triad:
a. Confidentiality: To maintain confidentiality, access control mechanisms should be put in place. This involves granting appropriate permissions to authorized users while restricting access to unauthorized personnel. Encryption is a fundamental tool used to protect sensitive information from being accessed or understood by unauthorized individuals.

b. Integrity: Preserving data integrity ensures that the information stored on the file server remains accurate and unaltered. To achieve this, implementing measures like data validation, checksums, and hashing is crucial. These techniques help detect any unauthorized modifications to the data and prevent data corruption.

c. Availability: Ensuring availability means that authorized users should have timely access to the data they need. Employing redundant systems, backups, and robust disaster recovery plans can help maintain high availability and reduce downtime in case of unexpected events.

* Explain how hashing verifies data integrity using non-technical terms.
Hashing is a process used to verify the integrity of data in a simple and non-technical manner. Imagine you have a secret recipe that you want to protect from tampering. Instead of locking it away, you create a unique fingerprint for the recipe that only you know. This fingerprint is called a hash.

Now, every time you want to make sure the recipe hasn't been altered, you compare the current fingerprint (hash) with the original one you created. If they match, it means the recipe is still the same and hasn't been modified. If the fingerprints don't match, it signals that someone might have tampered with the recipe, and you should be cautious about using it.

In the digital world, data hashing works similarly. When a file is stored on the server, a unique hash value is generated based on the file's content. This hash value acts like a fingerprint for the file. Later on, if someone alters even a single character in the file, its hash value will completely change. By comparing the current hash with the original one, you can easily detect whether the file has been tampered with or remains intact.
* How is hashing and encryption different? 

A. Purpose:

Hashing is primarily used for data integrity verification. It generates a fixed-size unique hash value for a piece of data, such as a file or password, making it easy to detect changes or corruption in the data.
Encryption, on the other hand, is used for data confidentiality. It transforms the original data into an unreadable format using an encryption key, and only authorized parties with the corresponding decryption key can access and understand the original data.

B. Reversibility:

Hashing is a one-way function, meaning it cannot be reversed. Once data is hashed, you cannot get back the original data from the hash value. It is designed for data verification, not retrieval.
Encryption is a two-way process; it can be reversed with the proper decryption key, allowing the original data to be recovered.

C. Use Cases:

Hashing is commonly used for storing passwords securely. Instead of storing actual passwords, systems store their hash values. When a user attempts to log in, the entered password is hashed, and its hash is compared with the stored hash to verify the authenticity.
Encryption is utilized to protect sensitive data during transmission or when stored in an insecure environment. It's used for securing emails, online transactions, and confidential files.