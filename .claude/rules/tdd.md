---
title: TDD (Test-Driven Development) Rule
description: 엄격한 RED-GREEN-REFACTOR 사이클 적용 기준 및 절차
---

# TDD Rule

**경고: 이 규칙은 Rigid입니다. 상황에 맞게 변형하지 마십시오. 프로젝트 AGENTS.md/CLAUDE.md에 명시된 규칙이 있으면 그것을 우선 적용하십시오.**

---

## 1. 적용 기준

### TDD 적용 필수

- **비즈니스 로직** — 실제 계산, 검증, 변환 로직 (복잡도 무관)
- **API 핸들러/라우트** — 요청-응답 처리 로직
- **유틸리티 함수** — 범용으로 쓰이는 도우미 함수
- **상태 관리 로직** — Redux, Context, Zustand 상태 변경 함수
- **훅** — useEffect, custom hooks의 동작 보증
- **버그 수정** — 버그 재현 테스트 작성 후 수정

### TDD 불필요

- **타입 정의** — TypeScript 타입, 인터페이스 (컴파일러가 검증)
- **설정 파일** — 환경 변수, JSON 설정 (테스트 대상 아님)
- **순수 UI 컴포넌트** — 렌더링만 하는 프레젠테이션 컴포넌트
- **SQL/쿼리** — DB 스키마 마이그레이션 (통합 테스트로 검증)
- **디자인/스타일** — CSS, 레이아웃 (시각적 검증)
- **삼중 import** — 단순 재수출 모듈

---

## 2. RED-GREEN-REFACTOR 사이클

### RED Phase (테스트 먼저 작성)

1. **하나의 동작만 정의** — 너무 많은 검증을 한 테스트는 금지. 한 테스트 = 한 행동.
   ```javascript
   // Good
   test('add(2, 3)은 5를 반환한다', () => {
     expect(add(2, 3)).toBe(5);
   });

   // Bad (여러 동작을 한 번에)
   test('add 함수가 모든 경우를 처리한다', () => {
     expect(add(2, 3)).toBe(5);
     expect(add(-1, 1)).toBe(0);
     expect(add(0, 0)).toBe(0);
   });
   ```

2. **반드시 실행해서 실패 확인** — 작성 후 `npm test`를 반드시 실행. 콘솔에 빨간색 오류 메시지가 보여야 함.

3. **실패 이유가 "기능 미구현"이어야 함** — 테스트 자체 오류, import 실패, 문법 오류는 X. 오직 함수/메서드가 없거나 반환값이 틀려야 함.
   ```javascript
   // Correct RED failure
   // ReferenceError: add is not defined

   // Wrong RED failure
   // SyntaxError: Unexpected token '=>'
   ```

### GREEN Phase (최소한의 구현)

1. **YAGNI 원칙** — "할 거야"를 하지 마라. 테스트를 통과할 최소 코드만 작성.
   ```javascript
   // GREEN을 위한 최소 구현
   function add(a, b) {
     return a + b;
   }

   // 과다 구현 (GREEN 이후, REFACTOR에서 정리)
   function add(a, b, options = {}) {
     const result = a + b;
     if (options.logResult) console.log(result);
     return result;
   }
   ```

2. **모든 테스트 통과 확인** — 신규 테스트뿐 아니라 기존 테스트도 `npm test`로 전부 초록색 확인.

3. **"간단하게 구현했으니 추가 테스트 생략"은 금지** — 모든 동작은 테스트로 검증.

### REFACTOR Phase (구조 개선)

1. **GREEN 유지 필수** — 모든 테스트가 여전히 통과해야 함. 하나라도 실패하면 변경 롤백.

2. **허용되는 작업**
   - 중복 코드 제거 (DRY)
   - 함수/메서드명 명확화
   - 헬퍼 함수 추출
   - 조건문 단순화
   - 상수화 및 매직 넘버 제거

3. **금지되는 작업**
   - **새로운 동작 추가** — 새 기능이 필요하면 RED로 돌아가기
   - 테스트 코드 수정 (더 관대하게 만들기)
   - 성능 최적화 (테스트 커버리지 없이)

4. **예시**
   ```javascript
   // GREEN (간단한 구현)
   function calculateDiscount(price, type) {
     if (type === 'gold') return price * 0.1;
     if (type === 'silver') return price * 0.05;
     return 0;
   }

   // REFACTOR (구조 개선, 기능 동일)
   const DISCOUNTS = { gold: 0.1, silver: 0.05 };

   function calculateDiscount(price, type) {
     return price * (DISCOUNTS[type] || 0);
   }
   ```

### 반복

RED → GREEN → REFACTOR → **RED(다음 동작)** → ...

다음 테스트 케이스로 돌아가기 전에, REFACTOR 단계가 완전히 끝났는지 확인.

---

## 3. 삭제 강제 규칙

### 규칙

**테스트를 작성하기 전에 프로덕션 코드를 먼저 작성했다면, 무조건 삭제하고 RED부터 시작하십시오.**

### 예시

```javascript
// 🚫 Wrong: 테스트 전에 구현
function processOrder(order) {
  // ... 100줄의 구현 코드
}

test('processOrder는 유효한 주문을 처리한다', () => {
  // ...
});

// ✓ Correct: 테스트 먼저, 구현은 RED에서
test('processOrder는 유효한 주문을 처리한다', () => {
  expect(processOrder({ items: [] })).toBeDefined();
});

// processOrder 함수를 작성 (RED → GREEN)
```

### "참고용으로 남기겠다"는 금지

- 스케치 코드, 임시 구현, "나중에 정리할" 코드 모두 삭제.
- 필요하면 주석이나 README.md에 문서화.
- 코드 저장소에 불완전한 구현을 두지 마라 (다른 개발자/미래의 나가 혼동함).

---

## 4. 변명 차단표

| 변명 | 반론 | 조치 |
|------|------|------|
| "너무 단순해서 테스트 불필요" | 단순할수록 테스트는 5초면 끝남. 버그 방지 이득이 훨씬 큼. | RED부터 시작 |
| "나중에 테스트 추가하겠다" | "나중"은 오지 않음. 지금 RED로 시작. 일정이 촉박하면 스코프 줄이기. | 즉시 RED 작성 |
| "시간이 없다" | TDD는 시간을 *절약*함. 버그 수정/리팩터링 시간이 줄어듦. | 일정 재조정 |
| "이미 작성한 코드가 있으니 삭제 낭비" | 다시 작성하는 시간이 유지보수 비용보다 훨씬 저렴. 기술 부채 해소. | 삭제 후 RED 작성 |
| "프로토타입이니까 TDD 안 해도 된다" | 프로토타입도 프로덕션이 될 수 있음. 처음부터 올바르게. | 프로토타입도 RED 적용 |
| "사양이 자주 바뀌니까 테스트는 낭비" | 테스트가 변경에 빠르게 대응하는 방법. 사양 변경이 잦을수록 TDD 필수. | 회귀 테스트 강화 |

---

## 5. 프로젝트별 규칙 우선 조항

**이 파일은 기본값(Fallback)입니다.**

현재 작업 중인 프로젝트의 다음 파일에 TDD 관련 규칙이 있으면 **이것을 우선 적용**하십시오:

1. `./AGENTS.md` (프로젝트 루트)
   - 섹션: "Testing Strategy", "Golden Rules" 중 테스트 관련 항목
2. `./CLAUDE.md` (`.claude/` 디렉토리)
   - "Testing" 섹션
3. `./docs/TESTING.md` 또는 `./CONTRIBUTING.md`
   - 명시된 테스트 정책

### 우선순위 순서

1. **프로젝트 AGENTS.md** (최우선)
2. **프로젝트 CLAUDE.md**
3. **프로젝트 문서 (docs/)**
4. **이 파일 (tdd.md)** (기본값)

### 규칙 충돌 시

프로젝트 규칙이 이 파일과 충돌하면, **프로젝트 규칙을 따르되**, AGENTS.md 상단에 그 이유를 기록하십시오.

예:
```markdown
## Testing Strategy

React 컴포넌트는 snapshot test 허용 (기본 tdd.md 규칙과 다름).
이유: 디자인 변경 감지 목적, 회귀 테스트 자동화.
```

---

## 6. 실행 체크리스트

매 작업 시작 전 확인:

- [ ] 이 작업이 TDD 대상인가? (위의 "적용 기준" 참고)
- [ ] 프로젝트 AGENTS.md/CLAUDE.md에 특화 규칙이 있는가?
- [ ] RED부터 시작했는가? (프로덕션 코드 먼저 작성했다면 삭제했는가?)
- [ ] 테스트를 `npm test`로 실행해서 **빨간색 실패** 확인했는가?
- [ ] GREEN에서 최소 코드만 작성했는가?
- [ ] 모든 테스트가 초록색인가? (신규 + 기존)
- [ ] REFACTOR에서 새 동작을 추가했는가? (하면 RED로 돌아가기)
- [ ] 최종 커밋 전에 `npm test` 다시 실행했는가?

---

## 참고

TDD의 목표:
1. **버그 조기 발견** — 개발 중 즉시 잡기
2. **문서화** — 테스트가 스펙 역할
3. **리팩터링 자신감** — 깨지면 바로 알 수 있음
4. **설계 개선** — 테스트 가능한 코드 = 느슨한 결합

이 규칙을 따르면 코드 품질과 개발 속도 모두 향상됩니다.
