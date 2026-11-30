# 프로젝트 사용법 (Usage)

이 문서는 `k8s-auto-recovery-lab` 프로젝트의 AWS EKS 환경 구축, 애플리케이션 배포, 장애 복구 실험, HPA 부하 테스트, 리소스 정리 절차를 설명합니다.

> **환경 안내:** 아래 명령어는 Windows PowerShell 기준입니다. `k8s-lab`, `auto-recovery-eks`, `ap-northeast-2`는 프로젝트에서 사용한 설정값이므로 다른 환경에서는 변경해야 합니다.

## 1. 사전 준비

- AWS 계정 및 EKS/VPC/IAM 등을 생성할 수 있는 권한
- AWS CLI 및 SSO 인증 설정
- Terraform
- kubectl
- PowerShell
- 실험용 k6 이미지가 저장된 ECR 저장소 및 필요한 접근 권한

```powershell
git clone https://github.com/Ohteakhyeon/k8s-auto-recovery-lab.git
cd k8s-auto-recovery-lab
```

`terraform/terraform.tfvars`를 자신의 환경에 맞게 설정합니다. 특히 EKS API 접근을 허용할 `public_access_cidrs`에 현재 공인 IP가 포함되어야 합니다.

> **주의:** 자격 증명이나 비밀값이 포함된 `terraform.tfvars`는 공개 저장소에 커밋하지 마세요.

## 2. AWS EKS 인프라 구축

```powershell
cd terraform

aws sso login --profile k8s-lab
$env:AWS_PROFILE = "k8s-lab"

terraform init
terraform plan -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
```

EKS 클러스터에 연결하고 노드 상태를 확인합니다.

```powershell
aws eks update-kubeconfig `
  --region ap-northeast-2 `
  --name auto-recovery-eks `
  --profile k8s-lab

kubectl get nodes
```

노드가 `Ready` 상태인지 확인합니다. HPA 테스트에는 Metrics Server가 정상 작동해야 하므로 다음도 확인합니다.

```powershell
kubectl top nodes
```

## 3. Online Boutique 배포

프로젝트 루트로 이동한 뒤 Namespace 및 애플리케이션을 배포합니다.

```powershell
cd ..

kubectl create namespace online-boutique
kubectl apply -k kubernetes/overlays/eks

kubectl get deployments -n online-boutique
kubectl get pods -n online-boutique
```

> Namespace가 이미 존재한다면 `kubectl create namespace`에서 `AlreadyExists` 오류가 발생할 수 있습니다. 이 경우 다음 배포 단계로 진행하면 됩니다.

## 4. Pod 수동·자동 복구 비교

별도의 실험용 Namespace에 단독 Pod와 Deployment 기반 Pod를 배포합니다.

```powershell
kubectl create namespace recovery-test

kubectl apply -f tests/recovery-comparison/manual-pod.yaml
kubectl apply -f tests/recovery-comparison/auto-deployment.yaml

kubectl get pods -n recovery-test
kubectl get deployments -n recovery-test
```

PowerShell 스크립트를 사용하여 복구 시간을 각각 측정합니다.

```powershell
.\tests\recovery-comparison\measure-manual.ps1
.\tests\recovery-comparison\measure-auto.ps1
```

실험 결과는 `tests/results/`의 CSV 파일로 저장됩니다.

**측정 지표:** Pod 삭제를 시작한 시점부터 새로운 Pod의 `Ready` 상태를 확인할 때까지의 경과 시간입니다. 전체 서비스 장애 복구 시간으로 해석하지 않으며, 수동·자동 실험의 삭제 옵션 및 개입 절차 차이를 함께 고려해야 합니다.

## 5. HPA OFF/ON 부하 테스트

### 공통 준비

gRPC 테스트용 Service와 k6 스크립트 ConfigMap을 생성합니다.

```powershell
kubectl apply -f tests/hpa/productcatalog-service.yaml

kubectl create configmap k6-hpa-scripts `
  --from-file=grpc-load-test.js=.\tests\hpa\grpc-load-test.js `
  --from-file=demo.proto=.\tests\hpa\demo.proto `
  -n recovery-test
```

> ConfigMap이 이미 존재하면 `AlreadyExists` 오류가 발생합니다. 스크립트를 변경한 경우에는 기존 ConfigMap을 갱신해야 합니다.

### HPA OFF: 단일 Replica 기준 측정

HPA가 없는 상태인지 확인하고, 고정 Replica 1개에서 부하 테스트를 실행합니다.

```powershell
kubectl get hpa -n recovery-test
kubectl get deployment productcatalog-auto -n recovery-test

kubectl apply -f tests/hpa/k6-load-off-job.yaml
kubectl logs -f job/k6-hpa-off -n recovery-test
```

### HPA ON: 자동 확장·축소 측정

```powershell
kubectl apply -f tests/hpa/productcatalog-hpa.yaml
kubectl get hpa -n recovery-test
```

다른 PowerShell 창에서 HPA 상태 변화를 관찰합니다.

```powershell
kubectl get hpa -n recovery-test -w
```

부하 테스트를 실행합니다.

```powershell
kubectl apply -f tests/hpa/k6-load-on-job.yaml
kubectl logs -f job/k6-hpa-on -n recovery-test
```

부하 종료 후 HPA 이벤트와 Replica 변화를 확인합니다.

```powershell
kubectl describe hpa productcatalog-auto -n recovery-test
kubectl get deployment productcatalog-auto -n recovery-test
```

**비교 지표:** k6 출력의 `grpc_req_duration` 평균 및 P95 응답시간, 검사 성공률, HPA의 Replica 변화입니다. Scale-in은 안정화 기간으로 인해 지연될 수 있습니다.

**주의:** 동일한 이름의 k6 Job을 다시 실행하려면 기존 Job을 삭제한 후 재생성해야 합니다. 실험 로그를 먼저 저장하세요.

```powershell
kubectl logs job/k6-hpa-off -n recovery-test |
  Out-File .\tests\results\hpa-off.log -Encoding utf8

kubectl logs job/k6-hpa-on -n recovery-test |
  Out-File .\tests\results\hpa-on.log -Encoding utf8
```

## 6. AWS 리소스 정리

실험 결과와 로그를 로컬에 저장한 후 Terraform이 관리하는 리소스를 정리합니다.

```powershell
cd terraform

aws sso login --profile k8s-lab
$env:AWS_PROFILE = "k8s-lab"

terraform plan -destroy -var-file="terraform.tfvars"
terraform destroy -var-file="terraform.tfvars"
```

`terraform plan -destroy`에서 삭제 대상이 프로젝트 리소스인지 확인한 뒤 Destroy를 실행합니다.

삭제 여부 확인:

```powershell
aws eks describe-cluster `
  --name auto-recovery-eks `
  --region ap-northeast-2 `
  --profile k8s-lab
```

클러스터 삭제가 완료되었다면 `ResourceNotFoundException`이 나타날 수 있습니다.

> **비용 및 데이터 주의:** Destroy 후 클러스터 내부 로그·이벤트를 다시 확인할 수 없을 수 있습니다. Terraform으로 관리하지 않은 ECR 저장소·이미지, 로그 그룹 등은 별도로 확인하고 정리하세요.
