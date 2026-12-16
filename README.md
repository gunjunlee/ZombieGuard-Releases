# ZombieGuard

[앱 다운로드 · Downloads](https://github.com/gunjunlee/ZombieGuard-Releases/releases)

Steam 창작마당의 ZombieGuard 설명 첫 줄에서 버전을 확인하고 같은 버전의 **Assets**에서 운영체제와 CPU에 맞는 `ZombieGuard-…zip`을 받으세요. 릴리스가 비어 있으면 아직 공개된 앱이 없습니다. GitHub의 **Source code**에는 실행 파일이 없습니다.

1. Steam에서 구독한 뒤 다운로드가 끝날 때까지 기다리세요.
2. ZIP과 함께 제공되는 `.sha256`과 파일의 SHA-256을 비교하세요. 일치하면 게임 폴더 밖에 압축을 푸세요.
3. 앱의 **고급 옵션**에서 **창작마당 일치**를 확인하고 **Steam 연결**을 선택하세요.

### 처음 실행할 때

공식 배포처와 ZIP의 SHA-256을 확인한 경우에만 아래 단계를 진행하세요. ZIP이 있는 폴더에서 터미널이나 PowerShell을 열고 아래 명령의 `파일명.zip`을 실제 이름으로 바꾸세요. 결과가 해당 버전의 `.sha256`에 적힌 값과 같아야 합니다. 테스트용 ZIP은 제작자가 전달한 값과 비교하세요.

- **Windows**에서 PowerShell에 `Get-FileHash ".\파일명.zip" -Algorithm SHA256`을 입력하세요. ZIP을 우클릭해 **모두 압축 풀기**를 선택하고, 풀린 폴더에서 **ZombieGuard.exe**를 두 번 클릭하세요. SmartScreen의 ‘Windows의 PC 보호’ 화면에서 인식할 수 없는 앱이라고만 나오면 파일 이름을 확인한 뒤 **추가 정보 → 실행**을 선택할 수 있습니다.
- **Mac**에서 터미널에 `shasum -a 256 "파일명.zip"`을 입력하세요. ZIP을 풀고 **ZombieGuard.app**을 **응용 프로그램**으로 옮겨 두 번 클릭하세요.
  - 개발자를 확인할 수 없다는 경고만 뜨고 앱을 신뢰한다면 **시스템 설정 → 개인정보 보호 및 보안**에서 ZombieGuard에 대한 **그래도 열기** 버튼이 표시될 때만 선택하세요. 요청 시 인증하고 **열기**를 누르세요.
  - **앱이 손상되었다는 경고가 뜨거나 버튼이 없으면 중단하세요.** 제작자에게 경고 문구와 앱 버전을 알려 주세요. 앱 서명 오류는 이 버튼으로 고칠 수 없습니다. [Apple 안내](https://support.apple.com/ko-kr/102445)
- **Linux**에서 `sha256sum "파일명.zip"`으로 확인하세요. 압축을 푼 폴더에서 터미널을 열고 `./ZombieGuard`를 실행하세요. 압축을 풀 때 실행 권한이 사라졌다면 `chmod +x ZombieGuard szb-probe szb-scan`을 먼저 실행하세요.

**해시가 다르거나 손상·악성코드 경고가 나오면 실행하지 마세요.** 실행 버튼이 없어도 운영체제의 보호 기능을 끄지 마세요. 앱 실행 경고와 런처의 ‘서명 없는 Java 모드 허용’은 별개입니다. 앱을 열기 위해 이 옵션을 켤 필요는 없습니다.

## English

Match the version on the first line of the ZombieGuard Steam Workshop description to a release above. Under **Assets**, download the ZombieGuard ZIP for your system and CPU. An empty release list means the app is not available yet. GitHub's **Source code** archives contain no app.

Subscribe and wait for Steam to finish. Check the ZIP against its companion `.sha256` file, then extract outside the game folder. Open **Advanced**, confirm **Workshop match** and choose **Connect Steam**.

### First launch

Continue only if you trust the source and have checked the ZIP's SHA-256. Open a terminal or PowerShell in the download folder. Replace `filename.zip` with the actual name and compare the output with the matching `.sha256` file or the checksum supplied by the tester distributing the build.

- **Windows** · Run `Get-FileHash ".\filename.zip" -Algorithm SHA256` in PowerShell. Right-click the ZIP, choose **Extract All** and double-click **ZombieGuard.exe** in the extracted folder. If SmartScreen only warns about an unrecognized app, select **More info**, check the filename and choose **Run anyway**.
- **Mac** · Run `shasum -a 256 "filename.zip"`. Extract the ZIP, move **ZombieGuard.app** to **Applications** and double-click it.
  - If the only warning is an unidentified developer and you trust the app, go to **System Settings → Privacy & Security**. Choose **Open Anyway** only if it appears for ZombieGuard. Authenticate if asked and click **Open**.
  - **Stop if macOS reports damage or the button is missing.** Send the developer the exact warning and app version. This button cannot repair a broken app signature. [Apple guidance](https://support.apple.com/en-us/102445)
- **Linux** · Run `sha256sum "filename.zip"`. In the extracted folder run `./ZombieGuard`. If extraction lost execute permissions, first run `chmod +x ZombieGuard szb-probe szb-scan`.

**Stop if the checksum differs or the system reports damage or malware.** Leave system protections enabled if no exception is available. Opening the app does not require enabling unsigned Java mods.

Based on ZombieBuddy by Andrey “Zed” Zaikin and contributors (MIT). See the included license and credits.
