# Ofnis Android tests (GitHub Action)

Runs Android instrumentation (Espresso / UI Automator) tests on [Ofnis](https://ofnis.com) devices, with Firebase Test Lab-style sharding, flaky-test retries and a merged JUnit report.

```yaml
- run: ./gradlew assembleDebug assembleDebugAndroidTest
- uses: ofinisai/android-test-action@v1
  with:
    api-key: ${{ secrets.OFNIS_API_KEY }}
    app: app/build/outputs/apk/debug/app-debug.apk
    test: app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
    shards: 4
    flaky-test-attempts: 2
- uses: actions/upload-artifact@v7
  if: always()
  with:
    name: ofnis-results
    path: ofnis-results
```

Other options: `type: game-loop` (with `scenario-numbers`) or `type: robo` (with `robo-directives`), `device-versions: "30,34"` for an Android 11 + 14 matrix, `use-orchestrator: true`, and `smart-shards: 4` to balance shards by earlier test times.

The step fails when tests fail (exit code 10, as with `gcloud firebase test android run`). Local APK paths are uploaded to Ofnis and deleted after 24 hours.

Without the Action, two lines do the same:

```yaml
- run: curl -fsSL https://ofnis.com/install.sh | sh
- run: ofnis test android run --app app-debug.apk --test app-debug-androidTest.apk --num-uniform-shards 4
  env:
    OFNIS_API_KEY: ${{ secrets.OFNIS_API_KEY }}
```

The action installs the `ofnis` CLI from https://ofnis.com/install.sh (checksums verified). Docs: https://ofnis.com/firebase-test-lab-alternative/
