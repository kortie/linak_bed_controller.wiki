### 구현 계획
#### 1단계: 프로토콜 분석
``` kotlin
kotlin// Linak BLE 서비스 UUID
private val LINAK_SERVICE_UUID = "99fa0001-338a-1024-8a49-009c0215f78a"
private val CONTROL_CHARACTERISTIC_UUID = "99fa0002-338a-1024-8a49-009c0215f78a"
```

#### 2단계: Android 앱 구조
```
app/
├── src/main/java/com/yourname/linakbed/
│   ├── MainActivity.kt
│   ├── BleManager.kt
│   ├── BedController.kt
│   └── ui/
│       ├── BedControlFragment.kt
│       └── SettingsFragment.kt
└── res/
    ├── layout/
    └── values/
```
#### 3단계: 주요 기능

- Bluetooth 스캔 및 연결
- 침대 높이/각도 조절
- 프리셋 포지션 저장/호출
- 연결 상태 모니터링