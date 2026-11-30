---
layout: post
title: "Custom Tabs와 ASWebAuthenticationSession, 그리고 앱과 웹의 로그인 상태"
date: 2026-11-30 09:00:00 +0900
categories: [til]
tags: [android, ios, oauth, session]
---

소셜 로그인을 붙이다가 Android는 Custom Tabs, iOS는 ASWebAuthenticationSession을 쓴다는 얘기를 듣고 정리해봤다. 둘 다 "앱 안에서 브라우저 띄우기"라서 같은 건 줄 알았는데, 막상 보니 목적이 조금 달랐다. 그리고 포인트 사용 화면까지 Custom Tab으로 열려고 하다 보니 로그인 상태 문제도 같이 고민하게 됐다.

## 왜 WebView가 아닌가

처음엔 그냥 WebView로 로그인 페이지 띄우면 되는 거 아닌가 싶었다. 그런데 WebView는 앱이 페이지를 완전히 통제할 수 있어서, 마음만 먹으면 사용자가 입력하는 비밀번호를 앱이 가로챌 수 있다. 그래서 Google 같은 곳은 WebView에서 OAuth 로그인을 아예 막아둔다(`disallowed_useragent` 에러가 이거였다).

또 WebView는 브라우저랑 쿠키를 공유하지 않아서, 이미 브라우저에서 로그인해 둔 상태여도 다시 로그인해야 한다.

그래서 나온 게 "시스템 브라우저를 앱 위에 살짝 띄우는" 방식이고, 플랫폼마다 그 도구가 다르다.

## Android: Custom Tabs

Chrome 같은 기본 브라우저를 앱 안에 띄우는 기능이다. 겉보기엔 앱 화면 같은데 실제로는 브라우저가 돌고 있다.

- 브라우저 쿠키를 그대로 쓴다. 브라우저에서 로그인해 둔 사이트면 로그인 상태가 유지된다.
- 툴바 색, 닫기 버튼, 메뉴 정도만 바꿀 수 있고 페이지 내용엔 손을 못 댄다.
- 결과를 앱으로 돌려주는 기능은 없다. 로그인 후 앱으로 돌아오게 하려면 리다이렉트 URL을 딥링크로 받아야 한다(`intent-filter` 설정).

마지막이 좀 번거로운 부분인데, 이걸 해결하려고 androidx.browser 1.9.0에 **Auth Tab**(`AuthTabIntent`)이 들어왔다. 리다이렉트 스킴(또는 https 호스트)을 넘기면 결과를 `ActivityResult`로 바로 받을 수 있어서 iOS 쪽이랑 사용감이 비슷해진다. Chrome 문서 기준으로 Chrome 137부터 기존 Custom Tabs 로그인을 그대로 대체할 수 있다.

지원 안 하는 브라우저에선 알아서 일반 Custom Tab으로 열린다. 다만 그때는 결과가 예전처럼 딥링크로 들어오기 때문에, 기존 `intent-filter` 처리는 지우지 말고 남겨둬야 한다. 미리 확인하고 싶으면 `CustomTabsClient.isAuthTabSupported()`를 쓰면 된다.

## iOS: ASWebAuthenticationSession

이름부터 "Authentication"이 들어가 있듯이 처음부터 로그인 용도로 만든 API다.

- 띄울 URL과 콜백 스킴을 넘기면, 리다이렉트가 그 스킴으로 오는 순간 창이 닫히고 콜백 URL이 completion handler로 들어온다. 딥링크 설정을 따로 안 해도 된다.
- Safari와 쿠키를 공유한다. 그래서 띄울 때 "OO 앱이 로그인하기 위해 'example.com'을(를) 사용하려고 합니다" 같은 시스템 알림이 먼저 뜬다. 처음 봤을 땐 우리 앱이 뭘 잘못한 줄 알았는데, OS가 강제로 띄우는 거라 앱에서 끄거나 문구를 바꿀 수 없다.
- `prefersEphemeralWebBrowserSession = true`로 두면 쿠키를 공유하지 않는 일회성 세션으로 열리고, 저 알림도 안 뜬다. 대신 매번 새로 로그인해야 한다.
- iOS 17.4부터는 커스텀 스킴 대신 https 주소로도 콜백을 받을 수 있다(Associated Domains 설정 필요). 그 아래 버전은 여전히 커스텀 스킴을 써야 한다.

iOS에서 Custom Tabs에 더 가까운 건 사실 `SFSafariViewController`다. 그냥 웹페이지를 앱 안에서 보여줄 때 쓰는 거고, iOS 11부터는 Safari와 쿠키도 공유하지 않아서 로그인 용도로는 잘 안 쓴다.

## 기본 로그인 흐름

둘 다 OAuth Authorization Code + PKCE 흐름이고, 브라우저를 띄우는 방식과 결과를 받는 방식만 다르다.

### Android (Custom Tabs)

```mermaid
sequenceDiagram
    participant A as App
    participant C as Custom Tab
    participant I as IdP (인증 서버)
    A->>A: code_verifier 생성
    A->>C: /authorize?code_challenge=... 열기
    C->>I: 로그인 페이지 요청
    I-->>C: 로그인 화면
    C->>I: ID/PW 입력
    Note over C: IdP 세션 쿠키 저장
    I-->>C: 302 myapp://cb?code=xxx
    C-->>A: 딥링크 (intent-filter)
    A->>I: POST /token (code + code_verifier)
    I-->>A: access_token, refresh_token
```

이 과정에서 Custom Tab(브라우저)에는 IdP 세션 쿠키가 남는다. 앱으로 돌아오는 단계가 딥링크라서 앱에 `intent-filter`를 따로 등록해야 한다. Auth Tab을 쓰면 이 부분이 `ActivityResult`로 바뀐다.

### iOS (ASWebAuthenticationSession)

```mermaid
sequenceDiagram
    participant A as App
    participant S as ASWebAuthenticationSession
    participant I as IdP (인증 서버)
    A->>A: code_verifier 생성
    A->>S: start(url, callbackURLScheme: "myapp")
    Note over S: "로그인하려고 합니다" 시스템 알림
    S->>I: 로그인 페이지 요청
    I-->>S: 로그인 화면
    S->>I: ID/PW 입력
    Note over S: Safari 쪽에 세션 쿠키 저장
    I-->>S: 302 myapp://cb?code=xxx
    S-->>A: completionHandler(callbackURL), 창 자동 닫힘
    A->>I: POST /token (code + code_verifier)
    I-->>A: access_token, refresh_token
```

흐름은 같은데 앱으로 돌아오는 단계가 콜백으로 바로 들어온다. 쿠키는 Safari 쪽에 남는다(ephemeral 세션이면 안 남는다).

## 앱은 로그인돼 있는데 Custom Tab은 로그아웃?

로그인 SDK가 Custom Tab으로 로그인을 하고, 포인트 사용 화면도 Custom Tab으로 열 계획이었다. SDK로 로그인했으니 Custom Tab에서도 당연히 로그인돼 있겠지 했는데, 따져보니 그렇게 단순하지 않았다.

위 흐름을 보면 로그인이 끝났을 때 로그인 흔적이 두 군데 남는다.

1. **앱**: SDK가 받아온 access token / refresh token
2. **브라우저**: 로그인 서버(IdP) 도메인의 세션 쿠키

포인트 페이지는 앱이 가진 토큰을 볼 수 없다. 브라우저 쿠키만 본다. 그리고 앱 토큰과 브라우저 쿠키는 만료 시점이 서로 상관없다. 결국 "앱이 로그인돼 있다 = Custom Tab도 로그인돼 있다"는 보장이 없다.

플랫폼별로 보면 더 애매하다.

- Android는 포인트 페이지가 같은 IdP로 로그인하고 IdP 쿠키가 살아 있으면, 리다이렉트 한 번으로 조용히 로그인될 수는 있다. 그런데 SDK가 띄운 브라우저와 포인트 페이지를 연 브라우저가 다르면(예: SDK는 Chrome, 기본 브라우저는 삼성 인터넷) 쿠키가 따로 놀아서 깨진다.
- iOS는 로그인을 ASWebAuthenticationSession으로 하고 포인트 페이지를 SFSafariViewController로 열면 쿠키를 아예 공유하지 않는다. 처음부터 성립하지 않는 가정이었다.

## 포인트 페이지에 로그인 상태 넘기기

앱 토큰은 살아 있는데 웹 세션만 없는 경우, 웹을 로그인시켜 주는 것 자체는 보안상 문제없다. 로그인된 앱이 자기 신원을 증명하고 웹 세션을 만드는 거니까. 중요한 건 방법이다.

토큰을 URL에 붙여서 넘기는 건 안 된다. 브라우저 기록, 서버 로그, Referer 헤더에 그대로 남는다. 대신 **일회용 코드**를 거친다.

```mermaid
sequenceDiagram
    participant A as App
    participant API as API Server
    participant C as Custom Tab
    participant W as Point Web
    A->>API: POST /sso-code (Bearer access_token)
    API-->>A: one-time code (30~60초, 1회용)
    A->>C: https://point.example.com/sso?code=xxx 열기
    C->>W: GET /sso?code=xxx
    W->>API: code 검증 (서버끼리)
    API-->>W: OK, userId
    W-->>C: Set-Cookie (웹 세션) + 포인트 화면
```

토큰은 브라우저에 한 번도 안 나간다. 코드가 새더라도 짧은 시간 안에 한 번밖에 못 쓴다.

## 만료되면 어떻게 하나

경우를 나눠보면 이렇다.

**앱의 refresh token까지 만료된 경우**
앱도 사실상 로그아웃 상태다. Custom Tab을 열기 전에 토큰 갱신을 먼저 해보고, 실패하면 앱에서 로그아웃시키고 다시 로그인을 태운다. 앱 화면만 로그인돼 보이는 상태로 두면 안 된다.

**앱 토큰은 유효하고 웹 세션만 없는 경우**
위의 일회용 코드 흐름으로 웹 세션을 만들어 준다.

**웹에서 세션 복구가 안 되거나 로그아웃한 경우**
Custom Tab은 앱에 직접 신호를 못 보낸다. 그래서 두 가지를 같이 쓴다.

```mermaid
sequenceDiagram
    participant W as Point Web
    participant API as API Server
    participant A as App
    W->>API: 로그아웃
    API->>API: refresh_token 폐기
    W-->>A: 302 myapp://auth/expired (딥링크)
    A->>A: 로컬 토큰 삭제
    Note over W,A: 딥링크가 안 온 경우 (사용자가 X로 닫음)
    A->>API: POST /token (refresh)
    API-->>A: 401 invalid_grant
    A->>A: 로그아웃 처리
```

딥링크는 빠르게 반영하기 위한 거고, 진짜 안전장치는 서버에서 refresh token을 폐기하는 쪽이다. 사용자가 탭을 그냥 닫아버려도 다음 갱신 때 어차피 걸린다.

## 포인트 쓰고 돌아왔을 때 동기화

Custom Tab은 결과를 돌려주지 않는다. 그래서 "돌아왔다"는 시점을 잡아서 서버에서 다시 받아오는 게 기본이다.

```mermaid
sequenceDiagram
    participant A as App
    participant C as Custom Tab
    participant W as Point Web
    participant API as API Server
    A->>C: 포인트 화면 열기
    C->>W: 포인트 사용
    W->>API: 포인트 차감
    W-->>C: 302 myapp://points/complete?txId=...
    C-->>A: 딥링크 수신 (또는 X로 닫음 → onResume)
    A->>API: GET /points
    API-->>A: 최신 포인트, 내역
```

- `onResume`이나 `CustomTabsCallback.onNavigationEvent`의 `TAB_HIDDEN`에서 포인트 API를 다시 호출한다. 사용자가 X로 닫아도 걸리니까 이건 필수.
- 완료 딥링크는 완료 화면을 보여주는 용도 정도로만 쓴다. URL에 붙은 값은 위조될 수 있으니까 "다시 조회해라"는 신호로만 보고, 숫자는 꼭 서버에서 다시 받는다.

## 언제 뭘 쓰나

| 상황 | Android | iOS |
| --- | --- | --- |
| 공지, 약관 같은 웹페이지 보여주기 | Custom Tabs | SFSafariViewController |
| OAuth / 소셜 로그인 | Auth Tab (미지원 시 Custom Tabs + 딥링크) | ASWebAuthenticationSession |
| 내가 만든 웹페이지를 앱과 깊게 연동 (세션 주입, JS 브릿지 등) | WebView | WKWebView |

포인트 페이지가 우리가 직접 운영하는 웹이라면 표의 마지막 줄, WebView 쪽이 더 맞을 수도 있겠다 싶었다.

- 외부 IdP 로그인은 지금처럼 Custom Tab (여기에 WebView 쓰면 안 됨)
- 포인트 페이지는 우리 서비스니까 WebView로 열고, 세션은 앱이 넣어준다
- 사용 완료 같은 이벤트는 JS 브릿지로 바로 앱에 넘긴다

이렇게 나누면 위에서 고민한 세션 넘기기, 동기화 문제가 꽤 단순해진다. 외부 로그인은 Custom Tab, 내 화면은 WebView. 일단 이 방향으로 팀이랑 얘기해 볼 생각이다.

## 같이 알아둘 용어

- **IdP (Identity Provider)**: 로그인을 담당하는 서버. 카카오, 구글, 사내 인증 서버 같은 것.
- **Redirect URI**: 로그인이 끝나고 인증 서버가 돌려보내는 주소. 여기에 인가 코드(`code`)가 붙어서 온다.
- **Authorization Code + PKCE**: 로그인 후 바로 토큰을 주지 않고 코드를 먼저 준 다음, 앱이 `code_verifier`로 토큰을 바꿔 가는 방식. 앱은 client secret을 안전하게 숨길 수 없어서, 코드를 가로채도 verifier가 없으면 쓸모없게 만드는 장치다. 모바일 OAuth에선 사실상 필수.
- **Custom URL Scheme**: `myapp://callback` 같은 앱 전용 주소. 간단하지만 다른 앱이 같은 스킴을 등록할 수 있다는 약점이 있다.
- **App Links / Universal Links**: `https://` 주소를 앱이 받도록 도메인 소유를 검증하는 방식(각각 Android, iOS). 커스텀 스킴보다 안전하다. Auth Tab이랑 ASWebAuthenticationSession(iOS 17.4+) 둘 다 https 콜백을 받을 수 있다.
- **Ephemeral session**: 쿠키를 남기지 않는 일회성 브라우저 세션. 공용 기기나 "다른 계정으로 로그인" 기능에 쓸 만하다.
- **One-time code (SSO code)**: 앱의 로그인 상태를 웹으로 넘기려고 서버가 잠깐 발급하는 1회용 코드.
- **Refresh token 폐기(revoke)**: 서버에서 refresh token을 무효화하는 것. 로그아웃을 여러 기기나 화면에 전파하는 가장 확실한 방법.
- **Source of truth**: 여러 곳에 같은 데이터가 있을 때 "정답"으로 삼는 곳. 포인트는 서버가 정답이다.

## 참고

- [Simplify authentication using Auth Tab - Chrome for Developers](https://developer.chrome.com/docs/android/custom-tabs/guide-auth-tab)
- [ASWebAuthenticationSession - Apple Developer](https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession)
- [RFC 8252: OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252)

{% include mermaid.html %}
