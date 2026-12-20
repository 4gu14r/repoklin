# Kripta Security Specification

## 1. Chosen data-access architecture

- Google through Firebase Authentication is the only account login.
- The Kotlin Multiplatform client sends Firebase ID tokens to the Spring Boot API.
- Spring Boot verifies every ID token with Firebase Admin SDK and derives the owner from the verified Firebase UID.
- The backend is the only runtime allowed to access Cloud Firestore. It uses a dedicated service identity with least-privilege IAM.
- Vault documents are stored at `users/{firebaseUid}/vaultEntries/{clientGeneratedEntryId}`.
- The client encrypts all sensitive fields with AES-256-GCM before network transmission.
- The backend stores only a versioned opaque envelope and generic outer metadata. It must never decrypt vault secrets.
- A per-UID immutable SHA-256 fingerprint of the random vault data key is stored at `users/{uid}/vaultMetadata/current`; the raw key is never sent to the backend.
- Create/update/delete verify the registered key fingerprint inside the same Firestore transaction as the record mutation.
- Trusted-device transfer envelopes expire after five minutes and can be atomically claimed once.

**Important:** Firestore Admin SDK bypasses Firestore Security Rules. Rules do not replace authorization in the Spring API. Every API read, update, and delete must scope its Firestore reference to the UID extracted from the verified token. Never trust a UID, email, owner ID, or role supplied by the client.

## 2. Firestore Security Rules

The current product architecture does not permit direct client access to Firestore. The rules therefore deny all client SDK reads and writes. The Spring service accesses Firestore through IAM using the Admin/server client.

Deploy the deny-by-default rules in `firestore.rules`:

```sh
firebase deploy --only firestore:rules
```

## 3. API security invariants

1. Protected API calls require a valid, non-expired Firebase ID token from the configured Firebase project.
2. The token must represent a Google sign-in and satisfy the verified-email policy.
3. The Firebase UID in the verified token is the only source of record ownership.
4. Every list operation reads only `users/{uid}/vaultEntries`.
5. Every update/delete addresses `users/{uid}/vaultEntries/{entryId}`; never query globally by document ID.
6. Missing and foreign-owned documents return the same not-found response.
7. Production CORS uses an explicit origin allowlist; wildcard origins are prohibited.
8. Firebase App Check is required for protected API calls after platform attestation is configured. Local emulator/debug mode must be explicit and must never silently become the production default.
9. Logs, crash reports, analytics, and error messages must not contain Firebase ID tokens, App Check tokens, plaintext secrets, ciphertext payloads, seed phrases, or passwords.
10. Request bodies enforce strict field validation and payload size limits.

## 4. Vault document invariants

Each document contains only:
- a 128-bit client-generated document ID authenticated as AES-GCM associated data;
- a SHA-256 fingerprint of the registered random vault key;
- generic non-secret outer kind/title/favorite fields;
- the versioned authenticated-encryption algorithm identifier;
- a fresh 96-bit nonce and encrypted payload with authentication tag;
- schema version and server timestamps.

No plaintext secret field is accepted or stored. The frontend must use authenticated encryption before any network request. Key custody is platform-protected and a one-time encrypted trusted-device pairing flow is available. If all trusted devices are lost, the vault is not currently recoverable; the app must never generate a replacement key for existing ciphertext. Legacy JSON payloads are not encrypted and must never be silently treated as ciphertext; migration must be explicit and user-safe. The current CSV export is plaintext; first-party encrypted backup/export is not yet implemented.

## 5. Adversarial tests required before release

1. Anonymous API request is rejected.
2. Missing, expired, revoked, wrong-project, malformed, or invalid-signature ID token is rejected.
3. A non-Google provider or account failing the verified-email policy is rejected.
4. A request body containing another user's UID cannot change ownership.
5. User B cannot list user A's documents.
6. User B cannot read, update, or delete user A's known document ID.
7. Missing and foreign-owned IDs do not reveal whether another user's record exists.
8. Missing/invalid App Check token is rejected on protected endpoints.
9. A record write/delete with a stale key fingerprint is rejected atomically.
10. Device-key transfers are UID-scoped, expire after five minutes, and can be claimed only once.
11. Concurrent first-device initialization cannot silently replace the first key fingerprint.
12. Unapproved browser origins fail CORS.
13. Oversized payloads and invalid field values are rejected.
14. Logs contain no sensitive values.
15. Firestore direct client SDK read/write attempts are denied by rules.

## 6. Release gate

Kripta is not production-ready until end-to-end encryption, secure device key storage/recovery, trusted-device enrollment, platform authentication, Firestore/Auth Emulator integration tests, App Check provider validation on real registered apps, cross-user authorization tests, rate limiting, log redaction, pagination, and a first-party encrypted backup/export or reviewed recovery process all pass. Desktop currently relies on a registered App Check debug token and is not production-ready while server-side App Check enforcement is enabled. A successful compile alone is insufficient.
