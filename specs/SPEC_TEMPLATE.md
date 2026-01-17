<!--
 Copyright (c) 2025 Geoffrey Huntley <ghuntley@ghuntley.com>. All rights reserved.
 SPDX-License-Identifier: Proprietary
-->

# [Feature Name] System Specification

**Status:** Draft\
**Version:** 1.0\
**Last Updated:** YYYY-MM-DD

---

## 1. Overview

### Purpose

[1-2 paragraphs describing what this system does and why it exists.]

### Goals

- **[Goal 1]**: Brief description
- **[Goal 2]**: Brief description
- **[Goal 3]**: Brief description

### Non-Goals

- [Explicitly out of scope item 1]
- [Explicitly out of scope item 2]
- [Deferred to future version items]

---

## 2. Architecture

### Crate Structure

```
crates/
├── loom-[feature]-core/           # Shared types (if needed)
│   ├── src/
│   │   ├── lib.rs
│   │   ├── types.rs               # Core types
│   │   └── error.rs               # Error types
│   └── Cargo.toml
├── loom-[feature]/                # Client SDK (if needed)
│   ├── src/
│   │   ├── lib.rs
│   │   └── client.rs
│   └── Cargo.toml
├── loom-server-[feature]/         # Server-side implementation
│   ├── src/
│   │   ├── lib.rs
│   │   ├── routes.rs              # Axum routes
│   │   ├── handlers/
│   │   │   ├── mod.rs
│   │   │   └── [handler].rs
│   │   └── repository.rs          # Database repository
│   └── Cargo.toml
```

### System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        [Component]                           │
│                                                              │
│  ┌────────────────┐     ┌────────────────┐                  │
│  │   [Module A]   │────▶│   [Module B]   │                  │
│  └────────────────┘     └────────────────┘                  │
│           │                      │                           │
│           ▼                      ▼                           │
│  ┌────────────────────────────────────────┐                 │
│  │              [Database/Store]           │                 │
│  └────────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Core Entities

### 3.1 [Entity Name]

```rust
pub struct EntityName {
    /// Unique identifier
    pub id: EntityId,
    /// Organization scope
    pub org_id: OrgId,
    /// Human-readable name
    pub name: String,
    /// Creation timestamp
    pub created_at: DateTime<Utc>,
    /// Last update timestamp
    pub updated_at: DateTime<Utc>,
}
```

### 3.2 [Another Entity]

```rust
pub struct AnotherEntity {
    // ...
}
```

---

## 4. Operations

### 4.1 [Operation Name]

**Description:** What this operation does.

**Request:**
```rust
pub struct OperationRequest {
    pub field: Type,
}
```

**Response:**
```rust
pub struct OperationResponse {
    pub field: Type,
}
```

**Flow:**
1. Step one
2. Step two
3. Step three

---

## 5. API Endpoints

### Public Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| `GET` | `/api/[feature]` | List items | Bearer |
| `POST` | `/api/[feature]` | Create item | Bearer |
| `GET` | `/api/[feature]/{id}` | Get item | Bearer |
| `PATCH` | `/api/[feature]/{id}` | Update item | Bearer |
| `DELETE` | `/api/[feature]/{id}` | Delete item | Bearer |

### Admin Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| `GET` | `/api/admin/[feature]` | Admin list | system_admin |

---

## 6. Database Schema

```sql
-- [Feature] tables
CREATE TABLE [feature]_items (
    id TEXT PRIMARY KEY,
    org_id TEXT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX idx_[feature]_items_org ON [feature]_items(org_id);
```

---

## 7. Error Handling

```rust
#[derive(Debug, thiserror::Error)]
pub enum [Feature]Error {
    #[error("Item not found: {0}")]
    NotFound(String),

    #[error("Permission denied")]
    PermissionDenied,

    #[error("Validation error: {0}")]
    Validation(String),

    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),
}
```

---

## 8. Configuration

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `LOOM_[FEATURE]_ENABLED` | `true` | Enable/disable feature |
| `LOOM_[FEATURE]_SETTING` | `value` | Description of setting |

---

## 9. Security Considerations

- **Authentication**: [How auth works for this feature]
- **Authorization**: [ABAC policies, role requirements]
- **Data Protection**: [Encryption, PII handling]
- **Audit Logging**: [What events are logged]

---

## 10. Testing Strategy

- **Unit Tests**: Test individual functions and types
- **Property Tests**: Use `proptest` for invariant testing
- **Integration Tests**: Test API endpoints with test database
- **Authorization Tests**: Verify ABAC policies in `tests/authz_*_tests.rs`

---

## 11. Dependencies

### Rust Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| `chrono` | 0.4 | Timestamps |
| `serde` | 1.0 | Serialization |
| `thiserror` | 1.0 | Error handling |
| `uuid` | 1.0 | ID generation |

---

## 12. Migration Path

### From Current State

1. [Step to migrate from existing implementation]
2. [Backward compatibility considerations]

### Future Considerations

- [Planned enhancements for v2]
- [Deferred features]

---

## 13. References

- [Related spec](./related-spec.md)
- [External documentation](https://example.com/docs)
