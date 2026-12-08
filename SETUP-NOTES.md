# Setup notes for Offline 2FA Authenticator

This copy of the mobile-agent-testers template is configured for the app
`C:\Users\harsh\Desktop\Offline 2FA Authenticator`.

## GitHub
- App repo (private): https://github.com/harshkumarsono811314-boop/offline-2fa-authenticator
- Testers repo (public): https://github.com/harshkumarsono811314-boop/mobile-agent-testers

## Already configured
- `app_dir: "."`, `framework: native`
- `app_id: com.offline2fa.authenticator.debug` (debug APK has the `.debug` suffix)
- `android_build: ./gradlew assembleDebug --build-cache`
- `apk_path: app/build/outputs/apk/debug/app-universal-debug.apk`
  (the universal APK: the ABI-split `head -1` could otherwise pick an ARM APK
  for an x86_64 emulator)
- `ios_personas: none` (the app is Android only), `block_hosts: ""` (fully offline app)
- Android personas: ravi (Hindi), grace (200% text), anna (small phone),
  malik (dark mode), mehmet (odd input), olga (settings labels)
- `AGENT_BRIEF.md` describes the app's setup, add-account, FLAG_SECURE and
  fake-secret rules.

## Still to do (Sourav's terminal)
1. Run the setup (creates the results key pair, sets `ARTIFACT_PASSPHRASE`
   and asks for the Claude token/API key - type it in the terminal, never in chat):
   ```
   cd "C:\Users\harsh\Desktop\Sourav\mobile-agent-testers"
   .\setup.ps1
   ```
2. The app repo is private, so give the workflow read access to it:
   create a fine-grained PAT for `offline-2fa-authenticator` with
   "Contents: Read-only", then:
   ```
   gh secret set SOURCE_REPO_TOKEN
   ```
   (paste the PAT at the hidden prompt)
3. Run the testers on the app repo:
   ```
   gh workflow run agent-testers.yml -f source_repo=harshkumarsono811314-boop/offline-2fa-authenticator
   ```
4. Collect + decrypt the results:
   ```
   bash scripts/collect.sh <run id>
   ```
