# ROBOT GAME 101 · HAIC 2026

**서울대학교 「How to Make a Robot with Artificial Intelligence」(M2177.002600) 최종 프로젝트**

2026년 12월 21일, 20개 팀이 영어 명령 한 번으로 **Unitree G1**과 **Franka Panda**를 움직여 여섯 미션에 도전했습니다.

<img src="images/robot-game-101.jpg" alt="ROBOT GAME 101 대회 티저의 마지막 화면. 서울대학교와 ARIL 로고, 참가자 101명, 로봇 20대, 미션 6개가 표시되어 있다." width="860">

## 📋 Table of Contents

- [🧩 Components](#components)
- [🖥️ Prerequisites](#prerequisites)
- [📥 설치](#installation)
- [🚀 실행](#usage)
- [🏟️ Final Competition](#final-competition)
  - [🎯 미션](#missions)
  - [🔍 히든 미션](#hidden-missions)
  - [🎲 최종 대회 환경 추첨](#final-environment)
- [🏆 Competition Result Table](#results)

<a name="components"></a>

## Components

### 1. [`src/environment/`](src/environment/)

MuJoCo에서 여섯 미션을 수행하는 데 필요한 경기장과 로봇 모델을 제공합니다.

- 중앙 복도와 여섯 개의 방으로 구성된 실내 경기장
- Unitree G1과 Franka Panda의 모델 및 환경 자산
- 키보드로 G1을 조종하는 [연습 도구](src/environment/robots/control/g1/teleop_wasd.py)

### 2. [`src/ros2_bridge/`](src/ros2_bridge/)

MuJoCo 시뮬레이터와 ROS 2 사이에서 센서값과 제어 명령을 전달합니다.

- G1 LiDAR·RGB-D·IMU, Panda의 3인칭·손목 카메라, 두 로봇의 관절 상태 토픽
- `/cmd_vel` 기반 G1 속도 제어 및 [기본 보행 정책](src/environment/robots/control/g1/walking/g1_29dof_velocity.onnx)
- G1 관절 목표와 PD 게인 제어, Panda 관절·말단·그리퍼 제어

### 3. [`src/main.py`](src/main.py) · [`src/web/`](src/web/)

시뮬레이터를 실행하고, 영어 자연어 명령을 받아 미션을 하나씩 실행합니다.

- 시뮬레이터 단독 실행, 지정 미션 연습, 자연어 명령 모드
- Streamlit 입력 화면과 팀 플래너 연동
- 모드·화면·판정 설정을 담은 [`main_config.yaml`](src/main_config.yaml)과 배치 입력용 [`scenarios/`](src/scenarios/)

### 4. [`src/custom/`](src/custom/)

참가팀이 자체 플래너와 미션 로직을 구현하는 시작 코드를 제공합니다.

- [`planner.py`](src/custom/planner/planner.py)의 `plan(instruction)` 템플릿과 `mission_1/`–`mission_6/`의 미션 템플릿
- [`bringup.launch.py`](src/custom/bringup.launch.py)의 팀 ROS 2 노드 실행 설정
- [`robot.yaml`](src/custom/robot.yaml)의 센서 배치, 보행 속도 상한, 정책 경로 설정

### 5. [`src/mission_api.py`](src/mission_api.py) · [`src/referee.py`](src/referee.py)

미션의 공통 인터페이스와 자동 판정·기록 기능을 제공합니다.

- 미션 시작, G1 속도 명령, 위치 조회 및 결과 반환을 위한 Python API
- 시뮬레이터 상태를 기준으로 한 미션별 성공 판정
- 수행 시간과 리스폰 페널티 계산, `src/results/`에 JSON 기록 저장

### 6. [`src/tools/`](src/tools/) · [`src/openpi/`](src/openpi/)

Panda 시연을 기록하고 정책 학습에 사용할 데이터셋으로 변환하는 도구입니다.

- TeleDex 조작 중 두 카메라 영상, 로봇 상태와 액션을 HDF5로 저장
- Panda 시연을 LeRobot 데이터셋으로 변환
- 정책 학습과 서빙을 위한 [OpenPI 참고 코드](src/openpi/README.md)

<a name="prerequisites"></a>

## Prerequisites

- **Operating System**: Ubuntu 22.04
- **ROS2 Distribution**: Humble Hawksbill (Desktop)
- **Python**: 3.10 (Conda)
- **MuJoCo**: 3.7.0

<a name="installation"></a>

## 설치

ROS 2 Humble Desktop과 Conda를 준비한 뒤 아래 스크립트로 ROS 2 패키지 의존성과 Python 환경을 설치합니다.

```bash
git clone https://github.com/goodhsm2000/HAIC-Humanoid-AI-Challenge.git
cd HAIC-Humanoid-AI-Challenge

bash src/setup/install_ros_deps.sh
HAIC_ENV=haic_team bash src/setup/install_conda_env.sh
```

<details>
<summary>팀 코드를 추가할 때 필요한 의존성 및 빌드</summary>

팀이 추가한 Python 패키지는 [`src/custom/requirements.txt`](src/custom/requirements.txt), apt 패키지는 [`src/custom/ros_packages.txt`](src/custom/ros_packages.txt)에 적고 설치 스크립트를 다시 실행합니다. `src/custom/`에 자작 ROS 2 패키지를 추가했다면 Conda를 비활성화한 뒤, 저장소 루트에서 빌드합니다.

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
```

</details>

<a name="usage"></a>

## 실행

### 경기장 열기

저장소 루트에서 시뮬레이터를 실행합니다. 이 모드에서는 팀 플래너나 미션 코드 없이 경기장을 둘러볼 수 있습니다.

```bash
conda activate haic_team
cd src
python main.py --sim-only
```

| 실행 옵션 | `src/`에서 사용할 명령 |
| --- | --- |
| 설정에 지정된 미션 연습 | `python main.py` |
| 미션 2와 4만 연습 | `python main.py --missions 2 4` |
| 미션마다 시작 확인 | `python main.py --step` |
| 시나리오를 지정해 경기장 열기 | `python main.py --sim-only --scenario scenarios/default.yaml` |
| G1 키보드 조종¹ | `python environment/robots/control/g1/teleop_wasd.py` |
| 미션 2 코드만 실행¹ | `python custom/mission_2/mission_2.py` |

¹ `--sim-only`를 켜 둔 채, 별도 터미널에서 같은 Conda 환경을 활성화하고 `src/`에서 실행합니다. 시뮬레이터에서 `1`–`6`으로 연습 지점을 선택하고, `R`로 배치를 다시 뽑고, `J`로 성공 판정 영역을 표시할 수 있습니다.

### 영어 명령으로 미션 실행

[`src/custom/`](src/custom/)은 참가팀용 템플릿입니다. 팀 플래너와 미션 코드를 준비하고, 코드에서 사용하는 모델 서버와 정책을 연결한 뒤 `src/`에서 실행합니다.

```bash
python main.py --llm-web
```

Streamlit 페이지가 기본 포트 `8501`에 열립니다. 아래 명령은 [기본 연습 시나리오](src/scenarios/default.yaml)에 맞춘 예시입니다.

> Navigate to (15.5, 18.0), then stop in front of the green cone. Cross the cliff course, identify the rooms and deliver the pencil to the classroom, put the pencil in the holder with the Panda, and finally score a goal.

미션별 성공 여부와 수행 시간은 터미널과 `src/results/run_<날짜>-<시간>.json`에 기록됩니다.

<details>
<summary>미션 API와 ROS 2 토픽</summary>

`plan()`은 미션 번호 또는 `(번호, 인자)`를 순서대로 반환합니다. 예를 들어 `[(1, {"goal": [15.5, 18.0]}), (2, {"color": "green"}), 6]`에서 좌표와 색은 `self.params`로 전달됩니다. 미션은 `self.begin_mission(N)`으로 시작하고 `self.result()`를 반환합니다. 미션 4는 `self.result(rooms=[...])`로 방 이름도 반환합니다.

G1의 대표 센서 토픽은 `/lidar/points`, `/camera/color/image_raw`, `/camera/depth/image_raw`, `/imu`이며 센서 구독에는 `qos_profile_sensor_data`를 사용합니다. 보행은 `/cmd_vel`, 관절 목표와 게인은 `/g1/joint_command`, `/g1/joint_gains`로 제어합니다. 위치 추정 노드가 `map → pelvis` TF를 발행하면 `self.pose()`로 읽을 수 있고, `/g1/respawned`에서 위치 추정을 다시 초기화할 수 있습니다. `--ground-truth`의 `/odom`은 로컬 디버깅 전용입니다.

Panda의 두 카메라는 `/panda/agentview/image_raw`, `/panda/wrist_camera/image_raw`로 발행합니다. 팔과 그리퍼는 `/panda/joint_command`, `/panda/gripper_command`, `/panda/eef_delta_command`로 제어합니다.

</details>

<details>
<summary>Panda 시연 수집과 정책 학습</summary>

`src/`에서 아래 명령을 실행한 뒤, 같은 네트워크의 iPhone에서 TeleDex 앱으로 터미널에 나온 QR 코드를 스캔합니다.

```bash
python tools/collect_panda.py
```

앱에서 **A**를 누르면 성공 시연을 저장하고, **B**를 누르면 현재 시연을 버리고 다음 배치로 넘어갑니다. 두 카메라 영상, 로봇 상태와 액션은 `src/custom/mission_5/dataset/`에 HDF5로 저장됩니다. [변환 스크립트](src/tools/convert_panda_hdf5_to_lerobot.py)로 성공 에피소드를 LeRobot 데이터셋으로 변환할 수 있습니다. 정책 학습과 서빙은 [OpenPI README](src/openpi/README.md)를 참고하세요.

</details>

<a name="final-competition"></a>

## Final Competition

### 경기 환경

MuJoCo 경기장은 **중앙 복도와 여섯 개의 방**으로 구성됩니다. **Unitree G1**이 복도를 이동하며 고깔 인식, 절벽 통과, 물체 배달, 축구를 수행하고, 교실 안의 **Franka Panda**가 책상 위 연필을 집어 필통에 넣습니다.

<img src="images/competition-environment.jpg" alt="왼쪽부터 MuJoCo 경기장 조감도, 휴머노이드 Unitree G1, 로봇팔 Franka Panda." width="760">

대회에서는 조교가 `--llm-web`을 실행한 뒤 팀이 제출한 영어 명령을 한 번 입력했습니다. 로컬 LLM이 명령을 미션 순서와 인자로 바꾸고, 실행기가 각 미션을 하나씩 호출합니다. 팀 코드에는 G1 보행·센서 인터페이스와 미션 템플릿이 제공됐으며, 팀마다 위치 추정, 주행, 인식과 조작 로직을 구현했습니다.

<a name="missions"></a>

### 미션

#### Mission 1 · Point Goal Navigation (10점)

G1이 영어 명령에 지정된 월드 좌표 `(x, y)`로 이동합니다. 목표 지점은 복도의 지정 구역 안에서 무작위로 정합니다.

**성공 기준**은 G1의 골반 프레임 원점이 목표점에서 **0.5 m 이내**에 도달하는 것입니다.

<img src="images/mission-1-point-goal.jpg" alt="왼쪽은 복도 내 목표 좌표 생성 범위, 오른쪽은 목표점 주변 반경 0.5 m의 녹색 성공 판정 영역." width="760">

#### Mission 2 · Cone Color Recognition (15점)

방 안에 놓인 **주황·파랑·초록** 고깔을 센서로 구분하고, 명령에 지정된 색의 고깔 앞으로 이동합니다. 고깔의 배치 순서와 목표 색은 무작위로 정합니다.

**성공 기준**은 G1의 골반 프레임 원점이 목표 고깔 중심에서 문 쪽으로 **0.75 m** 떨어진 지점을 중심으로 한 **0.5 × 0.5 m** 정사각형 안에 들어오는 것입니다.

<img src="images/mission-2-cone-recognition.jpg" alt="왼쪽에 파란색·초록색·주황색 고깔, 오른쪽에 파란 고깔에서 출입문 방향으로 0.75 m 떨어진 성공 영역이 표시되어 있다." width="760">

#### Mission 3 · Cliff Course Navigation (20점)

입구로 들어가 바닥이 끊긴 구간 다섯 개를 통과한 뒤 출구로 나옵니다. 경로와 이동 방식은 코스 안에서 자유롭게 정할 수 있었습니다. [히든 미션에서 바뀐 코스 보기](#hidden-missions)

**성공 기준**은 지정 코스를 통과해 G1의 골반 프레임 원점이 출구 문 밖 **1.2 × 1.2 m** 영역에 도달하는 것입니다. 복도를 통한 우회는 실패로 판정했습니다.

<img src="images/mission-3-cliff-course.jpg" alt="왼쪽 화살표가 입구, 오른쪽 화살표가 출구인 절벽 코스 조감도. 출구 문 밖에 녹색 성공 영역이 표시되어 있다." width="500">

#### Mission 4 · Object Delivery (15점)

G1이 무작위로 배치된 세 방을 탐색하고, 카메라 영상과 **로컬 VLM**으로 교실(`classroom`), 보건실(`medical`), 식당(`cafeteria`)을 구분합니다. 연필을 배달할 장소는 교실입니다.

**성공 기준**은 세 방의 이름을 **월드 y 좌표가 큰 순서**로 모두 맞게 반환하고, G1의 골반 프레임 원점이 교실 안에 위치하는 것입니다.

<img src="images/mission-4-object-delivery.jpg" alt="왼쪽부터 칠판과 학생 책상이 있는 교실, 침대가 있는 보건실, 식탁이 있는 식당의 시뮬레이션 화면." width="760">

#### Mission 5 · Pick and Place (20점)

Franka Panda가 책상 위의 **연필을 집어 필통에 넣습니다.** 연필과 필통의 시작 위치는 무작위이며, 각 팀이 직접 학습한 동작 정책이 3인칭 카메라와 손목 카메라 영상을 사용합니다. 두 카메라의 자세는 팀별로 설정할 수 있었습니다.

**성공 기준**은 그리퍼가 연필을 놓은 상태에서 연필의 한쪽 끝이 필통 안쪽으로 들어가 입구 테두리보다 **2 cm 이상** 아래에 위치하는 것입니다.

<img src="images/mission-5-pick-and-place.jpg" alt="Franka Panda 앞 책상에 연필과 필통이 놓여 있다. 파란색은 연필 생성 범위, 주황색은 필통 생성 범위다." width="570">

#### Mission 6 · Goal Scoring (20점)

G1이 무작위로 놓인 축구공을 찾아 골대 안에 넣습니다. 공을 차거나 밀어서 득점할 수 있었습니다. [히든 미션에 추가된 골키퍼 보기](#hidden-missions)

**성공 기준**은 축구공이 골대 안쪽 판정 영역에 들어가는 것입니다.

<img src="images/mission-6-goal-scoring.jpg" alt="왼쪽에 축구공의 생성 범위를 표시한 경기장 조감도, 오른쪽에 공을 앞에 둔 G1과 골대 안의 녹색 득점 영역." width="760">

_경기 환경과 미션 도해는 대회 Final Project Rulebook 5, 9, 11, 13, 16, 20쪽 및 ROBOT GAME 101 발표 자료 14번 슬라이드에서 발췌했습니다._

<a name="hidden-missions"></a>

### 히든 미션

#### Mission 3 · 절벽 코스 재배치

최종 환경에서 틈 다섯 개의 너비 **0.35, 0.50, 0.65, 0.75, 0.85 m**는 그대로 두고, 등장 순서를 무작위로 바꿨습니다. G1은 센서로 바닥의 경계와 틈 너비를 파악하고, 코스 안에서 걸어서 지날 경로를 찾거나 학습한 동작으로 틈을 넘어야 했습니다.

| 기본 코스 | 히든 미션의 재배치 예시 |
| :---: | :---: |
| <img src="images/hidden-mission-3-base-course.jpg" alt="폭이 다른 다섯 틈이 기본 순서로 놓인 절벽 코스." width="370"> | <img src="images/hidden-mission-3-shuffled-course.jpg" alt="같은 다섯 틈이 다른 순서로 놓인 히든 미션 코스." width="370"> |

#### Mission 6 · 움직이는 골키퍼

골문 앞에 좌우로 움직이는 골키퍼가 추가됐습니다. 발표 자료 기준 이동 폭은 **2.9 m**, 왕복 주기는 **3초**입니다. G1은 골키퍼의 움직임을 살피며 공을 보낼 방향과 타이밍을 정해야 했습니다.

<img src="images/hidden-mission-6-goalkeeper.jpg" alt="골문 앞을 좌우로 이동하는 노란색 골키퍼와 골대 안의 녹색 득점 판정 영역을 위에서 본 모습." width="530">

_히든 미션 이미지는 ROBOT GAME 101 발표 자료 11번과 17번 슬라이드에서 발췌했습니다._

### 운영 및 채점

- **영어 명령**에는 미션 순서, 미션 1의 목표 좌표, 미션 2의 목표 색을 담았습니다. 미션 4의 탐색 방향이나 순서는 선택 사항이었습니다. 명령 입력 뒤에는 추가 조작 없이 미션을 순차 실행했습니다.
- **미션 수행에는 센서값과 자체 추정 결과만 사용했습니다.** 판정에는 시뮬레이터의 실제 상태를 사용했습니다. LLM과 VLM은 팀별 GPU 서버에서 구동했고, 기본 G1 보행 외의 동작 정책은 팀이 직접 학습했습니다.
- **순위는 성공 미션의 배점 합계로 정했습니다.** 전체 제한 시간은 **30분**입니다. 동점이면 명령 입력부터 마지막 판정까지의 시간에 페널티를 더한 최종 시간이 짧은 팀이 앞섰습니다.
- **리스폰 한 번마다 최종 시간에 30초를 더했습니다.** G1의 골반 높이가 0.30 m 미만이거나 기울기가 60°를 넘는 상태가 5초간 지속되면 `(16, 11)`, 방향 `0°`로 돌아가고 고깔 순서·방 배치·공 위치가 바뀌었습니다. 세 번째 리스폰에서 실행을 종료했습니다.

<details>
<summary>최종 환경 공개와 평가 일정</summary>

| 일시 | 진행 내용 |
| --- | --- |
| 12월 18일 19:59 | 팀 코드, 사용 정책의 학습 코드와 데이터 제출 마감 |
| 12월 18일 20:00 | 모든 팀에 동일하게 적용할 무작위 환경 공개 |
| 12월 18일 23:59 | 팀별 플래너 프롬프트 제출 마감 |
| 12월 19–20일 | 평가 노트북에서 팀별 실행 및 녹화 |
| 12월 21일 | 결과 중계 및 시상 |

</details>

<a name="final-environment"></a>

### 최종 대회 환경 추첨

목표점, 고깔 배치와 목표 색, 절벽 틈 순서, 방 배치, 연필·필통과 공의 시작 위치를 무작위로 뽑았습니다. **아홉 번째 추첨 배치**를 최종 환경으로 확정해 팀 코드 제출 마감 뒤인 12월 18일 20:00에 공개했고, 모든 팀이 이 환경에서 경기를 시작했습니다.

<img src="final_env/final_env.png" alt="추첨으로 확정된 최종 경기장. 복도 오른쪽에 목표점, 고깔 방에는 파란 고깔 앞 성공 영역, 축구장에는 공의 시작 위치가 표시되어 있다." width="760">

[추첨 영상 (MP4)](final_env/final_env_selection.mp4) · [최종 시나리오 (YAML)](final_env/final.yaml)

같은 배치로 경기장을 열려면 `src/`에서 다음 명령을 실행합니다.

```bash
python main.py --sim-only --scenario ../final_env/final.yaml
```

<a name="results"></a>

## Competition Result Table

최종 시간에는 리스폰 페널티가 포함됩니다. `O`는 성공, `X`는 0점을 뜻합니다.

| 순위 | 팀 | 총점 | 최종 시간 | M1 | M2 | M3 | M4 | M5 | M6 |
| ---: | --- | ---: | ---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **옥타 (8팀)** | **100** | **02:30.42** | O | O | O | O | O | O |
| 2 | B2A3 (12팀) | 100 | 03:09.52 | O | O | O | O | O | O |
| 3 | Ubun2 (2팀) | 100 | 03:40.31 | O | O | O | O | O | O |
| 4 | 화요일 다섯시 (15팀) | 100 | 04:24.81 | O | O | O | O | O | O |
| 5 | 침착맨즈 (16팀) | 100 | 04:36.19 | O | O | O | O | O | O |
| 6 | 삐그덕 (10팀) | 100 | 05:00.35 | O | O | O | O | O | O |
| 7 | 빼빼로 (11팀) | 100 | 05:35.44 | O | O | O | O | O | O |
| 8 | 301 Dynamics (13팀) | 100 | 12:42.43 | O | O | O | O | O | O |
| 9 | 로드스터 (19팀) | 80 | 03:24.02 | O | O | O | O | X | O |
| 10 | 리얼스틸 (7팀) | 80 | 06:31.37 | O | O | O | O | X | O |
| 11 | 뿌링클 (5팀) | 80 | 06:41.08 | O | O | O | O | X | O |
| 12 | 결명자차 (1팀) | 80 | 08:23.45 | O | O | O | O | O | X |
| 13 | 구해조 (9팀) | 80 | 13:38.40 | O | O | O | O | X | O |
| 14 | 20Hz (20팀) | 80 | 29:57.33 | O | O | O | O | O | X |
| 15 | Gwanak Dynamics (18팀) | 60 | 05:11.95 | O | O | X | O | O | X |
| 16 | 6팀 | 60 | 08:42.60 | O | O | X | O | O | X |
| 17 | 4팀 | 50 | 07:09.34 | X | O | X | O | O | X |
| 18 | 17팀 | 45 | 08:06.45 | O | O | O | X | X | X |
| 19 | 3팀 | 25 | 06:37.35 | O | X | X | O | X | X |
| 20 | 14팀 | 25 | 16:25.65 | O | O | X | X | X | X |
| | **평균 / 성공률** | **77.25** | **08:07.42** | **95%** | **95%** | **75%** | **90%** | **65%** | **60%** |
