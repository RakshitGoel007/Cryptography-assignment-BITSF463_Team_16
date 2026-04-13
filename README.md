# Cryptography-assignment-BITSF463_Team_99
# Cryptography-assignment-BITSF463_Team_16

## 1. Project Explanation
This project is a simulation of a **Secure Centralized EV Charging Payment Gateway**, designed to facilitate digital transactions between EV Owners, Charging Station Franchises, and a Central Grid Authority. 

To address critical vulnerabilities in a decentralized network, the system integrates three advanced cryptographic concepts:
- **Blockchain Ledger**: Maintains an immutable, transparent record of all charging sessions, handling balances and dispute resolutions (e.g., hardware failure refunds).
- **Lightweight Cryptography (ASCON)**: Simulates the low-power Charging Kiosk encrypting the Franchise ID (FID) into a QR code payload for fast, secure transmission with low computational overhead.
- **Quantum Cryptography Simulation**: Demonstrates Shor's Algorithm (via Qiskit) factoring an RSA modulus to break a simulated classical public-key exchange, highlighting the vulnerability of classical encryption used to transmit user PINs.

## 2. Steps to Run the Code
The entire project is packaged into a single Jupyter Notebook (`BITS_F463_EV_Charging_Gateway.ipynb`) for easy execution and demonstration.

**Prerequisites:**
Ensure you have Python installed, along with the following libraries:
```bash
pip install ascon qiskit qiskit-aer
```

**Execution:**
1. Open `BITS_F463_EV_Charging_Gateway.ipynb` in Jupyter Notebook, VS Code, or Google Colab.
2. Select **"Run All"** (or execute the cells sequentially from top to bottom).
3. **Sections 1-4:** Initializes the data models, Grid Authority, and Blockchain logic.
4. **Section 5:** Initializes the ASCON-based Charging Kiosk.
5. **Section 6 & 7:** Runs the full client demo. This will automatically print the outputs of successful transactions, edge cases (wrong PIN, low balance, hardware failure), and the full blockchain integrity validation.
6. **Section 8:** Runs the Shor's Algorithm quantum simulation, factoring $N=15$ to crack the RSA-encrypted PIN.

## 3. Assumptions Made
As per the project guidelines, we made the following assumptions to handle edge cases:
- **Account Closure:** If a user or franchise account is closed mid-session (`is_active = False`), the transaction is cleanly rejected by the Grid.
- **Hardware Failure / Disputes:** If a payment succeeds but the hardware fails to dispense power, a reverse block (`dispute_flag = True`) is added to the blockchain, refunding the user and debiting the franchise. Duplicate disputes for the same transaction are automatically rejected.
- **Quantum Modulus:** For the Shor's algorithm simulation, we used a small RSA modulus ($N=15$) to allow the quantum period-finding circuit to run efficiently on standard local simulator hardware while effectively demonstrating the mathematical vulnerability.
- **ASCON Nonce/Key:** In this simulation, static keys/nonces are used for the kiosk for demonstration purposes; in production, these would rotate per transaction.

## 4. Team Members
**Team Number:** 16

- **Person A:** [Name], [BITS ID] - Blockchain & Core Grid Logic
- **Person B:** Rakshit Goel, [BITS ID] - ASCON Lightweight Cryptography & Kiosk Integration
- **Person C:** [Name], [BITS ID] - Client Functions & Edge Case Handling
- **Person D:** [Name], [BITS ID] - Quantum Cryptography Simulation (Shor's Algorithm)
