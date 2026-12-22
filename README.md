# ROBOT GAME 101 · HAIC 2026

**Final project for How to Make a Robot with Artificial Intelligence (M2177.002600), Seoul National University**

On December 21, 2026, 20 teams attempted six missions with **Unitree G1** and **Franka Panda**, using a single instruction in English.

<img src="images/robot-game-101.jpg" alt="Closing frame of the ROBOT GAME 101 teaser with the Seoul National University and ARIL logos and the counts of 101 participants, 20 robots, and 6 missions." width="860">

## 📋 Table of Contents

- [🧩 Components](#components)
- [🖥️ Prerequisites](#prerequisites)
- [📥 Installation](#installation)
- [🚀 Usage](#usage)
- [🏟️ Final Competition](#final-competition)
  - [🎯 Missions](#missions)
  - [📋 Competition Rules and Scoring](#competition-rules)
  - [📄 Final Project Rulebook (PDF)](docs/final-project-rulebook.pdf)
  - [🎲 Final Scenario Draw](#final-environment)
- [🎬 Top 5 Replays](#top-five-replays)
- [🏅 Awards](#awards)
- [🏆 Competition Result Table](#results)
- [💡 Additional Guides & Tips](#additional-guides)
  - [⌨️ MuJoCo Viewer Controls](#viewer-controls)
  - [🛠️ Implementation Guide](#implementation-guide)

<a name="components"></a>

## 🧩 Components

### 1. [`src/environment/`](src/environment/)

MuJoCo arena and robot models for the six missions.

- Indoor arena with a central corridor and six rooms
- Models and assets for the arena, Unitree G1, and Franka Panda
- [Keyboard teleoperation](src/environment/robots/control/g1/teleop_wasd.py) for G1

### 2. [`src/ros2_bridge/`](src/ros2_bridge/)

Bridge between the MuJoCo simulator and ROS 2 for sensor data and control commands.

- G1 LiDAR, RGB-D, and IMU data, Panda third-person and wrist camera feeds, and joint state topics for both robots
- G1 velocity control through `/cmd_vel` and a [default locomotion policy](src/environment/robots/control/g1/walking/g1_29dof_velocity.onnx)
- G1 joint targets and PD gains, plus Panda joint, end-effector, and gripper control

### 3. [`src/main.py`](src/main.py) · [`src/web/`](src/web/)

Simulator launcher and runner for missions specified by an English instruction.

- Simulator-only mode, individual mission practice, and natural-language instruction mode
- Streamlit interface connected to the team's planner
- [`main_config.yaml`](src/main_config.yaml) for run modes, display, and judging settings, and [`scenarios/`](src/scenarios/) for arena layouts

### 4. [`src/custom/`](src/custom/)

Starter code for teams to implement their own planners and mission logic.

- `plan(instruction)` template in [`planner.py`](src/custom/planner/planner.py) and mission templates in `mission_1/`–`mission_6/`
- [`bringup.launch.py`](src/custom/bringup.launch.py) for launching team ROS 2 nodes
- [`robot.yaml`](src/custom/robot.yaml) for sensor placement, locomotion speed limits, and policy paths

### 5. [`src/mission_api.py`](src/mission_api.py) · [`src/referee.py`](src/referee.py)

Shared mission API, automated judging, and results logging.

- Python API for starting missions, sending G1 velocity commands, querying its pose, and returning results
- Per-mission success checks based on simulator state
- Elapsed time and respawn penalties saved in JSON under `src/results/`

### 6. [`src/tools/`](src/tools/) · [`src/openpi/`](src/openpi/)

Tools for collecting Panda demonstrations and preparing datasets for policy training.

- HDF5 recording of both camera streams, robot states, and actions during TeleDex operation
- Conversion of Panda demonstrations to LeRobot datasets
- [OpenPI reference code](src/openpi/README.md) for policy training and serving

<a name="prerequisites"></a>

## 🖥️ Prerequisites

- **Operating System**: Ubuntu 22.04
- **ROS 2 Distribution**: Humble Hawksbill (Desktop)
- **Python**: 3.10 (Conda)
- **MuJoCo**: 3.7.0

<a name="installation"></a>

## 📥 Installation

Set up ROS 2 Humble Desktop and Conda, then use the scripts below to install the ROS 2 dependencies and create the Python environment.

```bash
git clone https://github.com/goodhsm2000/HAIC-Humanoid-AI-Challenge.git
cd HAIC-Humanoid-AI-Challenge

bash src/setup/install_ros_deps.sh
HAIC_ENV=haic_team bash src/setup/install_conda_env.sh
```

<details>
<summary>Installing dependencies and building team code</summary>

List additional Python dependencies in [`src/custom/requirements.txt`](src/custom/requirements.txt) and apt packages in [`src/custom/ros_packages.txt`](src/custom/ros_packages.txt), then rerun the installation scripts. If you add a ROS 2 package under `src/custom/`, deactivate Conda and build from the repository root.

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
```

</details>

<a name="usage"></a>

## 🚀 Usage

### Launch the Arena

Run the following commands from the repository root. Simulator-only mode lets you explore the arena without a team planner or mission code.

```bash
conda activate haic_team
cd src
python main.py --sim-only
```

| Mode | Command from `src/` |
| --- | --- |
| Practice the configured missions | `python main.py` |
| Practice Missions 2 and 4 | `python main.py --missions 2 4` |
| Confirm before starting each mission | `python main.py --step` |
| Open the arena with a specific scenario | `python main.py --sim-only --scenario scenarios/default.yaml` |
| Control G1 with the keyboard | `python environment/robots/control/g1/teleop_wasd.py` |
| Run the Mission 2 script on its own | `python custom/mission_2/mission_2.py` |

### Run Missions from an English Instruction

[`src/custom/`](src/custom/) contains the starter templates. Set up your team planner and mission code, connect any model servers and policies they use, then run the following command from `src/`.

```bash
python main.py --llm-web
```

The Streamlit interface opens on port `8501` by default. This example uses the [default practice scenario](src/scenarios/default.yaml).

> Navigate to (15.5, 18.0), then stop in front of the green cone. Cross the cliff course, identify the rooms and deliver the pencil to the classroom, put the pencil in the holder with the Panda, and finally score a goal.

Mission outcomes and elapsed times are printed in the terminal and saved to `src/results/run_<YYYYMMDD>-<HHMMSS>.json`.

<details>
<summary>Mission API and ROS 2 Topics</summary>

| Mission API | Purpose |
| --- | --- |
| `plan(instruction)` | Return mission IDs or `(ID, arguments)` pairs in execution order. The runner makes the arguments available as `self.params`. |
| `self.begin_mission(N)` | Start Mission N. |
| `self.result()` | Return the result. Use `self.result(rooms=[...])` to return room labels in Mission 4. |
| `self.pose()` | Read G1's pose when localization publishes the `map → pelvis` transform. |

| ROS 2 interface | Topics |
| --- | --- |
| G1 sensors | `/lidar/points`, `/camera/color/image_raw`, `/camera/depth/image_raw`, `/imu` |
| G1 control | `/cmd_vel`, `/g1/joint_command`, `/g1/joint_gains` |
| Panda cameras | `/panda/agentview/image_raw`, `/panda/wrist_camera/image_raw` |
| Panda control | `/panda/joint_command`, `/panda/gripper_command`, `/panda/eef_delta_command` |
| Respawn notification | `/g1/respawned` |

Use `qos_profile_sensor_data` for sensor subscriptions. `--ground-truth` enables `/odom` for local debugging.

</details>

<details>
<summary>Panda Demonstration Collection and Policy Training</summary>

1. Install **TeleDex** from the App Store. Connect the iPhone and simulator PC to the same network.
2. Start the collector from `src/`.

   ```bash
   python tools/collect_panda.py
   ```

3. Scan the terminal's QR code in TeleDex and tap **Connect**. Hold the phone face up and tap **Go**.
4. Move the phone to guide the arm. Tap **Toggle** to open or close the gripper, **Button A** to save a successful demonstration, or **Button B** to discard it.

| App Store | TeleDex controls | Recorded front and wrist views |
| :---: | :---: | :---: |
| <img src="images/teledex-app-store.jpg" alt="The TeleDex listing by Omar Rayyan in the iPhone App Store." width="156"> | <img src="images/teledex-controls.jpg" alt="TeleDex pose display and the Toggle, Button A, and Button B controls." width="109"> | <img src="images/panda-demonstration-cameras.jpg" alt="Front and wrist camera views of Panda holding a pencil above the holder." width="393"> |

The collector saves each episode as an HDF5 file in `src/custom/mission_5/dataset/` with both camera streams, robot state, and actions.

[Convert successful episodes to LeRobot](src/tools/convert_panda_hdf5_to_lerobot.py) · [Train and serve policies with OpenPI](src/openpi/README.md)

</details>

<a name="final-competition"></a>

## 🏟️ Final Competition

### Competition Arena

The MuJoCo arena consists of a **central corridor and six rooms**. **Unitree G1** moves through the corridor to recognize cones, cross the cliff course, deliver an object, and play soccer. **Franka Panda** picks up a pencil from a desk in the classroom and places it in a holder.

<img src="images/competition-environment.jpg" alt="From left to right, an overhead view of the MuJoCo arena, the Unitree G1 humanoid, and the Franka Panda robot arm." width="760">

Each team built a **planner powered by a local LLM** that maps an English instruction to an ordered list of missions and their arguments. The runner calls each mission in sequence. Teams built their localization, navigation, perception, and manipulation logic on top of the provided G1 locomotion policy and sensor interfaces.

<a name="missions"></a>

### Mission 1 - Point Goal Navigation (10 points)

G1 navigates to a world-frame target `(x, y)` specified in the English instruction. The target is sampled at random within a designated area of the corridor.

**Success criterion**: G1's pelvis frame origin reaches within **0.5 m** of the target.

<img src="images/mission-1-point-goal.jpg" alt="The corridor's target sampling area on the left and the green success region with a radius of 0.5 m on the right." width="760">

### Mission 2 - Cone Color Recognition (15 points)

G1 uses its sensors to distinguish **orange, blue, and green** cones and moves in front of the cone specified in the instruction. Both the cone order and the target color are randomized.

**Success criterion**: G1's pelvis frame origin enters a **0.5 × 0.5 m** square centered **0.75 m** from the target cone toward the door.

<img src="images/mission-2-cone-recognition.jpg" alt="Blue, green, and orange cones on the left and the success region 0.75 m from the blue cone toward the doorway on the right." width="760">

### Mission 3 - Cliff Course Navigation (20 points)

G1 enters the course, crosses five gaps in the floor, and leaves through the exit. Teams could choose their route and movement strategy within the course. Taking the corridor as a bypass resulted in a failed attempt.

**Success criterion**: G1 completes the designated course and its pelvis frame origin reaches the **1.2 × 1.2 m** area just outside the exit.

<img src="images/mission-3-cliff-course.jpg" alt="Overhead view of the cliff course, with the entrance arrow on the left, the exit arrow on the right, and a green success region outside the exit." width="500">

#### Hidden Rules (Announced December 4)

The five gap widths stayed at **0.35, 0.50, 0.65, 0.75, and 0.85 m**, and their order from the entrance to the exit was randomized. G1 could detect the position and width of each gap with its sensors, then find a walking route within the course or cross the gaps using learned motions.

| Default course | Example of a shuffled course |
| :---: | :---: |
| <img src="images/hidden-mission-3-base-course.jpg" alt="Five gaps of different widths in the default cliff course layout." width="370"> | <img src="images/hidden-mission-3-shuffled-course.jpg" alt="The same five gaps in a different order for the hidden challenge." width="370"> |

### Mission 4 - Object Delivery (15 points)

G1 explores three rooms in a randomized layout and uses camera images and a **local VLM** to identify the `classroom`, `medical` room, and `cafeteria`. The pencil must be delivered to the classroom.

**Success criterion**: G1 returns all three room labels in **descending order of world-frame y coordinate** and its pelvis frame origin is inside the classroom.

<img src="images/mission-4-object-delivery.jpg" alt="Simulated views of a classroom with a board and desks, a medical room with beds, and a cafeteria with dining tables." width="760">

### Mission 5 - Pick and Place (20 points)

Franka Panda **picks up a pencil from the desk and places it in a holder**. The pencil and holder start in random positions. Each team trains its own action policy using the third-person and wrist camera feeds and can configure both camera poses.

**Success criterion**: The gripper releases the pencil, leaving one end inside the holder and at least **2 cm** below its rim.

<img src="images/mission-5-pick-and-place.jpg" alt="Franka Panda faces a pencil and holder on a desk. Blue marks the pencil's sampling area and orange marks the holder's sampling area." width="570">

### Mission 6 - Goal Scoring (20 points)

G1 finds a soccer ball placed at random and puts it in the goal. Teams could score by kicking or pushing the ball.

**Success criterion**: The ball enters the scoring region inside the goal.

<img src="images/mission-6-goal-scoring.jpg" alt="Overhead view of the ball's sampling area on the left and G1 facing the ball and the green scoring region on the right." width="760">

#### Hidden Rules (Announced December 4)

A goalkeeper moves side to side in front of the goal. It covers a lateral span of **2.9 m** and takes **3 seconds** to complete a round trip. G1 must account for the goalkeeper's motion when choosing the direction and timing of its shot.

<img src="images/hidden-mission-6-goalkeeper-annotated.png" alt="Overhead view of the goalkeeper with a cyan dashed line marking its 2.9 m lateral travel span and a label showing the 3 s round trip." width="530">

<a name="competition-rules"></a>

### 📋 Competition Rules and Scoring

[Read the full Final Project Rulebook (PDF)](docs/final-project-rulebook.pdf) for detailed mission requirements, success criteria, and scoring rules.

- **The English instruction** specified the mission order, the target coordinates for Mission 1, and the target color for Mission 2. It could also specify a search direction or order for Mission 4. Once the instruction was entered, the runner executed the missions in sequence without further manual input.
- **Each team had to train every humanoid or manipulator action policy it used beyond the provided G1 walking policy.** Teams submitted the training code and data for their own policies.
- **During inference and mission execution, all policies, including the provided G1 walking policy, could use only sensor data and estimates derived from it.** This rule also covered controller inputs and LLM/VLM prompts. Simulator ground truth, including exact foot contacts and pelvis poses, was restricted to policy training and referee scoring. Teams ran their LLMs and VLMs on their assigned GPU servers.
- **Ranks were based on points earned from successful missions.** The time limit was **30 minutes**. Ties went to the team with the shorter final time, measured from instruction submission to the last verdict and adjusted for penalties.
- **Each respawn added 30 seconds to the final time.** If G1's pelvis height stayed below 0.30 m or its tilt stayed above 60° for five seconds, it respawned at `(16, 11)` with a heading of `0°`. The cone order, room layout, and ball position were randomized again. The third respawn ended the run.

<a name="final-environment"></a>

### 🎲 Final Scenario Draw

The target point, cone order and target color, gap order, room layout, and initial positions of the pencil, holder, and ball were sampled at random. The organizers selected the **ninth draw** as the final scenario and released it at 20:00 on December 18, after the code submission deadline. Every team started with this layout.

<img src="final_env/final_env.png" alt="Final arena selected by the draw, showing the navigation target on the right side of the corridor, the success area in front of the blue cone, and the ball's starting position on the soccer field." width="760">

[Scenario Draw Video (MP4)](final_env/final_env_selection.mp4)

<details>
<summary>Final Scenario (YAML)</summary>

```yaml
m1_goal: [14.7095, 2.2859, 90.0]        # mission 1 goal: world x, y, yaw_deg
m2_color: blue             # mission 2 target cone: green | blue | orange
cone_order: [green, orange, blue]   # cone colours left -> right (x 14.0, 15.5, 17.0)
room_order: [cafeteria, classroom, medical]   # rooms north -> south (y 17.5, 10.5, 3.5)
ball_xy: [10.9628, 6.2113]          # soccer ball (the white ring follows it)
gap_order: [0.75, 0.35, 0.5, 0.65, 0.85]   # mission 3 gap widths (m), entrance -> exit
panda_task:                    # mission 5: pencil and holder on the desk (world frame)
  pencil_xy: [21.1512, 12.6569]
  pencil_yaw_deg: 29.03
  cup_xy: [21.4168, 12.7031]
  cup_yaw_deg: 2.71
```

</details>

<a name="top-five-replays"></a>

## 🎬 Top 5 Replays

Each team's full replay plays on a silent loop.

| Rank | Team | Replay |
| ---: | --- | :---: |
| 1 | 옥타 (Team 8) | <img src="videos/top5/team-08.webp" alt="Competition replay for Team 8, 옥타" width="580"> |
| 2 | B2A3 (Team 12) | <img src="videos/top5/team-12.webp" alt="Competition replay for Team 12, B2A3" width="580"> |
| 3 | Ubun2 (Team 2) | <img src="videos/top5/team-02.webp" alt="Competition replay for Team 2, Ubun2" width="580"> |
| 4 | 화요일 다섯시 (Team 15) | <img src="videos/top5/team-15.webp" alt="Competition replay for Team 15, 화요일 다섯시" width="580"> |
| 5 | 침착맨즈 (Team 16) | <img src="videos/top5/team-16.webp" alt="Competition replay for Team 16, 침착맨즈" width="580"> |

<a name="awards"></a>

## 🏅 Awards

| Award | Team | Overall Rank |
| --- | --- | ---: |
| **Grand Prize** | 옥타 (Team 8) | 1st |
| **Excellence Award** | B2A3 (Team 12) | 2nd |

### Special Award

**삐그덕 (Team 10)** · 6th overall

<img src="videos/awards/soccer-highlight.webp" alt="Special Award highlight of Team 10 scoring past the moving goalkeeper" width="580">

<a name="results"></a>

## 🏆 Competition Result Table

Final times include respawn penalties. `O` indicates a successful mission and `X` indicates zero points.

| Rank | Team | Total Score | Final Time | M1 | M2 | M3 | M4 | M5 | M6 |
| ---: | --- | ---: | ---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **옥타 (Team 8)** | **100** | **02:30.42** | O | O | O | O | O | O |
| 2 | B2A3 (Team 12) | 100 | 03:09.52 | O | O | O | O | O | O |
| 3 | Ubun2 (Team 2) | 100 | 03:40.31 | O | O | O | O | O | O |
| 4 | 화요일 다섯시 (Team 15) | 100 | 04:24.81 | O | O | O | O | O | O |
| 5 | 침착맨즈 (Team 16) | 100 | 04:36.19 | O | O | O | O | O | O |
| 6 | 삐그덕 (Team 10) | 100 | 05:00.35 | O | O | O | O | O | O |
| 7 | 빼빼로 (Team 11) | 100 | 05:35.44 | O | O | O | O | O | O |
| 8 | 301 Dynamics (Team 13) | 100 | 12:42.43 | O | O | O | O | O | O |
| 9 | 로드스터 (Team 19) | 80 | 03:24.02 | O | O | O | O | X | O |
| 10 | 리얼스틸 (Team 7) | 80 | 06:31.37 | O | O | O | O | X | O |
| 11 | 뿌링클 (Team 5) | 80 | 06:41.08 | O | O | O | O | X | O |
| 12 | 결명자차 (Team 1) | 80 | 08:23.45 | O | O | O | O | O | X |
| 13 | 구해조 (Team 9) | 80 | 13:38.40 | O | O | O | O | X | O |
| 14 | 20Hz (Team 20) | 80 | 29:57.33 | O | O | O | O | O | X |
| 15 | Gwanak Dynamics (Team 18) | 60 | 05:11.95 | O | O | X | O | O | X |
| 16 | 핫식스 (Team 6) | 60 | 08:42.60 | O | O | X | O | O | X |
| 17 | Navy (Team 4) | 50 | 07:09.34 | X | O | X | O | O | X |
| 18 | FIVE GUYS (Team 17) | 45 | 08:06.45 | O | O | O | X | X | X |
| 19 | 딸깍 (Team 3) | 25 | 06:37.35 | O | X | X | O | X | X |
| 20 | WhereAmI? (Team 14) | 25 | 16:25.65 | O | O | X | X | X | X |
| | **Mean / Success Rate** | **77.25** | **08:07.42** | **95%** | **95%** | **75%** | **90%** | **65%** | **60%** |

<a name="additional-guides"></a>

## 💡 Additional Guides & Tips

<a name="viewer-controls"></a>

### ⌨️ MuJoCo Viewer Controls

**Position G1**

- Press `1`–`6` to move G1 to the corresponding mission's starting point.
- Press `G`, then double-click the floor to place G1 there. Press `G` again to cancel.
- Press `B` to respawn at `(16, 11)` with a yaw of `0°`. This counts as a respawn.

**Randomize and inspect the arena**

- Press `R` to resample the target point, cone order and target color, room layout, ball, pencil and holder positions, and cliff gap order. G1 stays in place, and the gap order stays fixed while it is on the cliff course.
- Press `J` to toggle the green success regions or `K` to toggle the random spawn regions, including the tabletop zones.
- Press `F` to toggle the world origin, G1 start frame, door centers, and cone centers.

These overlays are visible in the viewer only. Sensor observations are unaffected.

<a name="implementation-guide"></a>

### 🛠️ Implementation Guide

#### Execution Flow

```mermaid
---
config:
  theme: neutral
  flowchart:
    nodeSpacing: 24
    rankSpacing: 26
    padding: 8
---
flowchart TD
    subgraph Setup["Startup · main.py --llm-web"]
        direction LR
        Sim["Start MuJoCo and the ROS 2 bridge"] --> Bringup["Launch custom/bringup.launch.py once"]
    end
    subgraph Planning["Instruction to Plan"]
        direction LR
        Input["Submit an instruction in Streamlit"] --> Plan["plan(instruction) returns ordered mission steps"]
    end
    subgraph Execution["For Each Mission Step"]
        direction LR
        Run["MissionN.run() reads self.params and executes the mission"] --> Judge["Referee records the verdict and time"]
    end
    Setup --> Planning --> Execution --> Results["Finalize the JSON summary in src/results/"]
    classDef default fill:#f8fafc,stroke:#94a3b8,color:#0f172a
    style Setup fill:#f1f5f9,stroke:#cbd5e1,color:#1e293b
    style Planning fill:#f1f5f9,stroke:#cbd5e1,color:#1e293b
    style Execution fill:#f1f5f9,stroke:#cbd5e1,color:#1e293b
    linkStyle default stroke:#64748b,stroke-width:1px
```

#### Directory Layout

```text
src/
├── custom/                          Team code and runtime assets
│   ├── planner/planner.py           plan(instruction) → ordered mission steps
│   ├── mission_N/mission_N.py       MissionN(Mission).run(), one module per mission (1–6)
│   ├── bringup.launch.py            Shared ROS 2 nodes
│   ├── robot.yaml                   Sensors, walking limits, and policy paths
│   ├── requirements.txt            Python dependencies
│   └── ros_packages.txt            Additional apt and ROS 2 packages
├── main.py, mission_api.py          Runner and shared mission API
├── referee.py                       Judging, timing, and result logs
├── main_config.yaml, scenarios/     Run settings and arena layouts
├── web/                             Streamlit instruction page
├── ros2_bridge/, environment/       Simulator bridge, robots, and arena assets
├── setup/                           Environment and dependency installers
├── tools/                           Panda demonstration collection and conversion
└── openpi/                          Reference code for policy training and serving
```

Put team-specific code, maps, model files, and ROS 2 packages under `src/custom/`. The runner loads missions and the planner from the paths above. Keep the `MissionN` class name, the `plan(instruction)` function, and `bringup.launch.py` at their expected entry points.

#### Writing a Mission

Keep the starter module's imports and standalone entry point. The example below shows how Mission 2 subscribes to the camera and reads its target color. Implement cone detection and navigation inside `run()`.

```python
from rclpy.qos import qos_profile_sensor_data
from sensor_msgs.msg import Image


class Mission2(Mission):
    MISSION = 2

    def __init__(self) -> None:
        super().__init__()
        self.image = None
        self.create_subscription(
            Image, "/camera/color/image_raw", self.on_image, qos_profile_sensor_data
        )

    def on_image(self, msg: Image) -> None:
        self.image = msg

    def run(self) -> MissionResult:
        self.begin_mission(self.MISSION)
        color = self.params.get("color") or self.m2_color
        self.log(f"Target cone: {color}")
        # Detect the target cone in self.image, then navigate and stop.
        self.stop()
        return self.result()
```

- `begin_mission()` prepares the mission objects without moving G1. ROS 2 callbacks run in the background during `run()`.
- Set timeouts for sensor data and server responses so the runner can advance to the next mission. Stop G1 before returning the result for judging.
- For Mission 4, return the three room labels in descending world-frame y order using `self.result(rooms=[...])`.

#### Writing the Planner

Implement `plan(instruction)` in [`custom/planner/planner.py`](src/custom/planner/planner.py). For an instruction to approach the blue cone, score a goal, and then walk to `(14.2, 7.7)`, the return value is:

```python
[(2, {"color": "blue"}), 6, (1, {"goal": [14.2, 7.7]})]
```

| Entry | Meaning |
| --- | --- |
| `N` | Run mission N with no arguments. Mission IDs range from `1` to `6`. |
| `(N, {...})` | Pass the argument dictionary to that mission as `self.params`. |
| Mission 1 `goal` | `[x, y]` in world coordinates, in meters. |
| Mission 2 `color` | `"green"`, `"blue"`, or `"orange"`. |

In `--llm-web` mode, extract the target coordinates and cone color from the instruction. The practice fields `self.m1_goal` and `self.m2_color` are `None` in that mode.

#### Launching Shared ROS 2 Nodes

Add localization, navigation, or perception nodes to `LaunchDescription([...])` in [`custom/bringup.launch.py`](src/custom/bringup.launch.py). `main.py` launches it once after the simulator is ready and shuts it down when the runner exits. The nodes can serve every mission in the plan.

#### Sensor Placement

Use the `sensors` section of [`custom/robot.yaml`](src/custom/robot.yaml) to change camera and LiDAR mounts.

| Sensor | Settings | Default |
| --- | --- | --- |
| G1 D435i camera (`sensors.g1.camera`) | `pitch_deg`, `forward_m`, `up_m` | 15° down, 0 m forward, 0 m up |
| G1 Ouster LiDAR (`sensors.g1.lidar`) | `up_m` | 0 m vertical offset |
| Panda third-person camera (`sensors.panda.agentview`) | `pos`, `quat`, `fovy` | Desk-facing pose in the Panda base frame, 46° vertical field of view |
| Panda wrist camera (`sensors.panda.wrist`) | `pos`, `quat`, `fovy` | Pose in the hand frame, 75° vertical field of view |

Camera quaternions use `(w, x, y, z)` order. See `robot.yaml` for the complete default poses.

#### Adding Dependencies

| Dependency | Where to declare it | How to apply it from the repository root |
| --- | --- | --- |
| Python | [`src/custom/requirements.txt`](src/custom/requirements.txt) | `HAIC_ENV=haic_team bash src/setup/install_conda_env.sh` |
| apt or ROS 2 | [`src/custom/ros_packages.txt`](src/custom/ros_packages.txt) | `bash src/setup/install_ros_deps.sh` |
| Team ROS 2 package | `src/custom/<package>/package.xml` | Run the setup scripts, then build with `colcon build --symlink-install`. |

Keep runtime assets with the team code. Resolve paths relative to the module that uses them, for example `Path(__file__).resolve().parent / "maps" / "map.yaml"`.

#### Walking Policy and Speed Limits

The `walking` section of [`custom/robot.yaml`](src/custom/robot.yaml) is read at startup. `main.py` passes the settings to the simulator as `--policy` and `--max-vel`.

| Setting | Default | Purpose |
| --- | --- | --- |
| `walking.policy` | `null` | Use the [provided 29-DoF walking policy](src/environment/robots/control/g1/walking/g1_29dof_velocity.onnx). To select your own ONNX policy, give its path relative to `src/custom/`. |
| `walking.max_vel.vx` | `0.6` m/s | Forward velocity limit for `/cmd_vel`. |
| `walking.max_vel.vy` | `0.4` m/s | Lateral velocity limit for `/cmd_vel`. |
| `walking.max_vel.wz` | `0.7` rad/s | Yaw-rate limit for `/cmd_vel`. |

A replacement must match the [29-DoF policy interface](src/ros2_bridge/tools/g1_walk_policy_29dof.py). Its observations include base angular velocity, gravity direction, commanded velocity, gait phase, joint position offsets, joint velocities, and the previous action. The output contains targets for 29 joints. Practice with `--sim-only` and [keyboard teleoperation](src/environment/robots/control/g1/teleop_wasd.py) when checking a policy or speed setting.

#### Additional Policy Files

List additional policy files or directories under `policies` in `robot.yaml` using paths relative to `src/custom/`.

```yaml
policies:
  my_action: models/my_action.onnx
```

`main.py` checks that the configured paths exist. Mission code receives resolved `Path` objects, such as `self.policies["my_action"]`, and loads its own policy. Send G1 joint targets through `/g1/joint_command` when the policy controls the joints directly.
