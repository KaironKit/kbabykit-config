# K-BabyKit configuration

K-BabyKit Android 앱의 Plus 무료 개방을 제어하는 공개 설정 저장소입니다.
육아 기록·분석·일정·기기 내 자동 백업 복원은 무료이며, 현재 Plus 대상은 **음악·놀이방·와이파이 전송**입니다. **가족 연동은 준비 중**으로 표시하며 이용할 수 없습니다.

## 무료 개방 설정

[update/access_settings.json](update/access_settings.json)을 수정하고 main 브랜치에 저장합니다.

```json
{
  "free_access": {
    "plus": true,
    "remove_ads": true
  }
}
```

- `plus: true`: 음악·놀이방·와이파이 보내기/받기를 구매 없이 무료로 개방합니다. 현재 출시 설정입니다. 준비 중인 가족 연동은 활성화하지 않습니다.
- `plus: false`: 무료 개방을 종료합니다. 실제 Plus 구매자는 계속 이용합니다.
- `remove_ads`: K-MemoKit PC와 같은 JSON 형식을 유지하기 위한 예약 필드입니다. K-BabyKit에는 광고 제거 상품이 없으므로 기능에 영향을 주지 않습니다. 그대로 유지합니다.
- 두 값은 따옴표 없는 JSON boolean이어야 합니다. 키 누락·문자열·숫자·잘못된 JSON은 설정 확인 실패로 처리됩니다.
- 상품 가격과 실제 구매 권한은 이 파일로 변경하지 않습니다.

앱은 시작할 때, Plus 새로고침/구매 복원 때, 구매 직전에 GitHub Raw 파일을 확인합니다.
정상 응답은 즉시 적용하고 기기에 별도로 캐시합니다.
네트워크·HTTP·JSON 오류가 나면 마지막 정상 설정을 유지합니다.
정상 설정이나 캐시가 전혀 없으면 무료 개방 기본값은 false입니다.
계속 오프라인인 앱에는 새 설정을 강제로 전달할 수 없으며 다음 확인 성공 시 반영됩니다.

원격 주소:
https://raw.githubusercontent.com/KaironKit/kbabykit-config/main/update/access_settings.json

무료 개방 중에는 구매가 차단됩니다. 무료 개방을 종료해도 실제 Google Play Plus 구매 권한은 유지됩니다.
와이파이 보내기·받기는 같은 와이파이/핫스팟에서 휴대폰 사이에 직접 데이터를 전달합니다. 각 최신 앱이 설치된 기기는 자신의 무료 개방 또는 Play 구매 권한을 확인하며, 기기 내 자동 백업 복원은 계속 무료입니다. 가족 연동은 구매·무료 개방과 무관하게 준비 중이며, 이 JSON으로 활성화할 수 없습니다.
유료 판매를 시작하기 전 Google Play의 일회성 상품 `kbabykit_plus` 등록, 가격·배포 설정 및 구매 검증 설정을 완료해야 합니다.
