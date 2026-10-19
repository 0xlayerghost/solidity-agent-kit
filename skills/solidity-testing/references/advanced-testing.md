# Advanced Foundry Testing

Read only the section needed for the current testing task.

## Invariant Handlers

- Derive the handler action set from public state transitions and trust boundaries.
- Bound inputs before calls so the handler explores valid state instead of spending runs on input rejection.
- Model independent actors with explicit prank scopes and stop every `startPrank` in the same helper.
- Maintain ghost totals for deposits, withdrawals, fees, shares, rewards, or debt when they provide an independent accounting oracle.
- Use selectors to exclude administrative setup calls and actions that cannot occur in the deployed state.
- After minimizing a failure, add a deterministic regression test for the shortest meaningful sequence.

## Deterministic Fork Tests

- Select a named RPC endpoint and an explicit block number with `createSelectFork`.
- Assert the expected chain ID before interacting with canonical addresses.
- Check `address.code.length`, token decimals, pair constituents, proxy implementation, and other assumptions the scenario relies on.
- Document archive-node requirements when historical state is needed.
- Never let an absent environment variable turn a required CI test into a passing no-op. Use a separately selected profile or emit an explicit skip/failure policy.

## Adversarial Test Doubles

Use a malicious or non-standard test double only when the production contract accepts that behavior at its trust boundary:

- Reentrant or rejecting native-token receiver.
- ERC20 that returns no value, returns false, charges a transfer fee, rebases, or invokes a callback.
- Router, oracle, bridge, or callback target that returns malformed data or reverts.
- Signer tests for replay, malleability handling, wrong domain/chain, wrong recipient, expired deadline, and nonce reuse.

Assert the protocol's required response. Do not assume every non-standard token must be supported.

## Differential And Model-Based Tests

- Compare the contract against a simple, independently written reference model for pricing, shares, fees, rewards, and rounding.
- Use higher-precision arithmetic in the model where practical and state the permitted rounding error explicitly.
- Avoid importing production helpers into the model; shared code can reproduce the same defect on both sides.

## Mutation Testing

Use mutation testing when the repository has a supported tool and the risk justifies the runtime. Useful mutations include:

- Remove or invert an authorization check.
- Change `<` to `<=` at a boundary.
- Reverse a rounding direction.
- Skip a nonce increment or state update.
- Remove an external-call failure check.

Surviving security-relevant mutations indicate a test gap. Review equivalent or unreachable mutations before treating the score as meaningful.

## Gas Regression

- Use `forge snapshot` and review deltas for user-critical or frequently called paths.
- Do not fail ordinary tests on one exact gas value; compiler, optimizer, and dependency changes can alter it legitimately.
- Evaluate gas savings together with bytecode size, readability, and security impact.
