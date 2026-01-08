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

### 시간복잡도 

- 단일 충돌 검사: O(1) - 5개의 카테고리가 존재할 때 4번의 연산만 수행한다.
