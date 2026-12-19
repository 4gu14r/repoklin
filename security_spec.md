# Kripta Security Specification

## 1. Chosen data-access architecture

- Google through Firebase Authentication is the only account login.
- The Kotlin Multiplatform client sends Firebase ID tokens to the Spring Boot API.
- Spring Boot verifies every ID token with Firebase Admin SDK and derives the owner from the verified Firebase UID.
- The backend is the only runtime allowed to access Cloud Firestore. It uses a dedicated service identity with least-privilege IAM.
- Vault documents are stored at `users/{firebaseUid}/vaultEntries/{entryId}`.
- The backend stores opaque client-encrypted payloads only. It must never decrypt vault secrets.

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
- a server-generated document ID;
- a permitted non-secret kind/title/favorite field;
- a versioned authenticated-encryption algorithm identifier;
- an encrypted payload;
- a fresh nonce/IV for the encryption operation;
- schema version and server timestamps.

No plaintext secret field is accepted or stored. The frontend must use authenticated encryption before any network request. Legacy JSON payloads are not encrypted and must never be silently treated as ciphertext; migration must be explicit and user-safe.

## 5. Adversarial tests required before release

1. Anonymous API request is rejected.
2. Missing, expired, revoked, wrong-project, malformed, or invalid-signature ID token is rejected.
3. A non-Google provider or account failing the verified-email policy is rejected.
4. A request body containing another user's UID cannot change ownership.
5. User B cannot list user A's documents.
6. User B cannot read, update, or delete user A's known document ID.
7. Missing and foreign-owned IDs do not reveal whether another user's record exists.
8. Missing/invalid App Check token is rejected when enforcement is enabled.
9. Unapproved browser origins fail CORS.
10. Oversized payloads and invalid field values are rejected.
11. Logs contain no sensitive values.
12. Firestore direct client SDK read/write attempts are denied by rules.

## 6. Release gate

Kripta is not production-ready until end-to-end encryption, secure device key storage/recovery, trusted-device enrollment, platform authentication, Firestore integration tests, App Check, and cross-user authorization tests all pass. A successful compile alone is insufficient.
