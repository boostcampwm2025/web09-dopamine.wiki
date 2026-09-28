## 개요

이슈, 아이디어, 카테고리 등 서버 데이터를 Zustand(localStorage 기반)에서 TanStack Query로 이관한 과정을 기록합니다.

## 배경

초기 구현: Zustand + localStorage

DB 연결이 완료되기 전, CRUD 기능을 테스트하기 위해 Zustand의 `persist` 미들웨어를 사용하여 localStorage 기반으로 상태를 관리했습니다.

```typescript
// 기존 방식: use-category-store.ts
const createCategoryStore = (issueId: string) => {
  return create<CategoryStore>()(
    persist(
      (set) => ({
        categories: [],
        addCategory: (category) =>
          set((state) => ({
            categories: [...state.categories, category],
          })),
        // ...
      }),
      {
        name: `category-storage-${issueId}`, // 이슈별 localStorage key
      },
    ),
  );
};
```

이 방식으로 구현된 store들:

- `use-category-store.ts` - 카테고리 CRUD

- `use-idea-store.ts` - 아이디어 CRUD

- `use-issue-store.ts` - 이슈 상태 관리
  
## 문제점


### 1. localStorage 용량 과다 사용

이슈별로 별도의 localStorage key가 생성되어 데이터가 누적되었습니다:


- `category-storage-{issueId}`
- `idea-storage-{issueId}`
- 각 이슈마다 새로운 key가 생성 → 데이터 무한 증가

### 2. 서버-클라이언트 데이터 불일치

- localStorage의 데이터가 서버와 동기화되지 않음
- 다른 사용자의 변경사항이 반영되지 않음
- 새로고침 시에도 오래된 localStorage 데이터가 먼저 표시
  
### 3. 실시간 협업 불가

- SSE로 받은 이벤트를 localStorage에 반영하는 추가 로직 필요
- 상태 동기화 복잡도 증가

### 4. 캐시 관리의 어려움

- 수동으로 캐시 무효화(invalidation) 처리 필요
- stale 데이터 관리 기능 부재

## 해결: TanStack Query로 이관


### 아키텍처 변경

```

[Before]

Component → Zustand Store → localStorage

↓

서버 API (별도 호출)


[After]

Component → TanStack Query → 서버 API

↓

자동 캐싱 + 동기화

```

  
## 새로운 구조

#### Query (조회)

```typescript
// use-category-query.ts
export const useCategoryQuery = (issueId: string) => {
  return useQuery({
    queryKey: ['issues', issueId, 'categories'],
    queryFn: () => fetchCategories(issueId),
    staleTime: 1000 * 10,
    select: (data) =>
      data.map((category) => ({
        id: category.id,
        title: category.title,
        position: {
          x: category.positionX ?? 100,
          y: category.positionY ?? 100,
        },
      })),
  });
};
```

#### Mutation (생성/수정/삭제)

```typescript
// use-category-mutation.ts
export const useCategoryMutations = (issueId: string) => {
  const queryClient = useQueryClient();
  const queryKey = ['issues', issueId, 'categories'];

  const update = useMutation({
    mutationFn: ({ categoryId, payload }) => updateCategory(issueId, categoryId, payload),

    // 낙관적 업데이트
    onMutate: async ({ categoryId, payload }) => {
      await queryClient.cancelQueries({ queryKey });
      const previousCategories = queryClient.getQueryData(queryKey);

      queryClient.setQueryData(queryKey, (oldData) =>
        oldData?.map((cat) => (cat.id === categoryId ? { ...cat, ...payload } : cat)),
      );

      return { previousCategories };
    },

    // 에러 시 롤백
    onError: (_err, _variables, context) => {
      if (context?.previousCategories) {
        queryClient.setQueryData(queryKey, context.previousCategories);
      }
    },

    // 완료 후 서버 데이터로 동기화
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey });
    },
  });

  // ...
};
```

  

#### Operations (비즈니스 로직)

  

```typescript
// use-category-operations.ts
export function useCategoryOperations(issueId: string, ideas, scale) {
  const { data: categories = [] } = useCategoryQuery(issueId);
  const { create, update, remove } = useCategoryMutations(issueId);

  const handleAddCategory = useCallback(() => {
    create.mutate({
      title: '새 카테고리',
      positionX: calculateNewPosition(),
      positionY: 100,
    });
  }, [categories, create, scale]);

  // ...
}
```

  

---

## 트러블슈팅: 이관 도중 AI 구조화 직후 빈 화면

### 증상

카테고리 조회를 TanStack Query로 옮긴 직후, AI 구조화 버튼을 누르면 구조화는 성공(카테고리 생성 완료)하는데 **캔버스에 카테고리도 아이디어도 보이지 않는 빈 화면**이 떴습니다.

### 원인: 쓰는 곳과 읽는 곳이 달랐다

이관을 한 번에 끝내지 않고 훅 단위로 옮기다 보니, 한동안 카테고리의 **읽기와 쓰기가 서로 다른 저장소**를 보고 있었습니다.

| 경로 | 저장소 |
| --- | --- |
| 화면 렌더링 (`useCategoryOperations` → `useCategoryQuery`) | TanStack Query 캐시 |
| AI 구조화 결과 반영 (`useAIStructuring` → `setCategories`) | Zustand 스토어 **(미이관)** |

AI 구조화가 끝나면 `useAIStructuring`은 두 가지를 했습니다.

```typescript
// 1. 새로 생성된 카테고리를 Zustand에 저장 → 화면은 이 값을 읽지 않음
setCategories(nextCategories);

// 2. 모든 아이디어에 새 카테고리 id를 배정
const updatedIdeas = ideas.map((idea) => ({
  ...idea,
  categoryId: ideaCategoryMap[idea.id] ?? null,
  position: null,
}));
setIdeas(updatedIdeas);
```

그리고 화면은 아이디어를 이렇게 그렸습니다.

```tsx
// 카테고리 안의 아이디어: Query 캐시에 있는 카테고리 기준
{categories.map((category) => {
  const categoryIdeas = ideas.filter((idea) => idea.categoryId === category.id);
  // ...
})}

// 자유 배치 아이디어: categoryId가 null인 것만
{ideas.filter((idea) => idea.categoryId === null).map(/* ... */)}
```

결과적으로:

1. Query 캐시에는 **구조화 이전의 카테고리 목록**이 그대로 남아 있음 → 새 카테고리가 렌더링되지 않음
2. 아이디어는 전부 **새 카테고리 id**를 받음 → 캐시에 있는 어떤 카테고리와도 id가 맞지 않음
3. 동시에 `categoryId`가 null이 아니므로 **자유 배치 아이디어에도 해당하지 않음**

아이디어가 그려질 수 있는 두 경로에서 모두 빠지면서 화면이 비었습니다. 데이터는 서버에 정상 저장돼 있었고, 화면이 읽는 캐시만 갱신되지 않은 상태였습니다.

### 해결

AI 구조화 결과를 Zustand에 직접 쓰는 대신, 카테고리 쿼리를 무효화해 서버에서 다시 가져오도록 바꿨습니다.

```typescript
// Before
setCategories(nextCategories);

// After: TanStack Query 캐시 갱신 → 서버에서 최신 카테고리 데이터 fetch
await queryClient.invalidateQueries({ queryKey: ['issues', issueId, 'categories'] });
```

이후 후속 작업으로 경로를 하나로 정리했습니다.

- AI 구조화 완료 시 SSE로 브로드캐스트해, **다른 참여자의 화면도 같은 `invalidateQueries` 경로**로 갱신
- 더 이상 쓰는 곳이 없는 `use-category-store.ts`를 삭제해, 카테고리 서버 데이터를 쓸 수 있는 경로 자체를 제거

### 배운 점

저장소를 옮길 때는 **읽는 쪽만 옮기면 안 되고, 그 데이터를 쓰는 모든 경로를 함께 옮겨야** 합니다. 이번에는 조회 훅을 이관하면서 `setCategories`를 호출하는 다른 훅(`useAIStructuring`)을 놓쳤습니다. 이관 전에 기존 스토어의 setter를 호출하는 곳을 모두 찾아 목록으로 만들고, 목록이 빌 때까지 스토어를 지우지 않는 순서로 진행했어야 했습니다.

  

---

  

## 이관 결과

  

### 개선된 점

  
| 항목 | Before (Zustand) | After (TanStack Query) |
| --- | --- | --- |
| 데이터 소스 | localStorage | 서버 DB |
| 캐시 관리 | 수동 | 자동 (staleTime, gcTime) |
| 서버 동기화 | 별도 구현 필요 | invalidateQueries로 자동 |
| 낙관적 업데이트 | 수동 구현 | onMutate/onError 패턴 |
| 에러 처리 | 수동 구현 | 내장 롤백 메커니즘 |
| 다중 사용자 | 지원 안됨 | SSE + invalidation으로 지원 |

  

### 남아있는 Zustand 사용처

서버 데이터가 아닌 **UI 상태**는 여전히 Zustand로 관리합니다:


- `use-canvas-store.ts` - 캔버스 pan/zoom 상태

- `use-idea-card-stack-store.ts` - 아이디어 카드 z-index 관리

  

## 참고

- [TanStack Query 공식 문서](https://tanstack.com/query/latest)

- [Zustand persist 미들웨어](https://docs.pmnd.rs/zustand/integrations/persisting-store-data)