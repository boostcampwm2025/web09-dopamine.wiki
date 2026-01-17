
<img width="800" height="1000" alt="Mermaid Chart - Create complex, visual diagrams with text -2026-01-17-172806" src="https://github.com/user-attachments/assets/6aadd762-dee9-4227-9703-ad3bada53636" />


## 📌 Enums (열거형)

- 데이터베이스에서 사용되는 열거형 타입 정의

Enum Name | Values | Description
-- | -- | --
IssueStatus | BRAINSTORMING, CATEGORIZE, VOTE, SELECT, CLOSE | 이슈의 진행 상태
VoteType | AGREE, DISAGREE | 투표 유형 (찬성/반대)
IssueRole | OWNER, MEMBER | 이슈 내 참여자의 역할

## 🏗 Models (테이블 명세)
### 1. User (사용자)
- Table Name: users
- Description: 서비스 사용자 정보

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 사용자 고유 ID
email | email | VarChar(255) | Unique, Nullable | 이메일 주소
name | name | VarChar(30) | Nullable | 사용자 실명
displayName | display_name | VarChar(30) | Nullable | 표시 이름 (닉네임)
provider | provider | VarChar(30) | Nullable | 소셜 로그인 제공자
avatarUrl | avatar_url | VarChar(2048) | Nullable | 프로필 이미지 URL
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 2. Project (프로젝트)
- Table Name: projects
- Description: 사용자가 생성한 프로젝트

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 프로젝트 고유 ID
ownerId | owner_id | Char(36) | FK | 프로젝트 소유자 (users.id)
title | title | VarChar(255) | Required | 프로젝트 제목
description | description | Text | Nullable | 프로젝트 설명
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 3. ProjectMember (프로젝트 멤버)
- Table Name: project_members
- Description: 프로젝트에 소속된 멤버

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 멤버십 고유 ID
userId | user_id | Char(36) | FK | 사용자 ID (users.id)
projectId | project_id | Char(36) | FK | 프로젝트 ID (projects.id)
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 4. Topic (토픽)
- Table Name: topics
- Description: 프로젝트 내의 대주제

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 토픽 고유 ID
projectId | project_id | Char(36) | FK | 프로젝트 ID (projects.id)
title | title | VarChar(255) | Required | 토픽 제목
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 5. Issue (이슈)
- Table Name: issues
- Description: 토픽 하위의 구체적인 안건

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 이슈 고유 ID
topicId | topic_id | Char(36) | FK, Nullable | 토픽 ID (topics.id)
title | title | VarChar(255) | Required | 이슈 제목
status | status | IssueStatus | Default(BRAINSTORMING) | 이슈 상태
closedAt | closed_at | DateTime | Nullable | 이슈 종료일
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 6. IssueMember (이슈 멤버)
- Table Name: issue_members
- Description: 이슈에 참여하는 멤버 및 역할

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 멤버십 고유 ID
issueId | issue_id | Char(36) | FK | 이슈 ID (issues.id)
userId | user_id | Char(36) | FK | 사용자 ID (users.id)
role | role | IssueRole | Default(MEMBER) | 참여 역할
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 7. IssueConnection (이슈 연결)
- Table Name: issue_connections
- Description: 이슈 간의 관계 정의 (Self-Relation)

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 연결 고유 ID
issueAId | issue_a_id | Char(36) | FK | 연결된 이슈 A (issues.id)
issueBId | issue_b_id | Char(36) | FK | 연결된 이슈 B (issues.id)
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 8. Category (카테고리)
- Table Name: categories
- Description: 이슈 내 아이디어 분류를 위한 카테고리

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 카테고리 고유 ID
issueId | issue_id | Char(36) | FK | 이슈 ID (issues.id)
title | title | VarChar(255) | Required | 카테고리 명
positionX | position_x | Float | Nullable | 시각화 X 좌표
positionY | position_y | Float | Nullable | 시각화 Y 좌표
width | width | Float | Nullable | 시각화 너비
height | height | Float | Nullable | 시각화 높이
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 9. Idea (아이디어)
- Table Name: ideas
- Description: 이슈에 대해 등록된 아이디어

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 아이디어 고유 ID
issueId | issue_id | Char(36) | FK | 이슈 ID (issues.id)
userId | user_id | Char(36) | FK | 작성자 ID (users.id)
categoryId | category_id | Char(36) | FK, Nullable | 카테고리 ID (categories.id)
content | content | Text | Required | 아이디어 내용
positionX | position_x | Float | Nullable | 시각화 X 좌표
positionY | position_y | Float | Nullable | 시각화 Y 좌표
agreeCount | agreeCount | Int | Default(0) | 찬성 수
disagreeCount | disagreeCount | Int | Default(0) | 반대 수
isSelected | is_selected | Boolean | Default(false) | 최종 선정 여부
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 10. Comment (댓글)
- Table Name: comments
- Description: 아이디어에 대한 댓글

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 댓글 고유 ID
ideaId | idea_id | Char(36) | FK | 아이디어 ID (ideas.id)
userId | user_id | Char(36) | FK | 작성자 ID (users.id)
content | content | Text | Required | 댓글 내용
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 11. Vote (투표)
- Table Name: votes
- Description: 아이디어에 대한 투표 기록

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 투표 고유 ID
ideaId | idea_id | Char(36) | FK | 아이디어 ID (ideas.id)
userId | user_id | Char(36) | FK | 투표자 ID (users.id)
type | type | VoteType | Required | 투표 유형 (AGREE/DISAGREE)
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 12. Report (보고서)
- Table Name: reports
- Description: 이슈 종료 후 생성되는 보고서

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 보고서 고유 ID
issueId | issue_id | Char(36) | FK | 관련 이슈 ID (issues.id)
selectedIdeaId | selected_idea_id | Char(36) | FK, Nullable | 선정된 아이디어 ID (ideas.id)
memo | memo | Text | Nullable | 추가 메모
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)

### 13. WordCloud (워드클라우드)
- Table Name: word_clouds
- Description: 보고서 내 키워드 분석 데이터

Field (Logical) | Column (Physical) | Type | Attributes | Description
-- | -- | -- | -- | --
id | id | Char(36) | PK, UUID | 워드클라우드 ID
reportId | report_id | Char(36) | FK | 보고서 ID (reports.id)
word | word | VarChar(255) | Required | 단어 (키워드)
count | count | Int | Nullable | 빈도수
createdAt | created_at | DateTime | Default(now) | 생성일
updatedAt | updated_at | DateTime | UpdatedAt | 수정일
deletedAt | deleted_at | DateTime | Nullable | 삭제일 (Soft Delete)


