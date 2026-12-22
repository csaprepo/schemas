# CSAP Schemas

CSAP 공개 저장소에서 실제로 배포하는 JSON 데이터의 계약을 정의하는 JSON Schema 모음입니다. 모든 스키마는 JSON Schema Draft 2020-12를 사용합니다.

이 스키마들은 KISA 공식 배포물이 아니라 `csaprepo` 프로젝트가 정의한 검증 규칙입니다. 출처와 적용 원칙은 [`SOURCES.md`](SOURCES.md)를 확인하세요.

## 활성 스키마

| 파일 | 검증 대상 | 범위 |
| --- | --- | --- |
| `service.schema.json` | `services/data/services.json`의 개별 항목 | 인증 서비스 1건 |
| `services.schema.json` | `services/data/services.json` | 인증 서비스 배열 전체 |
| `provenance.schema.json` | `services/data/provenance.json` | 수집 출처·조건·건수·산출물 해시 |
| `vulnerability-guide.schema.json` | `guides/vulnerability/data/json/*.json` | 취약점 가이드 문서 1개 |

`services.schema.json`은 배열의 각 항목을 `service.schema.json`으로 검증합니다. 따라서 개별 서비스 구조를 변경할 때는 `service.schema.json`을 수정하고, 전체 파일의 최상위 구조를 변경할 때는 `services.schema.json`도 함께 수정해야 합니다.

## 관리 원칙

- 실제로 배포 중인 JSON에 대해서만 스키마를 유지합니다.
- Markdown으로만 제공하는 인증기준, FAQ, 자산관리대장 및 보안운영명세서는 이 저장소의 검증 대상이 아닙니다.
- 스키마를 변경할 때는 대응 JSON 전체를 같은 변경에서 검증합니다.
- 날짜와 URI의 `format` 검증 여부는 사용하는 JSON Schema 검증기의 설정에 따라 달라질 수 있습니다.
- 스키마의 존재는 KISA의 공식 보증이나 승인을 의미하지 않습니다.

## 관련 저장소

- [CSAP Services](https://github.com/csaprepo/services)
- [CSAP Guides](https://github.com/csaprepo/guides)
