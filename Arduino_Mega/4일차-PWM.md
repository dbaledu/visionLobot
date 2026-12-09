
## PWM(Pulse Width Modulation)

- pulse: 파형   
- Duty Cycle(듀티비): ==**한 주기(2ms)** 중 **High** 인 시간의 **비율**==   ==🔴(2ms 고정인지?)==
	- 듀티 50% = 128
	- 듀티 100% = 256
- 모터속도제어 - 바퀴회전속도, LED  밝기
- Fast PWM
- OCR 값(0~256 8비트 사용)을 변경하여 제어
- **변조(Modulation)**는 ==정보를 실어 보내기 위해 신호의 성질(진폭·주파수·위상 등)을 규칙적으로 바꾸는 과정==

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
- 


##### 실습 CDS + PWM 

- CDS 1024 -> LED 255
- map 함수



### **타이머카운터인터럽트**

- 내부 인터럽터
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


