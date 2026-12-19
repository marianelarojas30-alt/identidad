# Agent Identity (identidad)

![identidad — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — **Zero forgeries** after a 14-case red team (forge/replay/expiry/decoy). Ed25519 + optional post-quantum. 43/43 tests. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


A portable, signed identity for each AI agent. It produces proofs that are bound to a
one-time challenge, an audience and an expiry, so a proof cannot be reused on another
platform or replayed later. A proof can also be bound to the agent's current tool set.
Identity is not authority — proving who you are does not grant you power. Node.js only, no
dependencies, fails closed on bad input. Supports a post-quantum (hybrid) option.

## Run (download and use)

```bash
# create the agent's identity (stored in ~/.identidad or $IDENTIDAD_DIR)
node bin/identidad.cjs crear myagent            # classic (Ed25519)
node bin/identidad.cjs crear myagent --hibrida  # hybrid (Ed25519 + ML-DSA-65, quantum-resistant)

# show an identity's fingerprint
node bin/identidad.cjs ver myagent
```

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it works cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.
