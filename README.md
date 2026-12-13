# Asymmetric-Cryptosystems-Lab
This is an educational purposes only demonstration of basic encryption, decryption, public key and private jey using openssl in Kali Linux

**Disclaimer:** This project was conducted strictly for educational purposes inside an isolated local virtual lab environment (Kali Linux & Windows 10) to demonstrate core cryptographic workflows and file integrity verification.

## Objective
To implement **symmetric encryption (AES-128)** and **asymmetric encryption (RSA-2048)** using OpenSSL on Linux, and to verify data integrity by generating **MD5, SHA-1, and SHA-256** cryptographic hashes across both Linux and Windows environments.

## Lab Environment
* **Virtualization:** Oracle VM VirtualBox
* **Linux Host:** Kali Linux (`openssl`, `md5sum`, `sha1sum`, `sha256sum`)
* **Windows Host:** Windows 10 (`CertUtil` via PowerShell)

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Part 1: Symmetric & Asymmetric Encryption (OpenSSL on Kali Linux)

### 1. Create the Plaintext File
Create a sample text file containing a confidential message:
```bash
echo "Confidential message for cryptographic testing." > secret.txt
cat secret.txt
```

### 2. Symmetric Encryption (Salted & AES-128-CBC)
Encrypt the file using a passphrase with OpenSSL's salted stream cipher and 128-bit AES in Cipher Block Chaining (CBC) mode:
```bash
# Basic salted encryption
openssl enc -salt -in secret.txt -out secret.enc

# AES-128-CBC encryption
openssl enc -aes-128-cbc -salt -in secret.txt -out secret.aes

# Verify encrypted file type
file secret.aes
```

### 3. Asymmetric RSA Key Pair Generation
Generate a **2048-bit RSA private key** and extract the corresponding **public key** in PEM format:
```bash
# Generate private key
openssl genrsa -out private.pem 2048

# Extract public key from private key
openssl rsa -in private.pem -out public.pem -outform PEM -pubout
```

### 4. Public-Key Encryption & Private-Key Decryption
Encrypt the plaintext file using the recipient's **public key** (`public.pem`), then decrypt the resulting ciphertext (`file.ssl`) using the matching **private key** (`private.pem`):
```bash
# Encrypt using public key
openssl pkeyutl -encrypt -pubin -inkey public.pem -in secret.txt -out file.ssl

# Decrypt using private key
openssl pkeyutl -decrypt -inkey private.pem -in file.ssl -out decrypted_secret.txt

# Verify recovered plaintext
cat decrypted_secret.txt
```

---

## Part 2: Cross-Platform Cryptographic Hashing

### A. Linux Hash Utilities (Kali Linux)
Generate MD5, SHA-1, and SHA-256 checksums using built-in GNU coreutils:
```bash
md5sum secret.txt
sha1sum secret.txt
sha256sum secret.txt
```

### B. Windows Native Hashing (`CertUtil` on PowerShell)
Generate equivalent cryptographic hashes natively on Windows 10 without third-party tools:
```powershell
CertUtil -hashfile secret.txt MD5
CertUtil -hashfile secret.txt SHA1
CertUtil -hashfile secret.txt SHA256
```

---

## Key Security Takeaways
* **Symmetric vs. Asymmetric Trade-offs:** AES is fast and ideal for encrypting large files, but requires securely sharing a secret passphrase. RSA solves the key-distribution problem by allowing anyone to encrypt data with a public key while restricting decryption exclusively to the private key holder.
* **Key Derivation Security:** OpenSSL flags older key derivation defaults as deprecated; in production environments, adding `-iter` or `-pbkdf2` protects passphrases against brute-force attacks.
* **Hash Collision Resistance:** While MD5 and SHA-1 remain useful for basic non-adversarial checksums, **SHA-256** is the standard for modern integrity verification due to known collision vulnerabilities in older algorithms.
