# dexContainer 배포 저장소

빌드 산출물(APK)과 업데이트 manifest 만 올라간다. 소스는 private 저장소에 있다.

- `releases/latest/download/update.json` — versionCode, sha256, 파일명
- `releases/latest/download/dexcontainer.apk` — 서명된 APK

기기에서 갱신: `am broadcast -n com.devdaehee.dexcontainer/.ControlReceiver -a com.devdaehee.dexcontainer.CONTROL --es action update`
