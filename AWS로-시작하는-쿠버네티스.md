# 1장
## 컨테이너 기술의 대중화
- 컨테이너는 가상머신에 비해 매우 가볍고 빠르다
- 도커는 컨테이너를 동작시키기 위한 엔진, 도커가 유행한 이유
  - 컨테이너 이미지(dockerfile) 작성이 간편, IaC에 적합
  - 이미지 저장 및 공유를 위한 에코시스템이 완비됨 (도커 허브)
  - 조직의 문제 해결: 애플리케이션 팀이 미들웨어를 포함한 설정 관리
- 도커의 과제
  - 컨테이너 여러개를 연결 및 다중화
  - 로드밸런서 연결 관리, 부하 관리, 장애 관리

## 왜 쿠버네티스가 필요할까
- 위를 해결하기 위한 쿠버네티스
  - 오케스트레이션 계층을 두어, 그 위에서 컨테이너가 동작하게 함
  - 컨테이너가 배포될 가상머신 판단, 장애 발생한 컨테이너의 자동 복구 등의 기능을 지원
  - "앱 개발 시 높은 가용성과 확장성을 갖는 시스템을 쉽게 구축할 수 있게 한다"

- 쿠버네티스의 오브젝트: 파드, 레플리카셋, 디플로이먼트, 서비스

## Amazon EKS의 특징 소개
- 정의: 쿠버네티스를 제어하는 컨트롤 플레인을 제공하는 관리형 서비스
- 장점: 컨트롤 플레인의 유지 및 운영을 AWS에서 지원
- 특징
  - 쿠버네티스와 완전한 호환성을 가짐(기존에 동작하던 것을 수정 없이 동작시킬 수 있다)
  - VPC와 통합하여 파드에서 VPC 내부 주소 대역을 사용할 수 있고, 외부와의 통신을 직관적으로 구현할 수 있다
  - IAM을 통한 인증과 인가 (쿠버네티스 RBAC와 연동)
  - EKS에서 쿠버네티스 Service의 LoadBalancer를 설정하면 자동적으로 AWS의 ELB가 생성된다
  - 데이터 플레인 관리 지원
    - EKS 클러스터 관리 시 필요한 가상 머신 설정을 쉽게 해주는 관리형 노드 그룹 구조: 사용자가 설정한 컨테이너 이미지로 노드 생성 가능
    - 파게이트: 파게이트 서비스는 데이터 플레인 관리가 필요없지만 그만큰 호스트 접근 제한이나 제약이 있다

** 2장에서는 초기 방식인 EC2로 데이터 플레인 구축
** 4장에서는 관리형 노드 그룹과 파게이트 설명


# 2장 - 쿠버네티스 환경 구축, 앱 배포
- 예제 APP 구성: 싱글 페이지 프런트엔드 + REST API 백엔드의 웹 APP, 스케줄링된 배치 APP
  - 웹 APP: 파일을 S3에 저장, CloudFront(CDN)를 통해 정적인 웹 콘텐츠 배포, 백엔드는 워커 노드에 컨테이너로 배포, RDS 데이터베이스와 연동, 백엔드는 ELB로 부하 분산, 컨테이너 이미지는 ECR에 저장
  - 배치 APP: EKS에 배포됨, S3, RDS, ECR 사용, RDS 조작을 위한 EC2 인스턴스 사용

## EKS 구축 - eksctl 이용
### pre requisite
- VPC는 eksctl을 이용해서 구성할 수 있지만, 기본 리소스의 경우 EKS 클러스터와 별도로 구축했을 때 유연성을 가짐
- CloudFormation을 이용한 환경 구축: 관련 리소스를 한번에 구축 및 변경 삭제에 유용

### EKS 클러스터 구축 - 데이터 베이스 구축 - APP 빌드 및 배포
- 설치하기
![image](https://user-images.githubusercontent.com/26867199/191035235-447e2b6c-01e8-4cca-8718-5e0e6eca85e9.png)
- CloudFormation 으로 기본 리소스 생성하기
![image](https://user-images.githubusercontent.com/26867199/191036288-9a7fa47c-18b6-447f-9f9d-ac64e41f8bac.png)
  - 기본으로 제공한 CloudFormation 템플릿 파일의 리전이 available 하지 않으므로 이벤트를 참고해 적절하게 바꿔주었따
- aws configure 후 eksctl을 이용해 CloudFormation 스택이 생성된 모습
![image](https://user-images.githubusercontent.com/26867199/191044227-805c026f-7faf-4152-ba83-80a745af00d6.png)

### kubeconfig 설정
- kubectl에서 EKS 클러스터 접속 가능 여부 확인 - 노드 상태 확인

## EKS 클러스터 동작 확인
- pod 생성해보기: nginx pod

## 데이터 베이스 설정
- 작업
  - 데이터베이스와 bastion host 구축
  - 세션 관리자를 이용한 bastion host 접속
  - bastion host에 도구 설치, git clone
  - 데이터베이스 접속과 DDL, 데이터 불러오기

### 환경 설정
- Postgre SQL 사용, 여기서는 데이터베이스 관리용 서버(bastion host)를 두어 환경 제약에서 자유롭게 함, EC2로 구축
- 데이터베이스 구축을 위한 CloudFormation 템플릿 = eks-env
![image](https://user-images.githubusercontent.com/26867199/191046909-6166b562-294f-4092-88a9-f592390954f1.png)
- Availability zone을 바꿨더니 적절한 AMI를 못찾아서 실패..

### 엔드포인트 주소와 관리자 비밀번호 확인
- AWS Secrets Manager가 비밀번호 생성 및 디비 관리

### DB 작업
- 애플리케이션용 사용자 생성
- 애플리케이션용 DB 생성
- 접속 및 테스트

## 애플리케이션 빌드 및 배포
- 빌드 및 배포
- 컨테이너 이미지 저장할 레지스트리 준비
  - Amazon ECR 사용, 리포지터리 생성
- APP의 컨테이너 이미지 생성 및 레지스트리에 푸시
  - ECR 로그인, 이미지 태그 설정 과 push

- APP을 EKS에 배포
  - 네임스페이스 생성
  - kubeconfig에 namespace 반영
```
$ kubectl config set-context eks-work --cluster <클러스터 값> \
--user <AUTHINFO 값> \
--namespace <namespace 이름 값>

$ kubectl config get-contexts
```

  - DB 접속용 시크릿 생성
  - APP 배포
```
$ ECR_HOST=<AWS_ACCOUNT_ID>.dkr.ecr.ap-northest-2.amazonaws.com \
> envsubtst < 22_deployment_backend-app_k8s.yaml.template | \
pipe> kubectl apply -f -
```
  - 외부 공개
    - kubernetes service 생성 (type: LoadBalancer)

## 프런트엔드 빌드 및 배포
- 작업
  - 프런트앤드 APP 빌드
  - S3 버킷 및 CloudFront 배포 생성
  - 콘텐츠를 S3에 저장
  - 동작 확인

### 라이브러리 다운로드
### API 기본 URL 확인
### 빌드 실행
### 콘텐츠 업로드
- AWSCLI로 업로드하는 경우에는 로컬 디렉터리 상태와 동기화되어 차이가 나는 파일만 업로드할 수 있어 편리하다
### CloudFront 배포 캐시 무효화
- 콘텐츠 업로드 후 캐시 evict (distribution id 필요)

## 배치 어플리케이션 배포
- kubernetes 리소스인 cronjob을 이용해 배치 잡을 배포함

## APP에 대해 더 알아보기
- S3 접속: spring cloud 라이브러리를 사용, 스프링 클라우드가 지원하지 않는 동작은 AWS SDK for java를 이용

## 삭제하기 (친절하다)
- 쿠버네티스 리소스 삭제 -> EKS 클러스터 삭제 -> S3 버킷 비우기 -> 버킷 삭제 -> CloudFront 배포 삭제 -> DB, EC2 삭제 -> 기본 리소스 삭제
- 데이터 베이스, bastion host (EC2)는 정지 시 과금 없음
- S3 버킷, CloudFront distribution은 생성만으로는 차징없음
- EKS 클러스터는 생성만해도 비용 발생 (삭제 전까지 비용 발생)

## 더 공부할만한 것
- CloudFormation template 만드는 법
- aws cli 명령어 및 대략적 사용법
- aws 과금 정책? 무엇을 하면 과금이 되고, 아닌지
