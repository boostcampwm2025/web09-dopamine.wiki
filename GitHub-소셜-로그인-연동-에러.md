### 1. 문제 현상


NextAuth(Auth.js)와 Prisma Adapter를 사용하여 GitHub 소셜 로그인을 연동할 때, 아래와 같은 PrismaClientValidationError가 발생하며 로그인이 실패함.

<img width="693" height="51" alt="스크린샷 2026-01-21 오후 10 47 58" src="https://github.com/user-attachments/assets/1ce1b0d3-45d4-47fc-aa45-1b77dd4027eb" />


### 2. 원인

- GitHub OAuth는 인증 응답 시 refresh_token의 유효 기간을 나타내는 refresh_token_expires_in 필드를 함께 반환함.
- NextAuth의 Prisma Adapter는 Provider(GitHub)가 반환한 모든 토큰 정보를 Account 테이블에 저장하려고 시도함.


기본 Prisma Schema(schema.prisma)의 Account 모델에는 `refresh_token_expires_in` 컬럼이 정의되어 있지 않아, 존재하지 않는 컬럼에 값을 넣으려다 에러가 발생함.



### 3. 해결


`prisma/schema.prisma`파일의 Account 모델에 해당 필드를 추가하고 마이그레이션을 진행.


```prisma

model Account {
  // ... 기존 필드들
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?

  // GitHub 호환성을 위해 추가
  refresh_token_expires_in Int? 
}
```

마이그레이션 진행

```bash
npx prisma migrate dev --name add_refresh_token_expires_in
```
