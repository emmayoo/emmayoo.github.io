---
layout: post
title: "dev 앱인데 왜 운영 APNs 키를 쓸까: 푸시 환경과 iOS 배포 방식"
date: 2026-12-03 09:00:00 +0900
categories: [til]
tags: [ios, apns, fcm, push-notification, testflight, provisioning]
---

Firebase App Distribution(Ad Hoc)으로 받은 dev 앱에 iOS 푸시가 오지 않았다. Firebase 콘솔에 APNs 키를 **개발** 칸에만 넣고 **운영** 칸은 비워 둔 게 원인이었다.

## APNs 환경은 서명한 프로파일이 정한다

APNs는 `development`(Sandbox)와 `production` 두 환경으로 나뉜다. 기기 토큰이 어느 환경 것인지는 빌드의 `aps-environment` entitlement가 정하고, Xcode는 이 값을 **프로비저닝 프로파일**을 보고 넣는다. 번들 ID가 `.dev`여도 상관없다.

| 설치 방식 | 프로파일 | `aps-environment` |
| --- | --- | --- |
| Xcode·`flutter run` 직접 실행 | Development | `development` |
| Ad Hoc (App Distribution 등) | Ad Hoc | `production` |
| TestFlight·App Store | App Store | `production` |

환경이 다른 키로 보내면 APNs가 거절한다(`400 BadDeviceToken`: 토큰이 환경과 맞는지 확인하라는 에러). 그래서 Ad Hoc 빌드에는 Firebase의 **운영** 칸 키가 필요하다.

## 해결: .p8 하나를 두 칸에 모두 넣는다

- Firebase 콘솔의 Apple 앱 구성에는 개발/운영 키 칸이 따로 있고, 하나만 채워도 저장된다. 그래서 한쪽이 비어 있어도 알아채기 어렵다.
- APNs 인증 키(.p8)는 여러 앱과 두 환경에 함께 쓸 수 있고 만료되지 않는다. 단, 키를 만들 때 환경을 제한했다면 그 환경에서만 된다.
- .p8은 **한 번만 다운로드**할 수 있다.

## Ad Hoc과 TestFlight

둘 다 `production`이지만 설치할 수 있는 사람이 다르다.

| | Ad Hoc | TestFlight |
| --- | --- | --- |
| 설치 대상 | **UDID를 등록한 기기만** | 초대받은 사람 (TestFlight 앱) |
| 한도 | 기기 종류별 1년에 100대 | 내부 100명, 외부 10,000명 |
| 기기 추가 | UDID 등록 → 프로파일 재생성 → 다시 빌드 | 초대만 하면 됨 |
| 심사 | 없음 | 외부 테스터용 첫 빌드는 심사 필요 |
| 빌드 유효 기간 | - | 90일 |

기기를 지워도 100대 한도는 바로 늘지 않는다. **멤버십을 갱신할 때만** 목록을 정리할 수 있다.

## 용어

| 용어 | 뜻 |
| --- | --- |
| **Certificate** | 이 팀이 서명했다는 증명. Development용과 Distribution용이 있다. |
| **App ID** | Bundle ID와 앱이 쓰는 기능(Capability, 예: Push Notifications)을 묶어 등록한 것 |
| **Entitlement** | 빌드 서명에 들어가는 권한 목록 (`aps-environment` 등) |
| **UDID** | 기기 고유 식별자. Development·Ad Hoc 프로파일에 들어간다. |
| **Provisioning Profile** | 인증서 + App ID + 기기 목록 + 권한을 묶은 파일. "누가 어떤 앱을 어떤 기기에 어떤 권한으로 설치하는가" |
| **APNs 인증 키 (.p8)** | 서버가 APNs에 푸시를 보낼 때 쓰는 키. 앱 서명과는 별개다. |

App ID의 Capability를 바꾸면 그 App ID를 쓰는 프로파일은 무효가 되므로 **다시 만들어야 한다.** Push를 나중에 켰는데 예전 프로파일로 빌드하면 푸시 토큰이 생기지 않는다.

## 정리

- APNs 환경은 번들 ID가 아니라 **프로파일**이 정한다. 직접 실행만 development이고 Ad Hoc·TestFlight·App Store는 production이다.
- Firebase의 개발/운영 칸에 같은 .p8을 **둘 다** 넣어 둔다.
- Ad Hoc은 등록된 기기에서만 설치되고 심사가 없다. TestFlight는 초대만으로 설치된다.

## 참고

- [APS Environment Entitlement - Apple](https://developer.apple.com/documentation/bundleresources/entitlements/aps-environment)
- [Handling notification responses from APNs - Apple](https://developer.apple.com/documentation/usernotifications/handling-notification-responses-from-apns)
- [Communicate with APNs using authentication tokens - Apple](https://developer.apple.com/help/account/capabilities/communicate-with-apns-using-authentication-tokens)
- [Create a private key - Apple](https://developer.apple.com/help/account/keys/create-a-private-key/)
- [Enable app capabilities - Apple](https://developer.apple.com/help/account/identifiers/enable-app-capabilities/)
- [Devices overview - Apple](https://developer.apple.com/help/account/devices/devices-overview/)
- [TestFlight - Apple](https://developer.apple.com/testflight/)
- [TestFlight overview - App Store Connect](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview)
- [Set up an FCM client app on Apple platforms - Firebase](https://firebase.google.com/docs/cloud-messaging/ios/get-started)
