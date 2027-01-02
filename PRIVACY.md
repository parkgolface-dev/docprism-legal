# DocPrism 개인정보처리방침 (Privacy Policy)

시행일: 2027-01-02 (이전 판: 2026-12-10)

## 요약

**DocPrism 은 개인정보를 수집하지 않습니다.**

## 상세

- **문서 처리**: 열람하는 모든 파일(HWP, PDF, DOCX, 사진, 영상, 3D 모델 등)은 **기기 안에서만** 처리됩니다. 파일 내용, 파일 이름, 사용 기록 등 어떤 정보도 외부로 전송되지 않습니다.
- **네트워크 사용**: 앱이 네트워크를 쓰는 경우는 **업데이트 확인**과 **언어팩 내려받기**뿐입니다.
  - **업데이트 소식 확인**: 새 버전의 바뀐 내용을 알려 드리기 위해, 공개된 소식 파일 하나(GitHub 에 올려 둔 `changelog.json`)를 앱을 켤 때와 몇 시간에 한 번 내려받습니다. 이때 기기 정보·식별자·사용 기록은 보내지 않습니다. 푸시 알림 서비스(FCM 등)는 쓰지 않습니다.
  - **앱 업데이트**: 새 버전 내려받기와 설치는 Google Play 가 처리합니다.
  - **언어팩 내려받기**: 사진·스캔 글자 인식 자료를 Tesseract 공식 저장소(GitHub)에서 내려받습니다. 휴대폰 언어의 자료가 앱에 들어 있지 않으면 처음 한 번 자동으로 받고, 다른 언어는 사용자가 고를 때만 받습니다. 읽어 주는 음성은 휴대폰의 음성 엔진(예: Google 음성 서비스)이 내려받아 보관합니다. 이때 문서·사진 내용은 보내지 않습니다.
- **소리 내어 읽기**: 기기에 저장된 음성만 골라 휴대폰의 음성 엔진으로 읽습니다. 앱은 네트워크 음성을 쓰지 않습니다.
- **알림**: 새 버전이 나오면 휴대폰 알림으로 알려 드립니다. 알림은 기기 안에서 만들어지며, 알림 권한을 허용하지 않아도 앱의 모든 기능을 쓸 수 있습니다.
- **광고·분석·추적**: 광고 SDK, 분석(Analytics) SDK, 크래시 리포팅 등 제3자 추적 도구를 일절 포함하지 않습니다.
- **계정**: 회원가입·로그인이 없습니다.

## 앱 권한

| 권한 | 용도 |
|---|---|
| 인터넷(INTERNET) | 업데이트 소식 확인과 언어팩 내려받기에만 사용 |
| 알림(POST_NOTIFICATIONS, **선택**) | 새 버전 알림 표시 |
| 앱 설치 요청(REQUEST_INSTALL_PACKAGES) | Play 스토어판에서는 쓰지 않습니다(예전 직접 배포판의 업데이트 설치용) |
| 모든 파일 접근(MANAGE_EXTERNAL_STORAGE, **선택**) | 내장 탐색기로 기기 전체 폴더를 탐색할 때만 사용. 읽기 전용으로만 사용하며, 파일 내용·목록을 외부로 보내지 않음. 미허용 시 아래 SAF 방식으로 동작 |
| 폴더 접근(SAF, 사용자가 직접 지정) | 사용자가 선택한 폴더만 읽기 접근 |

## 문의

- 이메일: blue2fly.kr@gmail.com

---

# Privacy Policy (English)

Effective date: 2027-01-02 (previous version: 2026-12-10)

**DocPrism collects no personal data.** All files are processed entirely on-device; nothing about your files or usage is transmitted. Network access is used only for the update check and language packs. For updates, the app downloads one public file (`changelog.json`, hosted on GitHub) when it starts and once every few hours, so it can tell you what changed in a new version. This request sends no device identifiers or usage data, and no push service (such as FCM) is used. Downloading and installing new versions is handled by Google Play. Text recognition data is downloaded from the official Tesseract repository on GitHub: once automatically for your phone's language if it is not already included, and otherwise only for languages you choose. Read-aloud voices are downloaded and stored by your phone's speech engine, and the app uses only voices stored on the device. Your documents and photos are never sent. New-version notifications are created on the device; the notification permission is optional. The app contains no ads, analytics, or third-party tracking SDKs, and has no accounts. Storage access is limited to folders the user picks via Android's Storage Access Framework, or, if the user grants it, read-only all-files access for the built-in file explorer.

Contact: blue2fly.kr@gmail.com
