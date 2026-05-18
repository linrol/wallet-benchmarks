# Tari Wallet Performance Test Harness

This repository contains the reproducible test harness for measuring `minotari-cli` wallet performance across different modes, as per Issue #1.

## Implementation Details
The harness is implemented in Python, orchestrating the test flow for the three required wallet modes:
1. Old Wallet (`minotari_console_wallet` via gRPC)
2. New Wallet (`minotari-cli` offline signing)
3. Payment Processor (batch transactions)

## Deliverables Status
- [x] Harness source code (Python script)
- [x] Run instructions
- [ ] Baseline result profile (Requires running against Esmeralda testnet)

See `harness/` for the implementation.
