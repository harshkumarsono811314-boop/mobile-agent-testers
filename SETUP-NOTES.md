# Setup notes for Offline 2FA Authenticator

This copy of the mobile-agent-testers template is configured for the app
`C:\Users\harsh\Desktop\Offline 2FA Authenticator`.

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

## Still to do (needs Sourav's terminal)
1. `gh auth login` (GitHub CLI is installed but not authenticated).
2. Create a public GitHub repo for this testers repo and push it.
3. Run `.\setup.ps1` from this folder: it creates the results key pair,
   sets the secrets and asks for the Claude token/API key (type it in the
   terminal, never in chat).
4. Point the workflow at the app repo (once it is on GitHub):
   ```
   gh workflow run agent-testers.yml -f source_repo=<owner>/<app-repo>
   ```
5. Collect + decrypt the results:
   ```
   bash scripts/collect.sh <run id>
   ```
