# Examples

This directory contains six example Proven API projects — three standalone reference apps (`hello`, `echo`, and `inventory`) and three trial versions of the stateful `voting` app (`voting`, `voting-r6`, and `voting-r7`).

If you're new here, start with `hello` (smallest project with a proof), look at `echo` when you want to see how each JSON type maps across declarations, code, and contracts, read `inventory` to see how one operation's promises get split into separate clauses, and read `voting-r7` for a stateful multi-operation app.

Every example also serves its generated OpenAPI document at `/openapi.json` (not listed in the routes column below), as noted on the [Examples overview](https://docs.provenapi.org/examples/).

| Folder | What it does | Routes | Keeps state? |
| --- | --- | --- | --- |
| [`hello`](hello/) | Returns a fixed greeting (`"Hello, world!"`) | `GET /hello` | No (`EmptyState`) |
| [`echo`](echo/) | Returns the validated request body unchanged | `POST /echo` | No (`EmptyState`) |
| [`inventory`](inventory/) | Reserves stock for two products (older `format = 1` / `flat-v1` profile) | `GET /health`, `GET /inventory/{id}`, `POST /reservations` | Yes (`Stock`: two balances) |
| [`voting`](voting/) | Earliest R4 trial of the two-option voting app (read `voting-r7` instead) | `POST /polls`, `GET /polls/{id}`, `POST /polls/{id}/votes`, `GET /polls/{id}/results` | Yes (`Polls`) |
| [`voting-r6`](voting-r6/) | Earlier R6 trial of the two-option voting app (read `voting-r7` instead) | `POST /polls`, `GET /polls/{id}`, `POST /polls/{id}/votes`, `GET /polls/{id}/results` | Yes (`Polls`) |
| [`voting-r7`](voting-r7/) | Latest R7 trial of the two-option voting app across two polls | `POST /polls`, `GET /polls/{id}`, `POST /polls/{id}/votes`, `GET /polls/{id}/results` | Yes (`Polls`) |

## Hello

- **What it does:** [`hello/api.toml`](hello/api.toml) uses `format = 2` and `wire = "general-v1"`, declares a single `Greeting` model (`message: string`), and exposes `GET /hello` (`access = "none"`). [`hello/policy/bindings.json`](hello/policy/bindings.json) binds `hello` as a `"constant"` returning `{"message":"Hello, world!"}`, so there is no custom handler code.
- **Rules ([`hello/specs/`](hello/specs/)):**
  - [`hello/specs/Contract.antt`](hello/specs/Contract.antt): defines `Seed` as the single empty state, requires the state to match `Seed` (`ValidState`), and sets `Welcome` to the UTF-8 bytes of `"Hello, world!"`.
  - [`hello/specs/Witnesses.antt`](hello/specs/Witnesses.antt): defines and proves `Coverage` — that `Seed` is valid and `Welcome.message` equals those exact bytes.
- **Tests ([`hello/tests/caller.rt`](hello/tests/caller.rt)):** one test (`response`) checking that `hello().message.as_str() == "Hello, world!"`.
- **Docs:** [Hello](https://docs.provenapi.org/examples/hello)

## Echo

- **What it does ([`echo/api.toml`](echo/api.toml)):** uses `format = 2` and `wire = "general-v1"`. Declares a `Mode` enum (`ready`, `busy`), a nested `Detail` model (`note`, `enabled`, and a `marks` list of up to 64 `i32` values), and a `Probe` model covering strings, booleans, signed/unsigned integers (`i32`, `i64`, `u32`, `u64`), an enum, an optional `u32`, a bounded list (max 4 `i32` values), and a nested object. Exposes `POST /echo` (`access = "none"`), taking and returning `Probe`.
- **Rules ([`echo/specs/`](echo/specs/)):**
  - [`echo/specs/Contract.antt`](echo/specs/Contract.antt): keeps the single empty state `Seed` (`ValidState`) and defines `EchoEqual`, requiring the returned `Probe` to match the entire request record.
  - [`echo/specs/Imports.antt`](echo/specs/Imports.antt): imports `pos` (for signed integers) and `none` (for an absent optional field).
  - [`echo/specs/Models.antt`](echo/specs/Models.antt): defines `model_echo` and proves that it satisfies `Rule_echo`, is the only result that does, and stays a valid `Reply_echo`.
  - [`echo/specs/Witnesses.antt`](echo/specs/Witnesses.antt): defines a concrete `sample` request (with nested `detail`, missing `revision`, and empty lists) and proves `Coverage` — valid state, valid request arguments, and `Rule_echo` holding for echoing `sample`.
- **Tests ([`echo/tests/caller.rt`](echo/tests/caller.rt)):** one test (`response`) passing a `Probe` matching `sample` through `dispatch` and checking that `text`, `active`, `revision` (`None`), `samples`, `detail.marks`, and `detail.note` come back intact.
- **Docs:** [Echo](https://docs.provenapi.org/examples/echo)

## Inventory

Note: `inventory` uses `format = 1` and the older `wire = "inventory-v1"` (`flat-v1`) profile. Read it to see how contracts and proofs are structured, not as a template for new `format = 2` / `general-v1` projects (see [Inventory](https://docs.provenapi.org/examples/inventory)).

- **What it does ([`inventory/api.toml`](inventory/api.toml)):** declares bounded scalars (`Id`: 1–65535, `Quantity`: 1–1,000,000, `Units`: 0–1,000,000) and state `Stock`. Exposes `GET /health` (`access = "none"`), `GET /inventory/{id}` (`access = "read"`, `404 unknown_product`), and `POST /reservations` (`access = "transition"`, `404 unknown_product`, `409 insufficient_stock`).
- **Rules ([`inventory/specs/`](inventory/specs/)):**
  - [`inventory/specs/Contract.antt`](inventory/specs/Contract.antt): requires both balances to stay between 0 and 1,000,000 (`ValidStock`); partitions every reservation request into exactly one outcome — valid reservation including exact depletion, `UnknownProduct`, or `InsufficientStock` (`Branch` / `Decision`); checks that remaining stock plus reserved quantity equals old stock (`Debit` / `Balance`); ensures refusals leave both balances unchanged (`Refusal` / `RejectSame`); ensures the other product is untouched (`Frame`); checks that reads return exact stock or `MissingProduct` (`Read`); and proves `moves_in_range` to derive the stock bound after a step.
  - [`inventory/specs/Imports.antt`](inventory/specs/Imports.antt): imports natural-number subtraction, `eqb`, `leb`, and `cond`.
  - [`inventory/specs/Models.antt`](inventory/specs/Models.antt): defines `model_get_inventory` and `model_reserve` as reference functions and proves they follow the rules, are unique, return valid replies, and leave state unchanged on refusal.
  - [`inventory/specs/Preservation.antt`](inventory/specs/Preservation.antt): proves `preserves_reserve` — every reservation obeying `Rule_reserve` keeps both balances within `ValidStock`.
  - [`inventory/specs/Witnesses.antt`](inventory/specs/Witnesses.antt): proves `Coverage` across concrete runs starting from `Seed` `(10, 4)` (partial reserve plus read, exact depletion plus read, over-reserve, unknown product, max-stock boundary `(0, 1000000)`, and rejected invalid fields).
- **Tests ([`inventory/tests/`](inventory/tests/)):** [`inventory/tests/caller.rt`](inventory/tests/caller.rt) defines `domain_checks` (direct `reserve` and `get_inventory` calls covering partial reserves, exact depletion, insufficient stock, unknown IDs, and the 1,000,000 boundary) and `typed_checks` (going through `dispatch`, including out-of-range inputs `id = 65536` and `quantity = 0` returning `NoCall`). [`inventory/tests/main.rt`](inventory/tests/main.rt) runs both checks in sequence and returns `0` when all pass.
- **Docs:** [Inventory](https://docs.provenapi.org/examples/inventory) and [`docs/INVENTORY.md`](../docs/INVENTORY.md)

## Voting trials

Agents wrote these three folders across trials of different SDK versions. Read `voting-r7` (see [Voting](https://docs.provenapi.org/examples/voting) and the [`voting-r7` evidence record](../docs/evidence/voting-r7/README.md)):

- [`voting`](voting/api.toml): earliest R4 trial of the two-option voting app (`format = 2`, `general-v1`, contracts `CreateIfAbsent`, `ReadIdentity`, `CountBallot`, `ReadTotals`).
- [`voting-r6`](voting-r6/api.toml): earlier R6 trial of the two-option voting app (`format = 2`, `general-v1`, contracts `CreateOnce`, `Lookup`, `Cast`, `ReadTotals`).
- [`voting-r7`](voting-r7/api.toml): newest R7 trial linked from the [Voting](https://docs.provenapi.org/examples/voting) docs (`format = 2`, `general-v1`, contracts `Creation`, `Lookup`, `Voting`, `Counting`).

## How to run one

`proven new hello` creates Hello (see [Hello](https://docs.provenapi.org/examples/hello)). To preview another example from the repository, follow the commands from [Run an example](https://docs.provenapi.org/examples/#run-an-example):

```sh
git clone --depth 1 --branch sdk-v0.1.9-r10 https://github.com/proven-api/Proven
cp -r Proven/examples/voting-r7 my-voting
cd my-voting
proven dev
```

Per [Run an example](https://docs.provenapi.org/examples/#run-an-example), an installed SDK has approved rules for Hello only, so Hello can be proved out of the box. `proven dev` accepts any declared API, so a copy of Echo, Inventory, or Voting gets an unproved preview, while `check`, `prove`, `build`, and `test` refuse them with exit code `3`.

The recorded trials of SDK `0.1.9` did not include Echo, Inventory, or Voting.
