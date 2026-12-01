---
layout: post
title: "재설치해도 유지되는 디바이스 ID: Android ANDROID_ID와 iOS Keychain"
date: 2026-12-01 09:00:00 +0900
categories: [til]
tags: [android, ios, keychain, device-id, security]
---

디바이스 ID 설계 문서를 검토하면서 Android와 Apple 공식 문서를 같이 읽어봤다. "앱을 지웠다 다시 깔아도 같은 폰으로 알아본다"는 목표는 단순한데, 두 플랫폼이 주는 도구가 달라서 만드는 방법도, 값이 바뀌는 경우도 꽤 달랐다.

## 먼저, 무엇을 식별하나

"누구인지"를 나타내는 값이 여러 개라 처음엔 헷갈렸다. 셋은 가리키는 대상이 다르다.

| 이름 | 가리키는 것 | 언제 바뀌나 |
| --- | --- | --- |
| 계정 | 사람 | 탈퇴할 때 |
| 디바이스 ID | 폰 | 공장 초기화 등 (거의 안 바뀜) |
| 설치 ID | 이 폰에 깔린 앱 | 재설치할 때 (서버가 디바이스 ID로 다시 찾아줄 수는 있음) |

한 사람이 폰 두 대를 쓰면 계정은 1개, 디바이스 ID는 2개다. 로그인하지 않은 사용자도 디바이스 ID는 있다.

디바이스 ID의 목표는 하나다. **앱을 지웠다 다시 깔아도 같은 값이 나와야 한다.** 그래야 "전에 왔던 그 폰"으로 알아볼 수 있고, 계정당 기기 수 제한이나 같은 폰으로 가입을 반복하는 것을 막는 데 쓸 수 있다.

## Android: ANDROID_ID를 그대로 쓴다

Android는 OS가 이미 앱마다 고유한 값을 만들어 준다. `Settings.Secure.ANDROID_ID`, 문서에서는 SSAID라고도 부른다.

```kotlin
val id = Settings.Secure.getString(context.contentResolver, Settings.Secure.ANDROID_ID)
```

Android 8.0(API 26)부터 이 값은 **(앱 서명 키, 사용자, 기기) 조합마다 하나씩** 정해지는 64비트 hex 문자열이다.

- 서명 키가 다른 앱끼리는 값이 다르다. 그래서 다른 회사 앱과 같은 값으로 나를 엮을 수 없다.
- 앱을 지웠다 다시 깔아도 같은 값이 나온다.
- 8.0 전에 설치한 앱은 OTA 업데이트 뒤 재설치하면 값이 바뀌는 예외가 있다. minSdk가 26 이상이면 신경 쓸 필요 없다.

### 바뀌는 경우

공식 레퍼런스 문구는 이렇다.

> The value may change if a factory reset is performed on the device or if an APK signing key changes.

- **공장 초기화**: 바뀐다.
- **앱 서명 키 변경**: 바뀔 수 있다. Play App Signing에서 **업로드 키**만 바꾸는 건 상관없다. 실제 배포 서명 키가 그대로니까.
- **서명 키 교체(APK Signature Scheme v3 rotation)**: 문서는 교체 뒤에도 유지된다고 보장하지 않는다. 실제로 교체하기 전에 기기에서 직접 확인해야 한다.

### 폰 한 대가 여러 ID로 보이는 경우

"사용자"가 조합에 들어가기 때문에 다중 사용자 환경에서는 사용자마다 값이 다르다. 공식 문서 표현으로는 "각 사용자가 완전히 별개의 기기처럼 보인다". 업무 프로필이나 삼성 보안 폴더, 듀얼 앱도 내부적으로 별도 사용자 공간이라 **같은 폰이 서버에 여러 대로 보인다**. 이건 막을 수 없으니 "공간별로 따로 센다" 같은 규칙을 정책으로 정해 둬야 한다.

### Android도 UUID를 직접 만들면 안 되나?

처음엔 iOS처럼 UUID를 만들어 저장하면 두 플랫폼이 똑같아지니 좋지 않나 싶었다. 그런데 Android에는 **앱을 지워도 남는 저장소가 없다.**

- SharedPreferences나 파일은 앱을 지우면 같이 지워진다.
- 백업으로 살릴 수는 있지만, 보안 때문에 `allowBackup=false`로 끄는 앱이 많다. 켜 둬도 사용자가 백업을 꺼 두면 복원되지 않는다.
- Block Store는 Google Play 서비스가 있어야 한다. 같은 기기에서 재설치 뒤 값이 남는 것도 사용자가 기기 백업을 켜 둔 경우뿐이다.

결국 재설치할 때마다 새 UUID가 생겨서 "재설치 후에도 유지"라는 목표를 못 지킨다. OS가 주는 값 중에 이 목표를 만족하는 건 SSAID뿐이다.

### 그런데 공식 가이드는 "재설치 후 유지"를 권하지 않는다

[Android 식별자 가이드](https://developer.android.com/identity/user-data-ids)를 다시 읽어 보니 방향이 조금 달랐다.

- 기본 원칙은 **사용자가 초기화할 수 있는 식별자를 쓰라**는 것이다. 광고 외의 대부분 용도에는 Firebase 설치 ID(FID)나 앱이 만들어 내부 저장소에 둔 GUID면 충분하다고 한다. 둘 다 재설치하면 바뀐다.
- SSAID를 권하는 곳은 "로그인 없이 **내가 만든 여러 앱 사이에서** 상태를 공유할 때"다.
- 가짜 기기로 백엔드를 공격하는 걸 잡는 **부정 사용 탐지에는 Play Integrity API를 권한다.** 기기가 진짜인지, 앱이 변조되지 않았는지를 Google이 서명한 판정으로 확인할 수 있다. 재설치하거나 초기화해도 이전에 표시해 둔 기기를 알아보는 `deviceRecall` 기능(베타)도 있다.

그러니까 "재설치해도 같은 폰으로 알아본다"는 요구 자체가 프라이버시 관점에서 권장되는 방향은 아니다. 꼭 필요하면 SSAID를 쓰되, 부정 사용 방지가 진짜 목적이라면 Play Integrity를 함께 검토하는 게 맞다.

## iOS: UUID를 만들어 Keychain에 넣는다

iOS의 OS 제공 값은 `identifierForVendor`(IDFV)다. 그런데 **같은 개발사(vendor)의 앱을 모두 지우면** 다시 설치할 때 값이 바뀐다. 앱이 하나뿐이면 재설치할 때마다 바뀌는 셈이다. Xcode로 테스트 빌드를 깔거나 ad-hoc 배포본을 설치할 때도 바뀔 수 있고, 재부팅 뒤 잠금 해제 전에는 `nil`이 올 수 있다.

그래서 보통은 앱이 UUID를 직접 만들어 Keychain에 저장한다. Keychain 항목은 앱을 지워도 대개 남아 있다. 단, **이건 Apple이 문서로 보장하는 동작이 아니다.** "대개 유지된다" 정도로 생각하고, 바뀌는 경우를 정책에서 받아줄 수 있어야 한다.

### 속성 고르기

```swift
kSecAttrAccessible: kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly
kSecAttrSynchronizable: false
```

- `AfterFirstUnlock`: 부팅 후 한 번 잠금 해제한 다음부터는 백그라운드에서도 읽을 수 있다.
- `ThisDeviceOnly`: 새 기기로 옮겨지지 않는다. 백업을 다른 기기에 복원해도 따라가지 않아서 새 기기는 새 ID를 받는다. "기기" ID니까 이게 맞다.
- `kSecAttrSynchronizable = false`: iCloud 키체인으로 동기화하지 않는다. 사실 이 키를 아예 빼도 기본값이 false라서, 동기화 항목은 저장되지도 조회되지도 않는다. 그래도 저장·조회·삭제 쿼리에 같은 값을 명시해 두면 의도가 분명해진다. 반대로 동기화 항목까지 찾으려면 `kSecAttrSynchronizableAny`를 써야 한다. 참고로 이름이 `ThisDeviceOnly`로 끝나는 접근 속성은 동기화와 같이 쓸 수 없다.

### 함정: 첫 잠금 해제 전

폰을 재부팅하고 아직 비밀번호를 한 번도 넣지 않았으면 Keychain이 잠겨 있다. 이때 읽으면 `errSecInteractionNotAllowed`가 돌아온다. 백그라운드 푸시나 백그라운드 작업으로 앱이 깨어나면 실제로 이 상태에서 코드가 돈다.

여기서 이걸 "값이 없음"으로 처리하고 새 UUID를 만들어 덮어쓰면 **기존 값을 잃고 ID가 바뀌어 버린다.** 값은 멀쩡히 있는데 잠깐 못 읽었을 뿐인데 말이다. 그래서 상태 코드를 나눠서 처리해야 한다.

```swift
enum DeviceIdError: Error {
    case keychainLocked          // 첫 잠금 해제 전: 나중에 다시 읽는다
    case keychainFailure(OSStatus)
}

func loadOrCreateDeviceId() throws -> String {
    let base: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: "device-id",
        kSecAttrAccount as String: "device-id",
        kSecAttrSynchronizable as String: kCFBooleanFalse!,
    ]

    var query = base
    query[kSecReturnData as String] = true
    query[kSecMatchLimit as String] = kSecMatchLimitOne

    var item: CFTypeRef?
    let status = SecItemCopyMatching(query as CFDictionary, &item)

    switch status {
    case errSecSuccess:
        if let data = item as? Data,
           let value = String(data: data, encoding: .utf8),
           UUID(uuidString: value) != nil {
            return value
        }
        // 형식이 깨진 값: 지우고 새로 만든다. 이 경우 ID가 바뀐다.
        SecItemDelete(base as CFDictionary)
    case errSecItemNotFound:
        break                                   // 처음 실행: 새로 만든다
    case errSecInteractionNotAllowed:
        throw DeviceIdError.keychainLocked      // 새로 만들지 않는다!
    default:
        throw DeviceIdError.keychainFailure(status)  // 모르는 오류에도 새로 만들지 않는다
    }

    let newId = UUID().uuidString
    var add = base
    add[kSecValueData as String] = Data(newId.utf8)
    add[kSecAttrAccessible as String] = kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly

    let addStatus = SecItemAdd(add as CFDictionary, nil)
    guard addStatus == errSecSuccess else { throw DeviceIdError.keychainFailure(addStatus) }
    return newId
}
```

핵심은 **새로 만드는 건 `errSecItemNotFound`(또는 깨진 값)일 때뿐**이라는 것. 잠겨 있으면 이번 요청은 미루고 다음에 다시 읽는다. 그리고 여러 곳에서 동시에 부르면 둘 다 "없음"을 보고 각자 UUID를 만들 수 있으니, 읽기와 만들기를 lock 하나로 묶어 둔다.

### iOS에서 바뀌는 경우

| 경우 | 결과 |
| --- | --- |
| 공장 초기화 | 바뀐다 |
| Keychain 항목이 지워짐 | 바뀐다 (재설치 뒤 유지는 보장된 동작이 아님) |
| 저장된 값이 깨짐 | 지우고 새로 만드니 바뀐다 |
| 새 기기로 이전, 백업 복원 | `ThisDeviceOnly`라 따라가지 않는다. 새 기기는 새 ID |

## 디바이스 ID는 인증 수단이 아니다

이번에 가장 크게 남은 부분이다. 디바이스 ID는 **앱이 스스로 적어서 내는 이름표**다. 신분증처럼 누가 검증해 주는 값이 아니다.

- 앱을 거치지 않고 HTTP 요청을 직접 만들면 헤더에 아무 값이나 적을 수 있다.
- 루팅 기기나 에뮬레이터에서는 ANDROID_ID를 바꿀 수 있다.
- 탈옥 기기에서는 Keychain 값을 바꿀 수 있다.

그래서 생길 수 있는 일을 정리해 보면 이렇다.

| 위조 방식 | 결과 |
| --- | --- |
| 요청마다 다른 값을 보냄 | 매번 새 폰처럼 보인다. 가입 보상을 여러 번 받거나 기기 수 제한을 피할 수 있다 |
| 남의 값을 알아내서 보냄 | 어렵다. ANDROID_ID는 앱마다 다르고, Keychain 값은 그 폰을 손에 넣어야 볼 수 있다 |
| 남의 값으로 남의 계정에 들어감 | 계정을 로그인 토큰으로 확인한다면 불가능 |

여기서 나오는 원칙은 이렇다.

- **권한 판단(계정 접근, 결제, 보상 지급)은 로그인 토큰으로 한다.** 디바이스 ID로 하면 안 된다.
- **부정 사용 방지에는 "참고 신호"로만 쓴다.** "이 폰에서 가입이 너무 많네" 하고 의심할 근거 하나일 뿐, 이것만으로 막거나 허용하지 않는다. 기기가 진짜인지 확인해야 한다면 OS가 서명해 주는 판정을 쓴다. Android는 Play Integrity API, iOS는 App Attest가 이 역할을 한다.
- **서버에서 형식 검사를 한다.** 예를 들어 플랫폼 접두어를 붙여 보낸다면 `^a:[0-9a-fA-F]{16}$`, `^i:[0-9A-F-]{36}$`처럼. 위조를 막지는 못하지만 엉터리 값이 DB에 쌓이는 건 막는다.
- **로그와 오류 메시지에 값을 남기지 않는다.** 오류는 code만 넘긴다.

## 광고 ID와는 섞지 않는다

광고 측정 SDK를 같이 쓰는 앱이라면 두 가지를 알아 둘 만하다.

- **Google Play 정책**: 광고 ID는 SSAID, MAC 주소, IMEI 같은 영구 기기 식별자와 연결하면 안 된다. 개인 식별 정보와의 연결은 사용자의 명시적 동의가 있으면 예외가 있지만, 영구 식별자와의 연결에는 그런 예외가 없다. 직접 연결하지 않더라도 광고 쪽 데이터와 우리 서버 데이터를 **계정 ID를 키로 합치면** 사실상 연결한 셈이 된다고 본다(내 해석). 그래서 "합치지 않는다"를 원칙으로 문서에 적어 두는 게 안전하다.
- **iOS ATT**: ATT 동의가 필요한 건 "추적", 즉 우리 앱의 데이터를 다른 회사의 데이터와 엮어 맞춤 광고나 광고 측정에 쓰거나 데이터 브로커에게 넘기는 경우다. 직접 만든 ID를 자기 서버에서만 쓴다면 여기에 해당하지 않는다. 하지만 앱에 들어 있는 광고 측정 SDK가 추적에 해당하는 방식으로 동작하면, **앱 전체로는** ATT를 물어야 한다. 설계 문서에 "ATT 불필요"라고 적는다면 "이 ID 단독 기준"이라고 범위를 밝혀야 오해가 없다. App Store 개인정보 라벨도 앱에 들어 있는 서드파티 SDK가 수집하는 것까지 포함해 신고해야 한다.

## 정리

| | Android | iOS |
| --- | --- | --- |
| 값 | `ANDROID_ID` (OS 제공) | 앱이 만든 UUID + Keychain |
| 재설치 후 | 유지 | 대개 유지 (보장은 아님) |
| 바뀌는 경우 | 공장 초기화, 서명 키 변경 (rotation은 확인 필요) | 공장 초기화, Keychain 삭제, 깨진 값 |
| 폰 한 대가 여러 ID | 다중 사용자, 업무 프로필, 보안 폴더 | 없음 |
| 새 기기 이전 | 새 ID | 새 ID (`ThisDeviceOnly`) |
| 주의할 점 | 서명 키 교체 전 확인 | 첫 잠금 해제 전에 새로 만들지 않기 |

어느 쪽이든 디바이스 ID는 "이 폰이 전에 왔던 그 폰인가"를 알아보는 이름표일 뿐이다. 누구나 가짜로 적을 수 있으니 참고용으로만 쓰고, 중요한 판단은 로그인으로 한다. 그리고 재설치 뒤에도 유지되는 ID는 플랫폼이 권하는 방향이 아니니, 정말 그게 필요한지부터 따져 보는 게 먼저다.

## 같이 알아둘 용어

- **SSAID**: Settings.Secure.ANDROID_ID. 8.0부터 앱 서명 키별로 범위가 나뉜다.
- **IDFV (identifierForVendor)**: iOS가 같은 개발사 앱끼리 공유하도록 주는 ID. 그 개발사 앱을 모두 지우면 바뀐다.
- **APK Signature Scheme v3 / key rotation**: 앱 서명 키를 새 키로 바꾸면서 이전 키와의 연결(lineage)을 남기는 방식.
- **Play App Signing 업로드 키**: 개발자가 Play에 올릴 때 쓰는 키. 실제 배포 서명은 Google이 가진 앱 서명 키로 하기 때문에, 업로드 키를 바꿔도 사용자 기기에서 보이는 서명은 그대로다.
- **ATT (App Tracking Transparency)**: 다른 회사 앱과 웹사이트에 걸쳐 추적해도 되는지 묻는 iOS 권한 창.
- **Play Integrity API / App Attest**: 요청이 변조되지 않은 진짜 앱과 진짜 기기에서 왔는지를 플랫폼이 서명한 판정으로 확인하는 API. 각각 Android용과 iOS용이다.

## 참고

- [Settings.Secure.ANDROID_ID - Android Developers](https://developer.android.com/reference/android/provider/Settings.Secure#ANDROID_ID)
- [Best practices for unique identifiers - Android Developers](https://developer.android.com/identity/user-data-ids)
- [identifierForVendor - Apple Developer](https://developer.apple.com/documentation/uikit/uidevice/identifierforvendor)
- [kSecAttrSynchronizable - Apple Developer](https://developer.apple.com/documentation/security/ksecattrsynchronizable)
- [Restricting keychain item accessibility - Apple Developer](https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility)
- [Play Integrity API - Android Developers](https://developer.android.com/google/play/integrity/overview)
- [User Data 정책 - Play Console 고객센터](https://support.google.com/googleplay/android-developer/answer/10144311)
