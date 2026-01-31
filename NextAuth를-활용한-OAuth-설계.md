# OAuth 로그인 구현: Auth.js (NextAuth)

Murphy는 인증을 서비스의 중심 기능이 아니라, **의사결정과 협업 흐름을 방해하지 않기 위한 기반 인프라**로 바라본다.

이에 따라 OAuth 로그인 구현에는 Next.js 환경과 자연스럽게 통합되는 **Auth.js(NextAuth)**를 사용했다.

## 전체 인증 흐름 개요

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/6fd57cfd-6cdb-42cd-9c2f-e1e70ca21378" />

Murphy의 OAuth 인증 흐름은 다음 구조를 따른다.

- **User**
    
    브라우저를 통해 로그인 요청을 수행하는 사용자
    
- **Client (NextAuth)**
    
    OAuth Provider와 통신하며 인증 과정을 담당
    
- **Auth Server (Google / GitHub 등)**
    
    실제 사용자 인증을 수행하는 외부 인증 주체
    
- **Resource Server (Murphy Backend)**
    
    인증된 사용자의 세션 정보를 기반으로 리소스 접근을 제어
    

NextAuth는 이 과정에서

1. OAuth Provider와의 인증 수행
2. 토큰 및 세션의 보안 관리
3. 인증된 사용자에 대한 리소스 접근 세션 제공

을 책임진다.

## 토큰 저장 및 조회 전략

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/0d27db91-3729-48fc-baca-66d570164599" />

Murphy는 **JWT 기반 세션 전략**을 사용하며, 토큰의 저장과 조회 과정에서 **보안을 최우선 기준**으로 삼았다.

### 1. 안전한 토큰 저장

- OAuth Provider 인증 완료 후 **JWT 생성**
- JWT는 **HttpOnly Cookie**에 저장
    - JavaScript 접근 불가
    - XSS 공격 방지
- LocalStorage / SessionStorage 사용하지 않음

이를 통해 클라이언트 코드와 인증 토큰을 명확히 분리했다.

### 2. 세션 조회 메커니즘

클라이언트에서는 다음 흐름으로 세션을 사용한다.

- `SessionProvider`가 앱 최초 로딩 시 내부적으로 `getSession()` 호출
- 서버에서 쿠키를 해독해 세션 정보 생성
- 세션 정보를 React Context에 저장
- 이후 컴포넌트에서는 `useSession()`으로 **읽기 전용 접근**

이 구조의 장점은 다음과 같다.

- 세션 조회 시 **추가 네트워크 요청 없음**
- 인증 상태 변화가 전역적으로 자동 반영
- 인증 로직이 UI 코드에 스며들지 않음

## 왜 NextAuth(Auth.js)인가?

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/354c8641-9641-4888-8d1f-49e9c0edfdea" />

### 1. 다양한 OAuth Provider 지원

- Google, GitHub, Naver, Kakao 등 **60개 이상의 OAuth Provider**를 표준화된 방식으로 연동 가능
- Provider 추가/변경 시 인증 구조 전체를 건드릴 필요 없음

### 2. Database Agnostic 구조

NextAuth는 인증 자체를 특정 DB에 강하게 의존하지 않는다.

- Prisma, TypeORM, Drizzle 등 다양한 ORM과 호환
- 현재 Murphy의 **RDB Only 전략**과도 충돌하지 않음
- 인증 저장 구조 변경 시에도 유연한 대응 가능

### 3. 기본 보안 정책 내장

NextAuth는 기본적으로 다음 보안 요소를 제공한다.

- CSRF 토큰 자동 관리
- SameSite / HttpOnly Cookie 설정
- OAuth 표준 플로우 내장

이를 통해 인증 구현에 필요한 **보안 보일러플레이트를 최소화**할 수 있었다.

## Murphy의 인증 철학과의 정합성

Murphy에서 인증은 다음을 위한 수단이다.

- “누가 이 회의에 참여했는지”를 식별
- 투표, 채택 등 **행위의 책임 단위**를 명확히 하기 위함

반면,

- 장기적인 개인화
- 복잡한 권한 체계
- 사용자 계정 관리

는 서비스의 중심이 아니다.

NextAuth 기반 OAuth는

- 로그인은 빠르게
- 인증은 안전하게
- 서비스 로직과는 느슨하게

라는 Murphy의 방향성과 잘 맞는 선택이었다.