# DRP Security Architecture

## Core Components
- **Verifier:** Ed25519 signature verification
- **World Controller:** Coordinates boundaries, permissions, and transitions across World 1, World 2, and World 3
- **Secure Element (Supporter):** Hardware-backed **AES** encryption for data and protected memory, plus active Ed25519 verification support
- **World 2 (Secure Gateway):** Stores public keys and sensitive/private user or calibration data
- **World 1 (Secure Verified Platform):** Runs verified **GökMD** (S4/SSM-based) and **ESP-DL** inference pipelines
- **World 3 (Anti-Rollback & Verification Ring):**
  - **Software Anti-Rollback:** Verified execution context, isolated RAM region, monotonic version policy, and active Ed25519 checks via the Secure Element
  - **Hardware Anti-Rollback:** OTP eFuse `SECURE_VERSION` enforcement (`CONFIG_BOOTLOADER_APP_ANTI_ROLLBACK`)

## OTA Update & Auto-Rollback Flow
```text
Phone ──(Bluetooth)──▶ DRP ──▶ Ed25519 Verify + World 3 / SECURE_VERSION Check
                                 ├── true  ──▶ Stage to inactive A/B slot
                                 │              └──▶ OTA Updates Service
                                 │                    ├── health check OK ──▶ confirm & commit
                                 │                    └── failure/panic   ──▶ auto-rollback
                                 └── false ──▶ Delete OTA package
