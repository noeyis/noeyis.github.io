---
order: 1
item_layout: top-middle
border: weak
title: 카카오클라우드 OpenAPI 개발
caption: 2024.11 ~ 현재
quote: 카카오클라우드의 인프라 리소스를 외부 고객과 내부 서비스가 코드로 제어할 수 있도록 제공하는 공식 <a href="https://docs.kakaocloud.com/openapi" target="_blank" rel="noopener noreferrer">OpenAPI</a>입니다.
---

기존에는 외부에 제공되는 공식 OpenAPI가 없었고, 서비스별 백엔드 API가 서로 다른 규격으로 개발되어 있었습니다. 필드 명명 규칙, URI, HTTP Status Code, 페이지네이션, 에러 및 응답 구조가 서비스마다 달라 외부 고객과 내부 서비스가 일관된 방식으로 인프라 리소스를 제어하기 어려웠습니다.

이를 해결하기 위해 서비스별 백엔드 API를 공통 규격으로 변환하고, 인증·검증·요청 및 응답 변환을 Gateway에서 일관되게 처리하는 공식 OpenAPI를 개발했습니다. 초기 약 3~4개월 동안 개발자 2명이 6개 서비스, 약 200개 API를 구현했으며, 현재는 동일한 구조를 기반으로 9개 서비스까지 확장되었습니다.

**기술 스택** Kotlin, Spring Boot, Spring Cloud Gateway, Spring WebFlux, Redis, MongoDB, Kubernetes, GitHub Actions, Argo CD, Vault, OpenTelemetry, Jaeger

- **메타데이터 기반 API 정의 및 동적 라우팅**
  - API별 Controller·라우팅 코드의 중복을 줄이고 서비스 확장에 대응하기 위해, HTTP Method·Path·대상 API·DTO·권한·Processor 등을 메타데이터로 정의하고 애플리케이션 시작 시 검증된 Route를 동적으로 등록하는 Gateway 구조를 **공동 설계·구현함**
  - 별도 가공이 필요 없는 API는 메타데이터 등록만으로 노출하고, 서비스별 검증·변환이 필요한 API에만 DTO, Validation·Transform Processor 및 Error Translator를 구현하도록 공통 처리와 확장 영역을 분리함
  - 초기 약 200개 API 중 **대략 절반을 구현**하고 **Kubernetes Engine API 전체를 담당**해, 외부 API 계약 표준화와 복합 클라우드 리소스의 검증·변환을 구현함

- **공통 인터페이스 표준화 및 하위 호환성**
  - 서비스마다 달랐던 필드 규칙, URI, HTTP Status Code, 페이지네이션, 에러·응답 구조를 공통 규격으로 표준화하고 인증·검증·변환을 Gateway 필터 파이프라인으로 중앙화함
  - 요청 API 버전에 따라 DTO·Validation·Transform Processor를 분리하고, 구버전에는 신규 필드의 필수 검증 제외와 삭제된 응답 필드 보완을 적용해 백엔드 계약 변경으로부터 기존 Terraform Provider를 보호함
  - 구버전 요청과 기존 Terraform Provider의 정상 동작을 직접 검증했으며, 적용 후 **약 6개월간 관련 호환 오류 0건**을 유지함

- **Vault 기반 외부 Secret 관리**
  - Namespace 삭제 시 Secret이 함께 유실되어 수동 복구가 필요한 장애를 경험하고, 원인이 애플리케이션이 아니라 Secret 원본이 Namespace 생명주기에 종속된 기존 관리 구조에 있다고 판단함
  - 기존 Vault·Argo CD Vault Plugin을 적용해 Secret 원본을 Kubernetes 외부에서 관리하고, 자동 동기화와 Self Heal을 통해 Namespace 재생성 시 복원되도록 개선함
  - Namespace 삭제·재생성으로 자동 복구를 직접 검증했으며, 적용 후 **1년 넘게 Secret 유실로 수동 복구가 필요한 동일 장애 0건**을 유지함
  
- **배포 자동화 및 분산 추적**
  - Kubernetes 배포 구조와 GitHub Actions 기반 애플리케이션 빌드·컨테이너 이미지 생성·환경 반영 흐름을 구현함
  - OpenTelemetry·Jaeger를 연동하고 Gateway 처리 단계별 Span의 오류·소요시간을 시각화해 **오류 발생 단계와 지연 구간을 요청 단위로 식별**하도록 개선함
