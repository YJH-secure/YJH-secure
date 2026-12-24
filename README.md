# 양지혁 | 보안 포트폴리오

보안 컨설팅과 취약점 분석 및 모의해킹 분야를 준비하고 있습니다!
서버·네트워크·웹 보안부터 클라우드 보안까지 공부하며, 직접 확인한 결과와 배운 내용을 기록하고 있습니다.

**[개인 포트폴리오](https://yjh-secure.github.io/portfolio/)** · [기술 학습 기록(GitBook)](https://yjh-security.gitbook.io/yjh-security/) · [기술 블로그(Velog)](https://velog.io/@sunsuhak2020/posts)

## KT Cloud TECH UP 6인 팀 프로젝트

### SecureOps — Linux 서버 취약점 진단 및 보안 조치 자동화

KT Cloud TECH UP 사이버보안 교육과정  
6인 팀 프로젝트 · 팀장  
2026.11.04 ~ 2026.11.30 / 최종 발표 2026.12.01

서버의 보안 설정을 점검하고, 진단 결과를 공통 형식으로 저장해서 관리자 승인 기반의 개선 절차에 연결하는 프로젝트입니다.

**담당 역할**

- 보안 아키텍처 및 공통 진단 정책 설계
- JSON v1.2 공통 진단 결과 규격 수립
- CVSS v3.1 취약점 기술적 심각도 평가 기준 수립 및 조율
- 모듈 간 연동 기준 정리, PR 검토 및 통합 검증 조율

**팀 검증 결과**

- 서버 취약점 진단 기능 8종 구현
- Linux 통합 실행기 시험 수정 후 19/19 통과
- Ubuntu·Rocky Linux 주요 계정 파일 권한 점검 결과의 중앙 수집·저장·재조회 확인

서로 다른 개발 환경에서 기능을 연결하는 과정이 쉽지만은 않았습니다. 팀원들과 연동 기준을 정하고 하나씩 검증하면서 기술 지식만큼 서로의 업무를 이해하는 것이 중요하다는 점을 배웠습니다.

8종 전체의 실환경 통합 조치 및 재진단은 아직 남은 과제로, 현재 심화 프로젝트 PREPARE B에서 보완하고 있습니다!

[프로젝트 저장소](https://github.com/YJH-secure/SecureOps) · [개인 기여 및 상세 설명](https://yjh-secure.github.io/portfolio/secureops.html) · [최종 수행 현황](https://github.com/YJH-secure/SecureOps/blob/main/docs/final-project-status-20261201.md)

### PREPARE B — 온프레미스·클라우드 통합 보안 관리 고도화

*Prepare Before the Breach — Plan B, 두 번째 대안을 미리 준비합니다.*

KT Cloud TECH UP 사이버보안 심화 프로젝트  
6인 팀 프로젝트 · 팀장  
2026.12.07 ~ 현재 진행 중 / 중간발표 2026.12.22

SecureOps를 진행하면서 단순히 취약점을 찾아내는 것만큼, 어떤 문제를 먼저 해결해야 하는지 판단하는 과정도 중요하다고 느꼈습니다. 이를 바탕으로 서버와 클라우드의 보안 정보, 자산의 중요도, 위험도 및 개선 이력을 함께 관리할 수 있도록 기존 프로젝트를 고도화하고 있습니다.

**개인 기여**

- CIA 자산 중요도와 영향도·발생 가능성 기반 위험도 평가 정책 설계
- AI의 도움을 받아 Python 평가·집계 로직 구현, 직접 실행 및 검증
- AWS 보안 실습 환경 구축 및 공개 위협 정보(CISA KEV) 수집·정규화
- Wazuh SIEM 구축, TLS 신뢰 및 최소권한 접근통제 검증
- 팀원들과 아키텍처·연동 기준 수립, 통합 장애 분석 및 검증 조율

**팀 검증 결과 및 진행 상황 (2026.12.24 기준)**

- AWS·Wazuh 조사 권고의 중앙 저장·재조회 연계와 인증 표시 결과 확인
- Ubuntu 실습 환경에서 승인 기반 중앙 진단 3종 및 결과 단일 저장 성공을 팀원 보고로 확인
- 독립 재조회, 공식 위험도 평가, Dashboard 운영 연결 및 Rocky Linux 연동은 진행 중

위험도 평가를 설계하면서 기술적인 심각도만으로 위험도를 결정하기 어렵다는 것을 배웠습니다. 또 AI의 도움으로 구현한 코드도 직접 실행하고 검증하는 과정을 통해 동작 원리를 이해하려고 노력하고 있습니다.

아직 전체 운영 연동이 완료된 프로젝트는 아니지만, 확인한 결과와 남은 과제를 구분해서 하나씩 보완하고 있습니다!

[개인 기여 및 고도화 계획 보고서](https://yjh-secure.github.io/portfolio/prepare-b.html) · [중간발표 자료 (공개용 PDF)](https://yjh-secure.github.io/portfolio/assets/PREPARE_B_Midterm_Presentation_Public_20261222.pdf)

## 개인 보안 실습 및 분석

| 분야 | 실습 내용 |
| --- | --- |
| 시스템 보안 | Linux SSH 서버 보안 설정 및 PAM 계정 잠금 정책 검증 |
| 네트워크 보안 | Snort 탐지 정책 및 이벤트 로그 분석 |
| 웹 보안 | SQL Injection 위험, HTML Injection/XSS 위험, 파일 업로드 검증 구조 분석 |

별도의 격리된 교육용 환경에서 웹 보안 위험 분석 보고서 3건을 작성했습니다. 어떤 위험이 발생하는지뿐만 아니라 왜 발생하는지 이해하고, 실제 확인 결과와 아직 검증하지 못한 부분을 구분해서 기록하고 있습니다!

[개인 실습 기록](https://yjh-secure.github.io/portfolio/) · [웹 보안 분석 범위](https://yjh-secure.github.io/portfolio/secureops.html#weblab)

## 교육 이력

- 코리아 IT 아카데미 강남
  - Linux 1 | 2026.09.14 ~ 2026.10.12 | 김정우 강사 | 수강 완료
  - Linux 2 | 2026.10.19 ~ 2026.11.11 | 김정우 강사 | 수강 완료
  - Linux 3 | 2026.12.01 ~ 2026.12.14 | 김정우 강사 | 수강 완료
  - 정보보안1  네트워크 보안&해킹 | 2026.12.15 ~ 2027.01.13 (종료 예정) | 신기화 강사 | 수강 중
  - 정보보안2  시스템 보안&해킹 | 일정 미확정 | 수강 예정
  - 정보보안3  웹해킹&보안 | 일정 미확정 | 수강 예정

## 기술 활용 경험

| 분야 | 기술 |
| --- | --- |
| 시스템 및 가상화 | Linux, SSH, PAM, VMware |
| 네트워크 및 보안 장비 | GNS3, OPNsense, Snort |
| 클라우드 및 보안 관제 | AWS, Wazuh SIEM, TLS, RBAC |
| 취약점 및 위험도 평가 | CVSS v3.1, CIA 자산 중요도, 영향도·발생 가능성 |
| 자동화 및 결과 관리 | Python (기초 학습 및 AI 보조 구현), JSON, Markdown |
| 개발 협업 | Git, GitHub |

## 현재 학습 중인 분야

- 웹 애플리케이션 구조 및 HTTP/HTTPS
- 인증과 인가, 안전한 코드 작성
- Python 기반 보안 자동화
- 취약점 분석 및 기술 컨설팅 보고서 작성
- 교육용 CTF 기초, 로그·파일 분석 및 보안 개념

아직 실무 경험과 코드를 독립적으로 구현하는 역량은 부족하지만, 모르는 부분을 하나씩 공부하며 직접 이해하고 설명할 수 있는 수준으로 성장하고 싶습니다. 웹·시스템·네트워크·클라우드 분야별 기술 보고서도 꾸준히 준비하고 있습니다!

[보고서 저장소](https://github.com/YJH-secure/security-assessment-reports) · [기술 학습 기록(GitBook)](https://yjh-security.gitbook.io/yjh-security/) · [기술 블로그](https://velog.io/@sunsuhak2020/posts)
