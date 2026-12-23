# AI Agent Instructions

## Repository purpose

이 저장소는 CSAP 프로젝트가 실제로 배포하는 JSON 데이터의 검증 규칙을 JSON Schema Draft 2020-12로 제공한다.

## Active schemas

- `service.schema.json`: `services.json`의 개별 인증 서비스
- `services.schema.json`: 인증 서비스 배열 전체
- `provenance.schema.json`: 서비스 수집 출처와 산출물 무결성 정보
- `vulnerability-guide.schema.json`: 취약점 가이드 JSON 문서

## Source of truth

- 이 스키마들은 KISA가 배포한 공식 스키마가 아니라 `csaprepo` 프로젝트의 데이터 계약이다.
- 대상 데이터와 출처 관계는 `README.md`와 `SOURCES.md`에서 확인한다.
- 실제 데이터 형식이 스키마 설명과 충돌하면 변경 이력과 생성 코드를 확인하고, 데이터와 스키마를 같은 변경에서 정합화한다.

## Reading and analysis guidance

- 스키마와 대상 JSON을 실제 JSON 파서로 읽고, 단순 텍스트 검색만으로 구조 적합성을 판단하지 않는다.
- 단일 항목 스키마와 배열 전체 스키마를 구분한다.
- `$ref`, `$defs`, `required`, `additionalProperties`와 `format`의 의미를 함께 확인한다.
- `format` 검증은 검증기 설정에 따라 달라질 수 있음을 답변에 반영한다.
- 스키마가 존재한다는 이유로 KISA의 승인이나 공식 보증이 있다고 표현하지 않는다.
- 검증 결과, 데이터에 직접 존재하는 사실과 스키마 해석을 구분한다.

## Editing guardrails

- 실제로 배포 중인 JSON에 필요한 스키마만 유지한다.
- 대상 JSON 없이 예상 형식만으로 새 스키마를 만들지 않는다.
- 필드를 완화하거나 추가할 때 실제 데이터와 하위 호환성에 미치는 영향을 확인한다.
- `$id`와 외부 `$ref`는 공개 저장소에서 해석 가능한 안정적인 URL을 사용한다.
- Markdown 전용 자료를 검증하기 위한 JSON Schema를 다시 만들지 않는다.
- 검증 실패를 없애기 위해 `required`, 타입이나 `additionalProperties`를 임의로 완화하지 않는다. 데이터와 스키마 중 어떤 쪽이 잘못됐는지 먼저 확인한다.
- 계약을 변경하는 작업은 대상 데이터, 변경 필드, 호환성 영향과 관련 저장소를 먼저 제시하고 사용자의 명시적 요청을 확인한다.
- 기존 작업 트리의 관련 없는 사용자 변경사항을 보존한다.

## Instruction scope

- 이 파일에는 지속적으로 적용되는 저장소 전체 규칙만 유지한다.
- 반복되는 검증 절차는 테스트나 스크립트로 관리한다.
- 하위 폴더의 `AGENTS.md`가 더 구체적인 지침을 제공하면 가까운 지침을 우선한다.

## Validation

- 모든 스키마의 JSON 문법과 Draft 2020-12 선언을 확인한다.
- `service.schema.json`은 서비스 항목 전체에 적용한다.
- `services.schema.json`은 `services.json` 전체에 적용한다.
- `provenance.schema.json`은 실제 `provenance.json`에 적용한다.
- `vulnerability-guide.schema.json`은 취약점 JSON 전체에 적용한다.
- 삭제·이름 변경된 스키마를 가리키는 남은 참조가 없는지 검색한다.
- 변경 후 `git diff --check`와 `git status --short`를 확인한다.
