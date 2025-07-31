# 📘 인프라 고도화 문서

---

## 🏠 Home
- [홈 (Home)](https://github.com/100-hours-a-week/6-nemo-cloud/wiki)

## 🧱 v1: 단일 VM + 수작업 배포
- 🧩 [설계: Big Bang 방식 수작업 배포](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC)
- 🧩 [설계: CI(지속적 통합) 파이프라인](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)
- 🧩 [설계: CD(지속적 배포) 파이프라인](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)
- 🛠️ [구축: v1 인프라](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v1-%EC%9D%B8%ED%94%84%EB%9D%BC)
- 🛠️ [구축: v1 배포](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v1-%EB%B0%B0%ED%8F%AC)
- 🛠️ [구축: v1 CI/CD 파이프라인](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v1-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)
- 🛠️ [구축: v1 모니터링](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v1-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81)
- 🚨 [트러블슈팅](v1-troubleshooting/트러블슈팅.md)
- 📈 [부하테스트](v1-loadtest/부하테스트.md)
- 🧭 [회고](v1-review/회고.md)

---

## 🐳 v2: Docker 기반 3-Tier 분리
- 🧩 [설계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
- 🛠️ [구축: v2 인프라](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v2-%EC%9D%B8%ED%94%84%EB%9D%BC)
- 🛠️ [구축: v2 배포 파이프라인](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v2-%EB%B0%B0%ED%8F%AC-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)
- 🛠️ [구축: v2 모니터링](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v2-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81)
- 🚨 [트러블슈팅](v2-troubleshooting/트러블슈팅.md)
- 📈 [부하테스트](v2-compose/부하테스트.md)
- 🧭 [회고](v2-compose/회고.md)

---

## ☸️ v3: Kubernetes + GitOps
- 🧩 [설계: Kubeadm-Dev](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-Kubeadm%E2%80%90Dev)
- 🧩 [설계: EKS-Prod](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%A7%A9-%EC%84%A4%EA%B3%84:-EKS%E2%80%90Prod)
- 🛠️ [구축: Kubeadm-Dev](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v3-Kubadm-%EA%B8%B0%EB%B0%98-Dev-%ED%99%98%EA%B2%BD)
- 🛠️ [구축: EKS-Prod](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/%F0%9F%9B%A0%EF%B8%8F-%EA%B5%AC%EC%B6%95:-v3-EKS-%EA%B8%B0%EB%B0%98-Prod-%ED%99%98%EA%B2%BD)
- 🚨 [트러블슈팅](v3-troubleshooting/트러블슈팅.md)
- 📈 [부하테스트](v3-k8s/부하테스트.md)
- 🧭 [회고](v3-k8s/회고.md)

## 📕 최종 회고 및 향후 계획
- 🧑🏻‍💻 [glenn](glenn.md)
- 🧑🏻‍💻 [sean](sean.md)

