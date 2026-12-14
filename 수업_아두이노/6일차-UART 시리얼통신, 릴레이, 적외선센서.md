
### 사용소자

- MAX7219 : LED 제어 드라이버
- 1088AS : 도트 매트릭스

### 통신방법

RS232
- 통신거리가 짧음.(5m? 이내)
- 

RS485
- 무전기(워키토키), 서브모터
- 장거리통신. 노이즈에 강함
- 선이 하나(TX, RX). UART는 선이 두 개


Mega 2560 데이터시트 227페이지 참조(확인)

### **UART 기반의 비동기 직렬 통신(Serial Communication)**

- UART (Universal Asynchronous Receiver-Transmitter)
- TTL (Transistor-Transistor Logic) : 
	- 그 데이터를 전기 신호(`0`과 `1`)로 보낼 때 몇 볼트(보통 0V와 3.3V/5V)를 쓸지 정하는 **전압 규격**의 이름. 
	- 신호의 `0(Low)`과 `1(High)`을 나타내는 전압 기준. 
	- 보통 **Low는 0V**, **High는 3.3V 또는 5V**를 씁니다

보드는 USB 케이블을 통해 컴퓨터로 텍스트를 보낼 수 있습니다.  **시리얼 모니터**에 보드가 보내는 내용이 표시됩니다.

baud rate : 초당 비트수  ex) 9600비트

```c
Serial.begin(9600);      // baud rate 맞추기 초당 9600비트 속도로 컴퓨터와 연결

//char 받아서 write, print로 출력
if( Serial.available() ) {   수신 버퍼에 저장된 데이터의 바이트 수
	char c = Serial.read();
	Serial.write(c);
}

// int로 받아서 write로 출력하면 문자 출력 print는 아스키코드 출력
    int c = Serial.read();       // 보드에서 1바이트 읽고(수신)
    Serial.write(c);
```

Serial 연결은 양방향으로 작동합니다. Serial 모니터의 입력란에 텍스트를 입력하고 **보내기**를 누르면 한 번에 한 문자씩 보드로 전송되며, 스케치가 읽을 때까지 **버퍼**에 저장됩니다.

**Serial.begin()**

![[Pasted image 20261210122547.png|697]]



**Serial 객체 메서드**

| 함수                   | 기능                | 반환값          |
| -------------------- | ----------------- | ------------ |
| `Serial.available()` | 수신 데이터 개수 확인      | 바이트 수        |
| `Serial.read()`      | 데이터 1바이트 읽기       | 읽은 데이터 또는 -1 |
| `Serial.peek()`      | 다음 데이터 확인 (읽지 않음) | 데이터 또는 -1    |
| `Serial.flush()`     | 송신 완료 대기          | 없음           |

### 실습1 : 한글자 명령

- 보드와 시리얼 통신해서 LED 제어하기
	- 지금까지는 delay, timer, 버튼, CDS, H 브릿지 등으로 제어했음
- 통신속도(baudrate) - 38400
- PC에서 데이터를 보내면
- 데이터를 MEGA에서 받아보고
- LED를 맞게 점멸 시키면 됩니다.    ( 0 : 끄기   1:켜기 )
- switch-case를 사용해서 MEGA 데이터 수신처리를 해주세요.

**소스코드**

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // 문자가 대기 중이면 읽습니다
  int value = Serial.read();
  // '1'은 LED를 켜고, '0'은 끕니다
  if(value == '1') {
    digitalWrite(ledPin, HIGH);
  } else if (value == '0') {
    digitalWrite(ledPin, LOW);
  }
}

```


#### 실습2: 단어 명령

명령 하나에 문자 하나를 사용하면 금방 부족해집니다. 단어가 더 명확합니다. `on`, `off`. 단어는 여러 문자로 이루어져 있으므로 한 번에 줄 전체를 읽으세요. 텍스트 한 덩어리는 **String**이며, **Serial.readStringUntil()**은 지정한 문자, 즉 줄 바꿈 문자를 만날 때까지 문자를 읽고 해당 문자는 버립니다.

텍스트는 큰따옴표로 묶고, `"on"`처럼 씁니다. 문자는 작은따옴표로 묶고, `'o'`처럼 씁니다.

여러 명령 중 하나를 선택하려면 `else if`로 조건 검사를 연결하세요. 보드는 순서대로 조건을 검사하고 참인 첫 번째 조건에 해당하는 코드만 실행합니다. 마지막 `else`는 나머지 모든 경우를 처리합니다.

```cpp
if (command == "on") {
  // ...
} else if (command == "off") {
  // ...
} else {
  Serial.println("Unknown command");
}
```


#### 실습3 : 250 정수값 입력

**`parseInt()`는 시간 제한이 지나면 중단되며, 시간 제한은 1초입니다.**

`250`을 입력하면 보드에 `'2'`, `'5'`, `'0'` 세 문자가 전송된 다음 줄바꿈이 전송됩니다. `Serial.parseInt()`는 숫자 문자를 읽어 250이라는 숫자로 변환하고, 숫자가 아닌 문자를 처음 만나는 지점에서 멈춥니다.

여기에는 한 가지 주의할 점이 있습니다. **숫자가 도착하지 않으면 `parseInt()`는 숫자가 도착할 때까지 최대 1초 동안 기다린 다음 0을 반환합니다**. 입력하는 숫자마다 이런 일이 발생합니다. 숫자를 끝낸 줄바꿈이 아직 남아 있으므로 `Serial.available()`은 다시 0보다 큰 값이 되고, `parseInt()`는 숫자를 찾지 못해 1초 동안 기다린 다음 0을 반환합니다.
숫자를 입력할 때마다 LED가 1초 동안 멈추는 것을 볼 수 있습니다. `parseInt()`가 기다리고 있는 것입니다.

1초 대기시간을 변경하려면 Serial.setTimeout(100);

```cpp
if (Serial.available() > 0) {
  int n = Serial.parseInt();
  if (n > 0) {
    wait = n;
  }
}
```

```cpp
const int ledPin = 2;

int wait = 500;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
  Serial.setTimeout(100);
}

void loop() {
  // 대기 중인 문자가 있으면 숫자를 읽어 wait에 저장한다(0보다 큰 경우)
  if (Serial.available() > 0) {
    int n = Serial.parseInt();
    if (n > 0) {
      wait = n;
    }
    Serial.println(wait);
  }
  digitalWrite(ledPin, HIGH);
  delay(wait);
  digitalWrite(ledPin, LOW);
  delay(wait);
}
```

#### 실습4: 명령에 따라 깜박이기

`3`을 입력하면 LED가 세 번 깜박인 다음 멈춰야 합니다

**소스**

```cpp
const int ledPin = 13;

int blinksLeft = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Serial 모니터에서 입력한 숫자로 blinksLeft를 설정한다
  if (Serial.available() > 0) {
    int n = Serial.parseInt();
    if (n > 0) {
      blinksLeft = n;
    }
  }
  // blinksLeft가 0보다 큰 동안 한 번 깜박이고 1을 뺀다
  if(blinksLeft >0){
    digitalWrite(ledPin, HIGH);
    delay(200);
    digitalWrite(ledPin, LOW);
    delay(200);
    blinksLeft = blinksLeft - 1;
  }
}

```




##### 개별실습

**오버플로우 테스트**

```C
int count = 0;


void setup() {
  Serial.begin(9600);
}

void loop() {
  count = count + 1000;
  Serial.println(count);
  delay(50);
}
```

```c
Serial.println(1.5, 3);   // 두 번째 숫자는 소수점 뒤에 표시할 자릿수
```
### 실습2

- 아두이노 보드에서 PC로 데이터 전송
- 100ms 마다 조도 값 읽기


---

# 릴레이, 적외선센서

- 빛의스펙트럼
	- X선 자외선  가시광선  적외선  초단파 라디오파
	- 투명한 LED (CL-1L5)- 적외선 LED(발광)
	- ST5811 - 포토트랜지스터(빛으로 동작하는 트랜지스터) (수광)
		- PNP 트랜지스터는 low 일때 동작하는데  ST5811은 NPN 트랜지스터로 HIGH 일때 동작


### 실습 적외선 LED와 포토레지스터

- 포토레지스터 값 읽기 - Serial로 출력


### 실습 적외선 LED와 포토레지스터에서 적외선이 들어오면 LED 끄기

- 포토레지스터가 1이면 LED 끄기


### 실습

- 토글 기능.  가렸다가 손을 땟을 때 LED 켜고 가렸다가 손을 때면 LED 끄기



### 실습

- LCD 에 카운터 횟수, LED 상태 출력
- 카운터가 홀수일때  켜기 / 짝수일때 크기



#### 레벨 시프트 
적외선 + 포토트랜지스터  :==> **==포토커플러 ==**  = obtoc 커플러?
- 포토 트랜지스터 36V 가능하므로  적외선 회로는 5V --> 포토레지스터는 다른 회로로 24V 전압을 사용
- 레벨시프트 ; 5V로 다른 전압을 제어할 수 있음
-  아두이노 보드는 보통 5V인데 산업현장은 24V 사용하고 있음.




