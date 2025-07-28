## 🚀 v2 배포 파이프라인 구성

1. .env & Secret Manager  
   - 환경별 `.env` 파일 관리  
   - GCP Secret Manager 연동을 통한 보안 변수 주입

2. Dockerfile  
   - 멀티스테이지 Dockerfile  
   - 서비스별 환경 분기 및 빌드 최적화

3. docker-compose  
   - 개발/테스트 환경에서 컨테이너 구동  
   - 서비스별 YAML 분리 및 네트워크 설정 포함

4. 이미지 태그 및 버전 관리  
   - `dev-latest`, `prod-YYYYMMDD-HHMM`, `vX.Y.Z` 태그 체계 운영  
   - GCP Artifact Registry에 업로드 및 관리

5. CI/CD  
   - GitHub Actions 기반 자동화  
   - 환경별 워크플로우 (`dev-cicd.yml`, `prod-ci.yml`, `prod-cd.yml`)  
   - 공통 템플릿 기반 재사용 (`ci-template.yml`, `cd-template.yml`)

6. Scripts  
   - `deploy.sh`, `rollback.sh`, `healthcheck.sh`, `run.sh`, `backup.sh` 등  
   - 서버 내 통일된 배포 시나리오 및 롤백/알림 연동
