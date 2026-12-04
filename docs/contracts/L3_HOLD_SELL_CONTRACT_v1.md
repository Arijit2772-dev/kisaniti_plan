# holdsell/v1 — hold-or-sell advice, rules 1–3 (4 Dec 2026)

**Basis:** CHAT-24 and its design [HOLD_SELL_ADVISORY](../design/HOLD_SELL_ADVISORY.md); CHAT-59 A1 (user approved, 4 Dec): v1 follows the evidence and only rules 1–3; the five parameters stay unset; if a model is ever promoted, v1 refuses explicitly. This is a **subset** of `HoldSellAdviceV1` (design §6). Rules 4–7, the MSP window (§3), the per-horizon gain table and the chart are **not** in v1.

## 1. Boundary
- Information for the manager, not a decision. It never reserves stock, writes nothing, sends nothing and never sells (HS-T09).
- Needs `data.read`, so the read-only demo account can use it too.
- Uses only the newest imported price dataset and the lot's latest stored storage assessment. Nothing dated after the evaluation time is read (HS-T06).
- The rule itself is a pure, deterministic function with no database or network access (HS-T07).

## 2. Endpoint
`GET /api/v1/lots/{lot_id}/hold-sell-advice?transport_inr_per_quintal=<money>`

- `transport_inr_per_quintal` is optional. Format as in plan/v1: `0.00` to `999999.99`, two decimals. It is one cost applied to every mandi (DEMO, like the plan's manager-entered transport).
- 200 `HoldSellAdviceV1` (schema `contracts/holdsell/v1/advice.schema.json`).
- 404 for a lot of another FPO, exactly like a missing lot.
- 422 `VALIDATION_FAILED` for a malformed transport value.
- 409 `CONFLICT`, issue `HOLD_SELL_PARAMETERS_UNSET`: rule 3 meets a PROMOTED model (see §3).

## 3. Inputs and rules, in this order
**`P0`.** The best net price within the near term: the maximum over ELIGIBLE candidate mandis, and over the near-term horizons **1 and 7 days**, of (naive forecast point + the mandi's basis − transport), in ₹/quintal with exact decimals.
- The horizons {1, 7} are the plan's near-term horizons (ENGINEERING LEAN, CHAT-59).
- The source is kept: mandi, horizon, target date, point, basis and transport. `msp_considered` is always `false` in v1.

**Storage.** The lot's storage category comes from its linked sensor's latest assessment, using the same rule the plan uses (`STORAGE_FROM_LINKED_SENSOR_V1`). UNKNOWN is never ranked.

**Model status per horizon.** Taken from the models/v1 registry for the lot's variety, for each horizon 14, 30, 60, 90 and 120 days:
- `PROMOTED` if any model there is promoted;
- `NOT_PROMOTED` if the horizon was tested;
- `UNAVAILABLE` if it was not tested.

**Rules.**
1. **UNAVAILABLE** if `P0` cannot be computed. Reasons:
   - `VARIETY_NOT_FORECAST`: the lot has no forecast variety;
   - `NO_PRICE_DATA`;
   - `INSUFFICIENT_HISTORY`;
   - `NO_ELIGIBLE_MANDI`;
   - `TRANSPORT_MISSING`.
2. **SELL_NOW**, reason `STORAGE_HIGH`, if the storage category is HIGH.
3. If no horizon is PROMOTED: **NO_RELIABLE_SIGNAL**, reason `NO_PROMOTED_MODEL` ("no trustworthy forecast; sell when convenient").
   - If any horizon is PROMOTED, v1 does **not** compute rules 4–7 with unset parameters. It refuses with 409 `HOLD_SELL_PARAMETERS_UNSET`.

**UNKNOWN storage.** The design computes with ℓ(LOW) and ℓ(MEDIUM). In v1 both runs stop at rule 3 with the same answer, so the result is returned with the note `STORAGE_UNMONITORED`. No loss rate is used.

## 4. Output `HoldSellAdviceV1` (v1 subset)
`contract` = `holdsell.advice/v1`, followed by these fields:
- `lot_id`, `variety`, `available_kg`, `evaluated_at`;
- `dataset` (id, name, validation status), `input_cutoff` (the newest index day);
- `p0`: null, or the value with its source;
- `storage` (category, reason, device);
- `horizons` (h, model status);
- `recommendation` (`UNAVAILABLE` | `SELL_NOW` | `NO_RELIABLE_SIGNAL`), `reasons`, `notes`;
- `policy`:
  - `version` `HOLDSELL-V1-RULES-1-3`;
  - `parameters_unset` lists all five parameters: `loss_rate`, `holding_cost`, `money_rate`, `margin`, `range_limit`;
- `label` "Information only, not a decision and not a guarantee".

## 5. Tests
- **HS-T01:** each of rules 1, 2 and 3 with hand-computed `P0` (exact decimals), including the order (rule 1 before rule 2).
- **HS-T02:** HIGH storage gives SELL_NOW(storage) whatever the prices.
- **HS-T03:** UNKNOWN storage gives NO_RELIABLE_SIGNAL with `STORAGE_UNMONITORED`.
- **HS-T04:** no promoted model gives NO_RELIABLE_SIGNAL. A promoted model gives the explicit refusal, never a guess.
- **HS-T06:** the input cut-off is not after the evaluation time.
- **HS-T07:** the same inputs give an identical output.
- **HS-T09:** the call reserves nothing and writes nothing: the lot balance is unchanged and no row is added.
- Tenant: another FPO's lot answers 404.

HS-T05 (MSP window) and HS-T08 (sensitivity) are not in v1, because they need the MSP rule and the parameters.
