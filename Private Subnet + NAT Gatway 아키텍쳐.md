기존 인프라 구성에서는 **Web 서버, 애플리케이션 서버, DB(MySQL, Redis)** 를 모두 **Public Subnet**에 배치하여 운영했습니다.

이 방식은 초기 구성과 운영이 단순하다는 장점은 있었지만, DB까지 외부 네트워크에 직접 노출되는 구조로 인해

**보안 측면에서 한계**를 가지고 있었습니다.

이에 따라 이번 프로젝트에서는 **MySQL, Redis와 같은 데이터 저장소를 Private Subnet으로 분리**하고,

외부에서는 직접 접근할 수 없도록 구성하는 것을 목표로 했습니다.

이를 통해

- DB에 대한 외부 접근을  차단하고
- 애플리케이션 서버를 통해서만 내부 통신이 이루어지도록 하며
- 필요한 경우에만 NAT Gateway를 통해 제한적인 외부 통신을 허용하는 보다 **안전한 네트워크 아키텍처**를 구성하고자 합니다.

## 1. 아키텍처 구성

![아키텍쳐 이미지](https://github.com/user-attachments/assets/54ff54a5-6a32-439d-8401-907b73a72bd3)
### 서브넷 구성 요소

| **구분** | **서브넷 타입** | **배치 리소스** | **주요 특징** |
| --- | --- | --- | --- |
| **Public Subnet** | Public | Web Server 및 **Bastion Host** | **IGW**를 통해 인터넷과 양방향 통신 가능<br/> 외부 사용자 트래픽 수신 및 내부 진입점 역할 |
| **Private Subnet** | Private | **MySQL, Redis** | **외부 직접 접속 차단 (No Public IP)** <br/>  **NAT Gateway**를 통해 Outbound(패치 등) 트래픽만 허용 |

## 2. 네트워크 상세 설정 (Network Details)

### 2.1. 라우팅 테이블 (Routing Table)

트래픽의 이동 경로를 정의하여 Public과 Private 영역의 인터넷 연결 방식을 물리적으로 구분했습니다.

Public Subnet

![프라이빗 라우팅 테이블](https://github.com/user-attachments/assets/9d4ccc5a-c2ef-499c-a81c-2232abfbbb8f)

| **목적지 (Destination)** | **타겟 (Target)** |
| --- | --- |
| `0.0.0.0/0` | **Internet Gateway (IGW)** |
| `192.168.0.0/16` | LOCAL |

Private Subnet

![프라이빗 라우팅 테이블](https://github.com/user-attachments/assets/792d48eb-709a-4082-8cbc-a70df0626c43)

| **목적지 (Destination)** | **타겟 (Target)** |
| --- | --- |
| `0.0.0.0/0` | NAT Gateway(NATGW) |
| `192.168.0.0/16` | LOCAL |

### 2.2. 네트워크 ACL (Network Access Control List)

서브넷(Network) 단위의 방화벽으로, 트래픽이 서브넷에 진입/진출하기 전 1차적으로 필터링합니다.

- **Public Subnet ACL:** 서비스 포트(80, 443) 및 관리용 SSH(22) 허용.
- **Private Subnet ACL:**
    - **Inbound:** 외부 IP 대역 차단, 오직 **VPC 내부 대역(192.168.0.0/16)**에서의 접근만 허용.
    - **Outbound:** NAT Gateway를 통한 응답 및 내부 통신 허용.

## 3. 인스턴스 보안 정책 (ACG)

서버(Instance) 단위의 최종 방화벽으로, 각 리소스의 역할에 맞는 포트만 최소한으로 개방했습니다.

### Bastion Host (public Server)

외부 관리자가 내부망에 접근하기 위한 유일한 통로입니다.<br/>
본래는 Bastion Host를 별도로 두어 지정된 관리자 IP에서만 SSH를 허용하는 것이 바람직하나,<br/>
서버 증설 요금 부담으로 인해 Bastion Host와 public Server의 역할을 나누지 않고 하나의 서버에서 같은 역할을 합니다.

### Database Server (Private)
![인바운드 규착](https://github.com/user-attachments/assets/a5bf1b42-f0b1-4acd-a74f-5ad3e634ac7f)
![아웃바운드 규착](https://github.com/user-attachments/assets/88492387-b9c3-4c8a-a1c3-79d341bb1426)

- **Inbound (SSH):** **Bastion Host**의 보안 그룹(Source)에서 오는 트래픽만 허용.
- **Inbound (DB):** **Application Server**의 보안 그룹에서 오는 **MySQL(3306), Redis(6379)** 트래픽만 허용.
- **Outbound:** NAT Gateway를 통한 패키지 업데이트 및 설치 트래픽 허용.

## 4. 개발자 DB 접속 가이드

Private DB는 외부 IP가 없으므로 **SSH Tunneling**을 통해서만 접속 가능합니다.

### 접속 정보

- **Bastion Host:** `[Bastion_Public_IP]` (퍼블릭 서버 IP)
- **DB Host:** `[DB_Private_IP]`
- **SSH Key:** `프로젝트_Key.pem`

### DB Tool 설정 (DBeaver / Redis Desktop Manager)

1. **Main/Connection:** 접속하려는 **DB의 Private IP** 입력.
2. **SSH Tunneling 활성화:**
    - **Jump Server:** Bastion Host IP(Public Server IP) 입력.
    - **User:**  접속 계정 username (또는 설정된 OS 계정).
    - **Auth:** Private Key 파일 선택.
3. **Test Connection** 수행 후 사용.