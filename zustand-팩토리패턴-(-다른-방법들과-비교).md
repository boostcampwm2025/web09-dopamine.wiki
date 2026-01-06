### zustand 스토어 코드

```typescript
// 1. 팩토리 함수: 스토어를 생성하는 함수
const createIdeaCardStackStore = (issueId: string) => {
  return create<IdeaCardStackState>()(
    persist(
      (set, get) => ({
        cardStack: [],
        bringToFront: (cardId) => { /* ... */ },
        // ...
      }),
      {
        name: `idea-card-stack-storage-${issueId}`, // issueId별로 다른 storage
      }
    )
  );
};

// 2. 캐시: 생성된 스토어를 저장
const storeCache = new Map<string, ReturnType<typeof createIdeaCardStackStore>>();

// 3. 훅: 필요할 때 스토어를 가져오거나 생성
export const useIdeaCardStackStore = (issueId: string = 'default') => {
  if (!storeCache.has(issueId)) {
    storeCache.set(issueId, createIdeaCardStackStore(issueId)); 
  }
  return storeCache.get(issueId)!();
};
```


## 이점


### 1. 데이터 격리

```typescript
// Issue A의 카드 스택
useIdeaCardStackStore('issue-A').cardStack; // [card1, card2]

// Issue B의 카드 스택 (완전히 독립적)
useIdeaCardStackStore('issue-B').cardStack; // [card3, card4]
```
- 각 이슈마다 독립적인 z-index 스택 관리
- 다른 이슈의 데이터에 영향을 주지 않는다

### 2. 동적 생성

```typescript
// 런타임에 필요할 때만 스토어 생성
const newIssueStore = useIdeaCardStackStore('new-issue-123');
```
- 미리 모든 스토어를 만들 필요 없다
- -> 메모리 효율적

### 3. 캐싱을 통한 성능 최적화

```typescript
const storeCache = new Map<string, ...>();

// 같은 issueId면 기존 스토어 재사용
if (!storeCache.has(issueId)) {
  storeCache.set(issueId, createIdeaCardStackStore(issueId));
}
```
- 동일한 issudId에 대해 스토어를 재생성하지 않음


### 4. 독립적인 localStorage 키

```typescript
{
  name: `idea-card-stack-storage-${issueId}`, // 각 이슈별 고유 키
}
```

- localStorage에서도 데이터 충돌을 방지한다
- 


### 만약 팩토리 패턴이 아니라면?

```typescript
// 모든 이슈가 같은 cardStack 공유
const useCardStack = create(() => ({
  cardStack: []
}));

// Issue A에서 카드 추가
useCardStack.getState().cardStack.push('card-A');

// Issue B로 이동했는데 card-A가 보임
```

### 다른 대안

1. useState 사용

```typescript
const [cardStack, setCardStack] = useState<string[]>([]);
```
문제점:
- 컴포넌트 언마운트 시 상태 소실
- localStorage 수동 관리 필요
- 이슈별 독립적 관리 어려움
- 여러 컴포넌트에서 접근하려면 props drilling이 일어남

2. Context API 사용

- 이슈별 독립적 Context 생성이 복잡함
- localStorage 수동 관리
- Provider 중첩 (리렌더링 유발)
- 성능 최적화가 어려움


여러 이슈를 동시에 관리하려면?

```typescript

// 여러 이슈를 동시에 열 수 없음
// 예: 탭으로 Issue #42, #99, #123을 동시에 열고 싶다면?

export default function MultiIssueView() {
  return (
    <div>
      {/* 각 이슈마다 별도의 Provider 필요 */}
      <CardStackProvider issueId="42">
        <IssuePage issueId="42" />
      </CardStackProvider>
      
      <CardStackProvider issueId="99">
        <IssuePage issueId="99" />
      </CardStackProvider>
      
      <CardStackProvider issueId="123">
        <IssuePage issueId="123" />
      </CardStackProvider>
    </div>
  );
}
```

> Context API는 **계층적 구조**를 사용하므로, issueId를 **매개변수로 지정**하여 원하는 스토어에 접근할 수 없다. 대신 **Provider 중첩**을 통해 구현해야 하는데, 이는 복잡하고 비효율적이다.

