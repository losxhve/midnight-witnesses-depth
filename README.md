# Bounty #291 — Witnesses in Depth: Patterns, Types, and Real Use Cases

**Midnight Blockchain · ZK Smart Contracts · Compact Language**

---

## Table of Contents

1. [Introduction: What Is a Witness?](#1-introduction-what-is-a-witness)
2. [Witness vs. Circuit Logic: The Fundamental Separation](#2-witness-vs-circuit-logic-the-fundamental-separation)
3. [Pattern 1 — Secret Key Verification (Private Input Authentication)](#3-pattern-1--secret-key-verification-private-input-authentication)
4. [Pattern 2 — Division with Remainder (Bounded Arithmetic)](#4-pattern-2--division-with-remainder-bounded-arithmetic)
5. [Pattern 3 — Merkle Path Provision (Membership Proof)](#5-pattern-3--merkle-path-provision-membership-proof)
6. [Pattern 4 — Amount Computation (Confidential Token Transfer)](#6-pattern-4--amount-computation-confidential-token-transfer)
7. [Pattern 5 — Custom Witness for Structured Data (Age Verification)](#7-pattern-5--custom-witness-for-structured-data-age-verification)
8. [Built-in Witness Types vs. Custom Witnesses](#8-built-in-witness-types-vs-custom-witnesses)
9. [Type Safety Considerations](#9-type-safety-considerations)
10. [Putting It All Together](#10-putting-it-all-together)

---

## 1. Introduction: What Is a Witness?

In a zero-knowledge smart contract on Midnight, the **witness** is the collection of private, off-chain data that a prover supplies to a circuit. The circuit then uses this data to compute a proof, which is verified on-chain. The critical property is that the witness data itself is **never revealed** to the ledger — only the proof that the circuit's constraints were satisfied is published.

Think of a witness as the "secret input" to a computation. If the circuit is a lock, the witness is the key. The lock (circuit) checks that the key is correct, but it does so without ever showing the key to anyone watching.

Formally, a ZK circuit defines a relation `R(x, w)` where:
- `x` is the **public input** (also called the instance or ledger state)
- `w` is the **private input** (the witness)

The prover knows `(x, w)` and wants to convince the verifier that `R(x, w) = true` without revealing `w`. The witness is the embodiment of that private knowledge.

In Midnight's Compact language, witnesses are declared with the `private witness` keyword inside an `export circuit` block. They live exclusively on the prover's side and are consumed during proof generation.

Here is the simplest possible example:

```
export circuit SecretKeyVerification {
    public ledger authorizedHash: Field;
    private witness secretPreimage: Field;

    let computedHash = hash(secretPreimage);
    assert(computedHash == authorizedHash);
}
```

The witness `secretPreimage` is a field element the prover knows. The circuit hashes it and checks equality with the public `authorizedHash`. If the assertion passes, the verifier knows the prover knew the correct preimage — but the verifier never learns what that preimage was.

---

## 2. Witness vs. Circuit Logic: The Fundamental Separation

One of the most important concepts to internalise is the distinction between **witness data** and **circuit logic**. They serve fundamentally different roles:

| Aspect | Witness Data | Circuit Logic |
|---|---|---|
| **Who provides it** | The prover (off-chain) | The developer (compile-time) |
| **What it contains** | Secret values, private state | Constraints, assertions, derivations |
| **Visibility** | Hidden from the ledger | Computed transparently as part of proof |
| **Mutability** | Chosen per proof generation | Fixed at contract deployment |
| **Purpose** | Supplies inputs the circuit checks | Defines *what* to check |

A helpful analogy: the circuit logic is a **recipe**, and the witness is the **ingredient** the cook brings from home. The cook follows the recipe using their private ingredient and produces a finished dish (the proof). Anyone can verify the dish was made correctly without tasting the secret ingredient.

Concretely, in Compact:

```
export circuit Example {
    // PUBLIC — visible on-chain
    public ledger publicValue: Field;

    // PRIVATE WITNESS — supplied by prover, never published
    private witness secretValue: Field;

    // CIRCUIT LOGIC — the constraints
    //   This is NOT witness data; it is the rule the witness must satisfy.
    let doubled = secretValue * 2;
    assert(doubled == publicValue);
}
```

The `secretValue * 2` and `assert(...)` are circuit logic. They describe a computation, not data. The witness is just `secretValue`. The circuit uses the witness as an operand in its computation, but the computation itself is part of the circuit's fixed structure.

**Why this matters:** If you accidentally put a secret into the circuit logic (e.g., hard-coding a secret value in a `let` binding), that value becomes part of the circuit's description and is therefore **public and fixed for all time**. You lose both secrecy and flexibility. Witnesses exist precisely to avoid this: they let each prover supply their own private data without baking it into the contract.

---

## 3. Pattern 1 — Secret Key Verification (Private Input Authentication)

This is the most fundamental witness pattern. It proves that the prover knows a secret value (a key, password, or preimage) that corresponds to a public commitment.

### When to use it

- Password-less login systems
- Token ownership verification
- Any situation where Alice proves she knows a secret that maps to a known public value

### How it works

1. An authority computes `hash(secret)` and publishes the hash on-chain.
2. A prover who knows the secret generates a proof by providing the secret as a witness.
3. The circuit hashes the witness and checks it matches the on-chain hash.
4. The ledger records only that a valid proof was submitted — the secret remains off-chain.

### Compact Example

```
export circuit SecretKeyVerification {
    public ledger authorizedHash: Field;
    private witness secretPreimage: Field;

    let computedHash = hash(secretPreimage);
    assert(computedHash == authorizedHash);
}
```

### Variations

- **Multiple authorised secrets:** Use an array of public hashes and check `computedHash` is contained in the set. The witness is still a single preimage.
- **Salt-based hashing:** If `authorizedHash = hash(secret || salt)`, the salt can be public and the witness is just the secret.
- **Pedersen commitments:** Instead of a simple hash, use a homomorphic commitment scheme for stronger privacy properties.

---

## 4. Pattern 2 — Division with Remainder (Bounded Arithmetic)

ZK circuits operate over finite fields, not integers. Division is not a native operation — there is no `/` operator for `Field` types. To prove a division relationship, you supply the quotient and remainder as witnesses and verify the equation `dividend = divisor * quotient + remainder` along with the bounds `0 <= remainder < divisor`.

### When to use it

- Proving you split a value into parts
- Range proofs (verifying a value lies in `[0, bound)`)
- Token splitting, fee calculations, and any protocol that needs integer division semantics

### How it works

1. The public ledger stores the `total` and `divisor`.
2. The prover supplies `quotient` and `remainder` as witnesses.
3. The circuit checks `total == quotient * divisor + remainder`.
4. The circuit then range-checks `0 <= remainder < divisor`.
5. If all assertions pass, the prover has demonstrated a valid decomposition.

### Compact Example

```
export circuit DivisionWithRemainder {
    public ledger total:   Field;
    public ledger divisor: Field;

    private witness quotient:  Field;
    private witness remainder: Field;

    assert(total == quotient * divisor + remainder);
    assert(remainder >= 0);
    assert(remainder < divisor);
}
```

### Why the witness matters here

Without a witness, the circuit would have no way to obtain `quotient` and `remainder` because fields don't have a division operator. The prover knows these values from their off-chain computation and proves they are correct. The circuit need only verify, not compute.

### Deeper: Range constraints

The assertions `remainder >= 0` and `remainder < divisor` look simple but are subtle. In a field, `remainder >= 0` is always true for a non-negative integer, but if `remainder` wraps around (e.g., a negative number represented modulo the field order), the check catches it. More robust implementations use bit-decomposition range proofs (checking each bit of `remainder` individually) to avoid ambiguity.

---

## 5. Pattern 3 — Merkle Path Provision (Membership Proof)

Merkle trees are the backbone of blockchain state management. A Merkle membership proof shows that a particular leaf belongs to a tree with a known root, without revealing the leaf's position or the other leaves.

### When to use it

- Proving an address is in an allowlist (private voting, airdrops)
- Proving a token ID exists in a collection
- Any anonymous set membership scenario

### How it works

1. The Merkle root is stored as public ledger state.
2. The prover supplies the leaf value and the sibling hashes along the path from leaf to root.
3. The circuit recomputes the root by repeatedly hashing the current node with its sibling.
4. It asserts the computed root matches the public root.

### Compact Example

```
export circuit MerkleMembership {
    public ledger merkleRoot: Field;

    private witness leaf:           Field;
    private witness siblingHashes:  [Field; 3];  // depth = 3

    let computedHash = leaf;

    computedHash = hash(computedHash, siblingHashes[0]);
    computedHash = hash(computedHash, siblingHashes[1]);
    computedHash = hash(computedHash, siblingHashes[2]);

    assert(computedHash == merkleRoot);
}
```

### The witness's role

The Merkle path (the sequence of sibling hashes) is the quintessential witness structure. It is **computationally infeasible** for the circuit to derive the path from the root alone — the path is information the prover knows by traversing the tree. The circuit only verifies that the path hashes up to the root.

### Deeper: Index bits

In a real implementation, each sibling can be on the left or right side depending on the leaf's index. The circuit should also receive the leaf index bits as witnesses (or as public inputs if the position is known). The hash at each level uses the position: `hash(left, right)` vs `hash(right, left)`. This ensures the proof is bound to a specific leaf.

---

## 6. Pattern 4 — Amount Computation (Confidential Token Transfer)

Confidential transfers are the killer app for ZK smart contracts. The circuit must prove that a transfer is valid — sender has enough balance, amounts are non-negative, balances are conserved — without revealing any of the actual values.

### When to use it

- Private token transfers (stablecoins, CBDCs, gaming tokens)
- Confidential auctions (proving a bid is valid without revealing the amount)
- Any financial operation requiring privacy

### How it works

1. The ledger stores **commitments** (not plaintext) of sender and receiver balances.
2. The prover supplies all secret values as witnesses: current balances, transfer amount, new balances.
3. The circuit checks:
   - `senderBalance >= amount` (sufficient funds)
   - `amount > 0` (positive transfer)
   - `newSenderBalance >= 0`, `newReceiverBalance >= 0` (non-negative balances)
   - `newSenderBalance == senderBalance - amount` (conservation)
   - `newReceiverBalance == receiverBalance + amount` (conservation)
   - The commitments match (not shown in the simplified example)

### Compact Example

```
export circuit ConfidentialTransfer {
    public ledger senderBalancePublic:   Field;
    public ledger receiverBalancePublic: Field;

    private witness senderBalanceSecret:   Field;
    private witness receiverBalanceSecret: Field;
    private witness amount:                Field;
    private witness newSenderBalance:      Field;
    private witness newReceiverBalance:    Field;

    assert(senderBalanceSecret >= amount);
    assert(amount > 0);
    assert(newSenderBalance >= 0);
    assert(newReceiverBalance >= 0);

    assert(newSenderBalance   == senderBalanceSecret - amount);
    assert(newReceiverBalance == receiverBalanceSecret + amount);

    // In production: assert(commit(senderBalanceSecret) == senderBalancePublic);
    //               assert(commit(receiverBalanceSecret) == receiverBalancePublic);
}
```

### The witness's role

Every secret value in a confidential transaction must come from a witness. The circuit cannot "look up" the sender's balance — only the prover knows it. The circuit's job is to enforce that the relationships between these secret values satisfy the rules of the token protocol.

### Deeper: Nullifiers and double-spending

In a complete confidential transfer system, you also nullify the old balance commitment and create a new one. The nullifier itself is typically derived from a secret witness (e.g., a random nonce) so that the same commitment cannot be spent twice. This is an advanced extension of the pattern shown here.

---

## 7. Pattern 5 — Custom Witness for Structured Data (Age Verification)

Not all witness data fits neatly into a single `Field` or `Bool`. When the data has internal structure — multiple components that jointly encode a real-world concept — you need a custom witness arrangement.

### When to use it

- Verifying that a person is above a certain age (date of birth)
- Proving citizenship or residency (structured identity attributes)
- Any scenario where the witness encodes a complex real-world fact

### How it works

1. Define multiple witness fields that together capture the structured data.
2. In the circuit, validate each component independently (range checks).
3. Compute the derived property (age) from the components.
4. Assert the derived property satisfies the policy (age >= minimum).

### Compact Example

```
export circuit AgeVerification {
    public ledger minimumAge: Field;

    private witness birthYear:  Field;
    private witness birthMonth: Field;
    private witness birthDay:   Field;

    assert(birthYear  >= 1900);
    assert(birthMonth >= 1);
    assert(birthMonth <= 12);
    assert(birthDay   >= 1);
    assert(birthDay   <= 31);

    let currentYear: Field = 2026;
    let age = currentYear - birthYear;
    assert(age >= minimumAge);
}
```

### Why custom witnesses are necessary here

A date of birth is not a single field element — it has three components (year, month, day) with distinct semantic meanings and validity ranges. No single built-in Compact type captures this. By designing three witness fields and adding range constraints for each, we encode the real-world semantics directly in the circuit.

### Deeper: Accuracy trade-offs

The age computation shown is simplified — it only subtracts the year. A precise implementation would also check whether the current month/day has passed and subtract one from the age if not. This requires more witnesses (current month, current day) and more circuit logic. The trade-off between precision and circuit complexity is a recurring design choice when working with custom structured witnesses.

---

## 8. Built-in Witness Types vs. Custom Witnesses

Compact provides several built-in types that can serve as witnesses directly:

| Built-in Type | Description | Use Case |
|---|---|---|
| `Field` | A single field element modulo `p` | Numbers, hashes, scalars |
| `Bool` | A boolean value (true/false) | Flags, switches, binary choices |
| `[T; N]` | Fixed-size array of type `T` | Merkle paths, batch data |

These cover many common cases, but they are not enough when:

1. **The data has semantic structure** that constraints must validate (like DOB with year/month/day ranges).
2. **The data requires cross-field relationships** (like quotient + remainder in division where the remainder must be bounded by the divisor).
3. **The data represents a real-world identity** that the circuit must decompose and verify in multiple steps.

### Decision framework

Ask yourself these questions:

- **Is my witness a single scalar value?** → Use `Field` or `Bool` (built-in).
- **Is my witness a fixed-length list of homogeneous values?** → Use `[Field; N]` (built-in).
- **Does my witness have multiple fields with different semantics and range constraints?** → Design custom witness fields.
- **Do I need to prove relationships between my witness fields?** → Design custom witness fields with cross-constraints in the circuit.

### Best practice

Even when using custom witnesses, base them on `Field` and `Bool` — the built-in primitives. Don't try to create complex composite types at the witness level. Instead, use multiple primitive witnesses and constrain their relationships in the circuit logic.

---

## 9. Type Safety Considerations

Type safety in ZK circuits is different from type safety in general-purpose programming. The consequences of a type error can be subtle and severe.

### Field is the universal type

In Compact, almost everything is a `Field`. This is convenient for arithmetic but dangerous for semantics. A `Field` element representing a "year" and a `Field` element representing a "balance" are indistinguishable to the compiler. The only thing that differentiates them is the **circuit constraints** you add.

### Common pitfalls

1. **Confusing witness fields:** If you have two `Field` witnesses with different meanings but swap them in your assertions, the circuit still compiles — it just checks the wrong thing. This is a logic bug, not a type error.

2. **Integer overflow illusion:** `Field` arithmetic is modulo `p`, not integer arithmetic. The assertion `remainder >= 0` is always true if `remainder` is a non-negative integer, but a large number that wraps around modulo `p` can appear negative. Always add explicit range constraints.

3. **Unconstrained witnesses:** A witness that appears in the circuit but is never used in any assertion is **unconstrained**. An attacker can use any value for it, including malicious ones. Every witness should appear in at least one constraint.

4. **Index confusion in arrays:** When using `[Field; N]` for Merkle paths or other ordered data, the order of elements is critical. A wrong ordering compiles successfully but produces incorrect proofs. Document the expected ordering.

5. **Hash confusion:** `hash(a, b)` is not the same as `hash(b, a)`. When hashing sibling pairs in a Merkle tree, the circuit must know the correct ordering (which is determined by the leaf index bits).

### Mitigation strategies

- **Name witnesses descriptively** — `senderBalance`, `birthMonth`, not `x`, `y`, `z`.
- **Add redundant constraints** to catch errors: e.g., check both `total == q*d + r` and `r < d` even if one seems to imply the other.
- **Test with boundary values** — edge cases near 0 and `p-1` are where field arithmetic surprises manifest.
- **Write documentation comments** for each witness explaining its role and expected range.
- **Consider using a proof-of-concept simulator** that lets you run the circuit locally with sample witness values before deploying on-chain.

---

## 10. Putting It All Together

We have explored five distinct witness patterns:

| # | Pattern | Witness Contains | Circuit Verifies |
|---|---|---|---|
| 1 | Secret Key Verification | A secret preimage | hash(preimage) == publicHash |
| 2 | Division with Remainder | Quotient + remainder | total = q*d + r, 0 <= r < d |
| 3 | Merkle Path Provision | Leaf + sibling hashes | recomputedRoot == merkleRoot |
| 4 | Confidential Transfer | Balances + amount | conservation, non-negativity, commitments |
| 5 | Custom Structured Witness | Date-of-birth components | range checks, computed age >= minimum |

### The core insight

Across every pattern, the same principle holds: **the witness carries what the prover knows and the circuit enforces what must be true**. The witness is the "private knowledge" input; the circuit is the "public rulebook."

When designing your own ZK circuits on Midnight:

1. **Start by identifying what must remain private.** Those values become witnesses.
2. **Then write the circuit logic** that constrains those witnesses relative to public state.
3. **Use built-in types** for simple scalars; **create custom witness structures** for multi-component data with domain-specific semantics.
4. **Add rigorous range constraints** to prevent field arithmetic from producing unexpected results.
5. **Test every witness** — unconstrained witnesses are security holes.
6. **Document the intended semantics** of each witness field so future developers (and your future self) don't accidentally swap them.

The `contracts/witness-patterns.compact` file that accompanies this tutorial contains all five patterns in a single, runnable Compact file. Use it as a reference when implementing your own circuits.

---

## References

- Midnight Documentation: https://docs.midnight.network/
- Compact Language Reference: https://docs.midnight.network/develop/compact/
- Bounty #291 Specification: Midnight Discord #bounties channel
- Merkle Tree: Ralph Merkle, "A Digital Signature Based on a Conventional Encryption Function" (1987)
- Zero-Knowledge Proofs: Goldwasser, Micali, Rackoff (1985)

---

*Tutorial prepared for Bounty #291 — Witnesses in Depth. All Compact code examples are illustrative and may require adaptation for production use.*
