---

description: "spec 008 일시 중지와 +긴급 작업 목록"
---

# Tasks: 일시 중지와 급한 일 끼워 넣기

**Input**: `specs/008-pause-urgent/`의 plan.md, spec.md(R-801~R-808, R-811~R-815, R-831~R-838), research.md(P1~P11, R12~R26, F10~F13), data-model.md(§1~§13), contracts/(moka-sim-v1-additions-008.md, storage-values-008.md), quickstart.md. 화면 시안 `~/Dev/ai-platform/projects/moka/design/008-mockup.html`(저장소 밖, 2026-12-02 사람 확정, M1은 1-4번)

**Tests**: 넣는다. 헌법 II와 AGENTS.md "실패하는 테스트를 먼저 쓰고 실패를 확인한 뒤 구현한다". 테스트 태스크마다 Red 커밋을 남기고, 구현 태스크에서 Green 커밋을 남긴다.

**Organization**: plan "작업 단위" 일곱 순서로 묶는다. 각 태스크 끝의 `〔단위 N〕`은 Issue 하나가 된다. 사용자 이야기는 US1(일시 중지), US2(긴급 끼워넣기)다.

**원본 규칙**: 규칙, 값, 모양은 data-model.md와 contracts/가 원본이다. 태스크는 절 번호를 가리키고 문장을 옮겨 적지 않는다. 시험은 그 절의 규칙을 빠짐없이 덮는다.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 다른 파일을 고치고 아직 안 끝난 태스크에 기대지 않아 병렬로 할 수 있다
- **[Story]**: US1~US2(spec.md)
- **[사람]**: 실제 앱 확인을 사람이 해야 끝난다
- **[화면 뒤]**: 확정 시안 글자를 쓰는 태스크. 시안은 확정됐다(T002)
- **[승인 N]**: plan "승인 항목" N번. 그 단위 PR "사람이 볼 결정"에 올리고 병합이 승인이다

## 공통 규칙 (모든 태스크)

- 테스트 표시 이름은 R-ID로 시작한다(ADR-0003): 일시 중지 `FR-20 R-80x`, 긴급 `FR-19 R-81x`, 공통 `R-83x`. MokaCore·MokaStore는 Swift Testing, 앱 시험 번들은 XCTest.
- 시간 규칙은 주입한 `MokaClock`과 `GregorianCalendar.make(timeZone:)`으로 시험한다. 실제 시간을 기다리지 않는다. 일시 중지 길이, 하루 경계(05:59·06:00, 05:00에 고른 "내일 아침까지"), 10초를 모두 주입 시계로 본다(R-835).
- 실제 판단 API, Keychain, 앱 DB를 시험·CI·`moka-sim`에서 열지 않는다. `FakeDecisionProvider`, `InMemoryKeyStore`, `InMemory*` 저장소, 시뮬레이터 `judge`만 쓴다. 가짜 할 일만 쓴다(예: "가짜 할 일 A", "가짜 긴급 일 U").
- 기존 시험의 기대값을 바꿔야 통과하면 멈추고 원인을 본다. 예외는 셋이고 PR에 바뀐 줄과 이유를 적는다: 값을 덧붙인 `ValueTypeTests`의 `allCases`, init 인자가 늘어 기계적으로 고친 `NotchSession` 생성 자리(승인 8), 도는 중 할 일을 지울 때 돌려주기를 0으로 기대한 시험(승인 9, P4).
- 새 이벤트가 없는 시뮬레이터 시나리오의 golden은 바이트 그대로다(R-834). 바뀌면 멈춘다.
- `@unchecked Sendable`과 경고 억제를 쓰지 않는다. `Package.swift`, `project.yml`, CI, 의존성, DB 스키마는 바꾸지 않는다.
- 화면 문구는 고객용 해요체이고 확정 시안 글자를 그대로 쓴다. 값을 끼워 넣는 글자는 MokaCore(`PauseText`, `NotchStatus`), 고정 글자는 뷰 상수(`NotchText`)다(data-model §13).
- 검증 명령: `swift test`, `cd tuning && python3 -m pytest`, 앱 빌드와 앱 시험(quickstart 4). 결과는 PASS/FAIL/SKIP/NOT_RUN.

---

## Phase 1: Setup

- [ ] T001 기준 상태 확인: `swift test`, `cd tuning && python3 -m pytest`, 앱 빌드, quickstart 4의 앱 시험을 돌려 기존 시험이 PASS인지 기록한다. 기존 storage golden 전부(`Tests/MokaCoreTests/Fixtures/sim/*.expected.jsonl`)의 파일 해시 목록을 PR "완료 증거"에 적는다(R-834 비교 기준) 〔단위 1〕
- [x] T002 [사람] 시안 `008-mockup.html`의 M1~M19 확정(사용자 결정 2026-12-02, M1은 1-4번 "꺼 두고 이유 한 줄", PR #189) 〔단위 4〕

---

## Phase 2: 단위 1 — 일시 중지 순수 로직과 `moka-sim` (US1 바탕) [승인 1·2·4·6·8·9]

**목적**: 리눅스 `swift test`만으로 일시 중지 규칙 전부를 재현한다. 앱은 컴파일에 필요한 줄만 고치고 버튼은 만들지 않는다. 시뮬레이터 출력 키 셋(`pause`, `urgent_pin`, `return_task`)은 이 단위에서 함께 넣는다(뒤 둘은 `null`).

- [ ] T003 [P] `Tests/MokaCoreTests/ValueTypeTests.swift`: `UserAction.allCases` 끝에 `pause`·`resume`(data-model §10), `Defaults.pauseMin` 30과 `Defaults.pausePresets` `[30, 60, 120]`(data-model §11). 컴파일 실패를 확인한다(`FR-20 R-815`, `FR-20 R-801`) 〔단위 1〕
- [ ] T004 `Sources/MokaCore/DecisionLog.swift`(값 둘), `Sources/MokaCore/Defaults.swift`(값 둘, 직접 입력 범위는 새 상수 없이 `quantumMinRange`, P10). T003 PASS 〔단위 1〕
- [ ] T005 [P] [US1] `Tests/MokaCoreTests/NotchTimerTests.swift`와 `Tests/MokaCoreTests/NotchSessionPauseTests.swift`(새): data-model §1 끝 시각 규칙(`.minutes`는 두 줄을 마친 시각부터, 초안은 고른 시각부터, `.untilMorning`), 남은 일시 중지 시간이 0 이하이면 숫자 없음, §2 표의 같은 하루 줄 전부(도는 중·초안의 누름, 길이 고름, 돌아가기, 등록·안 적기, "다시 시작", 길이 끝남, 지움, 정상 종료, 잠자기), §3 돈 초·경과 분·이어 돌 때 끝 시각과 시작 시각(research R13), §5 첫 행동 갱신, 같은 하루 제출의 쓰기 실패(아무것도 남지 않고 남은 초부터 이어 돎). spec US1-1·2·3·6·7·8. data-model §12 "컴파일러가 잡지 못하는 자리" 셋(`lifecycleCheckpoint`의 멈춘 채 `quit` 체크포인트와 `sleep` 0건, `lifecycleRefund`의 저장한 남은 초, `refund`의 `guard`). 도는 중과 멈춘 채 지울 때 돌려줄 초(P4). 실패를 확인한다(`FR-20 R-802`, `R-803`, `R-804`, `R-805`, `R-807`, `R-815`, SC-801, SC-808) 〔단위 1〕
- [ ] T006 [US1] `Sources/MokaCore/NotchTimer.swift`(case `paused`, P1), `Sources/MokaCore/Scheduler/PauseState.swift`(새: `PauseState`·`PauseOrigin`·`PauseStage`·`PauseLength`, 끝 시각과 돌려줄 초 함수 하나, data-model §1·§3), `Sources/MokaCore/NotchSession.swift`(칸 `pause`, init 인자 기본값 없음, 일시 중지·다시 시작 함수, `edited`·`lifecycleCheckpoint`·`lifecycleRefund`·`refund`·`nextMark`·`addedTask`의 멈춤 분기, `:5` 주석 고침). 시험의 `NotchSession` 생성 자리를 기계적으로 고치고 PR에 목록을 적는다. T005 PASS 〔단위 1〕
- [ ] T007 [P] [US1] `Tests/MokaCoreTests/NotchSessionPauseTests.swift`·`SessionAssemblyTests.swift`: data-model §2 표의 "넘김" 줄 전부와 §4 끝내기·초안 끝내기 순서(커밋 → 세션 교체 → `budgetDay` 기록에 돌려주기 → `SessionAssembly.activate`), §4 실패 표(`holding`과 입력 중 각각, 커밋 실패 뒤 다시 끝내도 `day_end` 한 줄, 돌려주기 실패는 로그 한 줄), P3(입력 중 활성화는 끝내지 않음, 경계를 넘긴 제출은 `StoreBatch` 하나이고 실패하면 글이 남음, 붙은 `dueDecision`이 제출 뒤에도 남음, 경계를 넘긴 돌아가기는 `resume` 줄 0개), 빈 다음 줄이 첫 행동을 덮지 않음, 초안 멈춤의 같은 하루·넘김 길마다(돌아가기, 길이 고름, "다시 시작", 활성화), 초안 멈춤 중 지운 뒤 새 초안을 고르지 않음. spec US1-4·5·9·12, 05:59·06:00. 실패를 확인한다(`FR-20 R-806`, `R-802`, SC-802) 〔단위 1〕
- [ ] T008 [US1] `Sources/MokaCore/NotchSession.swift`(하루 경계 끝내기 함수), `Sources/MokaCore/SessionAssembly.swift`(모드에 일시 중지 인자를 기본값 없이 넘김, `settle`은 `.paused`에서 세션 그대로, 끝내기는 `activate` 앞 별도 단계). T007 PASS 〔단위 1〕
- [ ] T009 [P] [US1] `Tests/MokaCoreTests/NotchModeTests.swift`: data-model §6 표 일곱 줄, `.paused.clearsDraft` 거짓, 멈춘 동안 빠른 입력은 저장만 하고 초안 그대로. `Tests/MokaCoreTests/AutoStartTests.swift`: data-model §7 `awaitsFirstInput`이면 시작 0건, "다시 시작"으로 끝낸 초안은 3초 규칙. `Tests/MokaCoreTests/DayBudgetTests.swift`: data-model §3 표의 길마다 돌려줄 초("이어 돈 뒤 긴급으로 끊김" 줄은 단위 2 T021), 멈춘 동안 쓴 시간 그대로, "더 할래요" 전 `used_s ≤ 가용 시간`. 실패를 확인한다(`R-831`, `R-832`, `FR-20 R-805`, `R-833`, SC-806, SC-808) 〔단위 1〕
- [ ] T010 [US1] `Sources/MokaCore/Scheduler/NotchMode.swift`(`.paused`), `Sources/MokaCore/Scheduler/AutoStart.swift`(조건 하나), `Sources/MokaCore/Scheduler/DayBudget.swift`(필요하면). T009 PASS 〔단위 1〕
- [ ] T011 [P] 시뮬레이터 Red: `Tests/MokaCoreTests/Fixtures/sim/storage-008-pause.json`과 기대 출력(contracts 예의 `pause`·`resume` 부분, 초안 멈춤과 길이 끝, `"until_morning"`, 끝 시각과 하루 경계를 모두 지난 첫 이벤트, US1-9 재현의 05:50 `tick`), `errors/`에 contracts "종료 코드 2" 경우마다 하나(멈출 수 없는 모드의 `pause`, 일시 중지 중이 아닌 `resume`, 초안 `pause`의 두 줄, 멈춘 동안 `complete`·`skip`·`switch`·`start`·`choose_quantum`·`pause`), 기존 `unknown-type.json`을 예약되지 않은 이름으로 바꿈, storage 없이 `pause`를 쓴 `storageOnly` 픽스처, 필드 모양 오류(`length`의 0·181·소수·모르는 문자열·누락, `done_note`·`next_note`가 문자열이 아님), 새 불변식 위반 경우. `SimGoldenTests.swift`·`SimScenarioTests.swift` 표에 넣는다. 기대 출력은 contracts "읽는 법"대로 손으로 따라가 PR에 적는다. 실패를 확인한다(`R-834`) 〔단위 1〕
- [ ] T012 `Sources/MokaCore/Sim/SimScenario.swift`(이벤트 `pause`·`resume`, 새 이벤트가 있을 때만 켜고 spec 005 켜짐도 함께, research R18), `SimStorageRunner.swift`(이벤트 처리 전 끝 시각 판정과 활성화 차례 한 번, research R21, `enter_title`·`add_task`는 멈춘 동안 저장만, `set_default_quantum`은 설정만, `quit`·`activate` 멈춤 분기), `SimOutput.swift`(키 셋과 순서, `urgent_pin`·`return_task`는 `null`), `SimStorageState.swift`(새 불변식). T011 PASS, 기존 golden 바이트 그대로 〔단위 1〕
- [ ] T013 [P] `tuning/tests/test_schema_contract.py`: storage-values §6 가운데 `user_action = 'pause'`·`'resume'`, `checkpoints.trigger = 'pause'` 줄이 들어감. 스키마가 이미 받는 값이라 처음부터 PASS일 수 있고, 그러면 Red 커밋 없이 계약 고정으로 PR에 적는다 〔단위 1〕
- [ ] T014 앱 컴파일: `App/Sources/AppState.swift`, `App/Sources/Views/ExpandedView.swift`, `CollapsedView.swift`, `GuideIllustration.swift`에서 새 case `paused`와 `NotchSession` init 인자 때문에 필요한 줄만 고친다. 동작은 바꾸지 않는다. 앱 빌드 PASS, 기존 앱 시험 PASS 〔단위 1〕

**확인 지점**: `swift test` PASS(새 시험, 기존 시험, 기존 golden 바이트 그대로), pytest PASS, 앱 빌드 PASS. PR "사람이 볼 결정"에 승인 1·2(`pause`·`resume`)·4·6·8·9.

---

## Phase 3: 단위 2 — 긴급 순수 로직과 `moka-sim` (US2 바탕) [승인 2·3·4·7·8]

**목적**: 긴급 입력, 한 번에 쓰기, 칩 상한과 늘리기, 고정, 복귀 띄움을 리눅스 `swift test`로 재현한다. 앱은 컴파일에 필요한 줄만 고친다.

- [ ] T015 [P] `Tests/MokaCoreTests/ValueTypeTests.swift`: `UserAction.allCases` 끝에 `urgent`, `SchedulerChoice.allCases` 끝에 `urgentPinV1`·`urgentReturnV1`(data-model §10). 컴파일 실패를 확인한다(`FR-19 R-815`, `R-813`, `R-814`) 〔단위 2〕
- [ ] T016 `Sources/MokaCore/DecisionLog.swift`. T015 PASS 〔단위 2〕
- [ ] T017 [P] `Tests/MokaStoreTests/StorageContractTests.swift`와 `Tests/MokaCoreTests/` 메모리 구현 시험: `TaskRepository` 긴급 전용 메서드(P7)가 한 트랜잭션으로 새 할 일(진행 중, 마감이 없으면 오늘), 끊긴 할 일(대기, 미룬 횟수 그대로, 첫 행동), 체크포인트 `urgent`, 로그 줄 `urgent`를 쓰고 새 할 일을 돌려줌. 실패를 주입하거나 진행 중이 아닌 할 일을 넘겨 거부되면 넷 모두 0건이고, 거부는 쓰기 실패와 다른 오류다(data-model §8 쓰기 순서 3, §12 저장 계약 시험). 메모리와 GRDB가 같은 결과. 실패를 확인한다(`FR-19 R-812`) 〔단위 2〕
- [ ] T018 `Sources/MokaCore/Storage.swift`(메서드와 메모리 구현), `Sources/MokaStore/GRDBTaskRepository.swift`(`applyCarryJudgment` 무늬), 시험 대역. 스키마 스냅샷 그대로. T017 PASS 〔단위 2〕
- [ ] T019 [P] [US2] `Tests/MokaCoreTests/UrgentInputTests.swift`(새): data-model §8 남은 초 식(한 시각 `t`, `budgetDay`가 오늘이 아니면 돌려받을 초 0, 시간 끝이면 0, `remainingMinutes`를 쓰지 않음, 오늘 기록이 없거나 "더 할래요" 뒤면 상한 없음), 칩 처음 값(남은 분 0이면 기본 작업 시간, P2), 제출 판정 표(칩 ≤ 남은 분이면 확인 없음, 더 길면 언제나 확인, 행별 글자 값과 수락·거절 결과), 확인 줄 재계산과 누른 순간 값(research R22), 확인 줄 중 하루 경계와 시간 끝 표(행과 N 고정, 겹치면 시간 끝 행), 1→0 전환 직후 1초 무시, 키 표의 순수 판정(키 반복, 0.5초, Esc의 행 판정). 실패를 확인한다(`FR-19 R-811`, `R-812`) 〔단위 2〕
- [ ] T020 [US2] `Sources/MokaCore/Scheduler/UrgentInput.swift`(새: `UrgentInput`, 남은 초, 칩 처음 값, 제출 판정. `QuantumChip.extendNeeded`는 바꾸지 않음). T019 PASS 〔단위 2〕
- [ ] T021 [P] [US2] `Tests/MokaCoreTests/NotchSessionUrgentTests.swift`(새), `SchedulerPickTests.swift`, `PriorityOrderTests.swift`: data-model §9 사건 표 전부, 고정된 할 일을 워밍업·가중 순환보다 먼저 고르고 몫과 최근 고르기를 바꾸지 않음(research R23), R-408 빼기 유지, `order` 맨 앞, 복귀 띄움(모드 7, 고정 없음, 끊긴 할 일이 대기, `urgent_return_v1`, 메모리 그대로, 오늘 끝·이월 카드가 먼저, "더 할래요" 뒤), 둘째 긴급은 복귀 한 단계, 긴급 할 일이 도는 중 일시 중지는 고정·끊긴 할 일 그대로이고 `pause` 줄의 선택 규칙이 `urgent_pin_v1`. data-model §8 쓰기 순서 4~6(`day_budget` 한 번 쓰기, `last_start_day`, 세션 교체), 끊을 할 일이 각 단계에서 사라지면 입력을 닫고 긴급 쓰기 0건·돌려주기 한 번·버린 할 일이 되살아나지 않음, 입력 중 시간 끝이 와도 닫지 않고 경과 분은 고른 분. data-model §12 순서 시험 가운데 긴급 몫 전부(멈춘 U가 하루 경계로 대기가 되면 이월 답 뒤 A가 아니라 U, U 완료 → A 복귀 → A 시작 → A 미루기 뒤 A가 바로 다시 뜨지 않음, 고정된 할 일에 이월 답 셋). data-model §3 표의 "이어 돈 뒤 긴급으로 끊김" 줄(`endsAt − now`를 돌려줌). 세션·기록 수준 결과: 0분 "돌아가기"는 기록 0건이고 두 줄을 버림(이미 시간 끝이면 시간 끝 화면 칸으로 넘김), 확인 줄 중 하루 경계를 넘긴 뒤 누르면 돌려주기가 `budgetDay` 기록에만 감, 확인 줄 중 시간 끝에서 "늘리고 시작"은 돌려주기 0초·계기 `urgent`·경과 분은 고른 분, 제출 때 진행 중이 아니면 거부로 입력을 닫고 다시 요청하지 않음, 쓰기 실패만 입력과 두 줄을 남기고 다시 요청함(data-model §12 순서 시험의 긴급 줄 전부). spec US2-1~7. 실패를 확인한다(`FR-19 R-811`~`R-815`, `R-833`, SC-803, SC-804, SC-806) 〔단위 2〕
- [ ] T022 [US2] `Sources/MokaCore/NotchSession.swift`(칸 `urgent: UrgentState?`, init 인자 기본값 없음, 긴급 함수, `NotchSession.swift:118·306·437` 생성 자리), `Sources/MokaCore/SessionAssembly.swift`(복귀 띄움), `Sources/MokaCore/Scheduler/SchedulerPick.swift`(`PickInput`에 고정 값), `Sources/MokaCore/PriorityOrder.swift`(고정된 할 일을 맨 앞). 시험 생성 자리를 기계적으로 고치고 PR에 목록을 적는다. T021 PASS 〔단위 2〕
- [ ] T023 [P] 시뮬레이터 Red: `Tests/MokaCoreTests/Fixtures/sim/storage-008-urgent.json`과 기대 출력(contracts 예 전체, 수락한 `extend: true`, "N분만 할래요"를 남은 분 `quantum_min`으로, plan 위험 9의 길: A를 끊은 U를 멈춘 채 하루 경계를 넘기고 이월 답 뒤 `urgent_pin` U가 `order` 맨 앞에서 뽑힘), `errors/`에 `storage-008-urgent-extend-not-needed`, `-extend-no-cap`, `-extend-after-more`, `-extend-missing`과 도는 중이 아닐 때 `urgent`, 멈춘 동안 `urgent`, storage 없이 쓴 `urgent`·`resume`, 필드 모양 오류(`title` 빈 값·누락, `quantum_min` 범위 밖, `extend`가 불리언이 아님, 두 줄 필드가 문자열이 아님, `storage-005-extend-not-bool` 무늬), 새 불변식 위반 경우. 실패를 확인한다(`R-834`) 〔단위 2〕
- [ ] T024 `Sources/MokaCore/Sim/SimScenario.swift`(이벤트 `urgent`), `SimStorageRunner.swift`, `SimOutput.swift`(`urgent_pin`·`return_task` 값, `notch_rule`의 새 이름), `SimStorageState.swift`(긴급 불변식). T023 PASS, 단위 1까지의 golden 바이트 그대로 〔단위 2〕
- [ ] T025 [P] `tuning/tests/test_schema_contract.py`: `user_action = 'urgent'`, `scheduler_choice = 'urgent_pin_v1'`·`'urgent_return_v1'`, `checkpoints.trigger = 'urgent'`. T013과 같이 처음부터 PASS면 PR에 적는다 〔단위 2〕
- [ ] T026 앱 컴파일: 새 칸 `urgent`와 메서드 때문에 필요한 줄만 `App/Sources/AppState.swift`와 앱 시험 대역에서 고친다. 앱 빌드 PASS, 기존 앱 시험 PASS 〔단위 2〕

**확인 지점**: `swift test` PASS, pytest PASS, 앱 빌드 PASS. PR "사람이 볼 결정"에 승인 2(`urgent`)·3·4·7·8.

---

## Phase 4: 단위 3 — 일시 중지 앱 연결, 버튼 없음 (US1) [승인 5·9]

**Goal**: `AppState`가 일시 중지 흐름을 맡는다. 버튼은 단위 4가 연다. 병합되면 보이는 동작 둘이 바뀐다(도는 중 할 일을 지우면 남은 시간을 돌려줌(P4), 앱을 다시 켠 뒤 첫 초안은 입력 전까지 자동 시작 안 함(R-832)). 둘 다 PR "사람이 볼 결정"에 올린다.

**Independent Test**: 주입 시계와 가짜 공급자로 `AppState` 함수를 직접 불러 멈춤·끝·경계·종료를 확인하는 앱 시험.

- [ ] T027 [P] [US1] `Tests/MokaCoreTests/CoreSettingsTests.swift`: `default_pause_min` 읽기(1~180 정수, 없거나 형식 오류·범위 밖이면 30, storage-values §5). 실패를 확인한다(`FR-20 R-808`) 〔단위 3〕
- [ ] T028 [US1] `Sources/MokaCore/CoreSettings.swift`(키와 읽기·쓰기). T027 PASS 〔단위 3〕
- [ ] T029 [P] [US1] `App/Tests/MokaAppTests/AppPauseTests.swift`(새): quickstart 4 단위 3 목록 전부(멈춘 동안 새 판단 질의 0건과 이미 나간 질의 결과 저장, 깨어남·기본 작업 시간 변경·자동 시작 설정 변경·판 클릭 뒤에도 자동 시작 0건(data-model §7), 1초 타이머가 멈춘 동안 돌고 기다리는 동안 꺼짐과 끝 펼침 한 번(P6, `updateRefreshTimer`), 잠든 동안 끝나도 깨어나 펼침, 멈춘 채 종료·지우기와 도는 중 지우기의 돌려주기, 일시 중지 두 줄이 쓰기 실패 뒤에도 남음(`notesDraft`와 따로), 일시 중지 중 게이트가 열리지 않고 끝날 때 다시 판정(P11), 일시 중지가 끝나는 모든 길에서 `requestScores`(data-model §5), `isPinnedOpen` 규칙(data-model §2), 앱을 다시 켠 뒤 첫 초안 자동 시작 0건, 멈춘 동안 빠른 입력(`enterTitle`)은 저장만 하고 초안 그대로, 멈춘 채 하루 경계를 넘긴 뒤 활성화가 끝내기 → `SessionAssembly.activate` → 판단 질의 순서로 돌고 이월 카드부터 보임, 설정 키 읽기). 실패를 확인한다(`FR-20 R-802`~`R-808`, `R-832`, `R-833`, SC-801, SC-808) 〔단위 3〕
- [ ] T030 [US1] `App/Sources/AppState.swift`: 입력 단계 상태, 활성화 순서(켤 때 복구 → 멈춘 채 하루 경계 끝내기 → `SessionAssembly.activate` → 판단 질의, plan "앱 연결"), 1초 타이머 조건 넓히기, 질의 실행기 막기(research F11), 빠른 입력 `enterTitle`(`:869`)을 멈춘 동안 저장만, 수명(종료·잠자기·지우기), `awaitsFirstInput`, `refreshGate`. Red·Green 커밋을 따로. T029 PASS 〔단위 3〕

**확인 지점**: 앱 시험 PASS, `swift test` PASS. 보이는 동작 둘을 PR "사람이 볼 결정"에.

---

## Phase 5: 단위 4 — 일시 중지 화면 (US1) [화면 뒤] [승인 5]

**Goal**: 사용자가 노치에서 일시 중지를 고르고, 멈춘 화면을 보고, "다시 시작"을 누른다.

**Independent Test**: 시안 1~7·11번 스냅샷과 버튼 앱 시험.

- [ ] T031 [P] [US1] [화면 뒤] `Tests/MokaCoreTests/NotchStatusTests.swift`와 `PauseText` 시험(새 파일이면 `Tests/MokaCoreTests/PauseTextTests.swift`): 확정 시안 M4~M10·M18 글자(남은 일시 중지 시간 `RemainingFormat`, 1시간이 넘으면 `14:20:00`, 0 이하이면 숫자 없음). `App/Tests/MokaAppTests/ScreenStateSnapshotTests.swift`·`SettingsSnapshotTests.swift`: data-model §13 가운데 `test_R801_pauseButtons`, `test_R801_pauseGateOpen`(M1 1-4번: 꺼진 버튼과 "첫 행동을 적거나 넘기면 멈출 수 있어요."), `test_R801_pauseLength`, `test_R801_pauseLengthCustomInvalid`, `test_R802_pauseNotes`, `test_R803_pausedExpanded`, `test_R803_pausedCollapsed`, `test_R804_waitingExpanded`, `test_R804_waitingCollapsed`, `test_R803_pausedDraft`, `test_R832_returnedDraft`, `test_R808_basicTabPause`(라이트·다크). `AppPauseTests.swift`: 길이 고르기와 기본값(선택지에 없는 값은 직접 입력 칸), 직접 입력 오류 문구 셋, 게이트가 열린 동안 누를 수 없음, 멈춘 화면 버튼이 "다시 시작"뿐, 기본 탭 칸이 다음 일시 중지에 반영됨, 쓰기 실패 문구(M15 첫 줄), 시간 끝·빈 상태·이월 카드·가용 시간 질문·오늘 끝·앱 DB를 열 수 없음(R-831 (1))에 "일시 중지"가 없음. 실패를 확인한다(`FR-20 R-801`, `R-802`, `R-803`, `R-804`, `R-808`, `R-831`, `R-836`, US1-10·11) 〔단위 4〕
- [ ] T032 [US1] [화면 뒤] `Sources/MokaCore/NotchStatus.swift`·`PauseText`(값 글자), `App/Sources/Views/PauseViews.swift`(새: 길이 고르기, 두 줄, 멈춘 펼친 화면, 기다림), `ExpandedView.swift`(버튼 자리), `CollapsedView.swift`(M6·M8), `NotchContentView.swift`(모드 분기), `NotchText.swift`(고정 글자), `BasicTabView.swift`(M16 칸). T031 PASS 〔단위 4〕
- [ ] T033 [사람] [US1] quickstart 6-1, 6-2, 6-3. 비교 페이지 `~/Dev/ai-platform/projects/moka/design/pr-<번호>/index.html` 〔단위 4〕

**확인 지점**: US1 시나리오 1~12, SC-801, SC-802. 스냅샷과 시안 비교.

---

## Phase 6: 단위 5 — 긴급 앱 연결, 버튼 없음 (US2)

**Goal**: `AppState`가 긴급 제출 흐름을 맡는다. 보이는 동작은 바뀌지 않는다.

**Independent Test**: 주입 시계로 제출부터 도는 데까지를 `AppState` 함수로 확인하는 앱 시험.

- [ ] T034 [P] [US2] `App/Tests/MokaAppTests/AppUrgentTests.swift`(새): quickstart 4 단위 5 목록 전부(제출부터 도는 데까지 주입 시계 10초 안, 입력 중 시간 끝이 와도 입력이 닫히지 않음(research F10, `pendingAction`과 따로), 확인 줄 숫자가 1초마다 다시 계산되고 누른 순간 값을 씀, 키 반복 무시와 뜬 직후 0.5초 뒤 새 Enter만 "늘리고 시작", Esc는 보이는 행으로 판정, 1→0 전환 직후 1초 동안 거절 누름과 Esc 무시, "돌아가기"로 시간 끝 화면 칸에 두 줄을 넘김, 복귀 제안, 쓰기 실패면 입력과 두 줄이 남고 거부면 닫힘, 고정과 순위 표시). 실패를 확인한다(`FR-19 R-811`~`R-814`, SC-803) 〔단위 5〕
- [ ] T035 [US2] `App/Sources/AppState.swift`: 긴급 입력 상태(제목·칩·두 줄·확인 줄), 1초 재계산, 제출, 시간 끝 화면 넘김, 복귀 제안 띄움, 할 일 탭 순위·"다음" 표시가 고정 순서를 따름. T034 PASS 〔단위 5〕

**확인 지점**: 앱 시험 PASS, 보이는 동작 변화 없음.

---

## Phase 7: 단위 6 — 긴급 화면 (US2) [화면 뒤]

**Goal**: 사용자가 도는 중 "+긴급"으로 급한 일을 넣고, 끝낸 뒤 복귀 제안을 본다.

**Independent Test**: 시안 1·8~10번 스냅샷.

- [ ] T036 [P] [US2] [화면 뒤] `App/Tests/MokaAppTests/ScreenStateSnapshotTests.swift`: `test_R811_urgentInput`, `test_R812_urgentNotes`, `test_R811_urgentExtend`, `test_R811_urgentExtendNoneLeft`, `test_R814_returnProposal`(라이트·다크, 확정 시안 M11~M15·M19 글자). `AppUrgentTests.swift`: "+긴급"이 도는 중에만 있음(시작 전·시간 끝·빈 상태·멈춤·앱 DB를 열 수 없음에 없음), 쓰기 실패 문구(M15 둘째 줄). 실패를 확인한다(`FR-19 R-811`, `R-812`, `R-814`, `R-836`) 〔단위 6〕
- [ ] T037 [US2] [화면 뒤] `App/Sources/Views/UrgentViews.swift`(새: 긴급 입력, 두 줄, 늘리기 확인, 복귀 제안 줄), `ExpandedView.swift`("+긴급" 버튼), `NotchContentView.swift`, `NotchText.swift`. T036 PASS 〔단위 6〕
- [ ] T038 [사람] [US2] quickstart 6-4(10초 확인). 비교 페이지 `design/pr-<번호>/index.html` 〔단위 6〕

**확인 지점**: US2 시나리오 1~7, SC-803, SC-804.

---

## Phase 8: 단위 7 — 도움말 (1) 노치 문장 [화면 뒤]

- [ ] T039 [P] [화면 뒤] `App/Tests/MokaAppTests/HelpContentTests.swift`: (1) 노치 설명 끝에 확정 시안 M17 문장, 따옴표 안 글자는 화면 상수에서 인용(spec 007 R-705), 항목 수·순서 그대로. 실패를 확인한다(`R-837`) 〔단위 7〕
- [ ] T040 [화면 뒤] `App/Sources/Views/HelpContent.swift`. 안내 장은 바꾸지 않는다. T039 PASS 〔단위 7〕
- [ ] T041 [사람] quickstart 6-5 〔단위 7〕

---

## Phase 9: 마무리

- [ ] T042 [P] GLOSSARY: research R19 코드 이름(`PauseState`, `PauseOrigin`, `PauseStage`, `PauseLength`, `PauseText`, `UrgentInput`, `UrgentState`)과 spec 용어(멈춘 작업 시간, 긴급 고정, 끊긴 할 일, 복귀 제안)를 단위 1 PR 전에 별도 PR로 내거나 단위 1·2 PR에 함께 넣는다 〔단위 1〕
- [ ] T043 대체 표기 확인: plan PR에서 붙인 "spec 008이 대체" 표기(R-838)가 구현과 맞는지 단위 6 PR에서 본다. 다르면 표기만 고치고 PR에 적는다 〔단위 6〕

---

## 의존과 순서

- T002는 끝났다(2026-12-02).
- 단위 1 → 단위 2 → 단위 3 → 단위 4 → 단위 5 → 단위 6 → 단위 7(plan "작업 단위").
- 단위 3은 단위 1 뒤, 단위 5는 단위 2·3 뒤, 단위 4는 단위 3 뒤, 단위 6은 단위 4·5 뒤다.
- 단위 7은 없는 버튼을 설명하지 않도록 단위 4와 6이 모두 병합될 수 있을 때 병합한다.
- 같은 단위 안에서 [P] Red 태스크는 나란히 쓸 수 있고, 각 Green은 짝 Red 뒤다. T005와 T007은 같은 `NotchSessionPauseTests.swift`를 쓰므로 T005 Red 커밋 뒤 T007을 이어 쓴다.

### 단위 안 병렬 예

- 단위 1: T003, T005, T009, T011, T013을 나란히 Red로 쓰고, T004 → T006 → T007 → T008 → T010 → T012 → T014 순으로 Green.
- 단위 2: T015, T017, T019, T023, T025를 나란히 Red로 쓰고, T016 → T018 → T020 → T021 → T022 → T024 → T026 순으로 Green.

## 작업 단위와 Issue

| 단위 | 태스크 | Issue 제목 후보 | 브랜치 |
|---|---|---|---|
| 1 | T001, T003~T014, T042 | spec 008 단위 1: 일시 중지 순수 로직과 moka-sim | `feat/<issue>-pause-core` |
| 2 | T015~T026 | spec 008 단위 2: 긴급 순수 로직과 moka-sim | `feat/<issue>-urgent-core` |
| 3 | T027~T030 | spec 008 단위 3: 일시 중지 앱 연결 | `feat/<issue>-pause-app` |
| 4 | T002, T031~T033 | spec 008 단위 4: 일시 중지 화면 | `feat/<issue>-pause-screens` |
| 5 | T034~T035 | spec 008 단위 5: 긴급 앱 연결 | `feat/<issue>-urgent-app` |
| 6 | T036~T038, T043 | spec 008 단위 6: 긴급 화면 | `feat/<issue>-urgent-screens` |
| 7 | T039~T041 | spec 008 단위 7: 도움말 노치 문장 | `feat/<issue>-pause-help` |

## FR·SC ↔ 태스크

| 요구 | 태스크 |
|---|---|
| R-801 | T003, T004, T005, T031, T032 |
| R-802 | T005~T008, T029~T032 |
| R-803 | T005, T006, T011, T012, T029~T032 |
| R-804 | T005, T006, T029~T032 |
| R-805 | T005, T009, T010, T011 |
| R-806 | T007, T008, T011, T029, T030 |
| R-807 | T005, T006, T029, T030 |
| R-808 | T027, T028, T031, T032 |
| R-811 | T019~T022, T034~T037 |
| R-812 | T017~T022, T034~T037 |
| R-813 | T015, T016, T021, T022, T035 |
| R-814 | T015, T016, T021, T022, T034~T037 |
| R-815 | T003, T005, T013, T015, T021, T025 |
| R-831 | T009, T010, T031 |
| R-832 | T009, T010, T029, T030, T031 |
| R-833 | T005, T009, T021, T029 |
| R-834 | T011, T012, T023, T024 |
| R-835 | 모든 시험(가짜만, 주입 시계) |
| R-836 | T031, T032, T036, T037 |
| R-837 | T039~T041 |
| R-838 | plan PR에서 끝남, T043 |
| SC-801 | T005, T011, T029 |
| SC-802 | T007, T011, T033 |
| SC-803 | T021, T034, T038 |
| SC-804 | T021, T023 |
| SC-806 | T009, T021, T023 |
| SC-807 | 기존 시험 번들 경계(quickstart 1) |
| SC-808 | T005, T009, T029 |
