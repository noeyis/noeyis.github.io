---
order: 6
item_layout: top-middle
border: weak
title: AI 기반 OpenAPI 개발 자동화
caption: 2026.04 ~ 현재
---

신규 서비스를 OpenAPI에 연동할 때마다 유사한 DTO, 데이터 변환 로직, 라우팅 설정을 반복해서 작성해야 했습니다. 반복적인 개발 작업을 줄이고 팀의 개발 규칙을 일관되게 적용하기 위해 AI 기반 코드 생성 도구를 주도적으로 설계·구축했습니다.

**기술 스택** Claude Code, Codex, Skills, Agents, Python

- **API 명세 기반 코드 생성 및 검증 자동화**
  - Python으로 API 명세 분석·경로 정규화·중복 검사를 자동화하고, 역할별 AI Agent를 통해 DTO·Processor·라우팅 설정 생성
  - 개발자가 작업 계획을 검토하고 서비스별 비즈니스 규칙을 구현하도록 설계하며, 생성 결과의 명세 일치 여부와 기존 기능에 대한 영향 자동 검증
  - 약 50개 API의 **1차 구현 시간을 3~4일에서 약 1시간으로 단축**하고 팀 공용 개발 도구로 정착
