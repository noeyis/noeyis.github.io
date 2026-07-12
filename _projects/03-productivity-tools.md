---
order: 3
item_layout: top-middle
border: weak
title: AI 기반 개발 생산성 및 운영 자동화 도구
caption: 2026.05 ~ 현재
quote: OpenAPI 개발과 운영 과정에서 반복되는 코드 작성과 여러 시스템에 분산된 운영 업무를 줄이기 위해 개인 주도로 시작한 사내 생산성 도구 프로젝트입니다.
---

Claude Code의 Skills·Agents와 프로젝트별 개발 규칙을 구성해 OpenAPI 코드를 자동 생성하고, 설정과 배포 상태를 한 화면에서 관리할 수 있는 웹 기반 어드민 콘솔을 개발했습니다. 코드 생성기는 팀의 OpenAPI 개발에 활용하고 있으며, 어드민 콘솔은 스테이지 환경에 배포해 사용하고 있습니다.

**기술 스택** Claude Code, Skills·Agents, LLM CLI, Next.js

- **OpenAPI 코드 생성기**
  - OpenAPI Gateway 구조와 저장소 개발 규칙을 Skills·Agents가 실행할 수 있는 규칙으로 정의하고, **API 명세를 입력하면 기존 프로젝트 구조에 맞는 코드를 생성**하도록 구현함
  - Request·Response DTO와 Transform Processor는 자동 생성하고, 도메인 판단이 필요한 Validation Processor는 Stub으로 생성하도록 책임을 분리함
  - 생성 전 대상 API 분석·실행 계획·개발자 검토 단계를 구성하고, API 메타데이터와 보일러플레이트 생성을 자동화해 **3개 서비스 연동 개발에 적용함**
- **OpenAPI 어드민 콘솔**
  - 여러 시스템에 분산된 OpenAPI 운영 작업을 하나의 웹 콘솔에서 처리할 수 있도록 **Next.js 기반 프론트엔드와 백엔드를 직접 설계·구현함**
  - OpenAPI 설정 관리, 배포 상태, 미배포 커밋 확인 기능을 통합하고 **스테이지 환경에 배포해 팀에서 사용**하도록 구성함
  - 설정 변경과 배포 현황 확인 과정에서 발생하는 반복 작업과 시스템 간 이동을 줄임
  - Rate Limit 관리 기능을 추가 개발 중임
