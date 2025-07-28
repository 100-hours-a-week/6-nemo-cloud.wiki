## 📊 v2 모니터링 구성

1. 디스코드 기반 알림 시스템
   - 배포/롤백 성공 여부, 헬스체크 실패 등 실시간 Discord Webhook 알림
   - Shell Script(`notify_discord.sh`) 연동

2. Netdata
   - GCP VM에 에이전트 설치
   - 실시간 리소스(CPU, RAM, Disk I/O, Net I/O 등) 대시보드 제공

3. SigNoz
   - OpenTelemetry 기반 APM 도구
   - Latency, Throughput, Error Rate 분석
   - Span 기반 트레이싱 분석 (Spring Boot, FastAPI 모두 적용