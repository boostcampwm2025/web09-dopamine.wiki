# API 명세서

이 문서는 현재 프로젝트의 실제 구현 기준(API 라우트/유틸/타입)을 바탕으로 정리한 최신 명세입니다.

## 공통

### Base

- Base URL: `/api`

### 인증/식별

- **로그인 사용자**: NextAuth 세션 사용
- **익명(빠른 이슈)**: 이슈별 쿠키(`issueId` 기반) 사용
- **헤더 기반 우회 인증**: `x-user-id` 헤더를 지원하는 엔드포인트가 있습니다(서버 간 호출/테스트 용도). 내부에서 세션보다 먼저 사용됩니다.

### 공통 응답 형식

모든 JSON 응답은 아래 구조를 따릅니다.

```ts
export interface ApiSuccess<T> {
  success: true;
  data: T;
  error: null;
}

export interface ApiError {
  success: false;
  data: null;
  error: {
    code: string;
    message: string;
  };
}

export type ApiResponse<T> = ApiSuccess<T> | ApiError;
```

#### 성공 예시

```json
{
  "success": true,
  "data": { "id": "abc" },
  "error": null
}
```

#### 실패 예시

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "SOME_ERROR",
    "message": "설명"
  }
}
```

### 공통 에러 코드 예시

- `UNAUTHORIZED`, `UNAUTHORIZED_USER`, `USER_ID_REQUIRED`
- `BAD_REQUEST`, `VALIDATION_FAILED`
- `INTERNAL_ERROR`, `INTERNAL_SERVER_ERROR`, `UNKNOWN_ERROR`
- 각 도메인별 상세 코드(하단 엔드포인트에 표기)

### SSE 공통

- 헤더: `Accept: text/event-stream`
- 응답: `Content-Type: text/event-stream`
- 변경 요청 시, 클라이언트가 가진 SSE 연결을 **자기 자신에게는 전송하지 않도록**
  `x-sse-connection-id` 헤더를 지원합니다(옵션).

---

## 공통 타입 (TS)

```ts
export type IssueStatus = 'BRAINSTORMING' | 'CATEGORIZE' | 'VOTE' | 'SELECT' | 'CLOSE';
export type VoteType = 'AGREE' | 'DISAGREE';

export interface Issue {
  id: string;
  topicId: string | null;
  title: string;
  status: string;
  closedAt: string | null;
  createdAt: string;
  updatedAt: string;
  deletedAt: string | null;
}

export interface IssueMapData {
  id: string;
  title: string;
  status: string;
  createdAt: string;
  updatedAt: string;
}

export interface IssueMember {
  id: string; // userId
  nickname: string;
  role: 'OWNER' | 'MEMBER';
  isConnected: boolean;
}

export interface Idea {
  id: string;
  issueId: string;
  userId: string;
  categoryId: string | null;
  content: string;
  memo: string | null;
  positionX: number | null;
  positionY: number | null;
  agreeCount?: number;
  disagreeCount?: number;
  myVote?: VoteType | null;
  createdAt: string;
  updatedAt: string;
  deletedAt: string | null;
  user?: {
    id: string;
    name: string | null;
    displayName: string | null;
    avatarUrl: string | null;
  };
  issueMember?: {
    nickname: string;
  } | null;
  category?: {
    id: string;
    title: string;
  } | null;
}

export interface Category {
  id: string;
  issueId: string;
  title: string;
  positionX: number | null;
  positionY: number | null;
  width?: number | null;
  height?: number | null;
  createdAt: string;
  updatedAt: string;
  deletedAt: string | null;
}

export interface Project {
  id: string;
  title: string;
  description: string | null;
  ownerId: string | null;
  createdAt: string;
  updatedAt: string;
  deletedAt?: string | null;
}

export interface ProjectListItem extends Project {
  memberCount: number;
}

export interface CreateProjectResponse {
  id: string;
  title: string;
  ownerId: string;
  createdAt: string;
}

export interface ProjectwithTopic {
  id: string;
  owner_id: string;
  title: string;
  description: string | null;
  created_at: string;
  topics: {
    id: string;
    title: string;
    issueCount: number;
  }[];
  members: {
    id: string;
    name: string | null;
    image: string | null;
    role: 'OWNER' | 'MEMBER';
  }[];
}

export interface WordCloudItem {
  word: string;
  count: number;
}
```

---

## 1. 인증/사용자

### 1.1 회원 탈퇴

- 메서드: `DELETE`
- 경로: `/api/auth/withdraw`
- 인증: 로그인 필요
- 응답 타입:

```ts
export interface WithdrawResponse {
  message: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "message": "회원탈퇴가 완료되었습니다." },
  "error": null
}
```

- 상태 코드: `200`, `401`, `500`
- 에러 코드: `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`

### 1.2 내 정보 수정

- 메서드: `PATCH`
- 경로: `/api/users/me`
- 인증: 로그인 필요
- 요청 본문: `{ displayName: string }` (1~10자, trim 적용)
- 응답 타입:

```ts
export interface UpdateMeResponse {
  id: string;
  name: string | null;
  displayName: string | null;
  image: string | null;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "user_1",
    "name": "Kang",
    "displayName": "BK",
    "image": null
  },
  "error": null
}
```

- 상태 코드: `200`, `400`, `401`, `500`
- 에러 코드: `BAD_REQUEST`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`

---

## 2. 프로젝트 (Projects)

### 2.1 프로젝트 목록 조회

- 메서드: `GET`
- 경로: `/api/projects`
- 인증: 로그인 또는 `x-user-id` 필요
- 응답 타입:

```ts
export type GetProjectsResponse = ProjectListItem[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [
    {
      "id": "p1",
      "title": "Alpha",
      "description": null,
      "ownerId": "u1",
      "createdAt": "2025-01-01",
      "updatedAt": "2025-01-01",
      "memberCount": 3
    }
  ],
  "error": null
}
```

- 상태 코드: `200`, `401`, `500`
- 에러 코드: `UNAUTHORIZED`, `PROJECT_LIST_FAILED`

### 2.2 프로젝트 생성

- 메서드: `POST`
- 경로: `/api/projects`
- 인증: 로그인 또는 `x-user-id` 필요
- 요청 본문: `{ title: string, description?: string }`
- 응답 타입:

```ts
export type CreateProjectApiResponse = CreateProjectResponse;
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "p1", "title": "Alpha", "ownerId": "u1", "createdAt": "2025-01-01" },
  "error": null
}
```

- 상태 코드: `201`, `400`, `401`, `500`
- 에러 코드: `TITLE_REQUIRED`, `UNAUTHORIZED`, `PROJECT_CREATE_FAILED`

### 2.3 프로젝트 삭제

- 메서드: `DELETE`
- 경로: `/api/projects`
- 인증: 로그인 또는 `x-user-id` 필요
- 요청 본문: `{ id: string }`
- 응답 타입:

```ts
export interface DeleteProjectResponse {
  ok: boolean;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "ok": true },
  "error": null
}
```

- 상태 코드: `200`, `400`, `401`, `500`
- 에러 코드: `ID_REQUIRED`, `UNAUTHORIZED`, `PROJECT_DELETE_FAILED`

### 2.4 프로젝트 상세 조회

- 메서드: `GET`
- 경로: `/api/projects/[projectId]`
- 인증: 로그인 또는 `x-user-id` 필요
- 응답 타입:

```ts
export type GetProjectResponse = ProjectwithTopic;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "p1",
    "owner_id": "u1",
    "title": "Alpha",
    "description": null,
    "created_at": "2025-01-01",
    "topics": [{ "id": "t1", "title": "Roadmap", "issueCount": 2 }],
    "members": [{ "id": "u1", "name": "Kang", "image": null, "role": "OWNER" }]
  },
  "error": null
}
```

- 상태 코드: `200`, `401`, `404`, `500`
- 에러 코드: `UNAUTHORIZED`, `PROJECT_NOT_FOUND`, `PROJECT_FETCH_FAILED`

### 2.5 프로젝트 수정

- 메서드: `PATCH`
- 경로: `/api/projects/[projectId]`
- 인증: 로그인 또는 `x-user-id` 필요
- 요청 본문: `{ title?: string, description?: string }`
- 응답 타입:

```ts
export type UpdateProjectResponse = Project;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "p1",
    "title": "Alpha v2",
    "description": "desc",
    "ownerId": "u1",
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-02"
  },
  "error": null
}
```

- 상태 코드: `200`, `401`, `500`
- 에러 코드: `UNAUTHORIZED`, `PROJECT_UPDATE_FAILED`

---

## 3. 프로젝트 초대 (Invitations)

### 3.1 초대 링크 생성

- 메서드: `POST`
- 경로: `/api/projects/[projectId]/invitations`
- 요청 본문: `{ emails: string[] }`
- 응답 타입:

```ts
export interface CreateInvitationResponse {
  id: string;
  token: string;
  projectId: string;
  expiresAt: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "inv1", "token": "uuid", "projectId": "p1", "expiresAt": "2025-01-08" },
  "error": null
}
```

- 상태 코드: `201`, `500`
- 에러 코드: `INVITATION_TOKEN_CREATE_FAILED`

### 3.2 초대 수락(프로젝트 참여)

- 메서드: `POST`
- 경로: `/api/projects/[projectId]/members`
- 인증: 로그인 필요
- 요청 본문: `{ token: string }`
- 응답 타입:

```ts
export interface AcceptInvitationResponse {
  projectId: string;
  memberId: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "projectId": "p1", "memberId": "pm1" },
  "error": null
}
```

- 상태 코드: `201`, `400`, `401`
- 에러 코드: `UNAUTHORIZED_USER`, `PROJECT_JOIN_FAILED` 등

### 3.3 프로젝트 나가기

- 메서드: `DELETE`
- 경로: `/api/projects/[projectId]/members/[memberId]`
- 인증: 로그인 또는 `x-user-id` 필요
- 응답 타입:

```ts
export interface LeaveProjectResponse {
  ok: boolean;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "ok": true },
  "error": null
}
```

- 상태 코드: `200`, `401`, `403`, `404`, `500`
- 에러 코드: `UNAUTHORIZED`, `PROJECT_NOT_FOUND`, `PROJECT_OWNER_CANNOT_LEAVE`, `PROJECT_MEMBER_NOT_FOUND`, `LEAVE_PROJECT_FAILED`

---

## 4. 토픽 (Topics)

### 4.1 토픽 생성

- 메서드: `POST`
- 경로: `/api/topics`
- 인증: 로그인 또는 `x-user-id` 필요
- 요청 본문: `{ title: string, projectId: string }`
- 응답 타입:

```ts
export interface CreateTopicResponse {
  id: string;
  title: string;
  projectId: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "t1", "title": "Roadmap", "projectId": "p1" },
  "error": null
}
```

- 상태 코드: `201`, `400`, `401`, `500`
- 에러 코드: `TITLE_REQUIRED`, `PROJECT_ID_REQUIRED`, `UNAUTHORIZED`, `TOPIC_CREATE_FAILED`

### 4.2 토픽 상세 조회

- 메서드: `GET`
- 경로: `/api/topics/[topicId]`
- 응답 타입:

```ts
export interface GetTopicResponse {
  id: string;
  title: string;
  projectId: string;
  createdAt: string;
  updatedAt: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "t1",
    "title": "Roadmap",
    "projectId": "p1",
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-01"
  },
  "error": null
}
```

- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `TOPIC_ID_REQUIRED`, `TOPIC_NOT_FOUND`, `TOPIC_FETCH_FAILED`

### 4.3 토픽 내 이슈 목록

- 메서드: `GET`
- 경로: `/api/topics/[topicId]/issues`
- 응답 타입:

```ts
export type GetTopicIssuesResponse = IssueMapData[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [
    {
      "id": "i1",
      "title": "Login",
      "status": "BRAINSTORMING",
      "createdAt": "2025-01-01",
      "updatedAt": "2025-01-01"
    }
  ],
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `ISSUES_FETCH_FAILED`

### 4.4 토픽 내 이슈 생성

- 메서드: `POST`
- 경로: `/api/topics/[topicId]/issues`
- 인증: 로그인 또는 `x-user-id` 필요
- 요청 본문: `{ title: string }`
- 응답 타입:

```ts
export interface CreateIssueInTopicResponse {
  issueId: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "issueId": "i1" },
  "error": null
}
```

- 상태 코드: `201`, `400`, `401`, `500`
- 에러 코드: `TITLE_REQUIRED`, `UNAUTHORIZED`, `ISSUE_CREATE_FAILED`

### 4.5 토픽 이슈 맵 - 노드 목록

- 메서드: `GET`
- 경로: `/api/topics/[topicId]/nodes`
- 응답 타입:

```ts
export interface IssueNode {
  id: string;
  issueId: string;
  positionX: number;
  positionY: number;
}
export type GetTopicNodesResponse = IssueNode[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [{ "id": "n1", "issueId": "i1", "positionX": 100, "positionY": 200 }],
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `NODES_FETCH_FAILED`

### 4.6 토픽 이슈 맵 - 노드 위치 수정

- 메서드: `PATCH`
- 경로: `/api/topics/[topicId]/nodes/[nodeId]`
- 요청 본문: `{ positionX: number, positionY: number }`
- 응답 타입:

```ts
export type UpdateTopicNodeResponse = IssueNode;
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "n1", "issueId": "i1", "positionX": 120, "positionY": 220 },
  "error": null
}
```

- 상태 코드: `200`, `400`, `500`
- 에러 코드: `POSITION_REQUIRED`, `NODE_UPDATE_FAILED`

### 4.7 토픽 이슈 맵 - 연결 목록

- 메서드: `GET`
- 경로: `/api/topics/[topicId]/connections`
- 응답 타입:

```ts
export interface IssueConnection {
  id: string;
  sourceIssueId: string;
  targetIssueId: string;
  sourceHandle: string | null;
  targetHandle: string | null;
}
export type GetTopicConnectionsResponse = IssueConnection[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [
    {
      "id": "c1",
      "sourceIssueId": "i1",
      "targetIssueId": "i2",
      "sourceHandle": null,
      "targetHandle": null
    }
  ],
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `CONNECTIONS_FETCH_FAILED`

### 4.8 토픽 이슈 맵 - 연결 생성

- 메서드: `POST`
- 경로: `/api/topics/[topicId]/connections`
- 요청 본문: `{ sourceIssueId: string, targetIssueId: string, sourceHandle?: string, targetHandle?: string }`
- 응답 타입:

```ts
export type CreateConnectionResponse = IssueConnection;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "c1",
    "sourceIssueId": "i1",
    "targetIssueId": "i2",
    "sourceHandle": null,
    "targetHandle": null
  },
  "error": null
}
```

- 상태 코드: `201`, `400`, `500`
- 에러 코드: `ISSUE_IDS_REQUIRED`, `CONNECTION_CREATE_FAILED`

### 4.9 토픽 이슈 맵 - 연결 삭제

- 메서드: `DELETE`
- 경로: `/api/topics/[topicId]/connections/[connectionId]`
- 응답 타입:

```ts
export interface DeleteConnectionResponse {
  ok: boolean;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "ok": true },
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `CONNECTION_DELETE_FAILED`

### 4.10 토픽 SSE 스트림

- 메서드: `GET`
- 경로: `/api/topics/[topicId]/events`
- 인증: 로그인 필요
- 응답: `text/event-stream`
- 상태 코드: `200`, `401`
- 주요 이벤트: `issue:status_changed`

---

## 5. 이슈 (Issues)

### 5.1 빠른 이슈 생성 (익명)

- 메서드: `POST`
- 경로: `/api/issues`
- 요청 본문: `{ title: string, nickname: string }`
- 응답 타입:

```ts
export interface CreateQuickIssueResponse {
  issueId: string;
  userId: string;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "issueId": "i1", "userId": "u1" },
  "error": null
}
```

- 부작용: 이슈 쿠키 설정(익명 참여용)
- 상태 코드: `201`, `400`, `500`
- 에러 코드: `NICKNAME_AND_TITLE_REQUIRED`, `ISSUE_CREATE_FAILED`

### 5.2 이슈 상세 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]`
- 응답 타입:

```ts
export type GetIssueResponse = Issue;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "i1",
    "topicId": null,
    "title": "Login",
    "status": "BRAINSTORMING",
    "closedAt": null,
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-01",
    "deletedAt": null
  },
  "error": null
}
```

- 상태 코드: `200`, `404`, `500`
- 에러 코드: `ISSUE_NOT_FOUND`, `ISSUE_FETCH_FAILED`

### 5.3 이슈 상태 변경

- 메서드: `PATCH`
- 경로: `/api/issues/[issueId]/status`
- 요청 본문: `{ status: IssueStatus, selectedIdeaId?: string | null, memo?: string | null }`
- 응답 타입:

```ts
export type UpdateIssueStatusResponse = Issue;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "i1",
    "topicId": "t1",
    "title": "Login",
    "status": "CLOSE",
    "closedAt": "2025-01-05",
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-05",
    "deletedAt": null
  },
  "error": null
}
```

- 부작용:
  - `CLOSE` 상태에서 리포트/워드클라우드 자동 생성
  - SSE 브로드캐스트: `issue:status_changed` (이슈/토픽)
- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `INVALID_ISSUE_STATUS`, `ISSUE_NOT_FOUND`, `ISSUE_STATUS_UPDATE_FAILED`

### 5.4 이슈 SSE 스트림

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/events`
- 인증: 로그인 세션 또는 이슈 쿠키 필요
- 응답: `text/event-stream`
- 상태 코드: `200`, `401`

### 5.5 AI 자동 분류

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/categorize`
- 요청 본문: 없음
- 응답 타입:

```ts
export interface CategorizeIdeasResponse {
  categories: Array<{ id: string }>;
  ideaCategoryMap: Record<string, string>;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "categories": [{ "id": "c1" }], "ideaCategoryMap": { "idea1": "c1" } },
  "error": null
}
```

- 부작용:
  - 기존 카테고리 소프트 삭제
  - 아이디어의 카테고리 재할당
  - SSE 브로드캐스트: `ai_structuring:started`, `ai_structuring:completed`, `category:created`, `idea:moved`
- 상태 코드: `200`, `400`, `500`
- 에러 코드: `NO_IDEAS_TO_CATEGORIZE`, `ISSUE_NOT_FOUND`, `AI_RESPONSE_INVALID`, `AI_CATEGORIZATION_FAILED`

---

## 6. 아이디어 (Ideas)

### 6.1 이슈의 모든 아이디어 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/ideas`
- 쿼리 파라미터: `filter` (`none` | `most-liked` | `need-discussion`)
- 응답 타입:

```ts
export type GetIdeasResponse = Idea[];
export interface GetIdeaFilteredIdsResponse {
  filteredIds: string[];
}
```

- 성공 예시 (전체):

```json
{
  "success": true,
  "data": [
    {
      "id": "idea1",
      "issueId": "i1",
      "userId": "u1",
      "categoryId": null,
      "content": "...",
      "memo": null,
      "positionX": 100,
      "positionY": 200,
      "agreeCount": 1,
      "disagreeCount": 0,
      "createdAt": "2025-01-01",
      "updatedAt": "2025-01-01",
      "deletedAt": null
    }
  ],
  "error": null
}
```

- 성공 예시 (필터):

```json
{
  "success": true,
  "data": { "filteredIds": ["idea1", "idea3"] },
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `IDEA_FETCH_FAILED`

### 6.2 아이디어 생성

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/ideas`
- 요청 본문: `{ content: string, userId: string, positionX?: number, positionY?: number, categoryId?: string | null }`
- 응답 타입:

```ts
export type CreateIdeaResponse = Idea;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "idea1",
    "issueId": "i1",
    "userId": "u1",
    "categoryId": null,
    "content": "...",
    "memo": null,
    "positionX": 100,
    "positionY": 200,
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-01",
    "deletedAt": null
  },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `idea:created`
- 상태 코드: `201`, `500`
- 에러 코드: `IDEA_CREATE_FAILED`

### 6.3 아이디어 상세 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]`
- 응답 타입:

```ts
export interface GetIdeaDetailResponse extends Idea {
  commentCount: number;
  myVote: VoteType | null;
  issueMember: { nickname: string } | null;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "idea1",
    "issueId": "i1",
    "userId": "u1",
    "categoryId": null,
    "content": "...",
    "memo": null,
    "positionX": 100,
    "positionY": 200,
    "commentCount": 2,
    "myVote": "AGREE",
    "issueMember": { "nickname": "BK" },
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-01",
    "deletedAt": null
  },
  "error": null
}
```

- 상태 코드: `200`, `404`, `500`
- 에러 코드: `IDEA_NOT_FOUND`, `IDEA_DETAIL_FETCH_FAILED`

### 6.4 아이디어 이동/카테고리 변경

- 메서드: `PATCH`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]`
- 요청 본문: `{ ideaId: string, positionX?: number, positionY?: number, categoryId?: string | null }`
- 응답 타입:

```ts
export type UpdateIdeaResponse = Idea;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "idea1",
    "issueId": "i1",
    "userId": "u1",
    "categoryId": "c1",
    "content": "...",
    "memo": null,
    "positionX": 300,
    "positionY": 400,
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-02",
    "deletedAt": null
  },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `idea:moved`
- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `IDEA_ID_REQUIRED`, `IDEA_NOT_FOUND`, `IDEA_UPDATE_FAILED`

### 6.5 아이디어 삭제

- 메서드: `DELETE`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]`
- 응답 타입:

```ts
export type DeleteIdeaResponse = null;
```

- 성공 예시:

```json
{
  "success": true,
  "data": null,
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `idea:deleted`
- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `IDEA_ID_REQUIRED`, `IDEA_NOT_FOUND`, `IDEA_DELETE_FAILED`

### 6.6 아이디어 투표

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/vote`
- 요청 본문: `{ voteType: VoteType }`
- 응답 타입:

```ts
export interface VoteResponse {
  agreeCount: number;
  disagreeCount: number;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "agreeCount": 3, "disagreeCount": 1 },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `vote:changed`
- 상태 코드: `200`, `400`, `500`
- 에러 코드: `INVALID_VOTE_REQUEST`, `VOTE_FAILED`

### 6.7 아이디어 선택

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/select`
- 요청 본문: 없음
- 응답 타입:

```ts
export interface SelectIdeaResponse {
  ok: true;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "ok": true },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `idea:selected`
- 상태 코드: `200`, `404`, `500`
- 에러 코드: `IDEA_NOT_FOUND`, `IDEA_SELECTION_BROADCAST_FAILED`

---

## 7. 카테고리 (Categories)

### 7.1 카테고리 목록 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/categories`
- 응답 타입:

```ts
export type GetCategoriesResponse = Category[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [
    {
      "id": "c1",
      "issueId": "i1",
      "title": "UX",
      "positionX": 100,
      "positionY": 100,
      "width": 600,
      "height": 400,
      "createdAt": "2025-01-01",
      "updatedAt": "2025-01-01",
      "deletedAt": null
    }
  ],
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `INTERNAL_ERROR`

### 7.2 카테고리 생성

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/categories`
- 요청 본문: `{ title: string, positionX?: number, positionY?: number, width?: number, height?: number }`
- 응답 타입:

```ts
export type CreateCategoryResponse = Category;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "c1",
    "issueId": "i1",
    "title": "UX",
    "positionX": 100,
    "positionY": 100,
    "width": 600,
    "height": 400,
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-01",
    "deletedAt": null
  },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `category:created`
- 상태 코드: `201`, `400`, `500`
- 에러 코드: `CATEGORY_ALREADY_EXISTS`, `CATEGORY_CREATE_FAILED`

### 7.3 카테고리 수정

- 메서드: `PATCH`
- 경로: `/api/issues/[issueId]/categories/[categoryId]`
- 요청 본문: `{ title?: string, positionX?: number, positionY?: number, width?: number, height?: number }`
- 응답 타입:

```ts
export type UpdateCategoryResponse = Category;
```

- 성공 예시:

```json
{
  "success": true,
  "data": {
    "id": "c1",
    "issueId": "i1",
    "title": "UX",
    "positionX": 120,
    "positionY": 120,
    "width": 600,
    "height": 400,
    "createdAt": "2025-01-01",
    "updatedAt": "2025-01-02",
    "deletedAt": null
  },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `category:updated`
- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `CATEGORY_ALREADY_EXISTS`, `CATEGORY_NOT_FOUND`, `CATEGORY_UPDATE_FAILED`

### 7.4 카테고리 삭제

- 메서드: `DELETE`
- 경로: `/api/issues/[issueId]/categories/[categoryId]`
- 응답 타입:

```ts
export type DeleteCategoryResponse = null;
```

- 성공 예시:

```json
{
  "success": true,
  "data": null,
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `category:deleted`
- 상태 코드: `200`, `404`, `500`
- 에러 코드: `CATEGORY_NOT_FOUND`, `CATEGORY_DELETE_FAILED`

---

## 8. 멤버 (Issue Members)

### 8.1 이슈 멤버 목록 조회 / 닉네임 중복 확인

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/members`
- 쿼리 파라미터: `nickname` (옵션)
- 응답 타입:

```ts
export interface NicknameDuplicateResponse {
  isDuplicate: boolean;
}
export type GetIssueMembersResponse = IssueMember[];
```

- 성공 예시 (중복 확인):

```json
{ "success": true, "data": { "isDuplicate": false }, "error": null }
```

- 성공 예시 (목록):

```json
{
  "success": true,
  "data": [{ "id": "u1", "nickname": "BK", "role": "OWNER", "isConnected": true }],
  "error": null
}
```

- 상태 코드: `200`, `404`, `500`
- 에러 코드: `MEMBERS_NOT_FOUND`, `MEMBERS_FETCH_FAILED`

### 8.2 이슈 참여

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/members`
- 요청 본문: `{ nickname?: string }`
- 응답 타입:

```ts
export interface JoinIssueResponse {
  userId: string;
}
```

- 성공 예시:

```json
{ "success": true, "data": { "userId": "u1" }, "error": null }
```

- 부작용:
  - 익명 참여 시 이슈 쿠키 설정
  - SSE 브로드캐스트 `member:joined`
- 상태 코드: `201`, `400`, `404`, `409`, `500`
- 에러 코드: `NICKNAME_REQUIRED`, `ISSUE_NOT_FOUND`, `NICKNAME_DUPLICATE`, `MEMBER_JOIN_FAILED`

### 8.3 특정 멤버 정보 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/members/[userId]`
- 응답 타입:

```ts
export interface GetIssueMemberResponse {
  id: string;
  nickname: string;
  role: 'OWNER' | 'MEMBER';
}
```

- 성공 예시:

```json
{ "success": true, "data": { "id": "u1", "nickname": "BK", "role": "OWNER" }, "error": null }
```

- 상태 코드: `200`, `404`, `500`
- 에러 코드: `MEMBER_NOT_FOUND`, `MEMBER_FETCH_FAILED`

### 8.4 고유 닉네임 생성

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/members/nickname`
- 응답 타입:

```ts
export interface GenerateNicknameResponse {
  nickname: string;
}
```

- 성공 예시:

```json
{ "success": true, "data": { "nickname": "행복한 고양이" }, "error": null }
```

- 상태 코드: `200`, `500`
- 에러 코드: `NICKNAME_GENERATION_FAILED`

---

## 9. 댓글 (Comments)

### 9.1 댓글 목록 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/comments`
- 응답 타입:

```ts
export interface CommentItem {
  id: string;
  content: string;
  createdAt: string;
  userId?: string;
}
export type GetCommentsResponse = CommentItem[];
```

- 성공 예시:

```json
{
  "success": true,
  "data": [{ "id": "c1", "content": "좋아요", "createdAt": "2025-01-01" }],
  "error": null
}
```

- 상태 코드: `200`, `500`
- 에러 코드: `COMMENT_FETCH_FAILED`

### 9.2 댓글 생성

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/comments`
- 요청 본문: `{ userId: string, content: string }`
- 응답 타입:

```ts
export type CreateCommentResponse = CommentItem;
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "c1", "content": "좋아요", "createdAt": "2025-01-01" },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `comment:created`
- 상태 코드: `201`, `400`, `500`
- 에러 코드: `CONTENT_REQUIRED`, `COMMENT_CREATE_FAILED`

### 9.3 댓글 수정

- 메서드: `PATCH`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/comments/[commentId]`
- 요청 본문: `{ content: string }`
- 응답 타입:

```ts
export type UpdateCommentResponse = CommentItem;
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "id": "c1", "content": "수정됨", "createdAt": "2025-01-01" },
  "error": null
}
```

- 부작용: SSE 브로드캐스트 `comment:updated`
- 상태 코드: `200`, `400`, `404`, `500`
- 에러 코드: `CONTENT_REQUIRED`, `COMMENT_NOT_FOUND`, `COMMENT_UPDATE_FAILED`

### 9.4 댓글 삭제

- 메서드: `DELETE`
- 경로: `/api/issues/[issueId]/ideas/[ideaId]/comments/[commentId]`
- 응답 타입:

```ts
export type DeleteCommentResponse = null;
```

- 성공 예시:

```json
{ "success": true, "data": null, "error": null }
```

- 부작용: SSE 브로드캐스트 `comment:deleted`
- 상태 코드: `200`, `404`, `500`
- 에러 코드: `COMMENT_NOT_FOUND`, `COMMENT_DELETE_FAILED`

---

## 10. 종료 모달 (Close Modal)

### 10.1 종료 모달 열기

- 메서드: `POST`
- 경로: `/api/issues/[issueId]/close-modal`
- 인증: 방장(OWNER) 필요
- 응답 타입:

```ts
export interface CloseModalResponse {
  success: true;
}
```

- 성공 예시:

```json
{ "success": true, "data": { "success": true }, "error": null }
```

- 부작용: SSE 브로드캐스트 `close_modal:opened`
- 상태 코드: `200`, `401`, `403`, `404`
- 에러 코드: `ISSUE_NOT_FOUND`, `USER_ID_REQUIRED`, `OWNER_PERMISSION_REQUIRED`

### 10.2 종료 모달 닫기

- 메서드: `DELETE`
- 경로: `/api/issues/[issueId]/close-modal`
- 인증: 방장(OWNER) 필요
- 응답 타입:

```ts
export type CloseModalCloseResponse = CloseModalResponse;
```

- 성공 예시:

```json
{ "success": true, "data": { "success": true }, "error": null }
```

- 부작용: SSE 브로드캐스트 `close_modal:closed`
- 상태 코드: `200`, `401`, `403`, `404`
- 에러 코드: `ISSUE_NOT_FOUND`, `USER_ID_REQUIRED`, `OWNER_PERMISSION_REQUIRED`

### 10.3 종료 모달 메모 업데이트

- 메서드: `PATCH`
- 경로: `/api/issues/[issueId]/close-modal`
- 인증: 방장(OWNER) 필요
- 요청 본문: `{ memo?: string }`
- 응답 타입:

```ts
export type CloseModalMemoResponse = CloseModalResponse;
```

- 성공 예시:

```json
{ "success": true, "data": { "success": true }, "error": null }
```

- 부작용: SSE 브로드캐스트 `close_modal:memo_updated`
- 상태 코드: `200`, `401`, `403`, `404`
- 에러 코드: `ISSUE_NOT_FOUND`, `USER_ID_REQUIRED`, `OWNER_PERMISSION_REQUIRED`

---

## 11. 리포트 (Reports)

### 11.1 워드클라우드 조회

- 메서드: `GET`
- 경로: `/api/issues/[issueId]/reports/word-cloud`
- 응답 타입:

```ts
export interface WordCloudResponse {
  wordClouds: Array<{ id: string; word: string; count: number | null }>;
}
```

- 성공 예시:

```json
{
  "success": true,
  "data": { "wordClouds": [{ "id": "w1", "word": "아이디어", "count": 3 }] },
  "error": null
}
```

- 상태 코드: `200`, `404`, `500`
- 에러 코드: `REPORT_NOT_FOUND`, `WORD_CLOUD_FETCH_FAILED`

---

## 12. SSE 이벤트 타입

### 이슈 이벤트

- `idea:created`, `idea:moved`, `idea:deleted`, `idea:selected`
- `category:created`, `category:updated`, `category:moved`, `category:deleted`
- `ai_structuring:started`, `ai_structuring:completed`, `ai_structuring:failed`
- `vote:changed`
- `comment:created`, `comment:updated`, `comment:deleted`
- `issue:status_changed`
- `close_modal:opened`, `close_modal:closed`, `close_modal:memo_updated`
- `member:joined`, `member:left`, `online_member:changed`

### 토픽 이벤트

- `issue:status_changed`

---

## 13. 참고

- `IssueStatus`: `BRAINSTORMING | CATEGORIZE | VOTE | SELECT | CLOSE`
- `VoteType`: `AGREE | DISAGREE`
