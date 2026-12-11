# 앱블락 개인정보처리방침 / App Block Privacy Policy

시행일 / Effective date: 2026-12-11

---

## 한국어

### 1. 수집하는 개인정보
앱블락(이하 "앱")은 회원가입이 없으며, 개발자는 사용자의 개인정보를 수집하거나 개발자의 서버로 전송하지 않습니다.

### 2. 기기 안에서만 처리되는 정보
- **블락 목록**: 사용자가 선택한 앱의 패키지명과 표시 이름.
- **집중모드 허용 목록**: 집중모드 중에도 사용하도록 사용자가 선택한 앱의 패키지명과 표시 이름.
- **집중모드 상태**: 집중모드가 켜져 있는지 여부와 종료 대기 진행 상황.
- **접근성 동의 여부**: 사용자가 앱 내 안내에 동의했는지 여부.

위 정보는 모두 앱 전용 저장공간에만 저장되며, 백업 및 기기 이전 대상에서 제외됩니다.

### 3. 접근성 서비스(AccessibilityService API) 사용
- **목적**: 사용자가 블락 목록에 추가한 앱, 또는 집중모드 중 허용 목록에 없는 앱이 열렸을 때 이를 감지하여 차단 화면을 표시하기 위함입니다.
- **접근하는 정보**: 화면에 새로 열린 앱의 패키지명만 확인합니다. 이 정보는 기기 안에서 블락 목록·허용 목록과 비교한 직후 폐기되며, 저장·기록·전송되지 않고 광고에 사용되지 않습니다.
- **접근하지 않는 정보**: 화면에 표시된 내용, 사용자가 입력하는 내용(비밀번호 포함) 등은 읽지 않습니다. 다른 앱을 대신 조작하지 않습니다.
- 접근성 서비스는 앱 내 안내를 확인하고 동의한 경우에만 동작하며, 기기 설정 > 접근성에서 언제든 중지할 수 있습니다.

### 4. 제3자 제공
접근성 서비스로 확인한 정보, 블락 목록, 허용 목록은 제3자에게 제공하지 않습니다.

### 5. 광고
앱은 첫 화면 하단에 Google AdMob 배너 광고를 표시합니다. 이 과정에서 Google은 광고 ID, 기기 정보, IP 주소, 광고 조회·클릭 기록 등 광고 제공에 필요한 정보를 수집·처리할 수 있습니다. 자세한 내용은 [Google 개인정보처리방침](https://policies.google.com/privacy)을 참고하세요. 기기 설정 > Google > 광고에서 광고 ID를 재설정하거나 삭제할 수 있습니다.

접근성 서비스로 확인한 정보, 블락 목록, 허용 목록은 광고에 사용되지 않으며 Google에 제공되지 않습니다.

### 6. 정보 삭제
앱을 삭제하면 기기에 저장된 모든 정보가 함께 삭제됩니다.

### 7. 문의
0songha0@naver.com

---

## English

### 1. Information we collect
App Block ("the app") has no account sign-up. The developer does not collect your personal information or send it to the developer's servers.

### 2. Information processed only on your device
- **Block list**: package names and display names of the apps you choose to block.
- **Focus mode allow list**: package names and display names of the apps you choose to keep available during Focus mode.
- **Focus mode state**: whether Focus mode is on, and the progress of a pending request to end it.
- **Accessibility consent**: whether you agreed to the in-app disclosure.

All of the above is stored only in the app's private storage and excluded from backups and device transfers.

### 3. Use of the AccessibilityService API
- **Purpose**: to detect when an app on your block list, or an app not on your allow list during Focus mode, is opened and show a blocking screen instead.
- **What is accessed**: only the package name of the app that has just come to the foreground. It is compared with your block list and allow list on the device and immediately discarded. It is never stored, logged, transmitted, or used for advertising.
- **What is not accessed**: the app does not read screen content or anything you type (including passwords), and it does not perform actions on other apps.
- The service works only after you agree to the in-app disclosure. You can stop it at any time in Settings > Accessibility.

### 4. Sharing with third parties
Information obtained through the Accessibility Service, your block list and your allow list are not shared with third parties.

### 5. Advertising
The app shows a Google AdMob banner ad at the bottom of its home screen. To serve ads, Google may collect and process information such as the advertising ID, device information, IP address, and ad views and taps. See [Google's Privacy Policy](https://policies.google.com/privacy). You can reset or delete your advertising ID in Settings > Google > Ads.

Information obtained through the Accessibility Service, your block list and your allow list are never used for advertising or shared with Google.

### 6. Deletion
Uninstalling the app deletes all data stored by the app on your device.

### 7. Contact
0songha0@naver.com
