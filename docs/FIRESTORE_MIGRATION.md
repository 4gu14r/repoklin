# PostgreSQL to Firestore migration and vault recovery

This guide applies when moving an existing Kripta deployment from the legacy
PostgreSQL-backed backend to the Firebase Authentication + Firestore backend.

**Do not delete the old PostgreSQL volume or remove the old deployment until the
new encrypted vault has been verified and backed up.** The migration is
intentionally client-mediated: the new server must never receive legacy
passwords, seed phrases, card data, or notes in plaintext.

## 1. Freeze and back up the legacy deployment

1. Announce a short maintenance window and stop writes to the old deployment.
2. Take a full PostgreSQL backup using the credentials and database name from
   the legacy deployment. Store it outside the Compose project directory.
3. Keep the old PostgreSQL volume and a copy of the old application image.
4. Do not run `docker compose down -v`, `docker volume prune`, or remove the
   legacy database volume during migration.

The backup is a rollback source, not something to upload to the new backend.

## 2. Export entries from a trusted legacy client

1. Start the previous, working version of Kripta against the backed-up legacy
   environment on a trusted device.
2. Sign in with the existing account and use the application's CSV export.
3. Treat the exported CSV as plaintext secret material. Save it only in a
   private local directory or encrypted removable storage; do not email it,
   upload it to a ticket, or commit it to Git.
4. Keep the export and backup until the new vault has been checked.

The new backend has no PostgreSQL/JPA compatibility layer and cannot safely
decrypt or re-encrypt legacy rows itself. This export/import path ensures that
encryption is performed on the trusted client with the user's newly generated
vault key.

## 3. Start the Firestore deployment

1. Configure the Firebase project, Google Authentication provider, Firestore,
   backend service identity, Firestore Emulator settings (for local testing),
   CORS allowlist, and App Check providers.
2. Apply the deny-by-default Firestore Rules. The backend Admin SDK bypasses
   those rules, so UID-scoped authorization in Spring Boot and least-privilege
   IAM are still required.
3. Deploy the backend and browser/mobile client versions that use the
   versioned AES-256-GCM envelope.
4. Sign in through Google/Firebase. The first trusted device creates a random
   256-bit vault key in its platform secure storage. The backend stores only a
   SHA-256 fingerprint of that key; it never receives the key itself.

Do not enable production access until the relevant client App Check providers
are registered and verified in Firebase Console.

## 4. Import and verify

1. On the same trusted device, import the CSV through Kripta's import screen.
2. Each imported entry is encrypted with AES-256-GCM before the client sends
   it to the API. The Firebase UID, schema version, and client-generated entry
   ID are authenticated as associated data.
3. Confirm the expected number of entries, open representative entries of
   each kind, check favorites and OTP fields, and confirm create/update/delete
   from a second session where appropriate.
4. Confirm that the user has a separate recovery strategy for the vault key.
   Trusted-device pairing protects against loss of one device, but it does not
   recover a vault after every trusted device is lost.
5. Only after the owner has verified the imported entries and key recovery
   strategy may the legacy environment be retired under the organization's
   retention policy.

**Important — two different file flows:**

- The legacy PostgreSQL migration still uses the previous client's CSV export.
  CSV is plaintext, not a backup format. Keep it only in a private,
  encrypted offline location, transfer it directly to the trusted migration
  device, and securely delete temporary copies after verification. The new
  client encrypts each imported entry with the current vault key before it is
  sent to the API.
- The current client also supports a local encrypted `.kripta` backup and
  restore for a vault that already uses the Firebase/Firestore encrypted
  format. The backup contains the encrypted vault records, is bound to the
  Firebase account and vault key, and can be restored only when that same
  account/key is available. It is the recommended ongoing backup for a
  migrated vault; it does not convert legacy PostgreSQL rows or replace the
  legacy CSV export/import step above.

Do not delete the PostgreSQL backup until the migration and rollback window
are complete. Once the new vault is verified, create a `.kripta` backup and
store it in a private location separate from the device.

## 5. Add another trusted device

Use the in-app **Add trusted device** action on an already trusted device.
It creates a five-minute, one-time encrypted key transfer. Sign in on the new
device with the same Google account and enter the pairing code. The backend
stores only the encrypted envelope and atomically allows one claim.

The code contains the temporary wrapping secret. Share it only with the
intended trusted device through a private channel; never paste it into a public
issue, chat room, telemetry system, or support ticket. If it expires, generate
a new code.

## Recovery and rollback limits

- A missing local key is never silently replaced when the account has encrypted
  records.
- The server rejects writes that do not match the account's registered key
  fingerprint.
- Trusted-device pairing works only while at least one device with the existing
  vault key remains available.
- If every trusted device and every encrypted recovery copy is lost, the
  ciphertext cannot be decrypted. Support cannot restore the key.
- Existing legacy plaintext rows are not automatically migrated by the new
  backend. Use the legacy-client export/import procedure above.
- Do not delete the old PostgreSQL backup until migration verification and the
  retention/rollback period are complete.
