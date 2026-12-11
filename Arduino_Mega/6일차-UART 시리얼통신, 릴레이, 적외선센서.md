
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

baud rate : 초당 비트수

9600비트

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

## **Serial.available()과 Serial.read() 차이**

|함수|기능|반환값|
|---|---|---|
|`Serial.available()`|수신 데이터 개수 확인|바이트 수|
|`Serial.read()`|데이터 1바이트 읽기|읽은 데이터 또는 -1|
|`Serial.peek()`|다음 데이터 확인 (읽지 않음)|데이터 또는 -1|
|`Serial.flush()`|송신 완료 대기|없음|
![[Pasted image 20261210122547.png|697]]



### 실습1
- 보드와 시리얼 통신해서 LED 제어하기
	- 지금까지는 delay, timer, 버튼, CDS, H 브릿지 등으로 제어했음
- 통신속도(baudrate) - 38400
- PC에서 데이터를 보내면
- 데이터를 MEGA에서 받아보고
- LED를 맞게 점멸 시키면 됩니다.    ( 0 : 끄기   1:켜기 )
- switch-case를 사용해서 MEGA 데이터 수신처리를 해주세요.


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
### 실습1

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




