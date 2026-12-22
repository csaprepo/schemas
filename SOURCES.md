# Sources

이 저장소의 JSON Schema는 KISA가 공식 배포한 스키마가 아니라 `csaprepo` 프로젝트가 공개 자료와 실제 배포 데이터 형식을 바탕으로 정의한 데이터 계약입니다.

## 프로젝트 정의 스키마

- 공식 KISA JSON Schema: 없음
- 작성 주체: `csaprepo` 프로젝트
- 확인일: 2026-12-22

| 스키마 | 프로젝트 데이터 | 공식 자료 출처 |
| --- | --- | --- |
| `service.schema.json` | `services/data/services.json`의 개별 항목 | [KISA CSAP 인증서 발급현황](https://isms-p.or.kr/sttus/vrtl/selectVrtlCrtfctList.do) |
| `services.schema.json` | `services/data/services.json` 전체 | [CSAP Services 출처](https://github.com/csaprepo/services/blob/main/SOURCES.md) |
| `provenance.schema.json` | `services/data/provenance.json` | [CSAP Services 출처](https://github.com/csaprepo/services/blob/main/SOURCES.md) |
| `vulnerability-guide.schema.json` | `guides/vulnerability/data/json/*.json` | [CSAP Guides 출처](https://github.com/csaprepo/guides/blob/main/SOURCES.md) |

스키마 파일의 존재는 KISA의 공식 보증이나 승인을 의미하지 않습니다. JSON 산출물을 유지하는 경우에만 대응 스키마를 함께 유지하고, 데이터 형식이 바뀌면 같은 변경에서 스키마와 README를 갱신합니다.
