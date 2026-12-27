---
order: 3
item_layout: top-middle
border: weak
title: 카카오클라우드 OpenAPI 품질 관리 및 운영 자동화
caption: 2026.03 ~ 현재
---

개발 인원이 늘어나면서 같은 유형의 요청에도 서비스마다 검증 방식과 오류 응답이 달라지는 문제가 발생했습니다. 서비스 간 일관성을 유지하기 위해 품질 개선 과제를 직접 제안하고, 공통 정책 수립부터 자동 검증 체계 구축까지 주도했습니다.

**기술 스택** Kotlin, Java, Python, Temporal, Elasticsearch, Kubernetes, GitHub Actions, Argo CD, Vault, OpenTelemetry

- **API 품질 기준 수립 및 개발 표준화**
  - 반복되는 QA 이슈를 분석해 입력 검증 순서와 오류 응답 정책을 수립하고, **공통 검증 계층을 구현해 전체 OpenAPI에 적용**
  - 설계 내용과 기술 선택의 근거를 문서로 기록하고, 구현 전 팀 내 설계 리뷰 진행
  - API 공통 개발 규칙을 문서화하고 코드 리뷰를 통해 서비스 간 구현 일관성 유지

- **E2E 테스트 자동화 체계 구축**
  - Python과 pytest로 E2E 테스트 환경을 구축해 기존에 QA에서 수동으로 확인하던 정상·오류 시나리오를 자동 검증
  - Gateway의 API 메타데이터와 E2E 테스트를 대조해 **신규·변경 API와 테스트 누락 영역을 식별하는 도구 개발**

- **Kubernetes 배포 및 운영 안정성 개선**
  - Kustomize와 Argo CD를 활용해 Kubernetes 환경에 OpenAPI를 배포하고, GitHub Actions로 **컨테이너 이미지 빌드 및 3개 리전의 배포 설정 갱신 자동화**
  - 스테이징 환경의 Namespace 삭제로 Secret이 유실된 경험을 바탕으로 Vault와 Argo CD를 연동해 Namespace 재생성 시 Secret이 자동 복구되도록 개선

- **운영 모니터링 및 장애 대응 도구 구축**
  - 운영망 접근이 제한된 환경에서도 오류 원인과 API 사용 현황을 확인할 수 있도록 **Temporal 기반 오류 알림 및 정기 리포트 구축**
  - Trace ID를 기반으로 Elasticsearch에서 오류 로그를 조회하고, 조회 실패 시 최대 24시간 동안 재시도해 기존 알림에 후속 정보 전달
  - OpenTelemetry·Jaeger 기반 분산 추적과 Next.js 운영 콘솔을 구축해 요청별 처리 흐름과 오류 발생 지점을 시각화
