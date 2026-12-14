# Agent Identity (identidad)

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

## Use it, but you can't copy how it works

This download is an armored build: the real engine ships encrypted and runs only when intact;
editing it or opening it with a debugger does not run the real engine; and it binds to its
install, so a copied folder stops working and you must download a fresh copy here. Honest
limit: nothing on someone else's machine is 100% reverse-proof — this stops casual copying and
automated analysis, with no server needed.

## License

See `LICENSE`.
