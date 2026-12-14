
## PWM(Pulse Width Modulation)

`digitalWrite()`는 두 가지 상태를 압니다. 켜짐 또는 꺼짐입니다. LED를 희미하게 빛나게 하려면 보드가 초당 수백 번 핀을 켰다 끕니다. 눈은 깜박임을 따라가지 못하고 평균을 보게 됩니다. 핀이 전체 시간의 4분의 1 동안 켜져 있으면 4분의 1만큼 밝게 보입니다.

이 방법을 **PWM**, 즉 펄스 폭 변조라고 합니다. 핀이 켜져 있는 시간의 비율을 **듀티 사이클**이라고 합니다.

```cpp
analogWrite(9, 0);    // 항상 꺼짐
analogWrite(9, 64);   // 전체 시간의 4분의 1 동안 켜짐
analogWrite(9, 127);  // 전체 시간의 약 절반 동안 켜짐
analogWrite(9, 255);  // 항상 켜짐
```


**~로 표시된 PWM 핀**

일부 핀에서만 PWM을 사용할 수 있습니다. Mega2560 보드에서는 2~13, 44~46 핀이 해당하며, 보드에는 각 핀 옆에 `~`가 표시되어 있습니다.

다른 핀에서는 `analogWrite()`로 밝기를 낮출 수 없습니다. 대신 반올림합니다. 값이 128보다 작으면 핀이 꺼지고, 128 이상이면 완전히 켜집니다. 
따라서 밝기를 낮출 LED를 연결할 때는 `~`가 표시된 핀에 연결하세요. 켜고 끄기만 하면 되는 LED는 `digitalWrite()`를 사용해 아무 핀에나 연결할 수 있습니다.



- pulse: 파형   
- Duty Cycle(듀티비): ==**한 주기(2ms)** 중 **High** 인 시간의 **비율**==   ==🔴(2ms 고정인지?)==
	- 듀티 50% = 128
	- 듀티 100% = 256
- 모터속도제어 - 바퀴회전속도, LED  밝기
- Fast PWM
- OCR 값(0~256 8비트 사용)을 변경하여 제어
- **변조(Modulation)**는 ==정보를 실어 보내기 위해 신호의 성질(진폭·주파수·위상 등)을 규칙적으로 바꾸는 과정==

![[Pasted image 20261212122109.png|526]]

**타이머카운터**
- 8비트 : 0~255  카운터
- 16비트 : 0 ~ 65535 카운터

**OCR (비교값)
- Output Compare Register (출력 비교 레지스터)
- 레지스터 이름
- 파형 반전 시점
- Fast PWM: OCR을 170을 준다면 타이머가 1씩 증가되면서 0~170까지 high  255까지 Low  그다음에 오버플로우되면서 0부터 다시 시작.
- Pluse Connect PWM(timer 1~5) : 1씩 증가되다가 다시 1씩 감소


analogWrite
- 정격전압을 넣어줘야하기 때문에 안전을 위해서 2.5V 이런씩으로 직접 전압을 지정하지 않고 0~1023  디지털값으로 넣어줌



**멀티비터**

- 테스트기. 
- 5v   5v      ->  5V
- 듀티 50%   ->  2.5V       <- 일정시간의 값을 평균해서 보여줌


**오실로스코프**

- 파형 검사


analogWrite(128)
- 60헤르츠 이상은 눈으로 인식 못함.
- high low 가 깜빡이지만 인식 못함.


### 실습: LED 서서히 켜기

변수에 밝기를 저장할 수 있습니다. `loop()`가 실행될 때마다 그 값을 LED에 쓰고, 값을 조금 더한 다음 잠시 기다립니다. LED가 단계적으로 더 밝아집니다:

```cpp
int brightness = 0;

void loop() {
  analogWrite(9, brightness);
  brightness = brightness + 5;
  if (brightness > 255) {
    brightness = 0;
  }
  delay(30);
}
```


#### 실습: 서서히 켜고 끄기

다시 어두워지게 하려면 단계의 방향을 바꿔야 합니다. 단계를 `fadeAmount`라는 별도의 변수에 저장하세요. 음수를 더하면 밝기가 낮아집니다:

변수 앞에 마이너스 기호를 붙이면 부호가 바뀝니다. `-fadeAmount`는 5를 -5로, -5를 다시 5로 바꿉니다.

`if`는 양쪽 끝을 모두 확인합니다. 맨 위에서는 단계가 -5가 되어 LED가 어두워지고, 맨 아래에서는 다시 5가 되어 LED가 밝아집니다. LED는 밝은 상태에서 어두운 상태로 갑자기 바뀌지 않고 서서히 밝아졌다 어두워집니다.
```cpp
int brightness = 0;
int fadeAmount = 5;

void loop() {
  analogWrite(9, brightness);
  brightness = brightness + fadeAmount;
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  delay(30);
}
```


#### 실습: RGB LED 켜기

**RGB LED**는 하나의 케이스 안에 빨간색, 초록색, 파란색 LED가 각각 하나씩 들어 있는 장치입니다. 다리는 네 개로, 각 색상에 하나씩 있고 세 LED가 함께 사용하는 다리가 하나 있습니다.

**공통 캐소드** RGB LED에서는 공통 다리가 세 LED 모두의 마이너스 쪽이므로 GND에 연결합니다. 각 색상 다리는 각각 별도의 저항을 거쳐 각자의 핀에 연결합니다.  각 색상은 일반 LED처럼 작동합니다. 핀을 `HIGH`로 설정하면 켜지고 `LOW`로 설정하면 꺼집니다.

한 색상에서 다른 색상으로 바꾸려면 새 색상을 켜는 동시에 기존 색상을 꺼야 합니다. 둘 다 켜져 있으면 두 색상이 섞여 보입니다.

**소스**

```cpp
const int redPin = 11;
const int greenPin = 10;
const int bluePin = 9;

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

void loop() {
  // 노란색
  digitalWrite(redPin, HIGH);
  digitalWrite(greenPin, HIGH);
  digitalWrite(bluePin, LOW);
  delay(1000);

  // 그다음 청록색, 자홍색, 흰색
  digitalWrite(redPin, LOW);
  digitalWrite(greenPin, HIGH);
  digitalWrite(bluePin, HIGH);
  delay(1000);

  //자홍색
  digitalWrite(redPin, HIGH);
  digitalWrite(greenPin, LOW);
  digitalWrite(bluePin, HIGH);
  delay(1000);

  // 흰색
  digitalWrite(redPin, HIGH);
  digitalWrite(greenPin, HIGH);
  digitalWrite(bluePin, HIGH);
  delay(1000);
}
```


**중간색상**

핀 11, 10, 9에는 모두 `~`가 있으므로 RGB LED의 각 색상을 `analogWrite()`로 밝기를 조절할 수 있습니다. 각 채널의 값은 0부터 255까지이며, 세 가지 값을 섞으면 여덟 가지보다 훨씬 많은 색을 만들 수 있습니다:

- 주황색: 빨강 255, 초록 80, 파랑 0
- 보라색: 빨강 128, 초록 0, 파랑 255
- 부드러운 흰색: 세 값 모두 60


### 실습: 가변저항

**가변 저항(분압기)**

가변저항기는 다리가 세 개인 손잡이입니다. 바깥쪽 두 다리는 5V와 GND에 연결하고, 가운데 다리는 손잡이의 위치에 따라 달라지는 전압을 제공합니다. 한쪽 끝에서는 0V, 다른 쪽 끝에서는 5V, 가운데에서는 2.5V입니다.

![[Pasted image 20261212135945.png|197]]
- 가변저항의 양쪽 단자에는 극성 구분이 없습니다.
- 양쪽 단자를 바꾸면 회전 방향에 따른 저항 및 ADC 값의 변화 방향이 반대로 됩니다.
- 가변저항은 저항값을 조절하는 부품이고, 가운데 **와이퍼**에서 전압을 얻으면 전압 분배기로 사용할 수 있습니다.


**용어 정리**
- **노브(Knob):** 사람이 손으로 잡고 돌리는 **바깥쪽 손잡이(캡)**
- **와이퍼(Wiper):** 내부 저항 트랙 위를 움직이며 접점 위치를 바꾸는 **내부 부품(및 그와 연결된 가운데 핀)**


**회로도**
![[Pasted image 20261212141539.png|349]]
- 왼쪽을 GND 에 오른쪽 단자를 5V연결하면 시계방향으로 증가
- 반대로 단자를 연결하면 반시계방향으로 증가

**소스**
```c
void setup() {
  Serial.begin(9600);
}

void loop() {
  // A0를 읽고, 읽은 값을 출력한 다음, 100 ms 동안 기다립니다
  int value = analogRead(A0);
  Serial.println(value);

  float v = reading * 5.0 / 1023.0;   // 전압으로 변경
  delay(100);
}
```


**백분율로 매핑하기(map() 함수)**

0부터 1023까지의 측정값은 사람에게 직관적이지 않습니다. 0부터 100까지의 백분율이 더 이해하기 쉽습니다. `map()`은 숫자를 한 범위에서 다른 범위로 변환합니다

```cpp
map(value, fromLow, fromHigh, toLow, toHigh)
```

```cpp
int percent = map(reading, 0, 1023, 0, 100);
```

숫자 다섯 개를 입력받습니다. 값, 해당 범위의 최솟값과 최댓값, 새 범위의 최솟값과 최댓값입니다. 0은 0이 되고, 1023은 100이 되며, 범위의 4분의 1 지점에 있는 값은 새 범위에서도 4분의 1 지점에 놓입니다. 256은 25가 됩니다.

`map()`은 정수로 작동하며 소수 부분은 버립니다. 백분율을 구할 때는 괜찮습니다.


**값을 범위 안에 유지하기( constrain() 함수)**

때로는 범위의 일부만 계산에 포함해야 합니다. 예를 들어 노브가 움직이는 범위 중 가운데 부분인 200에서 800까지의 값만 중요하고, 이를 0에서 100퍼센트로 나타내야 한다고 해 봅시다.

```cpp
int percent = map(reading, 200, 800, 0, 100);
percent = constrain(percent, 0, 100);
```

이렇게 하면 200일 때 0, 800일 때 100이 되지만, ==`map()`은 범위의 양 끝에서 값을 제한하지 않습니다==. 값이 0이면 -33이 되고, 1023이면 137이 됩니다. 0보다 작거나 100보다 큰 백분율은 의미가 없습니다.

`constrain(x, low, high)`는 숫자를 범위 안에 유지합니다. `low`보다 작은 값은 `low`가 되고, `high`보다 큰 값은 `high`가 되며, 그 사이의 값은 그대로 유지됩니다.

**손잡이 임계값**

**임계값**은 범위에 그은 선입니다. 이 선보다 높으면 스케치가 한 가지 동작을 하고, 낮으면 다른 동작을 합니다.
이 선을 `const`에 저장하면 이름을 붙일 수 있고, 한 곳에서 값을 변경할 수 있습니다.
`else`가 중요합니다. 이것이 없으면 값이 선을 넘었을 때 LED가 켜지고 다시는 꺼지지 않습니다.

```cpp
const int threshold = 600;

if (reading > threshold) {
  digitalWrite(13, HIGH);
} else {
  digitalWrite(13, LOW);
}
```



#### 실습: 가변저항(B10k)으로 LED 밝기를 조절

**회로도**
![[Pasted image 20261212153213.png]]

**가변저항 한쪽은 전원, 다른 한쪽은 접지 → 가변저항 가운데(와이퍼) → 보호용 고정저항(약 220Ω~330Ω) → LED 애노드(+) → LED 캐소드(-) → 접지(GND)** 순으로 연결


#### 실습: 가변저항으로 LED 제어하면서 값을 출력

가변저항 가운데 핀을 아날로그 입력 핀(`A0` 등)에 연결해 값을 읽고, `PWM` 핀으로 LED 밝기를 제어

**회로도**
![[Pasted image 20261212152028.png]]

- **가변저항 연결:**
    - 양 끝 핀 → 아두이노 `5V`, `GND`
    - 가운데 핀(와이퍼) → 아두이노 `A0`
- **LED 연결:**
    - 아두이노 **`9`번 핀(`~` 표시가 있는 PWM 핀)** → **220Ω~330Ω 저항** → **LED 긴 다리(`+`)**
    - **LED 짧은 다리(`-`)** → 아두이노 `GND`

**소스**

```cpp
const int potPin = A0;  // 가변저항 연결 핀
const int ledPin = 9;   // LED 연결 핀 (PWM 지원 핀)

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // 1. 가변저항 값 읽기 (0 ~ 1023)
  int potValue = analogRead(potPin);
  
  // 2. LED 밝기 범위로 변환 (0 ~ 255)
  int brightness = map(potValue, 0, 1023, 0, 255);
  
  // 3. LED에 밝기 신호 출력
  analogWrite(ledPin, brightness);
  
  // 4. 시리얼 모니터에 값 출력
  Serial.print("가변저항 값: ");
  Serial.print(potValue);
  Serial.print("  |  LED 밝기(PWM): ");
  Serial.println(brightness);
  
  delay(100); // 0.1초 간격으로 갱신
}
```


#### 실습 와이퍼 임계값 지정해서 LED 켜기

실습파일: variable_resister_LED_threadhold

```cpp


const int potPin = A0;  // 가변저항 연결 핀
const int ledPin = 9;   // LED 연결 핀 (PWM 지원 핀)

const int threshold = 600;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // 1. 가변저항 값 읽기 (0 ~ 1023)
  int potValue = analogRead(potPin);
  
  // 2. 임계값을 넘으면 LED를 켜고, 임계값보다 낮으면 끕니다
  if (potValue > threshold) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
  
  // 3. 시리얼 모니터에 값 출력
  Serial.print("가변저항 값: ");
  Serial.println(potValue);
  
  delay(100); // 0.1초 간격으로 갱신
}
```



### 실습: CDS + PWM 

- CDS 1024 -> LED 255
- map 함수


#### PWM 과 타이머

TIMER0~TIMER5는 ATmega2560 칩 안에 있는 **6개의 하드웨어 타이머/카운터**입니다. PWM 파형은 CPU가 아니라 이 타이머가 만들고, 각 PWM 핀은 특정 타이머에 배선되어 있습니다.

타이머가 0부터 계속 숫자를 세다가, `analogWrite()`로 넣은 값과 비교해 핀을 HIGH/LOW로 바꾸는 방식입니다.

| 타이머    | 비트   | PWM 핀      | 기본 주파수  | 주로 함께 쓰는 기능                       | 라이브러리      | 시간단위   |
| ------ | ---- | ---------- | ------- | --------------------------------- | ---------- | ------ |
| TIMER0 | 8비트  | 4, 13      | 약 980Hz | `millis()`, `delay()`, `micros()` | 내장         | ms, us |
| TIMER1 | 16비트 | 11, 12     | 약 490Hz | Servo (13개 이상일 때)                 | TimerOne   | us     |
| TIMER2 | 8비트  | 9, 10      | 약 490Hz | `tone()`                          | MsTimer2   | ms     |
| TIMER3 | 16비트 | 2, 3, 5    | 약 490Hz | Servo (25개 이상일 때)                 | TimerThree | us     |
| TIMER4 | 16비트 | 6, 7, 8    | 약 490Hz | Servo (37개 이상일 때)                 | TimerFour  | us     |
| TIMER5 | 16비트 | 44, 45, 46 | 약 490Hz | Servo (가장 먼저 사용)                  | TimerFive  | us     |


### **타이머카운터인터럽트**

- 내부 인터럽트
- 오버플로우 발생할때
- 인터럽트 주기를 1ms 지정하면 1ms마다 이벤트 발생

**Mstimer2 라이브러리 설치**
- document: https://www.pjrc.com/teensy/td_libs_MsTimer2.html

**소스**
```C
#include <MsTimer2.h>
const int LED_PIN = 8;
volatile bool ledOn = false;

void blink() {
 ledOn = !ledOn;
 digitalWrite(LED_PIN, ledOn);
}

void setup() {
  pinMode(LED_PIN, OUTPUT);

  MsTimer2::set(500, blink); // 500ms period마다 blink 함수 호출
  MsTimer2::start();         // 타이머 시작
}

void loop() {
  delay(1);
}
```

- volatile

### 7세그먼트 4자리 숫자 모두 출력 ( 잔상효과)
- FND(Flexible Numeric Display)
- 60해르쯔보다 빠르게 출력하게 잔상으로 계속 유지됨
- 한바퀴 8ms  ( D0~D3 )
- 숫자 한자리  -> 8세그먼트 -> 70mA (9 X 8)
- 메가 최대 40mA 로 전류가 부족함.  --> 트랜지스터(2N3906)로 해결


**2N3906 트랜지스터**

- ==**작은 전기 신호로 더 큰 전류의 흐름을 조절해 신호를 증폭하거나 ON/OFF 스위치 역할을 하는 반도체 소자**==
- 버튼 대신에 사용해서 하이/로 값을 유지하는 스위치(전기적으로 버튼 대신 사용)
- PNP는 Emitter보다 Base 전압을 낮추면 ON 됩니다.
	- Base : LOW -> 켜짐           High -> 꺼짐

![[Pasted image 20261208142431.png]]

- **Emitter(E):** 전류가 흐르는 기준 단자
- **Base(B):** 트랜지스터의 ON/OFF 제어 단자
- **Collector(C):** 부하 전류가 흐르는 단자

     회로도
      E  - 5V
      B  - 10K옴 저항 - 보드 연결 
      C - FND 채널 연결


회로도
- 1kΩ:  ==**갈색 - 검은색 - 빨간색** 조합==(4밴드 기준)
- 330Ω ==**주황 - 주황 - 갈색**==(4밴드 기준, 오차 금색)


D0~D3:  FND 채널 선택


#### 실습 : 7세그먼트 4자리 숫자(생일) 출력

- ==채널에 high 신호  -> 세그먼트 출력 -> 채널에  low 신호  ->   데이터버스에서 읽어감==
- 소자까지 안붙게 결선할 것
- 



#### 실습: 7세그먼트 4자리 숫자(생일) 출력 - 타이머 인터럽트 사용

- Mstimer2 세팅 -> start
- ISR 함수 선언
- loop안에 delay(1)
- 인터럽트 발생시간은 1ms




#### 과제 : 타이머 카운트다운


그런데 Mega 2560에서 `attachInterrupt()`로 사용할 수 있는 외부 인터럽트 핀은 다음과 같습니다.

|인터럽트|Mega 2560 핀|
|---|---|
|INT0|2|
|INT1|3|
|INT2|21|
|INT3|20|
|INT4|19|
|INT5|18|


