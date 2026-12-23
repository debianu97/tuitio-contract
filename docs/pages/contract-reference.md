# Smart contract reference

Both contracts are deployed on Stellar testnet. Errors are `contracterror`
enums; values below are the on-chain codes.

For calling these entrypoints from JavaScript or Go, see the
[integration guide](integration-guide.md).

## institution-registry

Errors: `AlreadyInitialized=1, NotInitialized=2, NotAdmin=3,
InstitutionNotFound=4, InstitutionExists=5, InvalidStatus=6, InvalidMetadata=7,
NoPendingAdmin=8, CooldownActive=9, InvalidCooldown=10`

Statuses: `Pending=0, Verified=1, Suspended=2, Deactivated=3`. Only `Verified`
is payable.

### `initialize(admin: Address) -> Result<(), Error>`
Sets the registry admin. Callable once. **Auth:** none (deployment-time).

### `register(caller: Address, payout: Address, name: String, country: String) -> Result<(), Error>`
Self-register as an institution, starting `Pending`. `name` is 1–128 bytes;
`country` is exactly 2 bytes (ISO alpha-2). A `Deactivated` address may
register again once its cooldown has elapsed (`CooldownActive` before then).
Its record is replaced by a fresh `Pending` one, keeps its `list` position, and
does not change `count`. **Auth:** `caller`. Emits `institution_registered`.

### `verify(institution: Address) -> Result<(), Error>`
Promote a `Pending` or `Suspended` institution to `Verified`. A `Deactivated`
institution is refused with `InvalidStatus`, so the admin cannot bypass its
cooldown. **Auth:** registry admin. Emits `institution_verified`.

### `suspend(institution: Address) -> Result<(), Error>`
Move a `Verified` institution to `Suspended`. Existing grants are untouched;
new grants naming the institution are rejected. **Auth:** registry admin.
Emits `institution_suspended`.

### `deactivate(institution: Address) -> Result<u64, Error>`
The institution withdraws its own registration. Allowed from `Pending` or
`Verified`. Refused with `InvalidStatus` from `Suspended`, so a suspension cannot
be shed by re-registering, and from `Deactivated`, so a running cooldown cannot
be restarted. Like suspension, it makes `is_verified` false and `payout_of`
trap. The re-registration time is fixed at this point as `now + cooldown()`,
and is returned. **Auth:** the institution's own admin address. Emits
`institution_deactivated`.

### `set_cooldown(seconds: u64) -> Result<(), Error>`
Set the cooldown applied to *future* deactivations. Must be between 1 and
31,536,000 (365 days), `InvalidCooldown` otherwise. Defaults to 2,592,000
(30 days) until set. Cooldowns already running keep their end time.
**Auth:** registry admin. Emits `cooldown_updated`.

### `update_payout(institution: Address, new_payout: Address) -> Result<(), Error>`
Rotate the address that receives tuition. **Auth:** the institution's own
admin address. Emits `payout_updated`.

### `propose_admin(new_admin: Address) -> Result<(), Error>`
Invite `new_admin` to take over registry administration. The role does not
move here: the current admin keeps every power until the invited address
accepts, so a mistyped address costs a second call rather than the ability to
verify and suspend institutions. Proposing again overwrites any outstanding
invitation. **Auth:** current admin. Emits `admin_proposed`.

### `accept_admin() -> Result<(), Error>`
Complete a handover started by `propose_admin`. Traps with `NoPendingAdmin`
when nothing is outstanding. **Auth:** the proposed admin — this is what proves
the incoming address is signable. Emits `admin_changed`.

### `cancel_admin_proposal() -> Result<(), Error>`
Withdraw an outstanding handover. Traps with `NoPendingAdmin` when there is
none. **Auth:** current admin. Emits `admin_proposal_cancelled`.

### `get_institution(institution: Address) -> Result<Institution, Error>`
Read. Returns `{admin, payout, name, country, status, registered_at}`.

### `payout_of(institution: Address) -> Result<Address, Error>`
Read, but only for `Verified` institutions — traps with `InvalidStatus`
otherwise. This is what the escrow calls before paying.

### `is_verified(institution: Address) -> bool`
Read. `false` for unknown or non-verified addresses, never an error.

### `list(start: u32, limit: u32) -> Vec<Address>`
Read. Institution addresses in registration order. `start` is a registration
position, not an id, and positions are append-only, so a page stays stable as
the registry grows. `limit` is clamped to 100; a `start` past the end returns
an empty vector rather than an error, so a caller can page until the result is
short. Every record is indexed regardless of status — filtering is the
caller's decision.

### `count() -> u32` · `admin() -> Result<Address, Error>` · `pending_admin() -> Option<Address>`
Reads. `pending_admin` is `None` when no handover is in flight.

### `cooldown() -> u64` · `reregister_after(institution: Address) -> Option<u64>`
Reads. The configured cooldown in seconds, and the earliest timestamp at which
a deactivated institution may register again (`None` when it is not
deactivated).

## tuition-escrow

Errors: `AlreadyInitialized=1, NotInitialized=2, GrantNotFound=3,
TermNotFound=4, InstitutionNotVerified=5, InvalidAmount=6, InvalidTermCount=7,
GrantNotActive=8, TermNotPending=9, TermNotAttested=10, TermNotDisputed=11,
OutOfOrderTerm=12, DisputeWindowOpen=13, DisputeWindowClosed=14, Overflow=15,
SettlementInFlight=16, InvalidDisputeWindow=17, BatchTooLarge=18,
InvalidSchedule=19, TermLocked=20, ScheduledGrant=21`

### `initialize(admin: Address, registry: Address, dispute_window: u64) -> Result<(), Error>`
Configure the escrow. `admin` resolves disputes (separate role from the
registry admin by design). `dispute_window` is in seconds and must be
non-zero. **Auth:** none (deployment-time).

### `create_grant(sponsor, beneficiary, institution, token_id, term_amount: i128, terms_total: u32) -> Result<u64, Error>`
Creates a grant and pulls `term_amount × terms_total` from the sponsor into
the contract. Rejects unverified institutions, non-positive amounts, zero
terms, and overflow. **Auth:** `sponsor`. Emits `grant_created`. Returns the
grant id.

### `create_scheduled_grant(sponsor, beneficiary, institution, token_id, term_amount: i128, unlock_times: Vec<u64>) -> Result<u64, Error>`
Like `create_grant`, except the grant has one term per entry in `unlock_times`,
and term `i` unlocks at ledger timestamp `unlock_times[i]` instead of by
attestation. The schedule must be non-empty, at most 120 entries, strictly
ascending, and not in the past (`InvalidSchedule`). It cannot be changed
afterwards. Scheduled terms have no attestation and no dispute window, so
`attest_term` and `dispute_term` return `ScheduledGrant`. **Auth:** `sponsor`.
Emits `grant_created`, then `grant_scheduled`. Returns the grant id.

### `attest_term(grant_id: u64, term_index: u32) -> Result<(), Error>`
The institution attests a completed term. Only the grant's *next* term is
accepted. Moves no funds; starts the dispute window. **Auth:** the grant's
institution. Emits `term_attested`.

### `release_term(grant_id: u64, term_index: u32) -> Result<(), Error>`
Pays an attested term to the institution's registered payout address, once
the dispute window has elapsed. For a scheduled grant, it pays the grant's next
term once its unlock time has arrived: `TermLocked` before then,
`OutOfOrderTerm` for any other index. Traps if the institution has been
suspended or deactivated. **Auth:** none — permissionless. Emits
`term_released`.

### `sweep(grant_ids: Vec<u64>) -> Result<u32, Error>`
Settles every grant in the batch whose current term is due (attested and past
its dispute window, or scheduled and past its unlock time), returning how many
were released. Permissionless, like `release_term`. Entries that are not due
are skipped rather than failing the batch: cancelled grants, terms not yet due,
unknown ids, and institutions that can no longer be paid — that last case would
otherwise trap and revert every other settlement in the same transaction. Each
grant settles at most one term per call. Rejects a batch larger than 20 with
`BatchTooLarge`.

### `dispute_term(grant_id: u64, term_index: u32) -> Result<(), Error>`
Freezes an attested term before its window closes. **Auth:** the grant's
sponsor. Emits `term_disputed`.

### `resolve_dispute(grant_id: u64, term_index: u32, release: bool) -> Result<(), Error>`
Admin settles a disputed term: `release=true` pays the institution,
`release=false` refunds the sponsor. The term becomes final and the grant
advances either way. **Auth:** escrow admin. Emits `term_refunded` (refund
path) and `dispute_resolved`.

### `cancel_grant(grant_id: u64) -> Result<(), Error>`
Refunds every unsettled term (`term_amount × (terms_total − next_term)`) and
closes the grant. Refused while a term is attested or disputed. For a scheduled
grant, it is also refused once the current term has unlocked, unless the
institution can no longer be paid (suspended or deactivated). In that case the
sponsor may cancel and recover everything. **Auth:** the grant's sponsor. Emits
`grant_cancelled`.

### `prune(grant_ids: Vec<u64>) -> Result<u32, Error>`
Permissionlessly removes the persistent grant records for completed or
cancelled grants, returning the number removed. Active grants and unknown ids
are skipped. Accepts at most 20 ids per call; larger batches return
`BatchTooLarge`. Per-term records and release schedules expire through their
existing storage TTL.
Pruned grant and term views are no longer available, so indexers should retain
the emitted event history. Emits `grant_pruned` once per removed grant.

### Reads
- `get_grant(grant_id) -> Result<Grant, Error>`
- `get_term(grant_id, term_index) -> Result<Term, Error>`. Unattested terms
  read as `Pending`.
- `get_terms(grant_id) -> Result<Vec<Term>, Error>`. Every term, in order, in
  one read. For a scheduled grant, each term's `release_after` is its unlock
  time.
- `get_schedule(grant_id) -> Result<Option<Vec<u64>>, Error>`. The unlock
  times, or `None` for an attestation-based grant.
- `settleable(grant_ids: Vec<u64>) -> Result<Vec<u64>, Error>`. The subset
  `sweep` would settle right now, using the same eligibility rules (max 20).
- `locked_amount(grant_id) -> Result<i128, Error>`. The amount still in escrow.
- `get_config() -> Result<Config, Error>` · `next_grant_id() -> u64`

## Events

Every state change emits a typed event (`registry_initialized`,
`escrow_initialized`, `institution_registered`, `grant_created`,
`grant_scheduled`, `term_attested`, `term_released`, `term_disputed`,
`dispute_resolved`, `term_refunded`, `grant_cancelled`, `grant_completed`,
`grant_pruned`, `institution_verified`, `institution_suspended`,
`institution_deactivated`, `cooldown_updated`, `payout_updated`, `admin_proposed`,
`admin_proposal_cancelled`, `admin_changed`). The indexer decodes these to
build the read model; field names in events are a public interface for
downstream consumers.
