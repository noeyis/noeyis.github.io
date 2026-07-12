---
order: 5
item_layout: top-middle
border: weak
title: 어드민 서비스 공통 SSO API 개발
caption: "2024.10"
quote: 사내 계정 기반 인증을 중앙에서 처리하고, 여러 어드민 서비스가 공통으로 사용할 수 있도록 구축한 SSO 인증 API입니다.
---

기존에는 서비스마다 로그인과 Token 관리 기능을 개별적으로 구현해야 해 인증 로직이 중복되고, 서비스별 구현 방식이 달라질 수 있었습니다. 사내 계정 서비스 연동과 Token Lifecycle을 공통 API로 분리해 각 어드민 서비스가 동일한 인증 흐름을 사용할 수 있도록 구성했습니다.

**기술 스택** Kotlin, Spring Boot, Spring MVC, Redis

- **공통 로그인 및 Token Lifecycle 구현**
  - 사내 계정 서비스와 연동해 사용자 계정 정보를 검증하고 로그인을 처리함
  - **Access Token·Refresh Token의 발급·검증·재발급** 흐름을 구현함
  - 로그인과 Token Lifecycle을 공통 SSO API로 중앙화해 **여러 어드민 서비스가 동일한 인증 흐름을 재사용**하도록 구성함
