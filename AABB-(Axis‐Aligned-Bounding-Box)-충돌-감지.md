### 배경

카테고리화 단계에서는 카테고리 카드를 캔버스 위에서 자유롭게 드래그할 수 있습니다. 그런데 카테고리끼리 겹치면 아래에 깔린 카테고리의 아이디어가 가려지고, 아이디어를 어느 카테고리에 드롭했는지도 헷갈립니다. 그래서 드래그 중에 **다른 카테고리와 겹치는 위치로는 이동하지 못하게** 막기로 했습니다.

카테고리 카드는 회전하지 않는 직사각형이므로, 가장 단순한 충돌 감지 방식인 AABB로 충분하다고 판단했습니다.

### AABB란

AABB는 축 정렬 경계 상자(Axis-Aligned Bounding Box)의 약자로, 2D/3D 공간에서 객체 간의 충돌을 빠르게 감지하는 알고리즘입니다.

축에 정렬된 사각형(또는 직육면체)을 사용하여 충돌을 판단합니다.

### 경계 상자 (Bounding Box)

객체를 감싸는 가장 작은 사각형으로, 4개의 좌표로 정의됩니다

```
┌─────────────────┐  ← top
│                 │
│     객체        │
│                 │
└─────────────────┘  ← bottom
↑                 ↑
left            right
```

```typescript
interface BoundingBox {
  left: number;    // 왼쪽 끝 x 좌표
  right: number;   // 오른쪽 끝 x 좌표
  top: number;     // 위쪽 끝 y 좌표
  bottom: number;  // 아래쪽 끝 y 좌표
}
```

### 충돌 감지 원리

두 사각형이 겹치지 않는 경우는 다음 4가지

1. rect1이 rect2의 왼쪽에 있음: rect1.right < rect2.left
2. rect1이 rect2의 오른쪽에 있음: rect1.left > rect2.right
3. rect1이 rect2의 위쪽에 있음: rect1.bottom < rect2.top
4. rect1이 rect2의 아래쪽에 있음: rect1.top > rect2.bottom

```typescript
const isOverlapping = !(
  rect1.right < rect2.left ||   // 왼쪽에 있지 않고
  rect1.left > rect2.right ||   // 오른쪽에 있지 않고
  rect1.bottom < rect2.top ||   // 위쪽에 있지 않고
  rect1.top > rect2.bottom      // 아래쪽에 있지 않다
);
// = 겹친다
```

비교에 `<`를 썼기 때문에 변이 정확히 맞닿은 경우(`rect1.right === rect2.left`)도 겹침으로 판정합니다.

### 적용: 캔버스 좌표로 경계 상자 만들기

카테고리의 위치(`position.x`, `position.y`)는 캔버스 좌표로 저장되지만, `getBoundingClientRect()`가 돌려주는 크기는 **줌이 적용된 화면 좌표**입니다. 그래서 측정한 크기를 `scale`로 나눠 캔버스 좌표로 맞춘 뒤 경계 상자를 만듭니다.

```typescript
const rect = element.getBoundingClientRect();
sizes.set(category.id, {
  width: rect.width / scale,   // 화면 좌표 → 캔버스 좌표
  height: rect.height / scale,
});
```

드래그 중인 카테고리의 다음 위치로 `rect1`을 만들고, 나머지 카테고리 각각을 `rect2`로 두고 비교합니다. 하나라도 겹치면 그 위치로의 이동을 막습니다.

### 트러블슈팅: 드래그 중 버벅임

#### 증상

충돌 감지를 붙인 뒤 카테고리를 드래그하면 카드가 커서를 부드럽게 따라오지 못하고 끊겼습니다.

#### 원인

처음에는 드래그 이벤트가 올 때마다 모든 카테고리에 대해 `document.querySelector`로 DOM을 찾고 `getBoundingClientRect()`로 크기를 측정했습니다.

- 드래그 중에는 이벤트마다 카드 위치(style)가 바뀝니다. 스타일이 바뀐 직후 `getBoundingClientRect()`로 레이아웃 값을 읽으면, 브라우저는 그 값을 돌려주기 위해 **레이아웃을 동기적으로 다시 계산**해야 합니다(forced synchronous layout).
- 여기에 카테고리 수만큼의 DOM 조회까지 더해져, 연속으로 들어오는 드래그 이벤트마다 이 비용을 치르고 있었습니다.

그런데 카테고리의 **크기는 드래그 중에 바뀌지 않습니다.** 바뀌는 것은 위치뿐입니다. 매번 잴 필요가 없는 값을 매번 재고 있었던 것입니다.

#### 해결

크기를 `useRef`의 `Map`에 캐싱하고, **크기가 바뀔 수 있는 시점에만** 다시 측정하도록 바꿨습니다.

```typescript
const categorySizesRef = useRef<Map<string, { width: number; height: number }>>(new Map());

useEffect(() => {
  const newSizes = new Map();
  categories.forEach((category) => {
    const element = document.querySelector(`[data-category-id="${category.id}"]`);
    if (element) {
      const rect = element.getBoundingClientRect();
      newSizes.set(category.id, { width: rect.width / scale, height: rect.height / scale });
    }
  });
  categorySizesRef.current = newSizes;
}, [categories, ideas, scale]);
```

재측정 조건(의존성 배열)은 다음과 같습니다.

| 의존성 | 이유 |
| --- | --- |
| `categories` | 카테고리 추가·삭제, 제목 변경으로 크기가 달라짐 |
| `ideas` | 카테고리에 아이디어가 들어오거나 빠지면 카드 높이가 달라짐 |
| `scale` | 줌이 바뀌면 화면 좌표 → 캔버스 좌표 환산값이 달라짐 |

`useState`가 아니라 `useRef`를 쓴 이유는, 크기 캐시는 화면에 그리는 값이 아니라 **충돌 계산에만 쓰는 값**이기 때문입니다. 갱신할 때 리렌더를 일으킬 필요가 없습니다.

이제 드래그 중에는 DOM을 전혀 건드리지 않고, 캐시된 숫자끼리의 비교만 수행합니다.

> 개선 전후를 수치로 측정하지는 않았습니다.

### 시간복잡도

- 두 상자 사이의 충돌 검사 1회: **O(1)** (비교 연산 4번)
- 드래그 이벤트 1회: 드래그 중인 카테고리를 나머지 모든 카테고리와 비교하므로 **O(n)** (n = 카테고리 수)

한 이슈의 카테고리 수는 많지 않아 공간 분할(쿼드트리 등) 없이 선형 비교로 충분하다고 판단했습니다. 병목은 비교 연산이 아니라 위의 DOM 측정이었습니다.

### 이후 추가된 개선 (팀원 작업)

- 겹치는 방향으로 드래그하면 완전히 멈추는 대신, x축·y축 중 이동 가능한 축으로 미끄러지도록 개선 (`use-draggable.ts`)
- 이미 겹쳐 있는 상태에서는 충돌 판정을 건너뛰어 카드가 갇히지 않도록 예외 처리 (`use-category-operations.ts`)
