
### 수업내용

- **==LCD 1602==** :   한 줄에 16개의 문자를 표시하고, 총 2줄을 표시할 수 있는 **문자형 LCD 모듈**입니다
- **==CdS==** : **조도 센서**. 빛의 밝기에 따라 저항값이 변하는 소자. **광저항(Photoresistor)**


### 실습파일

- lcd        :  hello  출력
- lcd_scroll : hello scroll
- lcd-ascii :  0 ~ z 까지 delay 지정해서 증가되면서 출력
- lcd_name_btn : btn 연결하여 클릭하면 코드 증가
- lcd_name_btn_isr : 버튼 처리를 인터럽트로 처리
- adc : 조도 센서 값 읽어서 lcd에 출력
- adc_led : 조도가 낮아지면 led 켜기


### 캐릭터 LCD(1602)

- 데이터버스 방식 사용
- 데이터시트
	- 5번 - High:읽기  Low:쓰기
- 10KΩ 가변저항 연결
- LiquidCrystal 라이브러리 사용 ( 0x01 명령을 152ms 동안 신호를 줘야할 것을 clear() 함수로 대체)
- 아스키코드:  D0~D7 까지 이용
- 한글 출력 방법은 찾아볼 것.
- 1번(V)   2번(현재저항값)   3번(GND)


**데이터버스**
- enable 펄스 신호가 들어가면 D0~D7까지 한꺼번에 전송
    '0'   - 코드 48   00110000 <- 8비트      
         001    00110000   -> 첫번째 자리
         010    00110000   -> 두번째 자리
         011    00110000   -> 세번째 자리
     

### LCD 핀구성

![[Pasted image 20261207161553.png]]

- 3번: LCD의 **VO 핀(Voltage for Contrast)**은 LCD 화면의 **문자와 배경 사이의 명암(대비)을 조절하는 핀**
- 15번 : A(Anode)   백라이트 LED 양극(+)
- 16번:  K(Cathode) 백라이트 LED 음극(-)

#### LiquidCrystal 라이브러리 설치

![[Pasted image 20261207103111.png]]

- API : https://docs.arduino.cc/libraries/liquidcrystal/#Usage/Examples
- example : https://docs.arduino.cc/learn/electronics/lcd-displays/#text-direction-example


### LCD 회로 구성

```arduino
The circuit:
 * LCD RS pin(4) to digital pin D22
 * LCD Enable pin(6) to digital pin 23
 * LCD D0(7)~D7(14) pin to digital pin 24 ~ 31
 * LCD R/W pin(5) to ground
 * 10K resistor(가변저항):   5V → 가변저항 → VO → LCD   : 가변저항값이 LCD로 입력
   * ends to +5V(2) and ground
   * wiper to LCD VO pin (3)  
 * A(15) -> 220 Ω -> 5V
 * K(16) --> ground      
```


### LCD에 "Hello" 문자 출력

```C
#include <LiquidCrystal.h>

//                RS E  D1 D2 D3 D4 D5 D6 D7 D8  
LiquidCrystal lcd(22,23,24,25,26,27,28,29,30,31);

void setup() {
  lcd.begin(16, 2);           //16칸 X 2줄
  lcd.print("hello, World!"); //1행에 출력
  lcd.setCursor(0, 1);        //0행 1열(두번째 쭐)
  lcd.print("Mega 2560");
}

void loop() {
  // put your main code here, to run repeatedly:
  delay(1);
}
```


```c
// 8bit로 제에     RS  E   D1  D2  D3  D4  D5  D6  D7  D8  
LiquidCrystal lcd(22, 23, 24, 25, 26, 27, 28, 29, 30, 31);


// 4bit로 제어
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
```


### 버튼 클릭해서 아스키 코드 증가

- 윗줄: 영문이름
- 아랫줄: 0~z 까지 HEX, char 출력
- 버튼 내부 풀업 사용하여 아스키코드 증가
- ISR 사용

##### 소스코드

```c
#include <LiquidCrystal.h>
/*
    숫자와 영문자 출력: 버튼 2개로 업다운 제어. 인터럽트방식
    by: KYM
    date : 2026/1207
*/

//                RS E  D1 D2 D3 D4 D5 D6 D7 D8  
LiquidCrystal lcd(22,23,24,25,26,27,28,29,30,31);
int BTN_PLUS_PIN = 2;
int BTN_MINUS_PIN = 3;
int code = '0';   
volatile bool plusPressed = false;
volatile bool minusPressed = false;


void onPressPlus(){
  plusPressed = true;
}

void onPressMinus(){
  minusPressed = true;

}

void setup() {
  Serial.begin(9600); 
  // pinMode 설정
  pinMode(BTN_PLUS_PIN, INPUT_PULLUP);
  pinMode(BTN_MINUS_PIN, INPUT_PULLUP);

  // name 출력
  lcd.begin(16, 2);           //16칸 X 2줄
  lcd.setCursor(0, 0);        //0행 1열(두번째 쭐)
  lcd.print("Kim yoomi");       
  lcd.setCursor(0, 1);        //0행 1열(두번째 쭐)
  lcd.print("Char: 0x");

  // plus btn 인터럽트 지정
  attachInterrupt(
      digitalPinToInterrupt(2),    // 이벤트 타겟( 인터럽트를 사용할 디지털 핀번호)
      onPressPlus,                 // 이벤트 핸들러(ISR) : 인터럽트 발생 시 실행할 함수
      CHANGE                       // 이벤트 타입: FALLING/ROW(LOW), RISING/CHANGE(HIGH) 
    );

  // minus btn 인터럽트
  attachInterrupt(
      digitalPinToInterrupt(3),    
      onPressMinus,                
      CHANGE                           
    );  
}

void charCheck(int num){    //숫자(48~57)  대문자(65~90)  소문자(97~122)
    code += num;
    if      (code == 58) code = 'A';     // '9' 다음이면 'A'로 이동
    else if (code == 64) code = '9';     // 'A' 이전이면 '9'로 이동
    else if (code == 91) code = 'a';     // 'Z' 다음이면 'a'
    else if (code == 96) code = 'Z';     // 'a' 다음이면 'Z'
    else if (code <= 47)  code = 'z';    // '0' 이전이면 'Z'
    else if (code >= 123)  code = '0';   // 'z' 이전이면 '0'

}

void charPrint(){
  lcd.setCursor(8, 1);        
  lcd.print(code, HEX);       // 16진수 : 41
  lcd.setCursor(11, 1);       
  lcd.write(code);            // 아스키코드의 글자
}



void loop() {

  // digit, char 출력
  charPrint();

  // plus 버튼 클릭되면
  if( plusPressed ) {
    delay(50);
    int plus_state = digitalRead(BTN_PLUS_PIN);
    if(plus_state == LOW) {
      charCheck(+1);
    }
    plusPressed = false;
  }

  // minus 버튼 클릭되면
  if( minusPressed ) {
    delay(50);
    int minus_state = digitalRead(BTN_MINUS_PIN);
    if(minus_state == LOW) {
      charCheck(-1);
    }
    minusPressed = false;
  }

  delay(1);
}
```


----


# ADC(Analog to Digital Converter)

- 아날로그 전압을 디지털 숫자로 변환하는 장치
- Mega 2560의 ADC는 10비트입니다. -> 입력 전압을 0~1023 범위의 숫자로 변환
- 아날로그 : 연속적인 값.   온도, 습도
- 디지털: 0/1
- 0~1023(10비트)   <==>   0~5V  매핑
	- 5V / 1024 = 약 4.9mV 마다 1씩 증가.

```c
void setup() {
    // 별도 설정 불필요
}

void loop() {
    int sensorValue = analogRead(A0);
    Serial.println(sensorValue);
}
```

`analogRead()`는 단순히 핀의 HIGH/LOW를 읽는 것이 아니라 ADC를 통해 입력 전압의 크기를 측정하는 함수입니다.
그래서 일반적인 아날로그 입력에서는 별도의 `pinMode()` 설정이 필요하지 않습니다.



**아날로그 입력**

디지털 핀은 `HIGH` 또는 `LOW`의 두 가지 값을 읽습니다. `A0`부터 `A15`까지 표시된 핀은 더 많은 일을 할 수 있습니다. 이 핀은 **아날로그** 입력이며 0~5V 사이의 전압을 측정합니다.
`analogRead(A0)`는 A0 핀을 측정하고 ==0(0볼트)부터 1023(5볼트)까지==의 정수를 반환합니다. 이는 1024단계이며, 각 단계는 약 **5밀리볼트**입니다. 

- Mega 2560의 A0~A15는 디지털 입출력으로도 사용할 수 있습니다.
- ==**아날로그 입력 핀은 기본적으로 입력 모드로 동작하도록 설계**되어 있어 **`pinMode()`가 필요하지 않습니다.**==
- `digitalRead()`로 HIGH 또는 LOW를 읽고 입력 핀의 전압을 디지털 논리 수준으로 판단
- analogRead()는 ==보드에 내장되어 있는 **ADC**==를 이용해 전압을 디지털 숫자로 변환



### CdS(Cadmium Sulfide) 조도 센서
- **CdS Cell** : 빛을 감지하는 핵심 재료인 황화카드뮴(Cadmium Sulfide)에서 따온 이름
- **LDR**(Light Dependent Resistor,)  조도 센서
- **Photoresistor(광저항)** 는 **빛(Photo-)** 과 **저항기(Resistor)** 가 합쳐진 단어
- **빛의 세기에 따라 저항값이 바뀌는 센서**. ->  어두우면 저항이 올라감 -> 전압 내려감
- 일종의 저항이라서 극성이 없음
- 10KΩ 연결:   CDS ->  ground -> 10K .  저항의 위치가 바뀌면 거꾸로 움직임?(확인해볼 것) 




### 회로 연결

**방법1**

- 밝아짐 → LDR 저항 감소 →  **A0 전압 증가**    
- 어두워지면  → LDR 저항 증가 →  **A0 전압 감소**   

```
5V
 |
[LDR]
 |
 +------ A0
 |
[10KΩ]
 |
GND
```

![[Pasted image 20261210135538.png|340]]



**방법2**

- 밝아짐 → LDR 저항 감소 →  **A0 전압 감소**      
- 어두워지면 → LDR 저항 증가 →  **A0 전압 증가**

```
5V
 |
[10KΩ]
 |
 +------ A0
 |
[LDR]
 |
GND
```



**전압분배법칙**

- 직렬로 연결된 여러 저항(또는 임피던스)에 전체 전압이 저항 크기에 비례하여 나뉘어 걸리는 원리
- $_k = V_{in} \times \frac{R_k}{R_{eq}} (R_{eq} = R_1 + R_2 + \dots + R_n$)

간단한 계산 예시

입력 전압 $V_{in} = 12\text{V}$, 직렬 저항 R₁ = 3Ω, R₂ = 9Ω일 때:

- 전체 저항: 3Ω + 9Ω = 12Ω
- R₁에 걸리는 전압: $12\text{V} \times \frac{3}{12} = 3\text{V}$
- R₂에 걸리는 전압: $12\text{V} \times \frac{9}{12} = 9\text{V}$

**LDR을 GND 쪽에 연결**  (어두워지면 입력값 증가)
```

    ┌━  저항  ━━┐           ←━        밝아지면 LDR 저항 감소 -> 아날로그 입력값 감소 
    GND - LDR - + - 10K 저항 - 5V   : 어두워지면 LDR 저항 증가 ->             증가
               A0

```

$V_{out}=5\times\frac{R_{LDR}}{10k+R_{LDR}}$


**LDR을 5V 쪽에 연결**   (어두워지면 입력값 감소)
```

     ━→        ┌━━━  저항  ━━━┐       밝아지면 LDR 저항 감소 -> 아날로그 입력값 커짐   
    5V - LDR - + - 10K 저항 - GND   : 어두워지면 LDR 저항 증가 ->             감소
               A0

```

$V_{out}=5\times\frac{10k}{R_{LDR}+10k}$


##### 소스코드

```c
#include <LiquidCrystal.h>

/*
    숫자와 영문자 출력: 버튼 2개로 업다운 제어. 인터럽트방식
    by: KYM
    date : 2026/1207
*/

//                RS E  D1 D2 D3 D4 D5 D6 D7 D8  
LiquidCrystal lcd(22,23,24,25,26,27,28,29,30,31);

const int BTN_PLUS_PIN = 2;
const int CDS_PIN = A0;

int code = '0';   
volatile bool plusPressed = false;


void onPressPlus(){
  plusPressed = true;
}


void setup() {
  Serial.begin(9600); 
  // pinMode 설정
  pinMode(BTN_PLUS_PIN, INPUT_PULLUP);    // 아날로그는 pinMode 설정할 필요 없음.  default로 INPUT으로 설정됨

  lcd.begin(16, 2);           //16칸 X 2줄
  lcd.setCursor(0, 0);        //0행 1열(두번째 쭐)
  lcd.print("CDS   : ");       
  lcd.setCursor(0, 1);        //0행 1열(두번째 쭐)
  lcd.print("volte : 2.99v");
}


void charPrint(int value, float volt){
  lcd.setCursor(8, 0);        
  lcd.print(value);           // 조도 값
  lcd.setCursor(8, 1);       
  lcd.print(volt);            // 전압
}

void loop() {
  //조도 센서 읽기
  int value = analogRead(CDS_PIN);   // 0~1023     
  // 전등밑에서 884  4.31 V가 출력됨. 손으로 가리면 전압 내려감  
  
  //float volt = value *5.0 / 1024;    // 전압 계산
  float volt =  map(value, 0, 1023, 0, 5);   // 전압 계산
    
  // 조도, 전압 출력
  charPrint(value, volt);

  delay(200);
}

```

```C
int sensorValue = analogRead(A0);
int mappedValue = map(sensorValue, 0, 1023, 48, 90);
Serial.println(mappedValue);
```

###  CDS 조도를 이용하여 LED 밝기 조절

##### 회로도

![[Pasted image 20261207152245.png]]

##### 소스코드

```C
const int RED_PIN = 8;
const int CDS_PIN = A0;

void setup() {
  Serial.begin(9600); 

  // pinMode 설정
  pinMode(RED_PIN, OUTPUT);
}


void loop() {

  //조도 센서 읽기
  int value = analogRead(CDS_PIN);   // 0~1023  raw data  
  // 기본으로 전등밑에서 884  4.31 V가 출력됨. 손으로 가리면 전압 내려감    
  Serial.println(value); 
  
  // 어두워지면 LED 켜기
  if(value < 150) {
    digitalWrite(RED_PIN, HIGH);           // 조도값을 밝기로 지정 
  } else {
    digitalWrite(RED_PIN, LOW);           // 조도값을 밝기로 지정 
  }

  delay(200);
}

```