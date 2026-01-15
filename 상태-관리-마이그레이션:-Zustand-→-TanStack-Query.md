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