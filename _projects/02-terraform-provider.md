---
order: 2
item_layout: top-middle
border: weak
title: 카카오클라우드 Terraform Provider 개발 및 SDK 생성 자동화
caption: 2025.07 ~ 현재
quote: 카카오클라우드의 인프라를 코드로 생성하고 관리할 수 있도록 공식 <a href="https://registry.terraform.io/providers/kakaoenterprise/kakaocloud/latest" target="_blank" rel="noopener noreferrer">Terraform Provider</a>와 SDK를 개발한 프로젝트입니다.
---

Terraform Provider의 Resource·Data Source를 설계·구현하고, 팀에서 공통으로 사용하는 Go SDK를 구축했습니다. 이후 API 명세 변경에 따른 SDK 호환성 문제를 해결하고 다중 언어 SDK 제공을 위한 명세 관리 체계를 구축했습니다.

**기술 스택** Go, Python, Terraform Plugin Framework, OpenAPI Generator, GitHub Actions

- **클라우드 리소스 상태 관리 및 변경 오류 개선**
  - 컴퓨팅·네트워크·Kubernetes 등 다양한 클라우드 리소스의 Terraform Resource 및 Data Source를 설계하고, **비동기 작업 이후 실제 리소스가 요청한 상태에 도달했는지 확인하는 로직 구현**
  - 실제 인프라에 변경이 없어도 **Terraform Plan에 변경 사항이 반복해서 표시되는 문제**를 서버 기본값 처리와 데이터 정렬 방식 개선으로 해결
  - 리소스 교체 시 재생성에 필요한 값이 누락되면 기존 리소스가 먼저 삭제될 수 있어, **ModifyPlan에서 필수값을 사전에 검증**하도록 개선

- **Go SDK 및 공통 클라이언트 구축**
  - Terraform Provider 개발에 앞서 서비스별 인증·엔드포인트·API 버전 관리를 공통화한 **Go SDK 및 공통 클라이언트를 설계·구현**

- **다중 언어 SDK 명세 관리 및 호환성 개선**
  - API 명세를 다시 생성할 때 중복된 모델의 이름이 바뀌어 기존 SDK 사용 코드가 동작하지 않는 문제 분석
  - Go·Java·Python SDK의 공통 명세에서 모델 이름을 통일하고 이름과 구조가 동일한 모델을 병합해 **중복 스키마 152개 제거 및 전체 명세 크기 약 18% 축소**
  - 개발용과 공개용 API 명세를 분리하고, Schema Lock으로 명세 변경을 감지해 **담당자가 승인한 변경만 SDK에 반영**하도록 구현
  - 개선된 명세 기반의 Go SDK를 Terraform Provider의 9개 서비스에 적용하고 OpenAPI 버전에 맞춰 SDK 릴리스 관리
