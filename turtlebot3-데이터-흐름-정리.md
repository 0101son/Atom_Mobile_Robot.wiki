# Enums
```h
enum MortorLocation{
  LEFT = 0,
  RIGHT, // = 1
  MOTOR_NUM_MAX // = 2
};

enum VelocityType{
  LINEAR = 0,
  ANGULAR, // = 1
  TYPE_NUM_MAX // = 2
};
```
Enum의 첫 번째 상수 LEFT에는 0이 할당되고, 그 다음 상수는 이전 값에 1을 더한 값을 갖습니다. 따라서 RIGHT는 1, MOTOR_NUM_MAX는 2가 됩니다.
MortorLocation은 모터의 위치(왼쪽/오른쪽)을 나타내는 열거형 변수로, 이 시스템은 총 두개의 모터를 가지고 있습니다.

```c++
static float goal_velocity_from_rc100[MortorLocation::MOTOR_NUM_MAX] = {0.0, 0.0};
```
컨트롤러를 사용한 주행에 사용되는 goal(reference) 속도 및 조향각을 저장하는 배열입니다.
그 외의 goal_velocity_from_cmd, goal_velocity_from_button은 디버그용 입니다.
(이후로 goal_velocity_from_rc100를 goal_velocity 라고 부르겠습니다)

# Turtlebot3Controller::getRCdata
요약: 시스템 조종을 위해 컨트롤러에서 값을 받아와 처리한 뒤, *get_cmd_vel (즉, goal_velocity)에 저장합니다.

![d_9h1XPMdH](https://github.com/0101son/Atom_Mobile_Robot/assets/46102205/201be79f-c0f1-4d1c-a378-9333a950574e)


### rc100_

![rc-100_01](https://github.com/0101son/Atom_Mobile_Robot/assets/46102205/6eb742aa-46cd-4a94-82f2-a06effa3a9df)

[RC-100A 컨트롤러와 수신기]
- RC-100A 컨트롤러의 수신기 모듈을 위한 클래스인 RC100의 인스턴스 입니다.
- .readData(): 수신기 입력을 uint16_t로 받아 옵니다. RC100 컨트롤러의 입력은 모두 버튼(1/0)으로, uint16_t의 각 비트에 저장됩니다.

### getRCdata(float *get_cmd_vel)
이 메서드를 실행시키면 rc100_.readData()로 값을 uint16_t형식의 데이터를 받아옵니다.
알고자 하는 버튼에 해당하는 인덱스 비트로부터 버튼값을 가져와 처리합니다.
각 버튼의 인덱스를 정리하면 다음과 같습니다:

| 버튼        | 인덱스 값 (uint16_t) |
|------------|------------------|
| RC100_BTN_U | 1                |
| RC100_BTN_D | 2                |
| RC100_BTN_L | 4                |
| RC100_BTN_R | 8                |
| ...        | ...              |
| RC100_BTN_5 | 256              |
| RC100_BTN_6 | 512              |

버튼 입력을 처리하여 reference값를 얻은 후, 파라미터로 입력받은 float 배열 포인터인 get_cmd_vel에 다음과 같은 순서로 저장합니다.
```C++
lin_x = constrain(lin_x, min_lin_vel_, max_lin_vel_);
ang_z = constrain(ang_z, min_ang_vel_, max_ang_vel_);

get_cmd_vel[0] = lin_x; // 직선(linear x) 속도
get_cmd_vel[1] = ang_z; // 조향(angular z) 각도
```
여기서 lin_x와 ang_z는 버튼의 입력 여부, 입력 시간을 통해 계산한 값입니다.
이때 계산 결과가 reference 범위를 넘지 않도록 constrain() 함수를 사용하여 제한합니다.

# ControlItemVariables
`ControlItemVariables` 구조체는 로봇의 다양한 제어 및 상태 정보를 저장하는 데 사용됩니다. 제어 reference(목표값)와 feedback(피드백, 실제 상태)과 관련된 구성 요소를 분석해보겠습니다.

1. **제어 Reference (목표값)**:
   - `cmd_vel_linear[3]`: 선형 속도 명령값을 저장합니다. 이 배열은 로봇의 x, y, z 축에 대한 선형 속도 명령을 포함합니다. 일반적으로 x축 선형 속도(`cmd_vel_linear[0]`)만 사용됩니다.
   - `cmd_vel_angular[3]`: 각속도 명령값을 저장합니다. 이 배열은 로봇의 x, y, z 축에 대한 각속도 명령을 포함합니다. 일반적으로 z축 각속도(`cmd_vel_angular[2]`)만 사용됩니다.
   - `joint_goal_position`: 조인트의 목표 위치를 저장합니다. 조인트별로 목표 위치값을 포함합니다.
   - `joint_goal_current`: 조인트의 목표 전류(토크 제어시 사용)를 저장합니다. 조인트별로 목표 전류값을 포함합니다.

2. **Feedback (피드백, 실제 상태)**:
   - `present_position[MortorLocation::MOTOR_NUM_MAX]`: 모터의 현재 위치를 저장합니다. 이 배열은 로봇의 각 모터(왼쪽, 오른쪽)의 현재 위치를 포함합니다.
   - `present_velocity[MortorLocation::MOTOR_NUM_MAX]`: 모터의 현재 속도를 저장합니다. 이 배열은 로봇의 각 모터(왼쪽, 오른쪽)의 현재 속도를 포함합니다.
   - `present_current[MortorLocation::MOTOR_NUM_MAX]`: 모터의 현재 전류를 저장합니다. 이 배열은 로봇의 각 모터(왼쪽, 오른쪽)의 현재 전류를 포함합니다.
   - `joint_present_position`: 조인트의 현재 위치를 저장합니다. 조인트별로 현재 위치값을 포함합니다.
   - `joint_present_velocity`: 조인트의 현재 속도를 저장합니다. 조인트별로 현재 속도값을 포함합니다.
   - `joint_present_current`: 조인트의 현재 전류를 저장합니다. 조인트별로 현재 전류값을 포함합니다.

이 구조체는 로봇의 목표 상태(제어 reference)와 실제 상태(feedback)를 모두 포함하고 있어, 로봇의 제어 시스템에서 중요한 역할을 합니다. 제어 시스템은 이 정보를 사용하여 로봇의 움직임을 계획하고, 명령을 내리며, 실제 성능을 모니터링하고, 필요한 경우 시스템을 조정할 수 있습니다.