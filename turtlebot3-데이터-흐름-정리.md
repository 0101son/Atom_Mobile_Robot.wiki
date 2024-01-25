# Turtlebot3Controller
시스템 조종을 위해 제일 먼저 컨트롤러에서 값을 받아옵니다.
> 요약:
```
graph LR
    A[Start] --> B{rc100_.available()}
    B -- No --> A
    B -- Yes --> C[rc100_.readData()]
    C --> D{Parse Received Data}
    D -->|RC100_BTN_U| E[Increase lin_x]
    D -->|RC100_BTN_D| F[Decrease lin_x]
    D -->|RC100_BTN_L| G[Increase ang_z]
    D -->|RC100_BTN_R| H[Decrease ang_z]
    D -->|RC100_BTN_6| I[Set lin_x to const_cmd_vel_ <br> Set ang_z to 0]
    D -->|RC100_BTN_5| J[Set lin_x to 0 <br> Set ang_z to 0]
    D -->|No Button Pressed| K[Keep lin_x and ang_z]
    E & F & G & H & I & J & K --> L[Constrain lin_x and ang_z]
    L --> M[Assign to get_cmd_vel]
    M --> N[End]


```
### rc100_
![rc-100a_product](https://github.com/0101son/Atom_Mobile_Robot/assets/46102205/b1af79a6-9d61-4b2c-8875-4e22d6272299)
[RC-100A 컨트롤러]
- RC-100A 컨트롤러의 수신기 모듈을 위한 클래스인 RC100의 인스턴스 입니다.
- .readData(): 수신기 입력을 uint16_t로 받아 옵니다. rc100 컨트롤러의 입력은 모두 버튼(1/0)으로, uint16_t의 각 비트에 저장됩니다.

### getRCdata(float *get_cmd_vel)
이 메서드를 실행시키면 rc100_.readData()로 값을 uint16_t형식의 데이터를 받아옵니다.
값의 각 비트로부터 버튼값을 parsing하여 저장합니다. 입력받은 float 배열 포인터인 get_cmd_vel에 다음과 같은 순서로 저장합니다.
```C++
lin_x = constrain(lin_x, min_lin_vel_, max_lin_vel_);
ang_z = constrain(ang_z, min_ang_vel_, max_ang_vel_);

get_cmd_vel[0] = lin_x; // 직선(linear x) 속도
get_cmd_vel[1] = ang_z; // 조향(angular z) 각도
```
여기서 lin_x와 ang_z는 버튼의 입력 여부, 입력 시간을 통해 계산한 값입니다.
이때 계산 결과가 reference 범위를 넘지 않도록 constrain() 함수를 사용하여 제한합니다.