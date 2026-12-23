---
eip: TBD
title: Sponsored Transactions
description: A transaction type in which a payer funds gas from a vault settled per block, while the sender keeps origin and value
author: TBD
discussions-to: TBD
status: Draft
type: Standards Track
category: Core
created: TBD
requires: 165, 1559, 2718, 2930, 3607, 7702, 7825
---

## Abstract

This EIP introduces a sponsored transaction type, `TX_TYPE`, under EIP-2718. A designated `payer`
funds gas from its `SponsorRegistry` vault, while the `sender` supplies `value` and remains the
transaction origin and the caller of the initial EVM message. The `payer` may be the `sender`.

The sender authorizes the transaction with an ECDSA signature. A `payer` with empty account code
authorizes gas expenditure with an ECDSA signature over a separate digest; a `payer` with non-empty
code authorizes it through a contract call. Funding is checked against the payer's vault as of the
previous block, and fees are settled from the vault once per block rather than debited per
transaction.

## Motivation

In EIP-1559 transactions, the sender must hold the native asset to pay for gas. Insufficient funds
for gas prevent an otherwise valid transaction from being included, even when another party is
willing to fund execution.

An application operating AI agents may want to pay their transaction fees without maintaining a
separate gas balance for each agent account. Sponsorship should let a payer authorize that
expenditure while preserving the sender's execution identity and responsibility for transferred
value. Clients need a common transaction format, authorization procedure, and fee state transition.
The relationship between sender and payer is outside the scope of this EIP.

A single payer may fund many otherwise independent senders in the same block. If each sponsored
transaction debits and refunds the payer's balance, every transaction sharing that payer reads and
writes the same account, and spending by the payer can invalidate transactions that were valid when
admitted. This EIP checks funding against a vault snapshot from the previous block and settles
fees once per block, so transactions sharing a payer do not depend on each other through the
payer's balance.

This EIP is narrower than general account-abstraction proposals such as EIP-8141. It adds no
opcodes, frame modes, or account semantics, and it is intended to coexist with them; see
[Relationship to other proposals](#relationship-to-other-proposals).

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119
and RFC 8174.

Clients MAY choose their validation and execution scheduling, including parallel execution, provided
that they produce the validity decisions, state transitions, and receipts required by this
specification.

### Parameters

| Parameter | Value | Description |
| --- | --- | --- |
| `TX_TYPE` | `0x53` (provisional) | The sponsored transaction type byte (EIP-2718). |
| `PAYER_AUTHORIZATION_MAGIC` | `0x00` | Domain-separation byte appended to `TX_TYPE` for an EOA payer digest. |
| `WILL_PAY_SELECTOR` | `0x1e0cf379` | Selector of `ISponsor.willPay(PaymentContext)`. |

The following values are fixed by the chain configuration for each block rather than by this EIP:

| Chain parameter | Ethereum value | Description |
| --- | --- | --- |
| `MAX_BLOCK_GAS` (`B`) | the block's gas limit | An upper bound on the total `gas_used` of all transactions in the block. |
| `MAX_TX_GAS` (`G`) | the EIP-7825 transaction gas limit cap | The maximum gas limit of a single transaction. |
| `SPONSOR_REGISTRY_ADDRESS` | `0xd0D3FDD3135Cd9D726A17024942922c079D24581` | Address of the chain's `SponsorRegistry`. |

A chain whose configuration bounds block contents differently MAY define `B` as any value that is
guaranteed to bound the total `gas_used` of a block, for example `M * G` on a chain that caps the
number of transactions per block at `M`. `B` and `G` MUST be non-zero.

Chains SHOULD set `SPONSOR_REGISTRY_ADDRESS` to the [canonical deployment](#canonical-deployment),
whose address is the Ethereum value above. A chain MAY use another address only for a registry
that meets the [registry requirements](#registry-requirements).

### Transaction payload

A sponsored transaction is the EIP-2718 envelope `TX_TYPE ‖ TransactionPayload`, where
`TransactionPayload` is the RLP serialization of the following 14-field list. The layout is the
EIP-1559 (`0x02`) field list, extended with `payer` and `payer_data` immediately before the `sender`
signature. The payload MUST contain exactly 14 fields:

```text
TX_TYPE ‖ rlp([
  chain_id,                  # uint64
  nonce,                     # uint64
  max_priority_fee_per_gas,  # uint64
  max_fee_per_gas,           # uint64
  gas_limit,                 # uint64
  to,                        # 20-byte address, or empty for contract creation
  value,                     # uint256
  data,                      # bytes
  access_list,               # [[address, [storage_key, ...]], ...]
  payer,                     # 20-byte non-zero address
  payer_data,                # bytes: payer authorization data
  y_parity,                  # 0 | 1: sender signature
  r,                         # uint256: sender signature
  s                          # uint256: sender signature
])
```

Field semantics (those not listed are as in EIP-1559):

- `chain_id`, `nonce`, `max_priority_fee_per_gas`, `max_fee_per_gas`, and `gas_limit` MUST fit
  unsigned 64-bit integers. `value` is an unsigned 256-bit integer. The fields retain their
  corresponding RLP scalar encodings; `to`, `data`, and `access_list` use the existing
  typed-transaction layouts.

- `payer` identifies the account whose `SponsorRegistry` locked balance funds an accepted sponsored
  transaction. It MUST be exactly 20 bytes and MUST NOT be the zero address. It MAY equal `sender`.

- Payer authorization is selected by the `payer` account code: empty code uses ECDSA; non-empty code
  uses the contract-authorization path.

- `payer_data` contains the payer authorization data. For an empty-code payer it is a 65-byte ECDSA
  signature encoded as `r ‖ s ‖ y_parity`, where `r` and `s` are 32-byte big-endian integers and
  `y_parity` is one byte (`0x00` or `0x01`). For a non-empty-code payer it is contract-specific
  authorization data passed as `PaymentContext.payerData`.

- `(y_parity, r, s)` is the `sender`'s ECDSA signature. The recovered `sender` is the transaction
  origin and the caller of the initial EVM message. Naming a `payer` does not substitute the `payer`
  for that caller.

The `sender` is not a separate payload field. It is recovered from `(y_parity, r, s)`, as in
existing signed typed transactions.

### Sender authorization

The sender signs the digest

```text
sender_digest = keccak256(TX_TYPE ‖ rlp([
  chain_id, nonce,
  max_priority_fee_per_gas, max_fee_per_gas, gas_limit,
  to, value, data, access_list,
  payer, payer_data
]))
```

The `sender` is the address recovered from `(y_parity, r, s)` over `sender_digest`. The preimage
includes `payer` and `payer_data`, so the `sender` signature commits to the chosen `payer` and the
supplied authorization data.

Both the `sender` signature `(y_parity, r, s)` and an EOA `payer` signature in `payer_data` MUST
satisfy the same ECDSA validity constraints as an EIP-1559 transaction signature: `y_parity` is 0 or
1, `r` and `s` are non-zero and less than the secp256k1 curve order `n`, and `s` is in the lower
half of the range (`s <= n/2`, the EIP-2 low-`s` requirement). A signature failing any of these is
invalid; clients MUST NOT accept a signature merely because it recovers to an address.

### Payer authorization

For a `payer` with empty account code, `payer_data` is a 65-byte string encoding an ECDSA signature
by `payer`, laid out as

```text
payer_data = r ‖ s ‖ y_parity        # 32 + 32 + 1 = 65 bytes
```

where `r` and `s` are 32-byte big-endian integers and `y_parity` is a single byte equal to `0x00` or
`0x01`. The signature is over

```text
payer_digest = keccak256(TX_TYPE ‖ PAYER_AUTHORIZATION_MAGIC ‖ rlp([
  chain_id, sender, nonce,
  max_priority_fee_per_gas, max_fee_per_gas, gas_limit
]))
```

`sender` is the address recovered from the sender signature, and `nonce` is the transaction nonce of
that sender. The remaining fields are taken directly from the transaction. The payer signature MUST
satisfy the ECDSA constraints above and recover to `payer`.

The payer authorization binds `chain_id`, `sender`, `nonce`, the fee parameters, and `gas_limit`. It
does not bind `to`, `value`, `data`, or `access_list`. The sender signature covers all unsigned
transaction fields, including the call, `payer`, and `payer_data`.

The EOA `payer` signature is carried as one 65-byte string in `payer_data`, whereas the `sender`
signature occupies the top-level RLP integer fields `y_parity`, `r`, and `s`.

The `sender` preimage is `TX_TYPE` followed by an RLP list. The EOA `payer` preimage inserts
`PAYER_AUTHORIZATION_MAGIC` (`0x00`) between `TX_TYPE` and the RLP list. Because an RLP list
encoding never begins with `0x00`, the two preimages cannot collide.

### Transaction validity

A sponsored transaction MUST satisfy the requirements below, each evaluated against the state and
block context prescribed for it. Admission-time checks (mempool acceptance) do not replace
validation against that context.

A transaction that fails any of these requirements, including a funding check or payer
authorization, is invalid and MUST NOT be included in a valid block. Validation of an invalid
transaction MUST NOT commit state changes, logs, refunds, nonce increments, or fee charges.

A transaction body that reverts or exhausts its available gas after successful validation is an
execution failure, not an invalid transaction. The payer remains responsible for its gas charges.

1. `TX_TYPE` is recognized and the payload RLP-decodes to exactly the field list above, with each
   field well-typed.

2. `payer` MUST be a non-zero 20-byte address.

3. The sender signature `(y_parity, r, s)` over `sender_digest` recovers to an address `sender`
   whose account nonce equals the transaction nonce. The sender account MUST have empty code or
   delegation code.

4. For an empty-code payer, `payer_data` MUST be exactly 65 bytes and satisfy "Payer authorization".
   For a non-empty-code payer, authorization MUST satisfy "Contract payer authorization". Both
   authorization paths are subject to the funding conditions below.

5. `max_fee_per_gas` MUST be at least `max_priority_fee_per_gas` and the block base fee. Both fee
   fields MUST fit unsigned 64-bit integers. `gas_limit` MUST cover the intrinsic gas specified
   under "Gas accounting".

6. Funding eligibility is determined by the payer's vault in `SponsorRegistry`. The same funding
   checks apply to EOA and contract payers. No separate payer allowlist or registration flag is
   required. Passing the funding checks does not establish payer authorization.

   Let `P` be the vault's `max_gasprice`. The water level is `W = min(B * P, 2^256 - 1)`, computed
   without intermediate overflow. The vault MUST have `withdraw_pending_amount = 0` and
   `lock_balance >= W`. A `max_gasprice` of zero sponsors no transaction with a non-zero gas price.

   `W` bounds everything one block can bill a payer: each accepted transaction pays at most `P` per
   gas, and the block's total `gas_used` is at most `B`.

   Admission reads the latest committed vault state and requires `max_fee_per_gas <= P`. Validation
   for block `N` reads the vault at block `N - 1` and requires `effective_gas_price <= P`. A top-up
   or `max_gasprice` increase in block `N` therefore takes effect for sponsorship from block
   `N + 1`.

   Admission also requires the sender's ordinary balance to cover `value`. When `payer` equals
   `sender`, the vault and ordinary balance remain separate funding sources; passing a funding check
   does not reserve funds for an individual transaction.

### Gas accounting (state transition)

For a valid sponsored transaction, gas fees are recorded against `payer` and settled from its
`SponsorRegistry` locked balance at block level; `value` is transferred from `sender`. Neither
ordinary account balance is pre-debited by `gas_limit * max_fee_per_gas`. An invalid transaction
commits no fee charge or nonce increment.

Let `base_fee_per_gas` be the block's base fee and

```text
priority_fee_per_gas = min(max_priority_fee_per_gas, max_fee_per_gas - base_fee_per_gas)
effective_gas_price  = base_fee_per_gas + priority_fee_per_gas
```

The following state transition applies to transactions that satisfy all validity requirements.

1. **Funding check.** Evaluate the `SponsorRegistry` funding conditions described under "Transaction
   validity", using the prescribed block context and effective gas price. The sender supplies
   `value` from its ordinary account balance. There is no combined
   `gas_limit * max_fee_per_gas + value` check when `payer` equals `sender`.

2. **Payer authorization.** After the funding check, evaluate payer authorization. If authorization
   fails, the transaction is invalid and the body MUST NOT execute. Revert the authorization frame's
   state changes and discard its logs and refund counter. The invalid transaction produces no
   canonical receipt, fee charge, or nonce increment.

3. **Nonce.** On the accepted path, the `sender` `nonce` is incremented once under the normal call
   or creation rules. There is no separate `payer` `nonce` increment for sponsoring the transaction.

4. **Execution.** Execute the body with `sender` as the caller of the initial EVM message. Transfer
   `value` from `sender` under the normal call or creation rules. Intrinsic gas includes
   `payer_data` at the calldata byte rates. Contract-`payer` authorization also consumes gas from
   this transaction. Let `gas_used` be the final gas usage after the applicable refund rules.

5. **Fee obligation.** Record `gas_used * effective_gas_price` as the `payer`'s fee obligation.
   Unused gas and allowed refunds reduce this amount. Since gas was not prepaid from an ordinary
   account balance, no corresponding gas refund is credited to `sender` or `payer`.

6. **Settlement.** After the last transaction of block `N` and before the block's state root is
   computed, process each `payer` with recorded obligations in ascending address order. Let `owed`
   be the sum of its fee obligations, `tips` the sum of the priority components
   (`gas_used * priority_fee_per_gas`) of its transactions, `L_prev` its `lock_balance` at block
   `N - 1`, and `L_final` its `lock_balance` after the block's last transaction. Then:

   ```text
   charged = min(owed, L_prev, L_final)
   vaults[payer].lock_balance  = L_final - charged
   balance(SPONSOR_REGISTRY_ADDRESS) -= charged
   balance(block fee recipient)      += min(tips, charged)
   ```

   The remainder, `charged - min(tips, charged)`, is the base-fee component and is burned. Funds
   locked in block `N` do not increase `L_prev`. Settlement does not alter transaction receipts.

   The funding check and the `SponsorRegistry` rules guarantee `charged = owed`. Every transaction
   naming `payer` in block `N` passed the funding check against `L_prev`, so `owed <= W <= L_prev`.
   `lock_balance` can only fall within a block through `claim`, which requires a withdrawal
   requested at least one block earlier (see "Registry requirements"). In that case
   `withdraw_pending_amount` was already non-zero at block `N - 1`, and no transaction naming that
   payer could pass the funding check in block `N`. The `min` terms are a defensive bound and do
   not cause a block to be rejected.

If the transaction body reverts after sponsorship is accepted, the payer still owes
`gas_used * effective_gas_price`, the sender nonce increment persists, and the body's value transfer
is reverted. For a contract payer, accepted authorization effects are outside the body's rollback
boundary.

`sender` and `payer` MAY be the same account. Gas is still funded through that account's
`SponsorRegistry` vault, while `value` comes from its ordinary balance. Self-payment does not switch
the transaction to the EIP-1559 prepayment and refund path.

### Receipt

The receipt for a sponsored transaction is encoded identically to an EIP-1559 (`0x02`) receipt,
under the `TX_TYPE` receipt envelope of EIP-2718: the receipt payload is
`rlp([status, cumulative_gas_used, logs_bloom, logs])`, with no sponsorship-specific fields. This
EIP adds no fields to the receipt and does not change the receipts root computation beyond the type
byte of the envelope. The `payer` is not stored in the receipt; a consumer that needs it reads it
from the transaction body (the `payer` field), which is available wherever the transaction itself
is.

### Contract payer authorization

Payer authorization is selected by the payer account code. Empty-code payers use the ECDSA
authorization specified under "Payer authorization". Non-empty-code payers, including accounts
carrying delegation code, use contract authorization.

Before invoking a contract payer, the client MUST verify the `SponsorRegistry` funding conditions
specified under "Transaction validity". If a funding check fails, the client MUST NOT invoke the
authorization call.

```solidity
struct Call {
    address to;
    uint256 value;
    bytes data;
}

struct PaymentContext {
    uint256 chainId;
    address sender;
    uint64 nonce;
    uint64 gasLimit;
    uint256 maxFeePerGas;
    uint256 effectivePriorityFeePerGas;
    Call[] calls;
    bytes payerData;
}

interface IERC165 {
    function supportsInterface(bytes4 interfaceId)
        external
        view
        returns (bool);
}

interface ISponsor {
    function willPay(PaymentContext calldata ctx)
        external
        returns (bool willing);
}
```

#### Registry interface validation

Before accepting a deposit or top-up through `lock()` or `lockFor(payer)`, `SponsorRegistry` MUST
check the payer's account code. For `lock()`, the payer is `msg.sender`; for `lockFor(payer)`, it is
the specified payer. Empty-code payers are exempt from interface detection. For a non-empty-code
payer, the Registry MUST probe the payer address, including when that address is a proxy or carries
delegation code, using [ERC-165](https://eips.ethereum.org/EIPS/eip-165).

Each probe MUST be a `STATICCALL` from `SponsorRegistry` to the payer, with a gas limit of `30,000`
and ABI-encoded `supportsInterface(bytes4)` calldata. The probes MUST run in the following order,
stopping on failure:

1. `supportsInterface(0x01ffc9a7)` returns `true`.

2. `supportsInterface(0xffffffff)` returns `false`.

3. `supportsInterface(0x1e0cf379)` returns `true`.

Each probe MUST succeed and return exactly one 32-byte canonical ABI boolean with the expected
value. A reverted call, an out-of-gas failure, a malformed return, or an unexpected value MUST
revert the deposit call. `ISponsor` contains only `willPay`, so its interface ID is `0x1e0cf379`;
`IERC165` is checked separately.

These checks apply to deposits and top-ups only. Withdrawals and claims MUST NOT depend on interface
support. Probe gas is charged to the enclosing deposit transaction. Clients MUST NOT add ERC-165
probes to the sponsored-transaction authorization procedure. Contract payers remain subject to the
funding checks and `willPay` authorization specified here.

#### Transaction authorization

The client MUST construct the calldata itself as `WILL_PAY_SELECTOR` followed by the ABI encoding
of a `PaymentContext`. `payer_data` is never used as calldata. The call is non-static, has `sender`
as both caller and `tx.origin`, transfers zero value, and starts at call depth 1.

The client MUST derive every context field except `payerData` from the transaction:

- `chainId`, `nonce`, `gasLimit`, and `maxFeePerGas` are the transaction's fields.
- `sender` is the recovered sender address.
- `effectivePriorityFeePerGas` is `priority_fee_per_gas` at the base fee of the block in which the
  call runs, as defined under "Gas accounting". It is not the signed `max_priority_fee_per_gas`.
- `calls` MUST contain exactly one element holding the transaction's destination, value, and data.
  The destination is the zero address for contract creation.
- `payerData` is `payer_data`, unchanged. It is interpreted only by the payer contract and MAY be
  empty.

The call receives `min(G, gas remaining after intrinsic gas)`. A non-positive allowance causes
authorization failure.

Gas consumed by the authorization call is deducted from the transaction's remaining gas.
Authorization succeeds only if the call succeeds, returns the canonical ABI encoding of `true`
(exactly 32 bytes: 31 zero bytes followed by `0x01`), and executes no `SELFDESTRUCT` in the
authorization frame or its descendants, including a descendant that later reverts.

On authorization failure, the authorization frame's state changes MUST be rolled back, and its logs
and refund counter MUST be discarded. Accepted authorization preserves its writes and logs even if
the transaction body later fails. Its logs precede the body logs, and its refund counter is combined
with the body's under a single transaction refund cap.

### SponsorRegistry

`SponsorRegistry` is the contract at `SPONSOR_REGISTRY_ADDRESS` that holds the native balance payers
lock to fund sponsored gas. Payers interact with it through ordinary calls. The protocol reads its
storage directly during validation and writes `lock_balance` directly during settlement, so its
storage layout is part of consensus. This section specifies what any registry must provide, then
the canonical contract that chains SHOULD deploy.

#### Storage layout

Vaults are stored in a mapping at slot `0`, keyed by payer address. For a payer `a`, let
`base = keccak256(left_pad_32(a) ‖ left_pad_32(0))`. Each field occupies a full slot:

| Slot | Field | Meaning |
| --- | --- | --- |
| `base + 0` | `lock_balance` | Balance available to fund sponsored gas. |
| `base + 1` | `max_gasprice` | Highest effective gas price the payer sponsors. |
| `base + 2` | `withdraw_pending_amount` | Non-zero while a withdrawal is pending. |
| `base + 3` | `withdraw_ready_block` | First block in which the pending withdrawal may be claimed. |

Upgrades MUST NOT reorder or repack these fields. The contract MUST NOT maintain any value derived
from `lock_balance` (such as a total), because settlement changes `lock_balance` without executing
contract code.

#### Interface

```solidity
interface ISponsorRegistry {
    function lock() external payable;
    function lockFor(address payer) external payable;
    function setMaxGasPrice(uint256 maxGasPrice) external;
    function withdraw(uint256 amount) external;
    function claim() external;

    function lockedBalanceOf(address payer) external view returns (uint256);
    function maxGasPriceOf(address payer) external view returns (uint256);
    function withdrawalOf(address payer)
        external
        view
        returns (uint256 amount, uint256 readyBlock);

    event Locked(address indexed payer, uint256 amount, uint256 newBalance);
    event MaxGasPriceSet(address indexed payer, uint256 maxGasPrice);
    event WithdrawRequested(address indexed payer, uint256 amount);
    event Claimed(address indexed payer, uint256 amount);
}
```

A vault is either *sponsoring* (`withdraw_pending_amount = 0`) or *leaving*
(`withdraw_pending_amount != 0`). The functions behave as follows:

- `lock()` and `lockFor(payer)` add `msg.value` to the payer's `lock_balance`. They MUST revert if
  `msg.value` is zero, if the vault is leaving, if `lockFor` names the zero address, or if the
  interface check under "Registry interface validation" fails.
- `setMaxGasPrice(maxGasPrice)` sets the caller's `max_gasprice`.
- `withdraw(amount)` MUST revert unless the vault is sponsoring, `lock_balance` is non-zero, and
  `amount` equals `lock_balance`. It sets `withdraw_pending_amount = amount` and
  `withdraw_ready_block = block.number + D`, where `D` is the registry's withdrawal delay. No funds
  move.
- `claim()` MUST revert unless a withdrawal is pending and `block.number >= withdraw_ready_block`.
  It pays `min(withdraw_pending_amount, lock_balance)` to the caller, subtracts that amount from
  `lock_balance`, and clears both withdrawal fields, returning the vault to sponsoring.

The native balance of `SPONSOR_REGISTRY_ADDRESS` is at least the sum of all `lock_balance` values:
`lock` adds to both, while `claim` and settlement subtract the same amount from both.

#### Registry requirements

Settlement can always collect what a block owes only if the registry preserves the properties the
funding check relies on. A registry at `SPONSOR_REGISTRY_ADDRESS` MUST:

1. use the storage layout and implement the interface and behavior specified above;
2. use a withdrawal delay `D` of at least one block;
3. lower `lock_balance` only through `claim`, apart from settlement itself;
4. keep no value derived from `lock_balance`.

A registry MAY add functions, such as administrative controls, that preserve these properties.

#### Canonical deployment

This EIP defines a canonical `SponsorRegistry`. It meets the requirements above, has no owner,
upgrade path, or pause, and uses a withdrawal delay of 256 blocks. It is deployed with a keyless
contract-creation transaction, the method used by EIP-2935, EIP-4788, EIP-7002, and EIP-7251. The
transaction is a pre-EIP-155 legacy transaction with a fixed signature, so nobody holds the
sender's key, and the transaction can only deploy this code, at the same address, on any chain
that accepts it:

```text
type      0x0
nonce     0x0
to        (empty: contract creation)
gas       0x7a120
gasPrice  0xe8d4a51000
value     0x0
input     SponsorRegistry initcode (keccak256 0x20f8ac99192331b66d38296cee91aacf75a670e313dd9cdf0131c4922dcb5be4)
v         0x1b
r         0x539
s         0x5353535353535353535353535353535353535353535353535353535353535353
```

```text
sender            0x459546D8485aa456A608c896f879D845CD96A430
address           0xd0D3FDD3135Cd9D726A17024942922c079D24581
transaction hash  0x85c21918a502187c5c779b13622ff7f714d1f2648609dbbf80df0d962fb949ad
runtime keccak256 0x43826846cd5b3a384519b1c8a3fb6444dae22c408a9fcee5faccacca06759a1a
```

The initcode is compiled with solc 0.8.30, EVM version `paris`, the optimizer at 200 runs, and no
metadata hash. The Solidity source, tests, and a script that rebuilds this transaction are in the
[canonical SponsorRegistry project](https://github.com/PharosNetwork/examples/tree/main/sponsored-transaction/registry). The initcode is:

```text
0x6080604052348015600f57600080fd5b506106c78061001f6000396000f3fe6080604052600436106100865760003560e01c80639621a7e4116100595780639621a7e414610161578063d2fa635e14610177578063e6b512d414610197578063f83d08ba146101aa578063f96f3820146101b257600080fd5b806314bf9d2b1461008b5780632e1a7d4d146100e65780634e71d92d14610108578063593557361461011d575b600080fd5b34801561009757600080fd5b506100cc6100a636600461063c565b6001600160a01b0316600090815260208190526040902060028101546003909101549091565b604080519283526020830191909152015b60405180910390f35b3480156100f257600080fd5b5061010661010136600461066c565b6101eb565b005b34801561011457600080fd5b506101066102b2565b34801561012957600080fd5b5061015361013836600461063c565b6001600160a01b031660009081526020819052604090205490565b6040519081526020016100dd565b34801561016d57600080fd5b5061015361010081565b34801561018357600080fd5b5061010661019236600461066c565b6103f5565b6101066101a536600461063c565b61043f565b610106610472565b3480156101be57600080fd5b506101536101cd36600461063c565b6001600160a01b031660009081526020819052604090206001015490565b33600090815260208190526040902060028101541561021d57604051632cd3d71b60e21b815260040160405180910390fd5b805460000361023f57604051630686827b60e51b815260040160405180910390fd5b8054821461026057604051635e03571d60e01b815260040160405180910390fd5b600281018290556102736101004361069b565b600382015560405182815233907ff7774b688d56120b783560a913ee60792a73dfd511812b7be5eccf10d08c6689906020015b60405180910390a25050565b336000908152602081905260408120600281015490918190036102e8576040516383e8949360e01b815260040160405180910390fd5b816003015443101561030d57604051630f2ca6e760e01b815260040160405180910390fd5b8154600090821061031f578254610321565b815b90508083600001600082825461033791906106b4565b9091555050600060028401819055600384015560405181815233907fd8138f8a3f377c5259ca548e70e4c2de94f129f5a11036a15b69513cba2b426a9060200160405180910390a280156103f057604051600090339083908381818185875af1925050503d80600081146103c7576040519150601f19603f3d011682016040523d82523d6000602084013e6103cc565b606091505b50509050806103ee576040516312171d8360e31b815260040160405180910390fd5b505b505050565b336000818152602081815260409182902060010184905590518381527fb8d20798969e4b3f7be30645700e82de207fc6062355ecf09ee9904fabf10718910160405180910390a250565b6001600160a01b0381166104665760405163a26bef6960e01b815260040160405180910390fd5b61046f8161047d565b50565b61047b3361047d565b565b3460000361049e5760405163977657db60e01b815260040160405180910390fd5b6001600160a01b03811660009081526020819052604090206002810154156104d957604051632cd3d71b60e21b815260040160405180910390fd5b6001600160a01b0382163b15610552576104fc826301ffc9a760e01b60016105af565b15806105195750610517826001600160e01b031960006105af565b155b80610534575061053282631e0cf37960e01b60016105af565b155b156105525760405163df4795c760e01b815260040160405180910390fd5b34816000016000828254610566919061069b565b909155505080546040516001600160a01b038416917fd4665e3049283582ba6f9eba07a5b3e12dab49e02da99e8927a47af5d134bea5916102a691348252602082015260400190565b604080516001600160e01b031984166024808301919091528251808303909101815260449091019091526020810180516001600160e01b03166301ffc9a760e01b1790526000908183610603576000610606565b60015b60ff16905060008083516020850189617530fa60203d148116156106325760206000803e816000511493505b5050509392505050565b60006020828403121561064e57600080fd5b81356001600160a01b038116811461066557600080fd5b9392505050565b60006020828403121561067e57600080fd5b5035919050565b634e487b7160e01b600052601160045260246000fd5b808201808211156106ae576106ae610685565b92915050565b818103818111156106ae576106ae61068556
```

Deployment uses 427,958 gas.

To deploy, any account sends `gas * gasPrice` (0.5 ether) to the sender, then broadcasts the signed
transaction. While this EIP is a Draft, any change to the contract changes this address.

Chains SHOULD deploy the canonical contract with this transaction. A chain that cannot process
the transaction, for example because it rejects pre-EIP-155 transactions or prices contract
creation differently, MAY deploy the same initcode by other means and set
`SPONSOR_REGISTRY_ADDRESS` to the resulting address. A chain that needs different registry
behavior MAY deploy its own registry that meets the requirements above.

On Ethereum, sponsored transactions are invalid while the code at `SPONSOR_REGISTRY_ADDRESS`
differs from the canonical runtime code. Other chains MUST have their registry in place before
activation.

## Test Cases

The following cases test the transaction encoding, authorization rules, and state transition
specified above:

1. **Round-trip encoding.** Encode and decode the 14-field sponsored transaction, checking field
   order and types, including `payer` and `payer_data`.

2. **Sender signature.** `sender_digest` is computed over the listed field set; recovery of
   `(y_parity, r, s)` yields the expected `sender`, and that `sender`'s `nonce` is checked.

3. **Payer authorization.** For an empty-code payer, `payer_data` is exactly 65 bytes in
   `r ‖ s ‖ y_parity` form and recovers to `payer`. Changing `chain_id`, `sender`, `nonce`, either
   fee field, or `gas_limit` changes `payer_digest`. Changing only `to`, `value`, `data`, or
   `access_list` leaves `payer_digest` unchanged but changes `sender_digest`. Each alternative
   requires a new sender signature. A `payer_data` length other than 65 fails EOA authorization.

4. **Domain separation.** A signature valid as `sender_digest` does not validate as `payer_digest`,
   and vice versa.

5. **Gas accounting.** For a valid transaction, record `gas_used * effective_gas_price` for `payer`
   and settle the aggregate from its vault. Check `payer_data` intrinsic gas, the priority-fee
   component, and the absence of an ordinary-account gas prepayment or refund. A body revert retains
   the payer obligation and sender nonce but reverts the body's value transfer. Funding or
   authorization failure makes the transaction invalid and commits no transaction effects. For
   settlement, `(L_prev, L_final, owed) = (500, 500, 500)` yields `charged = 500` and a final
   locked balance of `0`, the Registry balance falls by `500`, and the fee recipient receives
   `min(tips, 500)`. A same-block top-up, `(500, 800, 500)`, yields a final locked balance of `300`.
   The defensive bound `(1000, 0, 300)` yields `charged = 0`.

6. **Funding and contract authorization.** Check the water level `B * max_gasprice`, the pending
   withdrawal, and `max_gasprice` conditions, and the sender's `value` balance at normal admission.
   When `payer` equals `sender`, apply the same separate vault and ordinary-balance checks. Failed
   funding checks prevent the authorization call. Verify the fixed function selector, the
   transaction-derived context (including `effectivePriorityFeePerGas` at the executing block's base
   fee and `msg.sender == ctx.sender`), empty `payer_data`, the canonical ABI encoding of `true`,
   and
   the specified failure and rollback conditions. A `payer_data` holding another function's
   selector MUST NOT change which function is called.

7. **Registry interface detection.** Verify all three probes for initial deposits and top-ups,
   including `lockFor` by another account. Check the payer target, Registry caller, per-call gas
   limit, and canonical return values. A failed or malformed probe reverts the deposit. Empty-code
   payers skip detection. Withdrawals and claims remain independent of interface support.
   Contract-payer transaction authorization performs the specified funding checks and `willPay` call
   without an additional ERC-165 probe.

8. **Registry lifecycle.** `withdraw` with `amount != lock_balance` reverts. A vault with a
   pending withdrawal fails the funding check from the next block on and rejects `lock`. `claim`
   before `withdraw_ready_block` reverts, and at or after it pays `min(pending, lock_balance)` and
   clears both withdrawal fields. Settlement writes only `lock_balance`.

9. **Payload shape.** Reject RLP lists with fewer or more than 14 fields.

10. **Field constraints.** Reject a zero or incorrectly sized `payer`. Enforce the fee inequalities
   and the unsigned 64-bit bounds for `chain_id`, `nonce`, `gas_limit`, and both fee fields.

The following vector tests encoding and EOA signature recovery; it does not assert successful
execution. Decoding and re-encoding produce the same signed transaction, and signature recovery
yields the `sender` and `payer` shown.

```text
chain_id = 1337
nonce = 0
max_priority_fee_per_gas = 1
max_fee_per_gas = 10
gas_limit = 50000
to = 0x (contract creation)
value = 0
data = 0x6000
access_list = []
sender = 0x19e7e376e7c213b7e7e7e46cc70a5dd086daff2a
payer = 0x1563915e194d8cfba1943570603f7606a3115508
payer_digest = 0xa869aff4d1e5e7842591555af8f4d4ae957f4f16ce67846dae43ce4917401143
payer_data = 0x8db884349cab407ff72e20e2210dce9c197fb20972669e5229c63b6797a9786813be0756a50d40116344bea784813e3edc06c12297b69c28bb517609c3da324f00
sender_digest = 0xbcdd6a47eb61aebd0bf0c10495715e0b79117e7574f9c29232a13c1dd469e761
signed_transaction = 0x53f8aa82053980010a82c3508080826000c0941563915e194d8cfba1943570603f7606a3115508b8418db884349cab407ff72e20e2210dce9c197fb20972669e5229c63b6797a9786813be0756a50d40116344bea784813e3edc06c12297b69c28bb517609c3da324f0001a095792930f25103b264d0214d94b1474761e60ac682fcf4fb872025f7fc0464d0a04ada0eb20f64b5be56c19f9c34fcf026079129a9393da5d5171ab398a1d441eb
transaction_hash = 0xc66e09ea428485b2dbf61a7c74b39acaf302aa8670b3dd7d4f212c06709607fe
```

## Rationale

### Protocol scope

Transaction encoding, authorization, and gas accounting determine whether a sponsored transaction is
valid and how it changes state. Sponsored fees accrue during execution and are settled from
`SponsorRegistry` balances at block level, so settlement is part of the state transition. Local
queue policy remains outside the scope of this EIP. Clients may choose their internal execution
scheduling while preserving the validity decisions, state transitions, and receipts specified here.

The specification separates three layers. The transaction format, signing domains, authorization
rules, funding invariant, settlement, and `SponsorRegistry` storage layout are consensus rules and
are fixed here. The block gas bound `B`, the per-transaction cap `G`, and the withdrawal delay are
chain parameters, because EVM chains bound block contents in different ways. Mempool policy,
execution scheduling, Registry administration, and fee distribution beyond the block fee recipient
are left to implementations.

### Chain parameters

The water level must bound what one block can bill a payer. On Ethereum, the block gas limit gives
that bound directly. Chains that cap the number of transactions per block, or that otherwise size
blocks differently, may use any bound they can guarantee. A looser bound requires payers to lock
more, but does not weaken the invariant that settlement can always collect what is owed.

### Order-then-execute chains

This EIP makes a transaction that fails funding or payer authorization invalid, so a block producer
must leave it out. That fits chains that execute transactions while building a block. Some
high-throughput EVM chains commit to transaction order before executing it, and cannot remove a
transaction whose authorization fails at execution time. Such a chain has to include the
transaction as a failed execution, and the payer, having authorized nothing, cannot be charged for
it. The reference implementation charges these failures to the sender, bounded by the gas limit the
sender signed. That behavior is outside this specification.

### Payer pays gas, sender pays value

Separating gas funding from `value` transfer allows a `payer` to fund execution while the `sender`
remains responsible for transferred `value`. Block-level vault settlement avoids writing the same
`payer` balance after every transaction, which would create a shared dependency between otherwise
independent transactions. The previous-block funding snapshot gives those transactions a common
funding check; its cost is that a top-up cannot fund sponsorship in the same block. A contract
`payer` that updates shared quota state can still introduce execution dependencies.

The block fee recipient is credited at settlement rather than after each transaction for the same
reason: crediting it per transaction would make every sponsored transaction write the same account.
The Registry's native balance is debited by the same amount as `lock_balance`, so settlement
neither creates nor strands ether.

### SponsorRegistry design

Withdrawal is a full exit in two steps. A pending withdrawal removes the payer from sponsorship
immediately, while the funds stay debitable for transactions already admitted. A partial
withdrawal would stop sponsorship just the same, and would leave `claim` to interpret a remainder
whose size depends on settlement in between. `withdraw` takes an explicit `amount` equal to the
balance, so a caller whose balance was debited since it last read the vault gets a revert instead
of a smaller payout. `claim` pays `min(pending, lock_balance)` so that a debited balance pays out
less instead of trapping funds. `withdraw_pending_amount` stays a full `uint256` rather than a flag
so that partial withdrawals can be added later without changing the storage layout.

The canonical contract is deployed with a keyless transaction so that it has the same address on
every chain that accepts the transaction, and so that no one holds a key that could change it. It
has no administrative functions because the protocol writes its storage, and an upgrade could
otherwise change consensus-relevant behavior without a fork. It targets the `paris` EVM so that
chains without `PUSH0` can deploy the same bytecode. Its withdrawal delay is a constant in the
bytecode for the same reason. Settlement needs a delay of only one block; 256 leaves a margin.

`SPONSOR_REGISTRY_ADDRESS` is a chain parameter with a recommended value rather than a constant.
Ethereum needs a fixed value, and a shared address lets wallets and tooling work across chains
without a per-chain table. But some chains cannot run the keyless deployment, and some already
operate a registry. The recommendation is therefore about the contract first: chains share the
canonical bytecode and, where possible, its address. Chains that deviate are bound by the registry
requirements, which are what settlement depends on, rather than by a particular address.

### Contract payer calling convention

The client, not the sender, encodes the `willPay` call. If the transaction supplied the calldata,
the sender could call any function on the payer that returns a non-zero word, or describe a
transaction different from the one being billed. With the context built from the transaction, a
payer's limits on gas, fees, destination, and value are limits on what it is billed for.
`payerData` is the only field the sender controls.

`effectivePriorityFeePerGas` gives the tip the payer will actually be billed in the executing
block, so a payer's price policy needs no base-fee arithmetic. The cost is that the signed
`max_priority_fee_per_gas` cannot be recovered from it, and the value differs between admission and
execution, which run against different blocks. All nodes executing a given block still compute the
same value.

The caller of `willPay` is `sender`, so that a payer can key quotas and allowlists on the real
originator. The consequences are covered under Security Considerations.

### Fee field widths

`chain_id`, `nonce`, `gas_limit`, and both fee fields are limited to 64 bits. A fee of
`2^64 - 1` wei per gas is far above any realistic price, and fixed-width fields simplify
`PaymentContext` and water-level arithmetic. `value` remains 256-bit.

### ECDSA sender and account-based payer authorization

ECDSA recovery identifies the `sender` without an explicit sender field. Selecting payer
authorization by account code lets `payer_data` carry either a signature or contract-specific
authorization data passed as `PaymentContext.payerData`, without a kind discriminator. Allowing the
authorization call to write state lets a payer update quotas or per-sender accounting together with
its acceptance decision. Authorization failure rolls those changes back; acceptance retains them
even if the transaction body fails, so the payer can account for failed attempts it agreed to fund.

### Payer identity and signing domains

`sender_digest` commits to `payer` and `payer_data`, fixing the selected payer and authorization
data. Payer identity comes from signature recovery, so the EOA payer digest need not repeat `payer`.
The additional `0x00` byte separates the payer signing domain.

An EOA payer authorizes gas expenditure for a specified sender nonce and set of fee parameters. The
sender chooses the destination, transferred value, calldata, and access list, and authorizes those
choices with its own signature. This allows the sender to change the call without obtaining another
payer signature, provided that the payer-bound fields remain unchanged.

Sponsorship introduces no separate payer nonce. Transactions from different senders do not share a
payer nonce sequence. Transactions from the same sender remain subject to that sender's nonce
ordering. Shared execution state may still introduce dependencies between transactions.

If `payer` equals `sender` and the `payer` has empty code, both ECDSA authorizations remain
required: the `sender` signs `TX_TYPE ‖ rlp(...)`, and the `payer` signs
`TX_TYPE ‖ 0x00 ‖ rlp(...)`. Self-payment does not change the payload layout. A non-empty-code
`payer` follows the contract-authorization path even when it is also the `sender`.

### Transaction type

`0x53` is a provisional value used by the test vector; the final type byte is expected to be
assigned during the EIP process. The type byte forms part of both signing preimages, so the test
vector must be regenerated if it changes.

### Relationship to other proposals

**EIP-8141 (Frame Transaction).** EIP-8141 is a general transaction format for account abstraction
and post-quantum authentication, in which sponsorship is one capability among many, expressed
through `VERIFY` frames and the `APPROVE` instruction. This EIP does not modify EIP-8141 and is not
an alternative to it. It addresses none of signature agility, batching, account migration, or
post-quantum keys. Its scope is one case: an ECDSA or EIP-7702-delegated sender whose gas is paid by
another account. The two proposals differ in how that case is handled:

- *Payer funding.* In EIP-8141, `APPROVE` collects the transaction's maximum cost from the payer and
  the unused portion is refunded after execution. Its public mempool admits only transactions in
  which the sender pays, because a shared payer could invalidate many pending transactions by
  spending its balance. This EIP checks funding against a vault snapshot from the previous block and
  settles once per block, so a payer's activity in block `N` cannot change the funding result for
  its transactions in block `N`.
- *EOA payer scope.* An EOA payer here signs only the gas terms (`chain_id`, `sender`, `nonce`, fee
  fields, `gas_limit`) and leaves the call to the sender's signature.
- *Contract payers.* `willPay` may read and write the payer's own state, and accepted writes persist
  even if the body reverts. This allows on-chain quota policies without an off-chain signer.

The two transaction types can be activated independently or together. Nothing in this EIP
constrains the frame transaction format, its opcodes, or its mempool rules.

**Other prior work.** EIP-2711 (withdrawn) proposed a sponsored transaction type with a second
signature. ERC-4337 paymasters and relayers using EIP-7702 delegation provide sponsorship without a
new transaction type, but route execution through a contract and do not make the sender the
transaction origin.

## Backwards Compatibility

- The EIP-2718 envelope ensures `TX_TYPE` does not disrupt legacy transactions (`>= 0xc0`) or
  existing typed transactions.

- Tooling that does not support `TX_TYPE` needs the 14-field encoding and the signing preimages
  specified above. Existing ECDSA engines can produce the sender signature and an empty-code payer
  signature. A non-empty-code payer uses contract-specific authorization data passed as
  `PaymentContext.payerData` instead of a second ECDSA signature. New deposits and top-ups for
  non-empty-code payers must pass the Registry's ERC-165 checks.

- A transaction where `payer` equals `sender` still uses sponsored-transaction authorization,
  `payer_data` gas charging, and `SponsorRegistry` settlement. It does not become an ordinary
  EIP-1559 transaction.

- Chains that reject pre-EIP-155 transactions must accept the canonical deployment transaction
  once, for example through an allow-unprotected-transactions setting, or deploy the canonical
  initcode at another address as described under "Canonical deployment".

## Reference Implementation

The canonical `SponsorRegistry`, its tests, and the deployment script are in the
[canonical SponsorRegistry project](https://github.com/PharosNetwork/examples/tree/main/sponsored-transaction/registry).

A client implementation runs on the Pharos network. It instantiates the chain parameters as
`B = M * G`, where `M` is Pharos's maximum number of transactions per block, and `G` is its governed
per-transaction gas cap, and sets `SPONSOR_REGISTRY_ADDRESS` to its own registry at
`0x6971878d08a820dcd2ac83a879752788ade4f6c5`. That registry has the canonical storage layout and
interface, is upgradeable by chain governance, and makes the withdrawal delay a governed parameter.
The implementation differs from this specification in three ways:

- Pharos orders transactions before executing them, so it handles funding and authorization
  failures at execution as described in [Order-then-execute chains](#order-then-execute-chains),
  not as invalid transactions.
- It records priority fees per block proposer and distributes them per epoch, instead of crediting
  a block fee recipient.
- Its registry does not yet perform the ERC-165 checks under "Registry interface validation".

## Security Considerations

- **Authorization replay.** A payer authorization may be reused with different destinations, values,
  calldata, or access lists while its signed fields remain unchanged. Each alternative requires a
  sender signature over its complete payload. Once a transaction consumes the sender nonce, another
  transaction using that nonce cannot be executed on the same canonical history.

- There is no independent payer nonce, expiry, or per-authorization revocation field. A pending
  withdrawal or insufficient vault funding can prevent sponsorship without invalidating the
  signature itself; restoring eligibility can make it usable again. Funding checks do not reserve
  funds for outstanding authorizations, and actual gas consumption depends on execution state and
  the access list.

- **Fixed signing domains.** The `sender` preimage is `TX_TYPE ‖ rlp(...)`; the EOA `payer` preimage
  is `TX_TYPE ‖ 0x00 ‖ rlp(...)`. Changing either prefix or the listed fields changes signature
  validation.

- **Payer fee exposure.** The signed gas and fee fields bound an EOA payer's gas expenditure for the
  transaction. Contract payers authorize gas expenditure through `willPay`. Funding or
  payer-authorization failure makes the transaction invalid and commits no fee charge. A subsequent
  failure of the transaction body does not invalidate an otherwise valid transaction whose payer
  authorization has succeeded; the payer remains responsible for the applicable gas charges.

- **Blind signing.** Wallets presenting a payer authorization should identify the sender, nonce, gas
  limit, and fee parameters, and make the authorization scope explicit. An EOA payer authorization
  does not enforce restrictions on the transaction's destination or call contents. Wallets
  presenting the sender signature should also show the designated payer, destination, value,
  calldata, and access list.

- **Authorization interpretation.** The payer account code at validation time determines whether
  `payer_data` is an ECDSA signature or contract-specific data passed as `PaymentContext.payerData`.
  If the payer's code changes between signing and inclusion (for example, through an EIP-7702
  delegation), the same `payer_data` is interpreted under the other path.

- **Interface declarations.** ERC-165 reports declared interface support. A successful check does
  not establish correct contract behavior or consent to pay. Later code deployment, upgrades, or
  delegation changes can alter interface support. Each sponsored transaction naming a non-empty-code
  payer still requires successful `willPay` authorization.

- **Validation resources.** Invalid transactions can consume validation resources even though they
  cannot be included in a valid block. Nodes may apply local admission, caching, and rate-limiting
  policies to limit repeated unsuccessful validation. Such policies do not change consensus
  validity.

- **Mempool invalidation.** A pending transaction with an EOA payer depends on the sender's nonce
  and balance, the payer's code being empty, and four vault slots. Those slots change only through
  the payer's own Registry calls or through settlement. A withdrawal request invalidates all of a
  payer's pending transactions at once, but costs the payer a transaction to do so. A contract
  payer's `willPay` may read any state, so its verdict at admission is optimistic: any state change
  can turn it into a decline. Nodes SHOULD simulate `willPay` against the current head within the
  `G` cap, limit the number of pending transactions per contract payer, and revalidate on new
  heads. Nodes MAY decline to propagate transactions with contract payers. Public mempool rules for
  contract payers are an open question.

- **`willPay` caller.** `willPay` runs with `sender` as `msg.sender` and `tx.origin`, but the
  sender has consented to nothing beyond having its gas paid. A payer that reuses an entry point
  gated on `msg.sender` grants that entry point to anyone who names it as payer. The sender can
  also call `willPay` directly in an ordinary transaction, with any context, and the payer cannot
  tell that call from a protocol call. A payer MUST NOT let a direct call produce effects that go
  beyond the caller's own accounting.

- **`payerData` trust.** `payerData` is the one context field the sender controls. A payer that
  acts on it, for example a voucher or coupon identifier, is trusting the sender unless the data
  carries its own authentication.

- **Settlement writes.** Settlement changes `lock_balance` without executing Registry code. Contract
  logic that caches or aggregates `lock_balance` will drift. The Registry storage layout cannot be
  changed by an ordinary contract upgrade without a corresponding protocol change.

- **Non-canonical registries.** On a chain that uses its own registry, whoever controls that
  registry's code can break the registry requirements, for example with an upgrade that lets
  `lock_balance` fall outside `claim`. Settlement could then fail to collect what a block owes. The
  canonical contract avoids this by having no upgrade path. A chain that uses an upgradeable
  registry relies on its governance to preserve the requirements.
