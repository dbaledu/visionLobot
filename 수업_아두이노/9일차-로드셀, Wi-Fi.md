

**HX711**은 로드셀(Load Cell)에서 측정한 무게를 디지털 데이터로 변환해 주는 24비트 ADC(Analog-to-Digital Converter) 모듈


로드셀(**HBTLS601**)                                   ===>  HX711 
(휴스턴브릿지) 스트레인 게이지
        무게-> 미세한 전압 변화             무게(신호) 증폭 -> 24비트 ADC 변환 
                                                    1,677만 단계



schematic, 아트워크



**HX711 데이터시트 확인할 것  -> 통신방법**

게인128 사용  클럭 128 사용  -> 24비트 읽고 마지막에 게인값 설정
SCK - digitalRead
DOUt - digitalWrite

라이브러리 사용하면 t1~t4 타이밍을 몰라도 됨.
	- HX711 라이브러리 설치  : https://github.com/bogde/HX711


```cpp
#include <HX711.h>

const int DOUT_PIN = 4;
const int SCK_PIN = 5;

HX711 scale;

void setup() {
  Serial.begin(9600);
  scale.begin(DOUT_PIN, SCK_PIN);   // 채널 A, 게인 128

}

void loop() {
  long raw = scale.read();    // 24비트 로우데이터 1개
  Serial.print("raw:");
  Serial.println(raw);
  delay(100);
}
```

초기값 마이너스(50000) 정도로 시작함. 다를 수 있음. 책 올리면 90000 정도 나옴
누르면 증가. 위로 당기면 감소 

**캘리브레이션(Calibration, 보정)**
센서나 측정 장치가 측정하는 값이 실제 값과 얼마나 차이가 나는지 확인하고, 정확한 값을 측정하도록 조정하는 과정

초기값도 튀기 때문에 평균값 필터와 중간값 필터를 사용해서 선정

```
1) 아무것도 올리지 마세요 - 영점 측정 중...
offset = -7012
2) 1kg 분동을 올리고 엔터를 누르세요
3) 아무것도 올리지 마세요 - 영점 측정 중...
offset = -49030
4) 1kg 분동을 올리고 엔터를 누르세요
diff = 113009   scale = 113.01
```

EEPROM 에 캘리브레이션 한 scale값을 저장해두거나 프로그램 내부에 상수로 지정해 둘 수 있음




검교정 - 분동로우



#### 정확한 측정

```cpp

#include "HX711.h"

#define DT_PIN 3
#define SCK_PIN 2

HX711 scale;

// 기존에 캘리브레이션한 계수 입력
float calibrationFactor = 420.0;

const int SAMPLE_COUNT = 10;

float getFilteredWeight() {

  float values[SAMPLE_COUNT];

  // 10회 측정
  for (int i = 0; i < SAMPLE_COUNT; i++) {
    values[i] = scale.get_units(1);
  }

  // 오름차순 정렬
  for (int i = 0; i < SAMPLE_COUNT - 1; i++) {
    for (int j = i + 1; j < SAMPLE_COUNT; j++) {

      if (values[i] > values[j]) {
        float temp = values[i];
        values[i] = values[j];
        values[j] = temp;
      }
    }
  }

  // 최댓값과 최솟값 제외
  float sum = 0;

  for (int i = 1; i < SAMPLE_COUNT - 1; i++) {
    sum += values[i];
  }

  return sum / (SAMPLE_COUNT - 2);
}

void setup() {
  Serial.begin(9600);

  scale.begin(DT_PIN, SCK_PIN);

  scale.set_scale(calibrationFactor);

  // 영점 조정
  scale.tare();

  Serial.println("Weight Measurement Start");
}

void loop() {

  if (scale.is_ready()) {

    float weight = getFilteredWeight();

    Serial.print("Weight: ");
    Serial.print(weight, 2);
    Serial.println(" g");

  } else {
    Serial.println("HX711 Not Ready");
  }

  delay(300);
}

```



## 와이파이(ESP-01) 

- 3.3V  - 어댑터 필요
- 2.4 GB대 사용.  채널1, 6, 11 나눠서 사용
- softAP - 공유기(IPTime) 역할  -> IP 할당해줌
- SSID : 와이파이 이름
- 115200 baud rate
- 333 포트로 TCP 열기



### 실습: 로드셀값을 와이파이로 받아보기

시리얼모니터 설정 : baud rate : 115200 , both NL & CL

와이파이 모드 설정: AT+CWMODE=2
와이파이 이름 변경: AT+CWSAP="ESP-1307","12345678",6,3      //이름,PW,채널, 암호화방식   패스워드길이 4글자는 짧아서 안됨
와이파이 IP 확인:  AT+CIFSR     -->   +DIST_STA_IP:"80:e4:ba:ad:16:82","192.168.4.2"

PC에서 와이파이 검색하고 연결 패스워드 입력
--> 네트워크는 연결되었으나 인터넷은 안됨



![[Pasted image 20261215151955.png]]


### 실습: 소켓통신 조사

네트워크에 연결된 두 프로그램이 데이터를 주고받을 수 있도록 하는 프로그래밍 방식
TCP/UDP 포로토콜 모두 가능한데 보통 client-server 프로그램에 사용 
예시) 채팅서버, 게임서버 등..




프린터 연결    192.168.0.33
POC 기간  -> 방화벽 염. 외부 IP 2개 염. 경북 통해서 영이공이 들어올 수 있게 허용

## **ESP-01 프로그램 구조**

ESP-01에 Arduino IDE로 펌웨어를 업로드하고 다음 기능을 구현할 수 있습니다.

1. Wi-Fi 공유기에 접속
2. TCP 서버 실행
3. PC의 연결 대기
4. PC에서 문자열 수신
5. UART로 드라이브 보드에 명령 전달