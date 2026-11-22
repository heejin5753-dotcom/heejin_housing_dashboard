# heejin_housing_dashboard

개인용 내 집 마련 자산 관리 대시보드입니다.

- `index.html` — 잠금 화면이 붙은 대시보드 (자산 데이터는 들어 있지 않습니다)
- `data.enc.json` — 비밀번호로 암호화된 자산 데이터 (AES-256-GCM, PBKDF2-SHA256)

비밀번호를 입력해야만 브라우저 안에서 데이터가 복호화되어 화면이 열립니다.
