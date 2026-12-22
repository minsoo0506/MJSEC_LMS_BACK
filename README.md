# MJSEC LMS · Backend

명지대학교 보안동아리 **MJSEC**의 스터디 그룹, 과제, 출석을 관리하는 LMS의 백엔드입니다.
멘토가 스터디 계획을 올리면 멘티가 과제를 제출하고, 멘토가 피드백과 출석을 관리합니다.

> 원본 레포: [MJSEC-MJU/MJSEC_LMS_BACK](https://github.com/MJSEC-MJU/MJSEC_LMS_BACK) · 2025.07 ~ 2026.03

![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<br />

## 🙋 담당 업무

백엔드팀 메인테이너로서 아래 기능을 개발했습니다.

| 영역 | 구현 내용 |
| --- | --- |
| 회원가입 | 학번·이메일 형식 검증, 가입 신청을 `PendingUser`로 받아 관리자가 승인·거절하는 흐름 |
| 인증 | 커스텀 로그인·로그아웃 필터와 JWT 발급, 초기 관리자 계정 생성 |
| 권한 | Spring Security에서 관리자·회원 역할별 API 접근 제어, 그룹원 추가·삭제 시 요청자가 해당 그룹 멘토인지 검증 |
| 관리자 | 가입 승인·거절, 전체 회원 조회·삭제, 스터디 그룹 생성·수정·삭제·상태 변경, 그룹 상세 조회 |
| 스터디 그룹 | 그룹명 중복 확인, 멘토의 그룹원 추가·삭제, 중복 그룹원 방지 |
| 비밀번호 재설정 | 이메일 인증 코드를 Redis에 5분 TTL로 저장, 5회 실패 시 코드 폐기, 인증 후 30분 안에만 변경 허용 |
| 데이터 정리 | 그룹원이나 그룹을 삭제할 때 출석·과제 제출·댓글·활동 기록 등 연관 데이터를 함께 정리 |

<br />

## ✨ 주요 기능

- **회원** · 관리자 승인 기반 가입, JWT 로그인, 마이페이지 수정, 이메일 인증 비밀번호 재설정
- **스터디 그룹** · 그룹 생성·상태 관리, 멘토의 그룹원 관리와 경고
- **과제** · 주차별 계획 등록, 과제 제출·수정, 멘토 피드백, 제출 현황·통계
- **출석** · 주차별 출석 체크와 조회, 미출석 알림
- **공지·활동** · 공지사항, 스터디 활동 기록, 이미지 업로드
- **알림** · 주간 알림 스케줄러, 이메일·위키 연동

<br />

## 🏗️ 구조

```
src/main/java/com/mjsec/lms
├── admin          # 가입 승인, 회원·그룹 관리
├── auth           # 회원가입, 인증 코드, JWT
├── user           # 마이페이지, 비밀번호 재설정
├── studygroup     # 스터디 그룹, 멘토 기능, 활동
├── assignment     # 계획, 과제 제출, 피드백
├── attendance     # 출석, 출석 알림
├── announcement   # 공지사항
├── media          # 이미지 업로드·조회
├── notification   # 이메일, 위키, 스케줄러
└── common         # Security 설정, 필터, 예외 처리, 공통 응답
```

<br />

## ⚙️ CI · 보안 점검

- **CI** · `dev`, `main` 브랜치 push와 PR마다 GitHub Actions로 빌드하고 Docker 이미지를 만들어 올립니다.
- **보안 점검** · Semgrep으로 OWASP 규칙 기반 정적 분석을 돌리고, 결과를 SARIF로 GitHub에 올립니다.
- **배포** · 백엔드 push 시 프론트엔드 레포의 배포 워크플로를 함께 실행합니다.

<br />

## 🚀 실행

`.env`에 DB, JWT, 메일 설정을 채운 뒤 Docker Compose로 MySQL, Redis, 애플리케이션을 함께 띄웁니다.

```bash
docker compose up -d --build
```

API 문서는 실행 후 `/swagger-ui/index.html`에서 볼 수 있습니다.
