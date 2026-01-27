## 문제 상황

<img width="631" height="389" alt="스크린샷 2026-01-28 오전 3 13 47" src="https://github.com/user-attachments/assets/7acc5fc3-3af8-42bd-909d-eb04f831e523" />


- 카테고리(Category) 내부에 위치한 아이디어 카드에서 댓글 컴포넌트를 열었을 때, Stacking Context(쌓임 맥락) 문제로 인해 댓글 창이 이웃한 다른 카테고리 영역 밑으로 가려지는 현상 발생
- DOM 구조상 `카테고리 > 아이디어 카드 > 댓글 컴포넌트` 순서로 중첩되어 있음. 
- 부모 요소인 카테고리가 생성한 Stacking Context 내에 갇혀 있기 때문에, 자식인 댓글 컴포넌트의 `z-index`를 아무리 높여도 이웃한(형제 레벨의) 다른 카테고리보다 위로 올라올 수 없음.

<br />

---


## 해결 방법 1 - React Portal 사용
- Portal을 사용하여 부모 요소와의 의존성 제거

### 문제
- 아이디어 카드를 이동해도 댓글 컴포넌트가 함께 움직이지 않음

### 해결
- 댓글 버튼 기준 getBoundingClientRect()로 viewport 기준 좌표 계산
- 아래 이벤트를 통해 실시간 위치 추적
 - ResizeObserver (뷰포트 변경)
 - scroll 이벤트
 - MutationObserver (카테고리/아이디어 이동)
 - setInterval(50ms) (드래그 중 빠른 변화 대응)

<br />

---


## 해결 방법 2 - CommentLayer
- `해결 방법 1`은 `setInterval`을 통해 지속적으로 위치를 계산하고 있었기 때문에 댓글 컴포넌트가 활성화되면 아이디어 카드와 댓글 컴포넌트가 무한히 리렌더링되는 문제 발생
- Portal을 제거하고, `CanvasViewport`에 `CommentLayer` 컴포넌트를 추가하여 레이어에 댓글 컴포넌트를 렌더링하는 방식으로 변경
- Canvas 좌표계 영역에 있기 때문에 scale 값을 따로 props로 전달하지 않아도 줌/팬(Zoom/Pan) 스케일링이 자동으로 반영, 아이디어 카드에 따라 댓글 컴포넌트가 움직임

### 구현 중 문제와 해결 - 복잡한 위치 계산
- Canvas에 위치하기 때문에 정확한 위치 값을 계산하기 어려움(`Canvas Viewport`와 `Window Viewport` 간의 계산 필요).
- Canvas의 Viewport 위치, 아이디어 카드의 위치(Map), 클릭한 아이디어 카드 위치에 따라 계산된 댓글 컴포넌트의 위치를 전역으로 관리하여 사용

### 문제 - 동기화 한계
- 아이디어 카드의 위치가 변경되었을 때는 잘 적용되었지만, 부모 요소인 카테고리가 움직였을 때는 그 안에 있는 아이디어의 위치가 변경되지 않아 댓글 컴포넌트의 위치가 변경되지 않음
- `MutationObserver`를 통해 카테고리 이동에 따라 댓글 컴포넌트도 함께 움직이게 구현했으나, 아이디어 카드가 A 카테고리에서 B 카테고리로 이동했을 때, 기존 카테고리에 남겨진 아이디어 카드(형제 요소)들의 위치가 즉시 반영되지 않아 댓글 컴포넌트의 위치가 업데이트 되지 않는 문제가 발생


<br />

---


## 해결 방법 3 - 카테고리 카드 z-index 제어
- 현재 카테고리 카드의 경우 `overflow:hidden` 속성이 없어서 가능한 해결 방법.
- 댓글 컴포넌트가 활성화된 아이디어 카드가 있는 경우, 해당 아이디어가 속한 카테고리의 z-index를 일시적으로 다른 카테고리 보다 높게 설정하여 다른 카테고리에 가려지지 않게 하여 문제 해결
- 기존에 CommentLayer에 렌더하던 댓글 컴포넌트를 다시 아이디어 카드 안에서 렌더링되도록 수정
- 댓글 컴포넌트에 `position:absolute` 속성 적용, 아이디어 카드에 `position:relative` 속성 적용
- 별다른 동기화 로직 없이 댓글 컴포넌트가 아이디어 카드를 따라다님

[<img width="620" height="388" alt="스크린샷 2026-01-28 오전 3 14 36" src="https://github.com/user-attachments/assets/0d59a096-b994-472f-87f1-2055ae4205e0" />](https://github.com/user-attachments/assets/8387d273-14f0-417d-8ea2-2bcca76e1c3f)


