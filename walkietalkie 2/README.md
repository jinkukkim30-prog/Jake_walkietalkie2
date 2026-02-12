# 워키토키형 보이스 메신저 (WalkieTalkie PTT) — 템플릿 레포

이 레포는 **무전기(PTT: Push-to-Talk) 방식**의 보이스 메신저를 빠르게 시작할 수 있는 **MVP 템플릿**입니다.

- 앱: **Flutter (iOS/Android)**  
- 인증: **Firebase Authentication (Phone OTP)**  
- 친구목록: **연락처 기반 매칭 (전화번호 해시)**  
- 실시간 음성: **WebRTC (flutter_webrtc)**  
- 그룹: **멀티 선택 → 그룹 생성, 오너 권한/멤버 개인 설정 분리**
- 알림: **FCM(초대/호출 알림) 기본 골격 포함**

> ⚠️ 참고  
> - Firebase **Dynamic Links는 2025-08-25 이후 종료/비권장**이므로, 초대 URL은 **Universal Links / App Links + 웹 랜딩 + 스토어 링크** 방식으로 설계했습니다.
> - Firebase Phone Auth는 **SMS 전송 비용이 과금될 수 있고**(Blaze 필요/권장), 실제 비용/쿼터는 Firebase Pricing에서 반드시 확인하세요.

---

## 레포 구조

```
walkietalkie/
  apps/
    mobile_flutter/          # Flutter 앱
  functions/                 # Firebase Cloud Functions (TypeScript)
  firebase/                  # firestore.rules, indexes, hosting(초대 랜딩)
  docs/
    PRD.md
    ARCHITECTURE.md
    SECURITY_PRIVACY.md
```

---

## 빠른 시작 (로컬 개발)

### 1) Firebase 프로젝트 준비
1. Firebase Console에서 프로젝트 생성
2. Authentication → Sign-in method → **Phone** 활성화
3. Firestore Database 생성
4. Cloud Functions / Cloud Messaging 활성화
5. (선택) Hosting 활성화 (초대 랜딩)

### 2) Flutter 설정
```bash
cd apps/mobile_flutter
flutter pub get
```

FlutterFire CLI로 Firebase 옵션 생성:
```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

생성된 `lib/firebase_options.dart` 파일이 필요합니다(이 레포에는 포함하지 않았습니다).

### 3) Firebase Functions 배포
```bash
cd functions
npm i
npm run build
firebase deploy --only functions
```

### 4) Firestore Rules/Indexes/Hosting 배포
```bash
firebase deploy --only firestore:rules,firestore:indexes,hosting
```

---

## (선택) 초대 랜딩 페이지를 Vercel에 배포하기

Firebase Hosting 대신 Vercel을 사용하고 싶다면, 이 레포는 모노레포 구조이므로
정적 랜딩 페이지(`firebase/hosting/public`)가 **서빙 루트로 잡히도록** 설정해야 합니다.

- 코드 기반 설정: 레포 루트의 `vercel.json` 사용
- 대시보드 설정만으로: Root Directory를 `firebase/hosting/public`로 설정

자세한 내용은 `docs/VERCEL_DEPLOY.md`를 참고하세요.

---

## MVP에서 제공되는 핵심 기능

- 전화번호 + OTP 로그인
- 연락처 동기화 → 설치된 친구/미설치 친구 목록
- 1:1 PTT 통신 (앱이 실행 중일 때 자동 스피커 출력)
- 멀티 선택 그룹 생성 (오너/멤버 권한 분리)
- 그룹 PTT: **플로어(발언권) 락**으로 동시에 말하기 충돌 최소화
- 미설치 친구 초대(공유 시트)

---

## 로드맵 (추천)
- 백그라운드 수신/자동 재생(안드로이드 Foreground Service, iOS는 CallKit/PushKit 등 정책 고려)
- 그룹 확장(메시/피어-투-피어는 4~6명 이상에서 비효율) → SFU(LiveKit/mediasoup/Janus) 도입
- E2EE(추가 계층), 신고/차단, 스팸 방지, 리텐션/분석 이벤트 고도화

---

## 라이선스
MIT
