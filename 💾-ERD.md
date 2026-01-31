<img width="800" alt="Model Mapping Triangle Flow-2026-01-31-051049" src="https://github.com/user-attachments/assets/6b0e80fa-85ab-4176-8eed-825778db376c" />

---

## Enums (열거형)

*   **IssueStatus**: 이슈 진행 상태 (BRAINSTORMING, CATEGORIZE, VOTE, SELECT, CLOSE)
*   **VoteType**: 투표 유형 (AGREE, DISAGREE)
*   **IssueRole**: 이슈 내 역할 (OWNER, MEMBER)

| Enum Name | Values | Description |
| :--- | :--- | :--- |
| **IssueStatus** | BRAINSTORMING, CATEGORIZE, VOTE, SELECT, CLOSE | 이슈 진행 상태 |
| **VoteType** | AGREE, DISAGREE | 투표 유형 |
| **IssueRole** | OWNER, MEMBER | 이슈 내 역할 |

## Modules (테이블 명세)

### 1. User (users)

*   **Table Name**: users
*   **Description**: 서비스 사용자 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 사용자 고유 ID (UUID) |
| name | name | VarChar(30) | | 사용자 이름 |
| email | email | VarChar(255) | Unique | 이메일 주소 |
| emailVerified | email_verified | DateTime | | 이메일 인증 일시 |
| image | avatar_url | VarChar(2048) | | 프로필 이미지 URL |
| displayName | display_name | VarChar(30) | | 표시용 닉네임 |
| provider | provider | VarChar(30) | | 로그인 제공자 (Google, etc.) |
| createdAt | created_at | DateTime | Default(now) | 생성 일시 |
| updatedAt | updated_at | DateTime | UpdatedAt | 수정 일시 |
| deletedAt | deleted_at | DateTime | | 삭제 일시 (Soft Delete) |

### 2. Account (accounts)

*   **Table Name**: accounts
*   **Description**: OAuth 인증 계정 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 계정 고유 ID |
| userId | user_id | Char(36) | FK | 연결된 사용자 ID |
| type | type | String | | 계정 유형 |
| provider | provider | String | | 제공자 |
| providerAccountId| provider_account_id| String | | 제공자 측 계정 ID |
| refreshToken | refresh_token | Text | | 리프레시 토큰 |
| accessToken | access_token | Text | | 액세스 토큰 |

### 3. Session (sessions)

*   **Table Name**: sessions
*   **Description**: 사용자 세션 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 세션 ID |
| sessionToken | session_token | String | Unique | 세션 토큰 |
| userId | user_id | Char(36) | FK | 세션 사용자 ID |
| expires | expires | DateTime | | 만료 일시 |

### 4. Project (projects)

*   **Table Name**: projects
*   **Description**: 프로젝트(워크스페이스) 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 프로젝트 ID |
| ownerId | owner_id | Char(36) | FK | 소유자 User ID |
| title | title | VarChar(255) | | 프로젝트 제목 |
| description | description | Text | | 프로젝트 설명 |
| createdAt | created_at | DateTime | Default(now) | 생성 일시 |
| updatedAt | updated_at | DateTime | UpdatedAt | 수정 일시 |

### 5. ProjectMember (project_members)

*   **Table Name**: project_members
*   **Description**: 프로젝트 멤버십 매핑 (N:M)

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 멤버십 ID |
| userId | user_id | Char(36) | FK | 사용자 ID |
| projectId | project_id | Char(36) | FK | 프로젝트 ID |

### 6. Topic (topics)

*   **Table Name**: topics
*   **Description**: 프로젝트 내 주제 그룹

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 토픽 ID |
| projectId | project_id | Char(36) | FK | 속한 프로젝트 ID |
| title | title | VarChar(255) | | 토픽 제목 |

### 7. Issue (issues)

*   **Table Name**: issues
*   **Description**: 개별 논의 이슈

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 이슈 ID |
| topicId | topic_id | Char(36) | FK | 연결된 토픽 ID |
| title | title | VarChar(255) | | 이슈 제목 |
| status | status | Enum | Default(BRAINSTORMING) | 이슈 상태 |
| closedAt | closed_at | DateTime | | 종료 일시 |

### 8. IssueMember (issue_members)

*   **Table Name**: issue_members
*   **Description**: 이슈 참여자 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 참여 ID |
| issueId | issue_id | Char(36) | FK | 이슈 ID |
| userId | user_id | Char(36) | FK | 사용자 ID |
| nickname | nickname | VarChar(30) | | 이슈 내 닉네임 |
| role | role | Enum | Default(MEMBER) | 참여 역할 |

### 9. Idea (ideas)

*   **Table Name**: ideas
*   **Description**: 이슈 내 아이디어/의견

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 아이디어 ID |
| issueId | issue_id | Char(36) | FK | 속한 이슈 ID |
| userId | user_id | Char(36) | FK | 작성자 ID |
| categoryId | category_id | Char(36) | FK | 카테고리 ID |
| content | content | Text | | 내용 |
| agreeCount | agreeCount | Int | Default(0) | 찬성 수 |
| disagreeCount| disagreeCount | Int | Default(0) | 반대 수 |
| isSelected | is_selected | Boolean | Default(false) | 채택 여부 |

### 10. Vote (votes)

*   **Table Name**: votes
*   **Description**: 아이디어에 대한 투표

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 투표 ID |
| ideaId | idea_id | Char(36) | FK | 대상 아이디어 ID |
| userId | user_id | Char(36) | FK | 투표자 ID |
| type | type | Enum | | 투표 유형 (찬/반) |

### 11. Comment (comments)

*   **Table Name**: comments
*   **Description**: 아이디어에 대한 댓글

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 댓글 ID |
| ideaId | idea_id | Char(36) | FK | 대상 아이디어 ID |
| userId | user_id | Char(36) | FK | 작성자 ID |
| content | content | Text | | 댓글 내용 |

### 12. Category (categories)

*   **Table Name**: categories
*   **Description**: 아이디어 분류 카테고리

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 카테고리 ID |
| issueId | issue_id | Char(36) | FK | 속한 이슈 ID |
| title | title | VarChar(255) | | 카테고리명 |

### 13. Report (reports)

*   **Table Name**: reports
*   **Description**: 이슈 결과 리포트

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 리포트 ID |
| issueId | issue_id | Char(36) | FK | 대상 이슈 ID |
| selectedIdeaId| selected_idea_id| Char(36)| FK | 최종 선정된 아이디어 |
| memo | memo | Text | | 메모/요약 |

### 14. WordCloud (word_clouds)

*   **Table Name**: word_clouds
*   **Description**: 리포트용 워드클라우드 데이터

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | ID |
| reportId | report_id | Char(36) | FK | 리포트 ID |
| word | word | VarChar(255) | | 단어 |
| count | count | Int | | 빈도수 |

### 15. IssueNode (issue_nodes)

*   **Table Name**: issue_nodes
*   **Description**: 이슈의 그래프 노드 시각화 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 노드 ID |
| issueId | issue_id | Char(36) | FK, Unique | 연결된 이슈 ID |
| positionX | position_x | Float | | X 좌표 |
| positionY | position_y | Float | | Y 좌표 |

### 16. IssueConnection (issue_connections)

*   **Table Name**: issue_connections
*   **Description**: 이슈 간의 연결 선(Edge) 정보

| Field (Logical) | Column (Physical) | Type | Attributes | Description |
| :--- | :--- | :--- | :--- | :--- |
| id | id | Char(36) | PK | 연결 ID |
| sourceIssueId | source_issue_id | Char(36) | FK | 시작 이슈 |
| targetIssueId | target_issue_id | Char(36) | FK | 도착 이슈 |
| sourceHandle | source_handle | VarChar(20) | | 시작점 핸들 |
| targetHandle | target_handle | VarChar(20) | | 도착점 핸들 |