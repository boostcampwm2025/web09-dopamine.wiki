> ### 1️⃣ 이번주 해야할 사항

> 📍 **이번주 목표: 브로드캐스팅 구현 및 서버 연동**


- **이번주 MC: 이신욱**

### 지난주에서 밀린 할 일

- Status 문자열 > 상수로 변경
- 현재 투표를 하지 않아도 ‘다음’ 버튼으로 넘어갈 수 있어 보임
- 이슈 종료 버튼 클릭하고 모달이 뜨면 이슈 종료 버튼이 사라지는 문제
    - 기존엔 모달 닫기 기능을 막았는데 가능하게 하면서 생긴 문제


- summary 페이지에서 이슈 페이지로 이동 시 상태 종료로 업데이트가 안되는 문제
- 이슈 채택에서 호버 시에 효과가 없다
- 현재 하단의 회색 안내 문구가 **단계별로 바뀐다는 점이 잘 인지되지 않음**
- 투표 단계 진입 시 투표 UI가 바로 보이게 할 것인가? (투표 시작 버튼 없애기)
- 채택 페이지에서 투표 필터 보이게 하기
- 투표 페이지에서는 투표 필터 없애고 댓글 많은 것 시각화
- 투표 종료/시작 버튼 없애기

### 논의 필요

- 삭제 버튼 사라지는 시점 정하기
    - 브레인스토밍 단계 지나면 없애기
- issue page 리팩토링 → `신욱님`
- 이슈 투표 기능 filter 동점 이슈 로직 변경
    - 3개까지 표 하는데, 동점인 경우 모두 표시 → 동점인 게 아주 많은 경우… 문제
    - 찬성0표, 반대0표인 건 표시 안하기
- 이슈 filter 된 이슈 UI 변경
    - 구현하는 사람에게 맡기기?
- 브로드캐스팅 관련
    - **SSE**
- `최대 찬성` 필터링 시 `찬성-반대`가 큰 순서가 아닌 `찬성`이 많은 순서로 정렬되는 이슈
    - 필터 추가를 하는게 좋을 것 같음 (찬반순, 찬성순, 논의 필요)
- 지금 단계에서 눌러야 하는 버튼들을 헤더에서 따로 분리하기
    - 플로팅 바?
    - 혹은 아이디어 추가 자리에 넣기

<img width="688" height="401" alt="스크린샷 2026-01-19 오전 1 49 31" src="https://github.com/user-attachments/assets/1c549288-4ebb-42a2-8227-55ba94b33c13" />

- 단계가 바껴서 추가된 버튼 색상 변경하는 방식으로 결정


> ### 2️⃣ 태스크 분배

### 지난 할 일

- 현재 투표를 하지 않아도 ‘다음’ 버튼으로 넘어갈 수 있어 보임
- 투표 단계 진입 시 투표 UI가 바로 보이게 할 것인가? (투표 시작 버튼 없애기)
- 투표 페이지에서는 투표 필터 없애고 댓글 많은 것 시각화
- 투표 종료/시작 버튼 없애기

- 이슈 채택 페이지 filter 동점 이슈 로직 변경
    - 찬성0표, 반대0표인 건 표시 안하기 → 이미 PR로 올라와있음
    - 가끔 동점인 경우 모두 표시되지 않음
- 이슈 채택에서 호버 시에 효과가 없다
- 채택 페이지에서 투표 필터 보이게 하기
- 이슈 filter 된 이슈 UI 변경
    - 신욱님이 구현해두신 스타일 사용
- `최대 찬성` 필터링 시 `찬성-반대`가 큰 순서가 아닌 `찬성`이 많은 순서로 정렬되는 이슈
    - 필터 추가를 하는게 좋을 것 같음 (찬반순, 찬성순, 논의 필요)
- 이슈 종료 버튼 클릭하고 모달이 뜨면 이슈 종료 버튼이 사라지는 문제
    - 기존엔 모달 닫기 기능을 막았는데 가능하게 하면서 생긴 문제

---

### 이번주 할 일

- Redis 설계
    
    ```tsx
    user:{userId}                   ← 사용자 정보 (Hash)
    
    issue:{issueId}                 ← 이슈 메타 정보 (Hash)
    issue:{issueId}:users           ← 이슈 참여 사용자 목록 (Set)
    issue:{issueId}:ideas           ← 이슈에 속한 아이디어 목록 (Set)
    issue:{issueId}:categories      ← 이슈에 속한 카테고리 목록 (Set)
    
    idea:{ideaId}                   ← 아이디어 정보 (Hash)
    category:{categoryId}           ← 카테고리 정보 (Hash)
    
    vote:{issueId}:{ideaId}         ← 아이디어별 투표 수 (Hash)
    // vote:{issueId}:{ideaId}:users   ← 해당 아이디어에 투표한 사용자 (Set)
    ```
    
- 백엔드 연결이 먼저
- 브로드 캐스팅 SSE 초기 설정
    - 백엔드: api
    - 클라이언트: 이벤트 소스 연결
- 기존 것 모두 구현되면, SSE 추가 및 반영 (백엔드 API가 모두 나와야겠네요)
- 메인 페이지에서 랜덤 이슈 배정 (빠른 이슈 생성)
- 닉네임 모달 및 적용 + 방장 권한 검증 로직
- 사이드바에도 상태 반영
- summary 페이지 워드 클라우드

- 방 생성 (빠른 이슈 생성) → `다형`
    - 방 ID 및 메타정보 설정, 사용자도…
    - 지금 단계에서 눌러야 하는 버튼들을 헤더에서 스타일 변경
    - Status 문자열 > 상수로 변경
- 브레인 스토밍 → `성원`
    - 아이디어 생성/삭제
    - 본인이 낸 아이디어와, 다른 사람의 아이디어 구분해야 함
    - 삭제 버튼 사라지는 시점 정하기
        - 브레인스토밍 단계 지나면 없애기
    - 현재 하단의 회색 안내 문구가 **단계별로 바뀐다는 점이 잘 인지되지 않음**
- 카테고리화 → `건우`
    - 카테고리 생성/수정/삭제
    - 카테고리 간 아이디어 이동
    - AI 카테고리화 결과를 저장하는 로직 필요
    - 엔터 눌렀을 때 API 호출해서 DB 반영
- 투표 & 채택 → `보경`
    - 투표: 투표 수 반영…
    - 채택: 필터 계산 로직 → 백엔드로 이동
    - 채택: 채택된 아이디어
- 종료 → `신욱`
    - issue page 리팩토링
    - 종료되면 mysql로 넘겨야함…
    - 종료되면 리포트 테이블 만들어야함
    - 워드클라우드 돌려야함
    - summary 페이지에서 이슈 페이지로 이동 시 상태 종료로 업데이트가 안되는 문제


- 수요일에 태스크 랜덤으로 분배
- 마클 끝나고 모여서 Redis 스키마 확정하기

## Redis 설계

<h2>User</h2>
<pre><code>issue:{issueId}:user:{userId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>id
display_name
role             ← owner | member
joined_at
</code></pre>
<h2>Issue</h2>
<pre><code>issue:{issueId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>id
title
status          ← BRAINSTORMING / CATEGORIZE / VOTE / SELECT / CLOSE
created_at
updated_at
</code></pre>
<h2>Idea</h2>
<pre><code>idea:{ideaId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>id
user_id
category_id     ← null 가능
content
position_x
position_y
created_at
updated_at
</code></pre>
<h3>이슈 → 아이디어 목록</h3>
<pre><code>issue:{issueId}:ideas
</code></pre>
<p><strong>Type</strong>: <code>Set</code></p>
<pre><code>{ideaId}
</code></pre>
<h2>Category</h2>
<pre><code>category:{categoryId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>id
issue_id
title
position_x
position_y
width
height
created_at
updated_at
</code></pre>
<h3>이슈 → 카테고리 목록</h3>
<pre><code>issue:{issueId}:categories
</code></pre>
<p><strong>Type</strong>: <code>Set</code></p>
<pre><code>{categoryId}
</code></pre>
<h3>카테고리 → 아이디어 목록</h3>
<pre><code>cateory:{categoryId}:ideas
</code></pre>
<p><strong>Type</strong>: <code>Set</code></p>
<pre><code>{ideaId}
</code></pre>
<h2>Vote (아이디어별 집계)</h2>
<pre><code>vote:{issueId}:{ideaId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>agree_count
disagree_count
</code></pre>
<h3>유저별 투표 여부 (중복 방지) → 어떤 유저가 어떤 vote를 했는지에 관한 정보가 없음</h3>
<pre><code>// vote:issueId:{issueId}:idea:{ideaId}:users
idea:{ideaId}:votes:users
</code></pre>
<p><strong>Type</strong>: <code>Set</code></p>
<pre><code>{userId}
</code></pre>
<h2>Comment</h2>
<pre><code>comment:{commentId}
</code></pre>
<p><strong>Type</strong>: <code>Hash</code></p>
<pre><code>id
idea_id
user_id
content
created_at
updated_at
</code></pre>
<h3>아이디어 → 댓글 목록</h3>
<pre><code>idea:{ideaId}:comments
</code></pre>
<p><strong>Type</strong>: <code>List</code></p>
<pre><code>{commentId}
</code></pre>

분류 | Key 패턴 | 데이터 타입 | 필드 / 구성요소 | 설명
-- | -- | -- | -- | --
User (In Issue) | issue:{issueId}:user:{userId} | Hash | id, display_name, role | 이슈 내 참여자 정보 (role: owner/member)
Issue | issue:{issueId} | Hash | id, title, status, created_at, updated_at | 이슈 메인 정보 (status: BRAINSTORMING 등)
Issue Ideas | issue:{issueId}:ideas | Set | {ideaId} | 해당 이슈에 등록된 아이디어 ID 목록
Issue Categories | issue:{issueId}:categories | Set | {categoryId} | 해당 이슈에 생성된 카테고리 ID 목록
Idea | idea:{ideaId} | Hash | id, user_id, category_id, content, pos_x, pos_y, dates | 아이디어 상세 정보 (좌표 포함)
Idea Comments | idea:{ideaId}:comments | List | {commentId} | 아이디어에 달린 댓글 ID 목록 (순서 보장)
Category | category:{categoryId} | Hash | id, issue_id, title, pos_x, pos_y, width, height, dates | 카테고리 상세 정보 (좌표/크기 포함)
Category Ideas | category:{categoryId}:ideas | Set | {ideaId} | 특정 카테고리에 속한 아이디어 ID 목록
Vote (Count) | vote:{issueId}:{ideaId} | Hash | agree_count, disagree_count | 아이디어별 찬성/반대 개수 집계
Vote (History) | idea:{ideaId}:votes:users | Set | {userId} | 중복 투표 방지용 (투표한 유저 ID 저장)
Comment | comment:{commentId} | Hash | id, idea_id, user_id, content, created_at, updated_at | 댓글 상세 내용


<!-- notionvc: bb7241cf-581c-4bad-b463-02da56a5adcc -->