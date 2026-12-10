# 성능 지표 검사 도입 가이드 (초안)

이 문서는 성능 지표 검사를 다른 저장소에 붙이는 방법을 설명합니다.
두 저장소에서 실제로 한 작업만 근거로 썼습니다.

- **Form**: Expo-Form-Server (NestJS, TypeORM)
- **Attendance**: Expo-Attendance-Server (Kotlin, Spring, Hibernate). 원격 저장소 이름은 `Expo-Attention-Server`입니다.

표시를 세 가지 씁니다.

- **[읽음]**: 파일, PR 번호, Actions 실행 번호로 직접 확인했습니다.
- **[추정]**: 근거는 있지만 직접 확인하지는 못했습니다.
- **미확인**: 확인하지 못했습니다.

조사한 날짜는 2026-12-10입니다.

- Form: `origin/develop`과 같은 로컬 브랜치를 읽었습니다.
- Attendance: `origin/develop`과 `origin/main`을 읽었습니다.

파일 경로 뒤의 줄 번호(예: `파일:164`)는 조사 당시 기준입니다. 파일이 바뀌면 맞지 않을 수 있습니다.

---

## 1. 이 도구가 하는 일

AI가 만든 코드는 대개 잘 돌아갑니다. 그런데 쿼리를 하나 더 부르거나, 응답에 필드를 몇 개 더 싣는 일이 자주 생깁니다. 이런 변화는 리뷰에서 잘 보이지 않습니다. 하나씩은 작지만 쌓이면 서비스가 느려집니다.

이 검사는 PR마다 정해 둔 API를 실제 DB로 호출합니다. 그리고 쿼리 수와 응답 크기를 잽니다. 정해 둔 상한을 넘으면 PR 댓글과 실패 상태로 알려 줍니다.

**알려 줄 뿐, 병합을 막지는 않습니다.** 두 저장소 모두 이 검사(`perf-budget`)를 필수 체크로 두지 않았습니다. 그래서 검사가 실패해도 PR은 병합됩니다 [읽음, 두 저장소의 ruleset].

**잡는 것과 못 잡는 것**

아래 표의 **invariant 지표**는 조건을 바꿔 잰 값이 모두 같아야 통과하는 지표입니다.

| 변화 | 잡는가 | 근거 |
| --- | --- | --- |
| 쿼리 수 증가 | 잡습니다 | 회귀 시험 PR에서 실패했습니다. Form #338은 "8>7", Attendance #341은 "3>2"였습니다 [읽음] |
| 데이터가 늘수록 쿼리도 늘어나는 구조(N+1) | 데이터 양을 바꿔 두 번 이상 잴 때만 잡습니다 | invariant 지표로 잽니다. Form은 N=250과 500, Attendance는 프로그램 10개와 20개로 잽니다 [읽음] |
| 쿼리 수는 그대로이고 응답만 커짐 | 바이트 지표가 있어야 잡습니다 | Form은 바이트 지표가 4개 있습니다. Attendance는 쿼리 지표 1개뿐이라 못 잡습니다 [읽음] |
| 재지 않는 API의 변화 | 못 잡습니다 | 두 저장소 모두 API를 1개씩만 잽니다 [읽음] |
| 로직 오류, 코드 스타일, 응답 시간 | 못 잡습니다 | 이런 값은 재지 않습니다 |

- **N+1 쿼리**: 목록을 한 번 읽은 뒤 항목마다 쿼리를 한 번씩 더 부르는 구조입니다.

---

## 2. 붙이기 전 점검

**"실제 DB를 거치는 API"를 세는 기준은 두 가지입니다.**

- **기준 A (코드 경로)**: 코드를 따라가면 DB에 닿는 API를 셉니다.
- **기준 B (테스트)**: 서비스를 가짜(mock)로 바꾸지 않은 테스트가 실제 DB까지 거쳐 그 API를 부르는지 셉니다.

검사에 쓸 수 있는 것은 기준 B입니다. 이 검사는 테스트를 돌려서 재기 때문입니다. 가짜 서비스 뒤에서는 쿼리 수가 0이고, 응답도 가짜 값입니다.

| 점검 항목 | Form | Attendance |
| --- | --- | --- |
| 전체 API 수 | 34개 (컨트롤러 라우트) | 38개 (컨트롤러 API. 외부 호출 정의 20개는 뺌) |
| 기준 A: 코드상 DB에 닿음 | 32개 [추정] | 37개 [추정] |
| 기준 B: 실제 DB 테스트가 부름 | 4개 (4/34 = 11.8%), 앞선 조사 값 | 33개 (33/38 = 86.8%), 앞선 조사 값 |
| CI 타입 검사 | 없습니다. `pnpm run build`는 main 대상 PR에서만 돌고, `test/`와 `*spec.ts`는 빌드에서 빠집니다 | `verify`가 `compileKotlin`, `compileTestKotlin`을 돌립니다. 측정 소스(`perfTest`)는 컴파일하지 않습니다 |
| CI 린트 | 없습니다. PR #320에서 지웠고, 지금은 커밋 전 훅에서만 돕니다 | `ktlintCheck`가 돕니다. 측정 소스도 검사합니다 |
| 기본 브랜치 / PR 대상 | `main` / `develop` | `main` / `develop` |
| 병합 대기열 | 씁니다 (ruleset `protect-develop`) | 쓰지 않습니다 |
| `perf-budget`이 필수 체크인가 | 아닙니다 | 아닙니다 |
| main에 병합하면 배포되는가 | 됩니다 (`deploy.yml`, `push: main`) | 됩니다 (`deploy.yml`, `push: main`) |

**두 기준의 값이 다른 이유**

- **Form (32개와 4개)**
  - 34개 중 HTTP 테스트가 부르는 API는 26개입니다.
  - 그중 21개는 Expo-Form-Server의 `src/admin-access/admin-access.spec.ts`에서만 불립니다. 이 파일은 서비스를 가짜로 바꿉니다(:149-206).
  - 그래서 코드에는 DB 경로가 있지만, 테스트에서는 DB까지 가지 않습니다.
- **Attendance (37개와 33개)**
  - field-visit API 5개는 Expo-Attention-Server의 `FieldVisitApiSpec`이 서비스를 가짜로 바꿔서만 부릅니다. 그래서 기준 B에서 빠집니다.
  - SSE API `GET /attendance/summary/{expoId}/events`는 DB를 쓰는 코드 경로를 찾지 못해 기준 A에서 뺐습니다. 기준 B에서는 가짜 없이 불려서 33개에 들어 있습니다. 이 API가 DB를 읽는지는 미확인입니다.
  - 정리하면 37 − 5 + 1 = 33입니다.

**값을 어떻게 얻었나**

- 기준 A 값(32개, 37개)은 조사 에이전트가 코드를 따라가며 센 값이고, 이 문서를 쓸 때 다시 세지 않았습니다 [추정].
  - 기준 B보다 근거가 약합니다. 기준 B는 테스트 파일마다 줄 번호를 남긴 조사에서 왔고, 기준 A는 그런 기록이 없습니다.
  - 컨트롤러의 `@Get`, `@...Mapping`을 셌습니다.
  - 서비스에서 저장소(repository, store) 호출을 따라갔습니다.
  - 실행해서 확인하지는 않았습니다. 캐시나 분기 때문에 쿼리가 나가지 않는 경우는 미확인입니다.
- 기준 B 값(4개, 33개)은 HTTP 테스트가 부르고 서비스를 가짜로 바꾸지 않는 API를 코드에서 직접 센 값입니다.
  - 앞선 조사에서 코드를 읽어 센 값이고, 이 문서를 쓸 때 다시 세지 않았습니다.

**붙일 만한지 판단하기**

- 기준 B가 3개 이하면 효과가 작습니다. 이 기준은 판단일 뿐, 시험해서 얻은 값이 아닙니다.
- Form은 기준 B가 4개뿐입니다. Form은 측정용 테스트를 따로 써서 API 1개를 깊게 잽니다.
- 타입 검사가 측정 파일까지 확인하는지 먼저 보세요. 6장 함정 5에 이유가 있습니다.

---

## 3. 구성

검사는 세 부분으로 나뉩니다. 세 부분을 잇는 것은 **결과 JSON 파일 하나**입니다.

| 부분 | 하는 일 | 프로젝트마다 할 일 | Form | Attendance |
| --- | --- | --- | --- | --- |
| 측정 | API를 부르고, 쿼리 수와 바이트를 재서 결과 JSON을 씁니다 | **새로 씁니다** | `test/metrics/*.metrics-spec.ts`, `perf/measure.sh`, `perf-metrics.yml` | `src/perfTest/.../ProgramSummaryQueryCountPerf.kt`, `perf-metrics.yml` |
| 상한 | 지표마다 넘으면 안 되는 값을 적어 둡니다 | **계산합니다** | `perf/limits.json` | `perf/limits.json` |
| 보고 | 결과와 상한을 비교해 통과/실패를 정하고 댓글을 답니다 | **unslop 재사용 워크플로를 부릅니다** (4.3절). 두 저장소는 아직 복사본을 씁니다 | `.github/scripts/perf-report.cjs`, `perf-result-schema.jq`, `perf-report.yml` | Form 파일을 복사했습니다. 주석과 Node 설치 단계만 바꿨습니다 [읽음, diff] |

**결과 JSON이 연결점인 이유** (근거: Expo-Form-Server의 `report/metric-schema.md`)

- 보고 쪽은 지표의 뜻을 몰라도 됩니다. 몇 가지 칸만 읽고 표를 그리고 통과/실패를 정합니다(1장, 4장).
  - `metricSet`: 지표 묶음 이름
  - `metrics[].id`: 지표 이름
  - `kind`: 통과/실패를 가리는 방식입니다. 상한 이하면 통과(`max`)인지, 잰 값이 모두 같아야 통과(`invariant`)인지 정합니다.
  - `value`: 잰 값
- 그래서 측정은 어떤 언어로 써도 됩니다. 이 JSON만 맞게 쓰면 됩니다. Attendance는 Kotlin으로 같은 JSON을 썼습니다. 보고 쪽은 고치지 않았는데도 통과/실패가 제대로 나왔습니다(#339~#341) [읽음].
- 상한은 결과 파일에 넣지 않습니다. 상한 파일에 따로 둡니다(4장). 결과 파일은 PR의 코드가 만들기 때문입니다.
- 상한 파일의 지표마다 basis가 붙습니다.
  - **basis**: 상한을 어떻게 계산했는지 적어 두는 칸입니다. 잰 값, 여유 비율, 올림 방법을 적습니다.
  - `max`는 basis로 다시 계산할 수 있어야 합니다(6.1장).

---

## 4. 붙이는 순서

### 4.1 측정

- 잴 API를 1개 고릅니다. 목록을 돌려주고, 데이터가 늘어날 API가 좋습니다.
- 쿼리 수를 세는 방법:
  - Form: TypeORM `Logger`의 `logQuery`에서 SQL을 모읍니다.
  - Attendance: Hibernate Statistics의 `prepareStatementCount`로 셉니다. SQL 문장 기록에는 `StatementInspector`를 씁니다. 둘 다 이 테스트에서만 켭니다.
- 측정 테스트는 일반 테스트와 나눕니다.
  - Form: 파일 이름 끝 `.metrics-spec.ts`, 설정 파일 `vitest.config.metrics.ts`, 실행 명령 `pnpm perf:measure`
  - Attendance: 소스 폴더 `src/perfTest`, Gradle 태스크 `perfTest`. `test`, `check`, `build`에는 연결하지 않습니다.
- **확인할 것**
  - 결과 JSON이 스키마에 맞는지 봅니다.
  - 같은 실행에서 두 번 잰 값이 같은지 봅니다(`stable: true`).
  - 기본 브랜치에 push했을 때 측정이 성공하는지 봅니다.
  - 측정 결과는 **아티팩트**로 올라갑니다. 아티팩트는 CI 실행이 남기는 파일 묶음입니다. 이름은 `perf-metrics`입니다.

### 4.2 상한

- develop에 push했을 때 성공한 측정 값으로 정합니다.
- 계산 규칙 (Expo-Form-Server의 `report/metric-plan.md:342-344`, 조사 당시 기준):
  - 쿼리 수는 여유 없이 정합니다. 7을 쟀으면 상한도 7입니다. 여유를 두면 쿼리가 1개 늘어도 놓칩니다.
  - 바이트는 1.25배 한 뒤 1024 단위로 올립니다.
- **params**를 결과 JSON과 글자 그대로 맞춥니다.
  - params는 측정 조건입니다. 데이터 개수, 페이지 크기 같은 값입니다.
  - 6장 함정 3에 이유가 있습니다.
- **확인할 것**: 몇 번 실행해서 정했는지 basis에 남깁니다.
  - Form은 3번 실행해서 정했습니다.
  - Attendance는 1번 실행해서 정했고, #337 본문에 "확인 필요"라고 적었습니다.

### 4.3 보고 붙이기

- 새 저장소는 보고 스크립트를 복사하지 않고 unslop의 재사용 워크플로(`.github/workflows/report.yml`, `on: workflow_call`)를 부릅니다.
  - [`examples/perf-report.yml`](../examples/perf-report.yml)을 `.github/workflows/perf-report.yml`로 복사합니다.
  - 스크립트(`perf-report.cjs`, `perf-result-schema.jq`)는 실행할 때 unslop에서 받습니다. 호출하는 저장소에 둘 필요가 없습니다.
- 프로젝트에 맞게 `with:`로 바꿀 수 있는 값(괄호 안은 기본값):
  - `base-branch` (`develop`)
  - `measure-workflow` (`perf-metrics.yml`)
  - `artifact` (`perf-metrics`)
  - `limits-path` (`perf/limits.json`)
  - `status-context` (`perf-budget`)
  - `unslop-ref` (`main`): `uses:`의 `@` 뒤 값과 같게 둡니다.
- `uses:`는 `@main` 대신 태그나 커밋 sha로 고정하기를 권합니다. `@main`이면 unslop main의 변경이 바로 쓰기 권한(댓글, 상태)으로 실행됩니다.
- **확인할 것**: 예시 파일의 `workflows: [perf-metrics]`가 측정 워크플로의 `name:`과 같은지 봅니다. 6장 함정 2를 보세요.

**Form과 Attendance의 현재 상태**: 두 저장소는 재사용 워크플로가 생기기 전에 붙여서, 아직 `.github/scripts/`에 보고 스크립트 복사본을 둡니다. Attendance는 Form 파일을 복사하고 Node 설치 단계만 더했습니다(#338). 복사본에는 unslop의 일반화 변경(`baseBranch`, `limitsPath`)이 없습니다.

### 4.4 main 반영

- 보고 워크플로는 `workflow_run`으로 돕니다.
  - **workflow_run**: 다른 워크플로가 끝났을 때 이어서 도는 GitHub Actions 트리거입니다.
- 이 트리거는 **기본 브랜치(main)에 파일이 있어야** 돕니다. 6장 함정 1을 보세요.
- 그래서 develop에 병합하는 것만으로는 돌지 않습니다. 릴리스로 main에 넣어야 합니다.
  - Form: #332
  - Attendance: #285
- **확인할 것**
  - main 병합이 배포로 이어지는지 봅니다. 6장 함정 6을 보세요.
  - main에 넣은 뒤 첫 `perf-report` 실행이 생기는지 봅니다.

### 4.5 시험 PR 세 종류

비교 대상은 **기준선**입니다. 기준선은 PR이 갈라져 나온 develop 커밋에서 잰 값입니다. 두 저장소의 세 PR 모두 기준선을 찾았습니다.

| 종류 | 무엇을 바꾸나 | 기대 결과 | Form | Attendance |
| --- | --- | --- | --- | --- |
| 정상 | 문서 한 줄 | 성공, 모든 지표 통과 | #336 성공 | #339 성공. 2번 push했고 댓글 1개가 고쳐졌습니다 |
| 상한 변경 | 상한 +1 | 경고와 "(변경)" 표시 | #337: 7→8, **성공** | #340: 2→3, **성공** |
| 회귀 | 쿼리 1개 추가 | 실패 | #338: "8>7, 3>2" | #341: "3>2" |

- 시험 PR은 병합하지 않고 닫습니다. 두 저장소 모두 닫았습니다 [읽음].
- 상한을 바꾼 PR이 **성공**한다는 점을 기억하세요. 6장 함정 4를 보세요.

---

## 5. 두 저장소 비교

| 항목 | Form | Attendance |
| --- | --- | --- |
| 스택 | NestJS, TypeORM, Postgres, pnpm, Node 26 | Kotlin, Spring, Hibernate, Gradle, JDK 21 (temurin) |
| 쿼리 수 세는 방법 | TypeORM `Logger.logQuery` | Hibernate Statistics `prepareStatementCount`와 `StatementInspector` |
| 측정 테스트 분리 | 파일 이름 끝 `.metrics-spec.ts`와 전용 vitest 설정 | 소스 폴더 `src/perfTest`와 Gradle 태스크 `perfTest` |
| 측정 DB | CI `services: postgres` (이미지 다이제스트로 고정) | Testcontainers `postgres:17-alpine` (고정하지 않음) |
| 측정 API / 지표 | `GET /internal/surveys/:expoId/public-answers`, 지표 6개 (쿼리 2, 바이트 4) | `POST /internal/program-attendances/summary`, 지표 1개 (쿼리) |
| 상한 | 쿼리 7, 2 / 바이트 21504, 53248, 175 | 쿼리 2 |
| 바꿔야 했던 고정값 | 보고 스크립트가 PR을 고르는 방법을 고쳤습니다. 이제 이벤트의 PR 목록에서 develop 대상 PR을 고릅니다(#335의 커밋 `7f68d12`) | Node 22 설치 단계를 더했습니다. Gradle 프로젝트라 Node가 없었습니다(#338) |
| 걸렸던 것 | 측정 파일의 타입 오류가 CI를 통과했습니다. #303이 생성자 인자를 바꿨고, #326이 고쳤습니다 | 문제가 생겨 고친 기록을 찾지 못했습니다(#336~#342를 확인) |

두 저장소에 똑같이 생긴 일이 하나 있습니다. develop에 병합한 뒤 main에 반영하기 전까지는 보고가 돌지 않았습니다. 이 내용은 6장 함정 1에 있습니다.

---

## 6. 함정 모음

### 함정 1. `workflow_run`은 기본 브랜치에 있는 파일로만 돕니다

**실제로 겪음 (Attendance #338, #285 / Form #335, #332)**

| 저장소 | 근거 | 수준 |
| --- | --- | --- |
| Attendance | #338을 develop에 병합한 뒤 측정은 4번 돌았습니다(48320764921 외 3건). 그런데 보고는 한 번도 돌지 않았습니다. 첫 보고 실행 48325126464는 #285를 main에 병합한 뒤에 생겼고, 브랜치가 `main`입니다 | 실행 기록으로 확인 [읽음] |
| Form | 첫 보고 실행 48286153963은 #335의 develop 병합보다 늦고, #332의 main 병합 바로 뒤입니다 | 시간 순서로만 짐작한 것 [읽음]. Expo-Form-Server의 `perf-report.yml:8` 주석은 아직 "미확인"입니다 |

### 함정 2. `workflows:` 이름이 측정 워크플로 `name:`과 한 글자라도 다르면, 오류 없이 그냥 돌지 않습니다

**코드만 읽고 쓴 위험**

- 지금 두 저장소의 이름은 같습니다(Expo-Form-Server와 Expo-Attention-Server의 `perf-report.yml:11`, `perf-metrics.yml:1`) [읽음].
- 이름이 달라서 돌지 않은 일은 두 저장소 모두 없었습니다(미확인).
- `workflow_run`이 워크플로를 이름으로 찾기 때문에 생기는 위험입니다 [추정].
- 붙인 뒤에는 PR 하나로 보고 실행이 생기는지 꼭 보세요.

### 함정 3. 상한 파일의 params가 결과 JSON의 params와 똑같아야 합니다

**코드만 읽고 쓴 위험**

- 다르면 형식 오류로 실패합니다. 측정 조건이 다르면 같은 상한으로 비교할 수 없기 때문입니다(Expo-Form-Server의 `report/metric-schema.md` 6.2장).
- 코드 위치: Expo-Form-Server의 `.github/scripts/perf-report.cjs:157`, `:281` [읽음]. Expo-Attention-Server에도 같은 파일을 복사했습니다
- 실제 PR에서 일어난 적은 없습니다(미확인). Attendance #338 본문에 로컬에서 확인한 기록만 있습니다.
- 데이터 개수 같은 측정 조건을 바꾸면, 같은 PR에서 상한 파일의 params도 바꿔야 합니다.

### 함정 4. PR이 상한 파일을 고쳐서 검사를 피해 갈 수 있습니다

**실제로 겪음 (시험 PR Form #337, Attendance #340)**

지금 상태 [읽음, 두 저장소 같음]:

- **파일을 지우면** 막힙니다. 상한 파일이 사라지면 형식 오류가 납니다(Expo-Form-Server의 `.github/scripts/perf-report.cjs:551-553`).
- **값을 고치면** 막지 못합니다.
  - 통과/실패를 가릴 때 PR 쪽 상한 파일을 쓰기 때문입니다(Expo-Form-Server의 `.github/scripts/perf-report.cjs:164`).
  - 상한을 올린 시험 PR은 경고만 남기고 성공했습니다.
- `perf-budget`은 필수 체크가 아닙니다. 실패해도 병합을 막지 못합니다.
- Form에는 CODEOWNERS 파일이 있습니다. 하지만 ruleset이 코드 소유자 리뷰를 요구하지 않습니다(`require_code_owner_review: false`).

막는 방법 (**두 저장소 모두 아직 적용하지 않았습니다. 효과는 미확인입니다**):

1. `perf-budget`을 ruleset의 필수 체크에 넣습니다.
2. 상한 파일에 CODEOWNERS를 지정하고, ruleset에서 코드 소유자 리뷰를 켭니다.
3. 통과/실패를 가릴 때 base 쪽 상한 파일을 씁니다. 상한을 바꾸는 PR은 따로 사람이 승인합니다.

### 함정 5. 테스트 파일은 타입 검사를 받지 않아서 조용히 깨질 수 있습니다

**실제로 겪음 (Form #303, #326)**

- **Form** [읽음]
  - Expo-Form-Server의 `tsconfig.build.json`이 `test`와 `**/*spec.ts`를 빌드에서 뺍니다. Vitest는 타입을 검사하지 않습니다.
  - #303이 `SurveyPublicService`의 생성자 인자를 바꿨습니다. 측정 파일은 예전 인자를 그대로 썼는데도 CI를 통과했습니다.
  - #326에서 고쳤습니다.
- **Attendance** [읽음]: 사고는 없었지만 구조가 같습니다.
  - Expo-Attention-Server의 `verify`는 `perfTest` 소스를 린트하지만 컴파일하지는 않습니다(실행 48297813307 로그).
  - `perfTest` 컴파일은 필수 체크가 아닌 `perf-metrics`에서만 일어납니다.
- 대책: 측정 파일도 CI의 타입 검사나 컴파일에 넣습니다. 두 저장소 모두 아직 넣지 않았습니다.

### 함정 6. main 병합이 배포로 이어지는 저장소는 반영 시점을 따로 정해야 합니다

**실제로 겪음 (Form #332, Attendance #285)**

- 함정 1 때문에 검사를 켜려면 main에 반영해야 합니다.
- 두 저장소 모두 `deploy.yml`이 main에 push할 때 돕니다 [읽음].
  - Form: #332를 병합한 바로 뒤에 배포 실행 48285969744가 돌았습니다.
  - Attendance: #285를 병합한 바로 뒤에 배포 실행 48323441745가 돌았습니다.
- 검사만 켜려는 릴리스여도 배포가 같이 나갑니다. 각 팀의 배포 규칙에 맞춰 시점을 정하세요.

### 함정 7. 쿼리 수 상한은 여유가 0이라서, 맞는 변경도 걸립니다

**코드만 읽고 쓴 위험** (상한을 올리는 흐름은 시험 PR Form #337, Attendance #340으로 확인)

- 두 저장소 모두 쿼리 상한의 여유 비율이 1입니다. 잰 값이 곧 상한입니다 [읽음].
- 그래서 쿼리를 하나 더 쓰는 것이 맞는 변경도 실패합니다.
- 이럴 때는 **상한을 올리는 PR을 따로 만들고 사람이 승인합니다.** 상한 파일이 바뀐 PR에는 댓글로 경고와 바뀌기 전후 값이 나옵니다 [읽음].
- 맞는 변경이 실제로 막힌 일은 두 저장소 모두 아직 없습니다(미확인).
- 반대도 챙기세요. 쿼리를 줄였으면 상한도 같이 내려야 합니다(Attendance #337 본문).
- Form #324 본문에는 상한 7과 2 안에 이미 필요 없는 쿼리가 들어 있다고 적혀 있습니다. 상한은 "지금보다 나빠지지 않게" 지킬 뿐입니다. "지금이 좋다"는 뜻은 아닙니다.

---

## 7. 아직 확인하지 못한 것

- **시험 범위**: 두 저장소에서만 시험했습니다. 둘 다 Postgres를 쓰는 백엔드 서버이고, 각각 API 1개를 쟀습니다.
- **다른 스택**: Python, Go 같은 스택에서는 미확인입니다. Expo-Form-Server의 `report/metric-schema.md` 예시 2(프런트엔드 빌드)는 지어낸 예입니다.
- **하한 지표**: 처리량처럼 "이 값 이상이어야 하는" 지표는 지금 형식으로 적을 수 없습니다(Expo-Form-Server의 `report/metric-schema.md` 7장).
- **시간 지표**: 응답 시간은 잴 때마다 값이 흔들립니다. 지금 형식에는 평균 같은 통계값이나 허용 오차를 적을 칸이 없습니다(미확인).
- **병합 대기열**
  - Form은 대기열을 쓰고, 측정 워크플로에 `merge_group` 트리거가 있습니다.
  - 대기열 안에서 보고가 어떻게 도는지는 확인하지 않았습니다.
  - Attendance는 대기열을 쓰지 않습니다.
- **해 보지 않은 대책**: 함정 4의 우회 대책과 함정 5의 측정 파일 타입 검사는 아직 해 보지 않아서 효과를 모릅니다.
- **사례 없는 함정**: 함정 2(이름 불일치)와 함정 3(params 불일치)은 실제 사례 없이 코드와 문서로만 확인했습니다.
- **열려 있는 PR**: 댓글 문구를 바꾸는 PR이 아직 열려 있습니다(Form #340, Attendance #342).
- **숫자를 얻은 방법**
  - 이 문서의 숫자는 2026-12-10에 코드와 문서를 읽어 얻었습니다.
  - 테스트나 측정은 다시 돌리지 않았습니다.
  - 2장의 기준 B 값은 앞선 조사 문서에서 옮겼고, 다시 세지 않았습니다.
