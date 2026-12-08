# 양지혁 | 보안 포트폴리오

보안 컨설턴트를 목표로 서버·네트워크·웹 취약점 진단을 공부하고 있습니다.

취약점의 원인과 영향을 이해하고, 확인한 결과를 바탕으로 개선 방안을 제안하는 역량을 키우고 있습니다.

[개인 포트폴리오](https://yjh-secure.github.io/portfolio/) · [기술 블로그(Velog)](https://velog.io/@sunsuhak2020/posts)

## KT Cloud TECH UP 팀 프로젝트

### SecureOps — Linux 서버 취약점 진단 및 보안 조치 자동화

KT Cloud TECH UP 사이버보안 교육과정  
6인 팀 프로젝트 · 팀장  
2026.11.04 ~ 2026.11.30 / 최종 발표 2026.12.01

서버의 보안 설정을 점검하고, 진단 결과를 공통 형식으로 저장하여 관리자 승인 기반의 개선 절차에 연결하는 프로젝트입니다.

**담당 역할**

- 보안 아키텍처 및 공통 진단 정책 설계
- JSON v1.2 공통 진단 결과 규격 수립
- CVSS v3.1 취약점 기술적 심각도 평가 기준 수립 및 조율
- 모듈 간 연동 기준 정리, PR 검토 및 통합 검증 조율

**팀 검증 결과**

- 서버 취약점 진단 기능 8종 구현
- Linux 통합 실행기 시험 수정 후 19/19 통과
- Ubuntu·Rocky Linux 주요 계정 파일 권한 점검 결과의 중앙 수집·저장·재조회 확인

서로 다른 개발 환경에서 기능을 연결하는 데 어려움이 있었고. 팀원들과 연동 기준을 정하고 검증을 진행하며 기술 지식만큼 서로의 업무를 이해하는 것이 중요하다는 점을 배웠습니다.

8종 전체의 실환경 통합 조치 및 재진단은 후속 검증 과제로 남아 있습니다.현재 진행하고있는 심화 과정에서 관련 기능 포함 추가 작업중에 있습니다.

[프로젝트 저장소](https://github.com/YJH-secure/SecureOps) · [개인 기여 및 상세 설명](https://yjh-secure.github.io/portfolio/secureops.html) · [최종 수행 현황](https://github.com/YJH-secure/SecureOps/blob/main/docs/final-project-status-20261201.md)

## 개인 보안 실습 및 분석

| 분야 | 실습 내용 |
| --- | --- |
| 시스템 보안 | Linux SSH 서버 보안 설정 및 PAM 계정 잠금 정책 검증 |
| 네트워크 보안 | Snort 탐지 정책 및 이벤트 로그 분석 |
| 웹 보안 | SQL Injection 위험, HTML Injection/XSS 위험, 파일 업로드 검증 구조 분석 |

별도의 격리 교육 환경에서 웹 보안 위험 분석 보고서 3건을 작성했고, 실제 확인 결과와 미검증 사항을 구분해서 기록했습니다.

[개인 실습 기록](https://yjh-secure.github.io/portfolio/) · [웹 보안 분석 범위](https://yjh-secure.github.io/portfolio/secureops.html#weblab)

## 교육 이력

- KT Cloud TECH UP 사이버보안 교육과정 수강 중 09.30~
- 코리아 IT 아카데미 강남
  - Linux 1·2 수강 완료 (총 48시간 과정)
  - Linux 3 수강 중

## 기술 활용 경험

| 분야 | 기술 |
| --- | --- |
| 시스템 및 가상화 | Linux, SSH, PAM, VMware |
| 네트워크 및 보안 장비 | GNS3, OPNsense, Snort |
| 취약점 평가 및 결과 관리 | CVSS v3.1, JSON, Markdown |
| 개발 협업 | Git, GitHub |

## 현재 학습 중인 분야

- 웹 애플리케이션 구조 및 HTTP/HTTPS
- 인증과 인가, 안전한 코드 작성
- Python 기반 보안 자동화
- 취약점 분석 및 기술컨설팅 보고서 작성

웹·시스템·네트워크·클라우드 분야별 종합 진단 보고서를 준비하고 있습니다.

[보고서 저장소](https://github.com/YJH-secure/security-assessment-reports) · [기술 블로그](https://velog.io/@sunsuhak2020/posts)
