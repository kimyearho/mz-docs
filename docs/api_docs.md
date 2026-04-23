## 🧩 ChangeARPGMode

> ARPG 모드를 활성화하거나 비활성화한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| ARPGMode | boolean | true | true: ON / false: OFF |

---

### 동작

- ARPG 시스템 전체 활성/비활성
- 입력 처리 방식 변경
- 충돌 및 전투 시스템 ON/OFF

---

### 사용 시점

- 게임 시작 시
- 컷씬 진입/해제
- 전투 모드 전환

---

### 주의사항

- OFF 시 ARPG 기능 전체 비활성화
- 일부 이벤트가 정상 작동하지 않을 수 있음

---

### 사용 예

`ChangeARPGMode(true)`

---
<br>
## 🧩 MakeDynamicEvent

> 동적 이벤트(오브젝트)를 생성한다.

---
### 파라미터
| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| SrcMapId | number | 1 | 원본 이벤트가 있는 맵 ID |

---

### 동작

- 지정한 맵의 이벤트를 복사
- 현재 맵에 동적으로 생성

---

### 사용 시점

- 몬스터 스폰
- 트랩 생성
- 동적 오브젝트 생성

---

### 주의사항

- 원본 맵에 이벤트가 존재해야 함
- 과도한 생성 시 성능 저하

---

### 사용 예

`MakeDynamicEvent(1)`

---
<br>
## 🧩 GetCharacterFloatPosition

> 캐릭터의 정밀 좌표(실수)를 가져온다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| CharacterSpecification | struct | thisEvent | 대상 캐릭터 |

---

### 동작

- 소수점 단위 좌표 반환

---

### 사용 시점

- 거리 계산
- 탄환/히트박스 위치 계산

---

### 주의사항

- 정수 좌표와 혼용 시 오차 발생 가능

---

### 사용 예

`정밀 좌표 계산`

---
<br>
## 🧩 CalcDeg

> 두 캐릭터 간의 각도를 계산한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| SubjectCharacterSpecification | struct | thisEvent | 기준 캐릭터 |
| TargetCharacterSpecification | struct | thisEvent | 대상 캐릭터 |
| StoreDegreeVariableId | variable | 0 | 결과 저장 변수 |

---

### 동작

- 방향 각도 계산 후 변수 저장

---

### 사용 시점

- AI 방향 제어
- 투사체 방향 계산

---

### 주의사항

- 각도 기준 방향 확인 필요

---

### 사용 예

`플레이어 방향 계산`

---
<br>
## 🧩 CalcFar

> 두 캐릭터 간 거리를 계산한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| SubjectCharacterSpecification | struct | thisEvent | 기준 캐릭터 |
| TargetCharacterSpecification | struct | thisEvent | 대상 캐릭터 |
| StoreFarVariableId | variable | 0 | 결과 저장 변수 |

---

### 동작

- 거리 계산 후 변수 저장

---

### 사용 시점

- 공격 범위 판정
- AI 조건 분기

---

### 주의사항

- 타일 거리와 실제 거리 차이 존재

---

### 사용 예

`거리 조건 체크`

---
<br>
## 🧩 CheckInTheScreen

> 캐릭터가 화면 안에 있는지 확인한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| CharacterSpecification | struct | thisEvent | 대상 캐릭터 |
| XMargin | number | 2 | X 여유 범위 |
| YMargin | number | 2 | Y 여유 범위 |
| StoreResultSwitchId | switch | 1 | 결과 저장 스위치 |

---

### 동작

- 화면 내: ON
- 화면 밖: OFF

---

### 사용 시점

- AI 활성/비활성
- 최적화

---

### 주의사항

- margin 값에 따라 판정 달라짐

---

### 사용 예

`화면 체크`

---
<br>
## 🧩 CheckMoved

> 캐릭터의 이동 여부를 확인한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| CharacterSpecification | struct | thisEvent | 대상 캐릭터 |
| StoreResultSwitchId | switch | 1 | 결과 저장 스위치 |

---

### 동작

- 이동 시 ON
- 정지 시 OFF

---

### 사용 시점

- 애니메이션
- 상태 감지

---

### 주의사항

- 미세 이동도 감지됨

---

### 사용 예

`이동 감지`

---
<br>
## 🧩 SetupEnemy

> 이벤트를 ARPG 적으로 설정한다.

---
### 파라미터

| 이름 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| CharacterSpecification | struct | thisEvent | 대상 이벤트 |
| EnemyId | enemy | 1 | 적 ID |
| CollideAttackSkillId | skill | 0 | 충돌 공격 스킬 |
| DamageCommonEventId | common_event | 0 | 피격 이벤트 |
| DefeatEnemyCommonEventId | common_event | 0 | 사망 이벤트 |
| HpGauge | select | normal | HP 게이지 표시 |

---

### 동작

- 이벤트를 적으로 변환
- 전투 및 충돌 시스템 연결

---

### 사용 시점

- 맵 초기화
- 스폰 직후

---

### 주의사항

- EnemyId 오류 시 동작 불가
- ARPG 모드 필요

---

### 사용 예

`몬스터 설정`
