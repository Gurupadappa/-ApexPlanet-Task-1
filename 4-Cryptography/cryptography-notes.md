# Cryptography Fundamentals

## 1. Objective
To understand cryptographic concepts used to protect information, maintain data integrity, and secure digital communication.

## 2. Symmetric Encryption

Symmetric encryption uses the same key for encryption and decryption.

**Examples:**
- AES (Advanced Encryption Standard)
- DES (Data Encryption Standard)

**Advantages:**
- Fast encryption and decryption.
- Suitable for large amounts of data.

**Limitation:**
- Secure key distribution is required.

## 3. Asymmetric Encryption

Asymmetric encryption uses a pair of mathematically related keys: a public key and a private key.

**Examples:**
- RSA
- ECC

**Applications:**
- Secure key exchange.
- Digital signatures.
- Authentication.

## 4. Hashing

Hashing converts input data into a fixed-length digest.

Common algorithms:

| Algorithm | Description |
|---|---|
| MD5 | Produces a 128-bit hash; not secure against collisions. |
| SHA-1 | Produces a 160-bit hash; deprecated for security-sensitive use. |
| SHA-256 | Produces a 256-bit hash. |
| SHA-512 | Produces a 512-bit hash. |

Hashing is a one-way operation and is commonly used for integrity verification.

## 5. Digital Signatures

Digital signatures use private and public key cryptography to verify the authenticity and integrity of digital data.

## 6. Digital Certificates

Digital certificates bind an identity to a public key and are issued by trusted Certificate Authorities (CAs).

Common certificate information includes:
- Subject
- Issuer
- Public key
- Validity period
- Digital signature

## 7. Applications of Cryptography

- Secure online transactions.
- Password and data protection.
- Digital authentication.
- Secure communication.
- Data integrity verification.

## Conclusion

Cryptography provides essential security services such as confidentiality, integrity, authentication, and non-repudiation.