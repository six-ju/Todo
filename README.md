# Todo

할 일을 관리하는 웹 서비스입니다. (개인 프로젝트, 2024.11 ~ 2024.12)

## 기술
Node.js · Express · Sequelize · SQLite · EJS · Passport · JWT

## 주요 기능
- Passport 카카오 소셜 로그인
- JWT 기반 인증 미들웨어
- 할 일 CRUD, 마이페이지, 회원 탈퇴
- 관리자 로그인, 공지 작성, 게시물 삭제
- Google Analytics 연동

## 구조
Controller → Service → Repository 3계층으로 라우터, 비즈니스 로직, DB 접근을 나눴습니다.

```
controllers/  services/  repositories/  middleware/  passport/  routes/
```

## 실행
```bash
npm install
npm run dev
```
