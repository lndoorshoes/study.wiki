Route 53의 액티브-액티브, 액티브-패시브 장애 조치
- 액티브-액티브 장애조치: 리소스를 사용할 수 없는 경우 Route 53가 비정상 상태임을 판별하여 쿼리에 응답할 때 해당 리소스를 포함하지 않습니다. A-B 중 어느 한쪽이 비정상일 때 응답 가능한 리소스로 포함하지 않음. 대신 하나라도 살아있다면 정상 응답을 할 것임.
- 액티브-패시브 장애조치: 보조 리소스 또는 리소스 그룹은 기본 리소스가 사용 불가능할 경우를 대비해 대기 중에 있도록 하고 싶다면 이 장애 조치 구성을 사용


EC2의 배치 그룹
워크로드의 유형에 따라 다음 배치 전략 중 하나를 사용하여 배치 그룹을 생성할 수 있습니다.
- 클러스터 – 인스턴스를 가용 영역 안에 서로 근접하게 패킹합니다. 이 전략은 워크로드가 HPC 애플리케이션에서 일반적인 긴밀히 결합된 노드 간 통신에 필요한 낮은 지연 시간의 네트워크 성능을 달성할 수 있습니다.
- 파티션 – 인스턴스를 논리적 파티션에 분산해, 한 파티션에 있는 인스턴스 그룹이 다른 파티션의 인스턴스 그룹과 기본 하드웨어를 공유하지 않게 합니다. 이 전략은 일반적으로 Hadoop, Cassandra, Kafka 등 대규모의 분산 및 복제된 워크로드에 필요합니다.
- 분산 – 소규모의 인스턴스 그룹을 다른 기본 하드웨어로 분산하여 상호 관련 오류를 줄입니다.

CloudFront vs S3 Transfer Acceleration
- S3 TA는 CloudFront의 엣지 포인트를 활용하여 집중된 storage로의 장거리 요청 upload, download의 레이턴시를 낮추는 역할을 위한 S3의 옵션 같은 것임.
- Application을 구현하기 위해선 EC2가 필수겠지

Window File Server의 AWS Cloud 로의 이주.
- Migrating Existing Files to Amazon FSx for Windows File Server Using AWS DataSync


Amazon SQS queue
- Amazon Simple Queue Service(SQS)는 마이크로 서비스, 분산 시스템 및 서버리스 애플리케이션을 쉽게 분리하고 확장할 수 있도록 지원하는 완전관리형 메시지 대기열 서비스입니다. SQS는 메시지 중심 미들웨어를 관리하고 운영하는 데 따른 복잡성과 오버헤드를 없애고 개발자가 차별화 작업에 집중할 수 있도록 지원합니다. SQS를 사용하면 메시지 손실 위험을 감수하거나 다른 서비스를 가동할 필요 없이 소프트웨어 구성 요소 간에 모든 볼륨의 메시지를 전송, 저장 및 수신할 수 있습니다.

![image](https://user-images.githubusercontent.com/26867199/199726268-9fb7636f-aae9-488d-aeda-b71405fba855.png)

AWS Global Accelerator를 사용하는 목적
- 가속기는 AWS 글로벌 네트워크를 통해 엔드포인트로 트래픽을 전송하여 인터넷 애플리케이션의 성능을 향상시킵니다. 지연 시간에 민감한 애플리케이션을 위한 가속화
- 글로벌 가속기는 두 개의 정적 진입점 뒤에 오리진을 마스킹하여 공격 위험을 줄입니다.
- 글로벌 액셀러레이터는 애플리케이션 엔드포인트가 기본 AWS 리전에서 실패하고 있음을 감지하면 사용 가능한 가장 가까운 다음 AWS 리전에서 애플리케이션 엔드포인트로 트래픽 재라우팅이 즉시 트리거됩니다.


https://docs.aws.amazon.com/dms/latest/userguide/CHAP_LargeDBs.html https://aws.amazon.com/directconnect/
대규모 데이터 마이그레이션에는 수 테라바이트 가량의 정보가 포함될 수 있습니다. 이 프로세스는 네트워크 대역폭이 제한되거나 데이터 양이 너무 많기 때문에 번거로울 수 있습니다.AWS Database Migration Service(AWS DMS) 를 사용할 수 있음[AWS Snowball Edge](http://aws.amazon.com/snowball-edge/)및 Amazon S3 S3를 사용하면 다른 방법보다 더 빠르게 대규모 데이터베이스를 마이그레이션할 수 있습니다.