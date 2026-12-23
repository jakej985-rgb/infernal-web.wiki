# Development Setup

Requires Flutter 3.47.3 (the version pinned in CI and `build-vercel.sh`), Deno 2.x for the alert tests, and Node for the Supabase checks.

```bash
cd app
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter analyze
flutter test
flutter run -d chrome \
  --dart-define=SUPABASE_URL=https://your-project.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=your-publishable-key
```

Other checks:
```bash
deno test --no-lock supabase/functions/report-crash/alerts_test.ts
npm run test:supabase:local
bash build-vercel.sh   # needs SUPABASE_URL and SUPABASE_PUBLISHABLE_KEY set
```

Use only the publishable or anon Supabase key in the app and in Vercel. Never use the service role or secret key.
