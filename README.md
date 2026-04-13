## Project Overview
This project implements a secure centralized EV charging payment gateway that simulates real-world smart-grid charging transactions between an EV Owner, a Charging Kiosk, a Franchise, and a Grid Authority.  
The system is designed to provide secure payment processing, user and franchise registration, charging authorization, and immutable billing records.  

The implementation combines three major security components:
- Lightweight Cryptography using **ASCON** for QR payload encryption.
- Post-Quantum security demonstration through **RSA credential exchange** and **Shor’s Algorithm simulation**.
- **Blockchain Ledger** integration for immutable transaction storage and dispute/refund handling.

## Objectives
The main objectives of this project are:
- To simulate a complete EV charging payment workflow.
- To securely register users and franchises under grid zones.
- To generate secure kiosk QR payloads using lightweight cryptography.
- To validate EV owner credentials and process charging payments.
- To record valid transactions in a blockchain ledger.
- To handle edge cases such as insufficient balance, wrong PIN, account closure, tampered QR payloads, replay attacks, and charging hardware failure.

## System Entities
The system contains the following entities:
- **Grid Authority**: Maintains providers, zones, users, franchises, and the blockchain ledger.
- **Charging Kiosk**: Generates encrypted QR payloads, receives payment requests, verifies QR authenticity, and forwards validated requests to the Grid.
- **Franchise**: Represents the EV charging station operator receiving payments.
- **EV Owner**: Registers with the grid, scans the kiosk QR, and initiates charging payment.

## Features Implemented
### 1. Registration Module
- Franchise registration with name, zone code, password, account number, and initial balance.
- User registration with name, zone code, mobile number, PIN, and initial balance.
- SHA-3 based generation of:
  - UID for users
  - FID for franchises
  - VMID for vehicles/users

### 2. Lightweight Cryptography
- ASCON-128 is used to encrypt the kiosk QR payload.
- The QR payload contains the Franchise ID (FID) and a timestamp.
- A fresh random nonce is generated for each QR payload.
- QR payload integrity is verified during decryption.
- Replay attacks are reduced by validating QR expiry timestamps.

### 3. Payment Security
- User credentials are not sent in plaintext.
- VMID and hashed PIN are encrypted using RSA before transmission.
- The kiosk decrypts the RSA payload and validates the request before forwarding it to the Grid.
- This models a classical public-key exchange that can later be tested against a quantum attack scenario.

### 4. Blockchain Ledger
- Each valid transaction creates a new block.
- Each block stores:
  - Transaction ID
  - User ID
  - Franchise ID
  - Amount
  - Timestamp
  - Previous Block Hash
  - Dispute/Refund Flag
- Blockchain integrity is verified by checking:
  - Previous hash consistency
  - Recomputed self-hash consistency

### 5. Dispute and Refund Handling
- If charging hardware fails after payment success, the original transaction is reversed.
- A new reverse block is added with:
  - Negative transaction amount
  - `dispute_flag = True`
- Duplicate dispute requests are rejected.

### 6. Edge Cases Covered
- Wrong PIN
- Insufficient balance
- Closed user account
- Hardware failure after successful payment
- Duplicate dispute rejection
- Tampered QR payload
- QR replay / expired QR code

### 7. Quantum Security Demonstration
- The project demonstrates how RSA-protected credential exchange can become vulnerable in a post-quantum setting.
- A simulated Shor’s Algorithm attack is used to show how an attacker could reconstruct the RSA private key and recover encrypted credentials.
- This highlights the importance of moving toward quantum-resistant systems.

## Files Included
- `crypto-project-try.ipynb` — Main integrated notebook containing all implementations and demo flow.
- `README.md` — Project explanation and usage instructions.

## How to Run
### Requirements
Install the following Python packages before running the notebook:

```bash
pip install ascon rsa "qrcode[pil]"
```

### Execution Steps
1. Open the notebook `crypto-project-try.ipynb`.
2. Run all cells in order.
3. The notebook will:
   - Initialize the Grid Authority
   - Register franchises and users
   - Generate ASCON-protected QR payloads
   - Process secure EV charging payments
   - Record valid transactions on the blockchain
   - Simulate edge cases
   - Validate blockchain integrity
   - Demonstrate the quantum attack simulation

## Assumptions
- The system is a simulation and not a production deployment.
- RSA key sizes and quantum attack steps are simplified for educational demonstration.
- A centralized blockchain ledger is maintained by the Grid Authority.
- QR codes have a short validity window to reduce replay attacks.
- Duplicate disputes for the same transaction are not allowed.
- Account closure mid-session causes the transaction to fail.

## Output Demonstration
The notebook demonstrates:
- Successful registration of users and franchises
- Successful charging payment
- Balance updates for user and franchise
- Blockchain block creation
- Refund block creation after dispute
- Full ledger display
- Blockchain integrity verification
- Security failure when QR payload is tampered
- Quantum attack demonstration on RSA-based credential exchange

## Conclusion
This project satisfies the requirements of the Secure Centralized EV Charging Payment Gateway by integrating blockchain, lightweight cryptography, and quantum cryptography simulation into one working system.  
It not only implements the required core workflow but also extends the assignment through stronger integration, replay protection, tamper detection, and realistic end-to-end security testing.
**Team Number:** 16

- **Person A:** Siddharth Narawar, 2023A7PS0049H - Blockchain & Core Grid Logic
- **Person B:** Rakshit Goel, 2023A3PS0373H - ASCON Lightweight Cryptography & Kiosk Integration
- **Person C:** Sathwik Reddy, 2023A7PS0170H - Client Functions & Edge Case Handling
- **Person D:** Unnati Gupta, 2022B4AA0898H - Quantum Cryptography Simulation (Shor's Algorithm)
