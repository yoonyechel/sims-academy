# [CLI] 안티그래비티 CLI 프로젝트 오케스트레이션 및 가이드

안티그래비티 CLI(Antigravity CLI)의 코드 생성, 의존성 관리 및 통합 오케스트레이션(Orchestration) 기능을 활용하여 본 프로젝트를 효율적으로 빌드하고 차세대 버전까지 형상 관리를 유지하는 파이프라인 가이드라인이다.

## 1. 프로젝트 초기화 및 오케스트레이션 환경 설정
안티그래비티 작업 디렉터리를 생성하고 앞서 작성한 PRD 및 TDD 마크다운 파일들을 한곳에 배치하여 CLI 엔진이 전체 프로젝트 구조를 컨텍스트로 인식하게 설정한다.

```bash
# 1. 안티그래비티 프로젝트 디렉터리 생성 및 진입
mkdir -p antigravity-academy-erp/docs
cd antigravity-academy-erp

# 2. 위에서 생성한 PRD.md와 TDD.md 파일들을 docs/ 폴더 내에 위치시킵니다.
# (PRD_0 ~ PRD_6, TDD_System_Test_Specification 파일 적재)