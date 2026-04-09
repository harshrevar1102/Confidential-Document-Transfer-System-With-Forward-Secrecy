# Confidential Document Transfer System (CDTS)

A secure, multi-layered document transfer system designed to ensure **confidentiality, integrity, authentication, and forward secrecy** using modern cryptographic techniques.

---

## Overview

The **Confidential Document Transfer System (CDTS)** is built to securely transmit sensitive documents (medical, legal, financial) over potentially insecure networks.

Unlike traditional systems, CDTS combines **asymmetric cryptography, symmetric encryption, and key derivation mechanisms** to provide **end-to-end encryption with forward secrecy**.

---

## Features

* End-to-End Encryption
* Forward Secrecy using Ephemeral Keys
* Multi-layer Hybrid Encryption
* Data Integrity Verification
* Mutual Authentication (RSA-PSS)
* High Performance & Low Latency
* Logging & Performance Metrics

---

## System Architecture

The system follows a **5-module pipeline architecture**:

1. **User Authentication & RSA Key Management**
2. **Secure Key Exchange (ECDH + HKDF)**
3. **Hybrid Encryption Engine**
4. **Document Transfer Simulation**
5. **Metrics & Security Analysis**

---

## Workflow

1. Users authenticate and generate RSA key pairs
2. Ephemeral ECDH keys are generated for the session
3. Shared secret is computed using ECDH
4. HKDF-SHA256 derives a secure session key and nonce
5. Document is encrypted using:

   * RSA-OAEP (asymmetric layer)
   * Hybrid Shuffle (obfuscation layer)
   * ChaCha20-Poly1305 (symmetric AEAD layer)
6. Encrypted payload is transmitted
7. Receiver decrypts and verifies integrity using SHA-256
8. Ephemeral keys are deleted ensuring forward secrecy

---

## Cryptographic Techniques Used

| Component         | Purpose                      |
| ----------------- | ---------------------------- |
| RSA-2048          | Authentication & key signing |
| ECDH (P-256)      | Secure key exchange          |
| HKDF-SHA256       | Key derivation               |
| ChaCha20-Poly1305 | Symmetric encryption (AEAD)  |
| RSA-OAEP          | Asymmetric encryption        |
| SHA-256           | Hashing & integrity check    |
| RSA-PSS           | Digital signatures           |

---

## Key Concepts

### Forward Secrecy

Ephemeral keys are generated per session and deleted after use, ensuring past communications remain secure even if long-term keys are compromised.

### Hybrid Encryption

Combines asymmetric and symmetric encryption for both **security and efficiency**.

### AEAD (Authenticated Encryption)

ChaCha20-Poly1305 ensures:

* Confidentiality
* Integrity
* Authenticity

---

## 🛡️ Security Analysis

CDTS is resistant to:

* Brute Force Attacks
* Chosen Plaintext Attacks
* Pattern Analysis
* Replay Attacks
* Man-in-the-Middle (MITM) Attacks
* Data Tampering
* Forward Secrecy Attacks