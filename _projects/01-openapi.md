---
order: 1
item_layout: top-middle
border: weak
title: 카카오클라우드 OpenAPI 설계 및 개발
caption: 2024.11 ~ 현재
quote: 카카오클라우드의 인프라 리소스를 코드로 제어할 수 있도록 제공하는 공식 <a href="https://docs.kakaocloud.com/reference" target="_blank" rel="noopener noreferrer">OpenAPI</a>입니다.
---

서비스별 백엔드 API는 요청·응답 규격이 서로 달랐고, 이미 콘솔과 일부 외부 고객이 사용하고 있어 변경에 제약이 있었습니다. 기존 사용 환경에 영향을 주지 않으면서 일관된 외부 API를 제공하기 위해 Spring Cloud Gateway 기반의 OpenAPI를 공동 설계·구현했습니다.

**기술 스택** Kotlin, Spring Boot, Spring Cloud Gateway, Spring WebFlux, Redis, MongoDB, Kubernetes

- **메타데이터 기반 Gateway 설계**
  - 개발자 2명이 정해진 출시 일정에 맞춰 여러 API를 개발할 수 있도록 메타데이터 기반 라우팅 구조를 공동 설계·구현
  - 인증, 권한 확인, 감사 로그 기록은 Gateway에서 공통으로 처리하고 서비스별 검증·변환 로직은 Processor로 분리해 **단순 연동 API는 YAML 설정만으로 제공**
  - 외부 API 응답을 기다리는 시간이 긴 Gateway의 특성을 고려해 WebFlux 기반 논블로킹 방식 적용

- **클라우드 인프라 API 연동 및 표준화**
  - 컴퓨팅·네트워크·스토리지·Kubernetes 등 다양한 클라우드 서비스의 백엔드 API를 연동하고, 요청·응답 구조와 페이지네이션을 공통 규격으로 표준화
  - 신규 서비스 연동 전 백엔드 팀과 API 명세, 오류 코드 및 응답 기준 조율
  - 서비스별 도메인 규칙을 분석해 **리소스 상태·의존 관계·사용 한도를 Gateway에서 사전 검증**
  - 여러 백엔드 API 호출이 필요한 기능은 **Gateway에서 연관 리소스를 조회하고 API 호출 순서와 단계별 오류 처리를 구현**

- **API 버전 관리 및 하위 호환성**
  - 요청 버전에 따라 DTO와 검증·변환 로직을 선택하고 변경된 부분만 버전별로 분리해 **기존 SDK 및 Terraform Provider와의 호환성 유지**
  - 기존 사용자의 Terraform 구성 파일을 재현해 API 변경 이후에도 주요 기능이 정상 동작하는지 자동 검증
