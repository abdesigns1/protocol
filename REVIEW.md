# UMA Protocol Review

## Reviewer

Ayeni Victor

## Repository

UMAprotocol/protocol

## Scope

Reviewed:

- packages/core/contracts/optimistic-oracle-v3/implementation/OptimisticOracleV3.sol

## Methodology

Manual code review focused on:

- assertion creation flow
- dispute flow
- settlement flow
- bond handling
- external call and callback surfaces
- access control and state-transition safety

## Protocol Understanding

OptimisticOracleV3 allows a caller to assert a claim about the world by posting a bond.
A disputer can challenge the claim during the liveness window by posting a matching bond.
If undisputed, the assertion resolves true after expiry.
If disputed, resolution depends on the oracle or escalation manager configuration.

## Key Observations

1. Assertion creation checks:
   - non-zero asserter
   - unique assertion id
   - supported identifier
   - supported currency
   - minimum bond requirement

2. Dispute checks:
   - non-zero disputer
   - assertion exists
   - assertion not already disputed
   - assertion still within liveness period
   - dispute is allowed by policy

3. Settlement behavior:
   - marks assertion as settled before making transfers/callbacks
   - undisputed assertions pay the asserter after expiration
   - disputed assertions resolve using oracle output or escalation-manager settings
   - a percentage of disputed bond is paid to UMA Store

## Preliminary Findings

### Informational: External callback surface requires trusted integration assumptions

The contract invokes callbacks on `callbackRecipient` and `escalationManager` during dispute and resolution flows.
Although settlement uses `nonReentrant` and sets `settled = true` before downstream effects, integrators should ensure callback targets are trusted and cannot introduce unexpected behavior in surrounding systems.

**Impact**
This is primarily an integration and design risk rather than a confirmed bug in the reviewed contract.

**Recommendation**
Document trust assumptions for callback recipients and escalation managers, and review any downstream callback implementations separately.

### Informational: Bond economics depend on admin-controlled and cached parameters

The minimum bond is derived from cached currency final fee and `burnedBondPercentage`.
This means assertion cost and dispute economics depend on administrative configuration and synchronized UMA parameters.

**Impact**
Operational misconfiguration could make assertions too cheap, too expensive, or economically imbalanced.

**Recommendation**
Review admin procedures for updating currency/final-fee parameters and verify monitoring around bond configuration changes.

## Conclusion

No confirmed critical or high-severity vulnerability was identified during this preliminary manual review of `OptimisticOracleV3.sol`.
The most important areas for deeper follow-up are:

- escalation-manager policy behavior
- callback recipient implementations
- economic safety under different bond/final-fee configurations
