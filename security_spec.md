# Security Specification & Dirty Dozen TDD Payloads

## 1. Data Invariants
1. Every `/vaultUsers/{userId}` document can only be read, created, updated, or deleted by the verified authenticated user whose `request.auth.uid == userId` and `ownerId == request.auth.uid`.
2. Every `/vaultUsers/{userId}/items/{itemId}` document requires an existing parent `/vaultUsers/{userId}` document, `request.auth.uid == userId`, `ownerId == request.auth.uid`, and `request.auth.token.email_verified == true`.
3. `ownerId` and `createdAt` are strictly immutable after creation, and all `createdAt` / `updatedAt` timestamps must equal `request.time`.
4. All string fields enforce explicit `.size()` bounds; `kind` is restricted to `['credential', 'crypto', 'payment', 'identity', 'note']`.
5. No unauthenticated or cross-user `list` queries are permitted (`allow list` checks `isOwner(userId)` and `resource.data.ownerId == request.auth.uid`).

## 2. The "Dirty Dozen" Adversarial Payloads (Must Return PERMISSION_DENIED)
1. **Unauthenticated read**: Anonymous client reading `/vaultUsers/userA/items/item1`.
2. **Unverified email write**: Authenticated user with `email_verified: false` creating `/vaultUsers/userA`.
3. **Cross-user vault creation**: User B creating `/vaultUsers/userA` with `ownerId: "userB"`.
4. **Identity spoofing**: User A creating `/vaultUsers/userA/items/item1` with `ownerId: "userB"`.
5. **Shadow field injection on create**: User A creating `/vaultUsers/userA/items/item1` with extra field `isAdmin: true`.
6. **Shadow field injection on update**: User A updating `/vaultUsers/userA/items/item1` with extra field `role: "superuser"`.
7. **Orphan item write**: User A creating `/vaultUsers/userA/items/item1` when `/vaultUsers/userA` does not exist.
8. **ID poisoning**: User A creating `/vaultUsers/userA/items/bad$id..slash` or >128 char document ID.
9. **Resource exhaustion / oversized payload**: User A writing `encryptedPayload` > 16,000 chars or `title` > 160 chars.
10. **Client-forged timestamp**: User A creating an item with `createdAt` set to a past client `Timestamp` instead of `request.time`.
11. **Immutable field tampering**: User A updating `ownerId` or `createdAt` on an existing item.
12. **Cross-user list scraping**: User B running a `list` query on `/vaultUsers/userA/items`.
