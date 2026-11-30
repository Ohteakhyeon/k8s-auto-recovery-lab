Kubernetes 기반 장애 탐지 자동 복구 체계 구축 및 복구 시간 개선 검증
장애를 발견하는 인프라에서, 스스로 복구하는 인프라로
▪︎ 프로젝트 목적
Kubernetes의 자동 복구 기능이 실제 장애 상황에서 얼마나 효과적인지 알고 싶어서 프로젝트를 진행
단순하게 Kubernetes 환경을 구축하는 것이 아니라 장애를 직접 발생 시키고 수동 복구와 자동 복구를 비교하여 운영 안정성 개선 효과를 수치로 확인하는 것을 목적으로 했음
▪︎ 프로젝트 개요
> Kubernetes의 자동 복구 기능이 실제 장애 상황에서 어떻게 동작하는지 검증하고, 수동 복구와 자동 복구의 시간 차이를 분석한 개인 프로젝트
> 
> 
> Google Online Boutique를 AWS EKS에 배포하고, Pod 장애, CPU 부하, 잘못된 배포 등의 시나리오를 재현하였고 Kubernetes의 ReplicaSet, HPA, Readiness Probe, Rolling Update와 Prometheus 기반 장애 감지 체계를 활용하여 서비스 운영 안정성과 자동화 효과를 검증함
> 
항목	내용
기간	2026.10.13 ~ 2026.10.28
실습 환경	AWS EKS / Kubernetes
애플리케이션	Google Online Boutique (microservices-demo v0.10.7)
주요 기술	Docker, Kubernetes, Terraform, AWS EKS, GitHub Actions, Argo CD, Prometheus, Grafana, Alertmanager, k6
GitHub	https://github.com/Ohteakhyeon/k8s-auto-recovery-lab
역할: 클라우드 인프라 구축 및 Kubernetes 운영 자동화(개인 프로젝트)
Terraform 기반 AWS EKS 인프라 설계 및 구축
Docker, Kubernetes, GitHub Actions, Argo CD를 활용한 컨테이너 배포 환경 구성
Prometheus와 Grafana 기반 모니터링 및 장애 알림 체계 구축
ReplicaSet, HPA, Readiness Probe 기반 장애 복구 및 운영 안정성 검증
k6 부하 테스트와 장애 주입을 통한 복구 시간 및 성능 지표 분석
▪︎ 문제 해결 과정
Kubernetes Metrics Server 미구성으로 CPU 메트릭 조회 실패
문제:
HPA 테스트를 준비하면서 Pod와 Node의 CPU 사용량을 확인하려 했으나 Metrics API를 사용할 수 없었음
    ```powershell
    kubectl top nodes
    kubectl top pods -n recovery-test
    ```
해결:
kubectl top과 HPA는 모두 Metrics API를 통해 리소스 메트릭을 사용하므로 개별 Pod의 문제보다는 메트릭 제공 환경을 우선 점검해야 한다고 판단함
    ```powershell
    kubectl get deployment metrics-server -n kube-system
    ```
---
확인 결과 EKS 클러스터에 Metrics Server가 구성되지 않은 것을 확인하였고 EKS Add-on으로 메트릭 수집 체계를 먼저 정상화하는 방향을 선택
직접 Kubernetes 매니페스트로 설치할 수도 있지만  AWS EKS를 사용하고 있으므로 EKS Add-on을 통해 설치하고 관리하는 방식을 선택했음
    ```powershell
    aws eks create-addon `
      --cluster-name auto-recovery-eks `
      --addon-name metrics-server `
      --region ap-northeast-2 `
      --profile k8s-lab
    
    aws eks describe-addon `
      --cluster-name auto-recovery-eks `
      --addon-name metrics-server `
      --region ap-northeast-2 `
      --profile k8s-lab
    ```
---
설치 이후 CPU와 Memory 사용량이 정상 조회 되는 것을 확인
    ```powershell
    kubectl top nodes
    kubectl top pods -n recovery-test
    kubectl get hpa -n recovery-test
    ```
HPA 부하 테스트에서 Replica가 1→2→1로 자동 확장 자동 축소 되는 것을 확인함
Terraform State 불일치
문제:
HPA 테스트를 위해 AWS CLI로 Metrics Server Add-on을 설치했으나 Terraform State에는 해당 리소스가 등록되지 않아 Terraform에서 관리할 수 없는 문제가 발생함
해결:
Terraform은 State를 통해 코드에 선언된 리소스와 실제 AWS 리소스의 연결 관계를 관리하므로 기존 Add-on을 삭제하고 재생성하는 것보다는 State에 등록하는 것이 적절하다고 판단함
---
Metrics Server를 AWS CLI로 설치했기 때문에 Terraform State에는 해당 리소스가 등록되지 않았으므로 기존 리소스를 Terraform으로 관리하기 위해 metrics-server.tf 파일을 생성하여 Add-on 리소스를 정의
    ```powershell
    resource "aws_eks_addon" "metrics_server" {
      cluster_name  = aws_eks_cluster.main.name
      addon_name    = "metrics-server"
      addon_version = "v0.9.0-eksbuild.14"
    
      depends_on = [
        aws_eks_node_group.main
      ]
    }
    ```
기존 AWS 리소스를 유지하면서 Terraform State에 등록
    ```powershell
    terraform import -var-file="terraform.tfvars" aws_eks_addon.metrics_server auto-recovery-eks:metrics-server
    ```
---
Terraform 코드와 실제 AWS 인프라의 구성 차이를 확인하기 위해 Plan 실행
    ```powershell
    terraform plan -var-file="terraform.tfvars"
    ```
terraform plan에서 No changes를 확인하여 코드와 실제 인프라의 관리 상태가 일치하는 것을 확인함
k6 Proto 파일 로딩 실패
문제:
EKS 내부에서 k6를 이용해 ProductCatalog gRPC API의 부하 테스트를 실행하는 과정에서 demo.proto 파일을 정상적으로 불러오지 못해 테스트가 실행되지 않는 문제가 발생
해결:
오류가 ProductCatalog에 gRPC요청을 전송하기 전 Proto 파일 로딩 단계에서 발생했으므로 애플리케이션이나 네트워크 설정보다는 k6 컨테이너 내부의 파일 경로를 우선 점검해야 한다고 판단함
---
확인 결과 기존 테스트 스크립트에서는 ./tests/hpa 경로를 참조했으나 Kubernetes Job에서는 ConfigMap을 통해 /scripts 경로에 테스트 파일을 마운트하여 실제 파일 위치와 참조 경로가 일치하지 않았음
Kubernetes Job은 로컬 PC의 파일 시스템을 직접 참조할 수 없으므로 테스트 스크립트와 demo.proto 파일을 ConfigMap으로 제공하고 /scripts 경로에 마운트하는 방식을 선택하였고
    ```powershell
    volumeMounts:
      - name: k6-scripts
        mountPath: /scripts
    
    volumes:
      - name: k6-scripts
        configMap:
          name: k6-grpc-scripts
    ```
기존 스크립트의 ./tests/hpa경로가 컨테이너 내부 파일 위치와 일치하지 않았으므로 동일한 디렉터리에 배치된 Proto 파일을 참조하도록 client.load([’.’],’demo.proto’)로 수정
    ```powershell
    변경 전
    client.load(['./tests/hpa'], 'demo.proto');
    
    변경 후
    client.load(['.'], 'demo.proto');
    ```
테스트 스크립트와 Proto 파일을 Docker 이미지에 포함하는 방법도 있었지만 Docker 이미지에 파일을 포함하면 테스트 파일 변경 시 이미지 재빌드와 ECR Push가 필요로 함
ConfigMap을 활용하면 이미지 변경 없이 테스트 파일을 관리할 수 있기 때문에 ConfigMap 방식을 선택하였음
---
수정 이후 EKS 내부 k6 Job에서 180초 동안 총 18001건의 gRPC 요청을 오류 없이 처리하여 정상 동작 확인

▪︎ 개선
장애 복구 자동화: 운영자가 직접 Pod를 재생성하는 수동 복구 방식에서 ReplicaSet 기반 자동 복구 방식으로 개선
리소스 운영 자동화: 고정된 Replica 운영 방식에서 CPU 사용률에 따라 Pod 수를 자동 조정하는 HPA 기반 구조로 개선
배포 안정성 강화: Readiness Probe와 RollingUpdate를 적용하여 비정상 신규 Pod의 트래픽 수신을 방지하고 기존 정상 Pod를 유지하도록 구성
장애 탐지 체계 개선: 수동으로 Pod 상태를 조회하는 방식에서 Prometheus와 Alertmanager 기반 자동 장애 탐지 방식으로 개선
인프라 관리 일관성 확보: Terraform 외부에서 생성한 EKS Add-on을 State에 등록하여 IaC 기반 통합 관리 체계로 개선
▪︎ 성과
Pod 자동 복구
수동 복구와 자동 복구를 비교하기 위한 테스트
수동:
기존 Pod를 삭제한 후 사람이 장애 상황을 직접 확인하고 Enter를 입력해야 Pod를 재생성하도록 구성
1차:
![스크린샷 2026-11-30 231042.png](%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-11-30_231042.png)
2차:
![스크린샷 2026-11-30 231146.png](%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-11-30_231146.png)
3차:
![스크린샷 2026-11-30 231347.png](%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-11-30_231347.png)
자동:
Deployment와 ReplicaSet으로 관리되는 Pod를 사용하여 기존 Pod를 삭제하면 ReplicaSet이 원하는 Replica 수를 유지하기 위해 새 Pod를 자동 생성하도록 구성
1차:
![image.png](image.png)
2차:
![image.png](image%201.png)
3차:
![image.png](image%202.png)

회차	수동 복구	자동 복구
1회	8.979초	2.571초
2회	7.157초	4.199초
3회	7.477초	4.242초
평균	7.871초	3.671초

항목	값
실험 대상	ProductCatalog Pod
수동 복구 평균	7.871초
자동 복구 평균	3.671초
평균 시간 단축률	약 53.4%
---
HPA 자동 확장 테스트
CPU 사용률 증가시 Kubernetes HPA가 Pod를 자동으로 조정하는지 확인하는 테스트
HPA off
HPA가 없는 고정 Replicas 환경의 응답 성능을 기준값으로 확보하기 위해서 테스트를 진행함
![image.png](image%203.png)
![image.png](image%204.png)
HPA on
부하 증가에 따른 CPU 사용률과 Replica 수의 변화를 관찰하여 HPA의 자동 확장 자동 축소 동작을 확인함
![스크린샷 2026-12-01 004458.png](%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-12-01_004458.png)
![스크린샷 2026-12-01 005107.png](%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2026-12-01_005107.png)

측정 항목	HPA off	HPA on
부하 조건	100 RPS / 180초	100 RPS / 180초
총 반복 실행	18,001회	18,001회
gRPC 평균 응답시간	1.76ms	1.72ms
gRPC P95	3.16ms	3.13ms
Replica 변화	1개 고정	1 → 2 → 1
