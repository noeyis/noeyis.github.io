---
order: 2
item_layout: top-middle
border: weak
title: 카카오클라우드 Terraform Provider 개발
caption: 2025.07 ~ 현재
quote: 카카오클라우드의 인프라 리소스를 코드로 선언하고 관리할 수 있도록 제공하는 공식 IaC 도구인 <a href="https://registry.terraform.io/providers/kakaoenterprise/kakaocloud/latest" target="_blank" rel="noopener noreferrer">Terraform Provider</a>입니다.
---

공식 OpenAPI 출시 이후 고객이 카카오클라우드의 인프라 리소스를 선언적으로 구성하고 관리할 수 있도록 Terraform Provider를 개발했습니다. 개발자 4명이 서비스 영역을 나눠 초기 약 3개월 동안 공개 버전을 개발했으며, Image·Public IP·Kubernetes Engine Provider와 Provider에서 사용하는 Go SDK를 담당했습니다.

초기 공개 이후에는 담당 영역에서 유입된 운영 이슈와 Terraform Plan·State 정합성 문제를 개선했습니다.

**기술 스택** Go, Terraform Plugin Framework, OpenAPI Generator, OpenAPI

- **Image·Public IP·Kubernetes Engine Provider 개발**
  - Image와 Public IP의 **Resource·Data Source를 신규 설계**하고 생성·조회·수정·삭제·Import 기능을 구현함
  - **Kubernetes Engine Provider를 개발**하고 클러스터의 생성·조회·수정·삭제 및 상태 관리 Lifecycle을 구현함
  
- **Terraform State 일관성 및 반복 Diff 개선**
  - API 기본값·서버 자동 생성 값·컬렉션 순서·Import 응답 차이로 인해 실제 리소스를 변경하지 않아도 Terraform Plan에 변경 사항이 반복해서 나타나는 문제를 개선함
  - Image 생성 시에는 원본 볼륨 ID가 필요하지만 조회·Import 응답에는 포함되지 않는 계약 차이를 해결하기 위해, 생성 시에만 필요한 값을 ModifyPlan에서 Create·Import 상황에 따라 검증하도록 구성함
  - API 응답의 기본값과 자동 생성 값을 State에 일관되게 반영하고, 순서가 의미 없는 데이터는 Set 또는 정렬된 값으로 관리해 **Plan과 실제 리소스 상태가 수렴**하도록 구현함

- **OpenAPI 스펙 정규화 및 DTO Compaction**
  - Provider에서 사용하는 Go SDK를 카카오클라우드 OpenAPI의 Swagger 명세를 기반으로 생성함
  - 문서 작성용 저장소에서 API 명세를 관리하는 구조로 인해 동일한 도메인 객체가 API별로 중복 선언되고, SDK에서도 별도 모델로 생성되는 문제가 있었음
  - API의 operationId를 기준으로 모델명을 정규화하고, DTO 이름과 필드명·타입이 모두 같은 경우에만 공통 모델로 병합하는 Compaction 로직을 구현함
  - 모델 이름과 구조가 모두 일치하는 경우에만 병합하도록 제한하여 의미가 다른 DTO가 잘못 통합되는 위험을 방지함
  - components.schemas 모델 수를 **976개에서 824개로 152개(15.57%) 줄이고, 전체 OpenAPI JSON 크기를 약 18.03% 축소**해 Provider에서 공통 DTO·Mapper를 재사용할 수 있도록 개선함

- **Go SDK 생성 및 공통 Client 통합**
  - Terraform Provider에서 사용할 서비스별 Go SDK를 OpenAPI Generator로 생성하고 하나의 모듈로 통합하는 작업을 **단독으로 수행함**
  - 인증 토큰, 서비스별 Endpoint, HTTP Client·Transport, API Version을 단일 진입점에서 설정하는 공통 Client를 구현해 서비스별 설정 중복과 불일치를 줄임
  - 생성한 SDK를 팀에 제공해 **4명의 개발자가 동일한 SDK와 Client 구성**을 기반으로 각 서비스의 Provider 기능을 개발하도록 지원함
