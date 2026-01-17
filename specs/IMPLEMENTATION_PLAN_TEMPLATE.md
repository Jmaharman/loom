<!--
 Copyright (c) 2025 Geoffrey Huntley <ghuntley@ghuntley.com>. All rights reserved.
 SPDX-License-Identifier: Proprietary
-->

# [Feature Name] Implementation Plan

Implementation checklist for [`specs/[feature]-system.md`](./[feature]-system.md). Each item cites the relevant specification section.

---

## Phase 1: Core Types (`loom-[feature]-core`)

**Reference:** [[feature]-system.md §3](./[feature]-system.md#3-core-entities)

- [ ] Create `crates/loom-[feature]-core/Cargo.toml`
  - Dependencies: `chrono`, `serde`, `serde_json`, `thiserror`, `uuid`
  - See [[feature]-system.md §11](./[feature]-system.md#11-dependencies)

- [ ] Create `crates/loom-[feature]-core/src/lib.rs`
  - Re-export all types

- [ ] Create `crates/loom-[feature]-core/src/types.rs`
  - Core structs and enums
  - See [[feature]-system.md §3.1](./[feature]-system.md#31-entity-name)

- [ ] Create `crates/loom-[feature]-core/src/error.rs`
  - Error types using `thiserror`
  - See [[feature]-system.md §7](./[feature]-system.md#7-error-handling)

- [ ] Add to workspace `Cargo.toml`

- [ ] Run `cargo2nix-update` to regenerate `Cargo.nix`

**Tests:** [ ] unit tests, [ ] property tests

---

## Phase 2: Database Schema

**Reference:** [[feature]-system.md §6](./[feature]-system.md#6-database-schema)

- [ ] Create migration `crates/loom-server/migrations/NNN_[feature].sql`
  - Tables as specified
  - All indexes
  - Foreign key constraints

- [ ] Run `cargo2nix-update` after adding migration (per CLAUDE.md)

- [ ] Verify migration runs on fresh database

---

## Phase 3: Repository Layer (`loom-server-[feature]`)

**Reference:** [[feature]-system.md §3](./[feature]-system.md#3-core-entities)

- [ ] Create `crates/loom-server-[feature]/Cargo.toml`
  - Dependencies: `loom-[feature]-core`, `sqlx`, `tracing`

- [ ] Create `crates/loom-server-[feature]/src/lib.rs`
  - Re-export repository and routes

- [ ] Create `crates/loom-server-[feature]/src/repository.rs`
  - `[Feature]Repository` struct
  - CRUD operations: `create`, `get`, `list`, `update`, `delete`
  - Use `#[instrument]` for tracing

- [ ] Add to workspace `Cargo.toml`

**Tests:** [ ] repository unit tests with test database

---

## Phase 4: API Handlers

**Reference:** [[feature]-system.md §5](./[feature]-system.md#5-api-endpoints)

- [ ] Create `crates/loom-server-[feature]/src/routes.rs`
  - Define `router()` function returning `AuthedRouter`

- [ ] Create `crates/loom-server-[feature]/src/handlers/mod.rs`
  - Re-export all handlers

- [ ] Create individual handler files:
  - [ ] `handlers/create.rs` - POST endpoint
  - [ ] `handlers/get.rs` - GET single item
  - [ ] `handlers/list.rs` - GET list with pagination
  - [ ] `handlers/update.rs` - PATCH endpoint
  - [ ] `handlers/delete.rs` - DELETE endpoint

**Tests:** [ ] handler integration tests

---

## Phase 5: Server Integration

**Reference:** [[feature]-system.md §5](./[feature]-system.md#5-api-endpoints)

- [ ] Add `loom-server-[feature]` dependency to `crates/loom-server/Cargo.toml`

- [ ] Mount routes in `crates/loom-server/src/routes/mod.rs`
  - Add `.nest("/api/[feature]", loom_server_[feature]::router())`

- [ ] Add configuration to `crates/loom-server/src/config.rs`
  - Environment variables per [[feature]-system.md §8](./[feature]-system.md#8-configuration)

- [ ] Update `crates/loom-server/src/app_state.rs` if needed

---

## Phase 6: Authorization

**Reference:** [[feature]-system.md §9](./[feature]-system.md#9-security-considerations)

- [ ] Define ABAC policies in `crates/loom-auth/src/abac/`
  - Resource type: `[Feature]`
  - Actions: `Create`, `Read`, `Update`, `Delete`

- [ ] Add authorization tests in `crates/loom-server/tests/authz_[feature]_tests.rs`
  - Test each role's permissions
  - Test cross-org isolation

---

## Phase 7: Audit Logging

**Reference:** [[feature]-system.md §9](./[feature]-system.md#9-security-considerations)

- [ ] Add audit event types in `crates/loom-server-audit/src/events.rs`
  - `[Feature]Created`
  - `[Feature]Updated`
  - `[Feature]Deleted`

- [ ] Emit audit events from handlers

---

## Phase 8: Client SDK (`loom-[feature]`) [Optional]

**Reference:** [[feature]-system.md §2](./[feature]-system.md#2-architecture)

- [ ] Create `crates/loom-[feature]/Cargo.toml`
  - Dependencies: `loom-[feature]-core`, `loom-http`, `reqwest`

- [ ] Create `crates/loom-[feature]/src/lib.rs`

- [ ] Create `crates/loom-[feature]/src/client.rs`
  - `[Feature]Client` struct
  - Methods matching API endpoints

- [ ] Add to workspace `Cargo.toml`

**Tests:** [ ] client unit tests with mock server

---

## Phase 9: Documentation

- [ ] Add rustdoc to all public types
  - Module-level docs with examples
  - Struct/enum docs with field descriptions

- [ ] Update `specs/README.md`
  - Add entry to appropriate category table
  - Link spec to crate paths

- [ ] Update spec status to `Implemented`
  - Change `**Status:** Draft` to `**Status:** Implemented`

---

## Files to Modify

| File | Change |
|------|--------|
| `Cargo.toml` (workspace) | Add new crates to members |
| `crates/loom-server/Cargo.toml` | Add `loom-server-[feature]` dependency |
| `crates/loom-server/src/routes/mod.rs` | Mount `/api/[feature]/*` routes |
| `crates/loom-server/src/config.rs` | Add `LOOM_[FEATURE]_*` env vars |
| `specs/README.md` | Add spec to index |
| `Cargo.nix` | Regenerate via `cargo2nix-update` |

---

## Verification Checklist

After implementation:

- [ ] `cargo build --workspace` succeeds
- [ ] `cargo test --workspace` passes
- [ ] `cargo clippy --workspace -- -D warnings` clean
- [ ] `cargo fmt --all` applied
- [ ] `cargo2nix-update` run if Cargo.lock changed
- [ ] Migration runs on fresh database
- [ ] API endpoints return expected responses
- [ ] Authorization tests pass
- [ ] Audit events are logged correctly
