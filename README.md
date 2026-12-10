# unslop

AI가 만든 코드가 쿼리 수나 응답 크기를 조금씩 늘려 서비스가 느려지는 것을, PR 단계에서 알려 주는 도구입니다.

## 상태

초안입니다. 두 저장소(NestJS 하나, Kotlin/Spring 하나)에서만 시험했습니다.
보고 쪽(결과 판정, PR 댓글, 커밋 상태)은 재사용 워크플로로 옮기는 중입니다. 측정 쪽은 프로젝트마다 새로 씁니다.

## 쓰는 법 (보고 쪽)

1. 측정 워크플로가 결과 JSON을 아티팩트로 올리게 합니다. 형식은 도입 가이드 3장을 봅니다.
2. 상한 파일(기본 `perf/limits.json`)을 둡니다.
3. [`examples/perf-report.yml`](examples/perf-report.yml)을 `.github/workflows/perf-report.yml`로 복사하고 값을 맞춥니다.
4. 이 파일을 기본 브랜치(보통 main)에 넣습니다. `workflow_run`은 기본 브랜치에 있는 파일로만 돕니다.

## 원본과 복사본

- 보고 쪽의 원본은 이 저장소(unslop)입니다: `scripts/`와 `.github/workflows/report.yml`.
- Expo-Form-Server와 Expo-Attendance-Server의 `.github/scripts/perf-report.cjs`, `perf-result-schema.jq`, 테스트는 재사용 워크플로가 생기기 전에 만든 복사본입니다.
- 보고 로직이나 문구는 unslop에서 먼저 고칩니다. 복사본은 재사용 워크플로로 옮기기 전까지 손으로 맞춰야 합니다.
- 측정 쪽(측정 테스트, 측정 워크플로, 상한 파일)은 프로젝트마다 따로 둡니다. 원본이 없습니다.

## 문서

- [도입 가이드](docs/adoption-guide.md): 붙이는 순서, 두 저장소 비교, 함정 모음
