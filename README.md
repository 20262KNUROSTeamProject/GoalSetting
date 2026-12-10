# Goalsetting

## 1. 개요

본 패키지는 **사용자의 요청을 입력받아 목적지 이동부터 요금 계산 및 짐 수령 확인까지 관리하는 Goal Setting 기능**을 담당한다.

사용자가 목적지와 짐 무게를 입력하면 목적지까지의 예상 요금을 계산하고, 사용자의 승인 후 Nav2에 이동 목표를 전달한다. 주행 중에는 로봇의 위치 정보를 이용하여 이동 거리와 진행 상황을 확인하며, 목적지 도착 후에는 PIN 인증을 통해 짐 수령 여부를 확인한다.

### 시스템 구성

<img width="1163" height="546" alt="image" src="https://github.com/user-attachments/assets/e2f236d7-47a6-4610-a8e9-4fcb05a216f7" />


**Goalsetting 주요 구성**
- **Client**: 사용자 입력 처리 및 서비스·액션 요청
- **Server**: 목적지 관리, 요금 계산, Nav2 연동 및 짐 수령 인증
- **Nav2**: 로봇의 목적지 이동 및 자율주행 수행
- **AMCL**: 로봇의 현재 위치 정보 제공

---

## 2. 개발 환경

| 항목 | 환경 |
|---|---|
| OS | Ubuntu 22.04 |
| ROS 2 | Iron |
| Language | Python 3 |
| Navigation | Nav2 |
| Localization | AMCL |

---

## 3. 패키지 구성

```text
my_ws/src/
├── goalsetting/
│   ├── goalsetting/
│   │   ├── goalsetting_client.py
│   │   └── goalsetting_server.py
│   ├── package.xml
│   ├── setup.py
│   └── setup.cfg
│
└── goalsetting_interfaces/
    ├── action/
    │   └── GoToBuilding.action
    ├── srv/
    │   ├── CalculateFare.srv
    │   └── VerifyPickup.srv
    ├── CMakeLists.txt
    └── package.xml
```

- `goalsetting`: 사용자 요청을 처리하고 Nav2와 연동하는 Client 및 Server 패키지
- `goalsetting_interfaces`: Goal Setting에서 사용하는 사용자 정의 Action 및 Service 인터페이스 패키지

---

## 4. 주요 기능

### 4.1 목적지 선택 및 요금 계산

사용자가 목적지와 짐 무게를 입력하면 `CalculateFare` Service를 통해 예상 요금을 계산한다.

**목적지 목록**

| 번호 | 목적지 |
|---|---|
| 1 | 테크노 빌딩 |
| 2 | 종합 정보 센터 |
| 3 | 도서관 |

**요금 계산 기준**

| 구분 | 요금 기준 |
|---|---|
| 기본요금 | 3kg 이하: 0원 |
| 기본요금 | 3kg 초과 ~ 6kg 이하: 300원 |
| 기본요금 | 6kg 초과 ~ 10kg 이하: 500원 |
| 거리요금 | 0.15m 단위로 100원 추가 (가상환경 기준) |

- 최대 허용 짐 무게: 10kg
- 예상 요금은 현재 위치와 목적지 사이의 직선거리를 기준으로 계산한다.
- 최종 요금은 주행 중 AMCL 위치 정보를 이용해 누적한 실제 이동 거리를 기준으로 계산한다.

### 4.2 목적지 이동 및 주행 상태 확인

사용자가 예상 요금을 확인하고 이동을 승인하면 `GoToBuilding` Action을 통해 서버에 목적지 이동을 요청한다.

서버는 목적지 이름에 대응하는 좌표를 설정하고, Nav2의 `NavigateToPose` Action을 호출하여 로봇의 자율주행을 수행한다.

주행 중에는 다음 정보를 사용자에게 전달한다.

- 현재 주행 상태
- 목적지까지의 진행률
- 누적 이동 거리
- 남은 거리

### 4.3 짐 무게에 따른 속도 제한

안전한 짐 운반을 위해 짐 무게에 따라 로봇의 최대 주행 속도를 제한한다.

| 짐 무게 | 속도 제한 |
|---|---|
| 3kg 이하 | 최대 속도의 100% |
| 3kg 초과 ~ 6kg 이하 | 최대 속도의 70% |
| 6kg 초과 ~ 10kg 이하 | 최대 속도의 40% |

서버는 `/speed_limit` Topic을 통해 Nav2에 속도 제한 정보를 전달하며, 주행이 종료되면 속도 제한을 초기화한다.

### 4.4 PIN 기반 짐 수령 확인

목적지에 도착하면 사용자가 설정한 4자리 PIN을 입력한다.

서버는 `VerifyPickup` Service를 통해 입력된 PIN과 저장된 PIN을 비교한다. 인증에 성공하면 짐 수령이 완료되고 저장된 PIN을 초기화한다.

---

## 5. 데이터 인터페이스

Goalsetting은 사용자 정의 Action 및 Service와 Nav2에서 제공하는 Action, ROS 2 Topic을 이용하여 다른 시스템과 통신한다.

### 5.1 Action

| Action | 인터페이스 | 역할 |
|---|---|---|
| `/go_to_building` | `GoToBuilding` | Client에서 Server로 목적지 이동 요청 |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Server에서 Nav2로 실제 이동 목표 전달 |

**GoToBuilding**

- Goal
  - `building_name`: 목적지 건물 이름
  - `luggage_weight`: 짐 무게
  - `pickup_pin`: 짐 수령 PIN
- Feedback
  - `status`: 현재 주행 상태
  - `progress`: 진행률
  - `traveled_distance`: 누적 이동 거리
  - `remaining_distance`: 남은 거리
- Result
  - `success`: 이동 성공 여부
  - `message`: 처리 결과 메시지
  - `traveled_distance`: 최종 이동 거리
  - `final_fare`: 최종 요금

### 5.2 Service

| Service | 인터페이스 | 역할 |
|---|---|---|
| `/calculate_fare` | `CalculateFare` | 목적지와 짐 무게를 바탕으로 예상 요금 계산 |
| `/verify_pickup` | `VerifyPickup` | PIN 인증을 통한 짐 수령 확인 |

**CalculateFare**

- Request
  - `building_name`: 목적지 건물 이름
  - `luggage_weight`: 짐 무게
- Response
  - `accepted`: 요청 수락 여부
  - `message`: 처리 결과 메시지
  - `estimated_distance`: 예상 이동 거리
  - `base_fee`: 기본요금
  - `distance_fee`: 거리요금
  - `total_fee`: 예상 총요금

**VerifyPickup**

- Request
  - `entered_pin`: 사용자가 입력한 PIN
- Response
  - `verified`: 인증 성공 여부
  - `message`: 인증 결과 메시지

### 5.3 Topic

| Topic | Message Type | 역할 |
|---|---|---|
| `/amcl_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | AMCL로부터 로봇의 현재 위치 정보를 수신 |
| `/speed_limit` | `nav2_msgs/msg/SpeedLimit` | 짐 무게에 따른 로봇의 속도 제한 정보 전달 |

---

## 6. 실행 방법

### 6.1 패키지 빌드

```bash
cd ~/my_ws

source /opt/ros/iron/setup.bash

colcon build --packages-select goalsetting_interfaces goalsetting

source install/setup.bash
```

### 6.2 실행 순서

**① Nav2 및 Localization 실행**

시뮬레이션 환경과 자율주행에 필요한 Localization 및 Nav2 시스템을 먼저 실행한다.

**② Goalsetting Server 실행**

```bash
ros2 run goalsetting goalsetting_server
```

**③ Goalsetting Client 실행**

새 터미널에서 다음 명령어를 실행한다.

```bash
source /opt/ros/iron/setup.bash
source ~/my_ws/install/setup.bash

ros2 run goalsetting goalsetting_client
```

### 6.3 사용자 실행 과정

1. 목적지 선택
2. 짐 무게 입력
3. 예상 요금 확인
4. 이동 승인
5. 4자리 PIN 설정
6. 로봇 목적지 이동
7. 주행 상태 및 이동 거리 확인
8. 목적지 도착 후 PIN 입력
9. 짐 수령 인증 완료

---

## 7. 실행 결과

Client 실행 화면 - 목적지 및 짐 무게 입력 화면

<img width="951" height="822" alt="image" src="https://github.com/user-attachments/assets/61637723-d07d-47cf-83f2-a630bdb68d54" />


목적지 도착 및 PIN 인증

<img width="956" height="821" alt="image" src="https://github.com/user-attachments/assets/4bb056fd-5df5-42ad-a3fb-6eced2cf676b" />


---

## 8. 향후 계획

- **실제 무게 센서 연동**: 사용자가 직접 무게를 입력하는 방식에서 실제 짐 무게를 자동으로 측정하는 방식으로 개선
- **짐 보관함 잠금장치 연동**: PIN 인증 결과에 따라 보관함이 자동으로 열리도록 구현
- **결제 시스템 구축**: 최종 요금에 대한 QR 결제 및 PG(Payment Gateway) 결제 시스템 연동
- **실제 로봇 환경 적용**: 짐 적재 공간 및 로봇의 주행 안정성을 고려한 하드웨어 구조 개선
