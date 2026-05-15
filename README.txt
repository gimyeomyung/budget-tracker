# 지출 기록 앱 설치 방법

## 파일 구성
- index.html   → 앱 본체
- manifest.json → PWA 설정
- sw.js         → 서비스 워커 (오프라인/설치 지원)
- icon-192.png / icon-512.png → 앱 아이콘 (직접 추가 필요)

## 배포 방법 (GitHub Pages 무료)

1. GitHub 계정 생성 → github.com
2. 새 Repository 생성 (Public)
3. 이 파일들을 모두 업로드
4. Settings → Pages → Branch: main → Save
5. 몇 분 후 https://[내아이디].github.io/[저장소명]/ 접속 가능

## 앱으로 설치하기

### 아이폰
Safari로 접속 → 하단 공유 버튼 → "홈 화면에 추가"

### 안드로이드
Chrome으로 접속 → 주소창 옆 설치 아이콘 또는 메뉴 → "앱 설치"

## 아이콘 만들기
icon-192.png (192x192px), icon-512.png (512x512px) 이미지를
직접 만들거나 무료 사이트에서 생성:
https://favicon.io/favicon-generator/
