# 📘 인프라 고도화 문서

---

## 🧱 v1.0: 단일 VM + 수작업 배포
- 🧩 [설계: Big Bang 방식 수작업 배포](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/1.-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 🧩 [설계: CI(지속적 통합) 파이프라인][(2.-CI(지속적-통합)-파이프라인-구축-설계](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/2.-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84))
- 🧩 [설계: CD(지속적 배포) 파이프라인](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/3.-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
- 🛠️ [구축](v1-bigbang/구축.md)
- 📈 [부하테스트](v1-bigbang/부하테스트.md)
- 🧭 [회고](v1-bigbang/회고.md)

---

## 🐳 v2.0: Docker 기반 3-Tier 분리
- 🧩 [설계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/4.-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
- 🛠️ [구축](v2-compose/구축.md)
- 📈 [부하테스트](v2-compose/부하테스트.md)
- 🧭 [회고](v2-compose/회고.md)

---

## ☸️ v3.0: Kubernetes + GitOps
- 🧩 [설계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/5.-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
- 🧩 [설계: Kubernetes(ECS 또는 EKS) 기반 자동화](https://github.com/100-hours-a-week/6-nemo-cloud/wiki/6.-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)
- 🛠️ [구축](v3-k8s/구축.md)
- 📈 [부하테스트](v3-k8s/부하테스트.md)
- 🧭 [회고](v3-k8s/회고.md)
