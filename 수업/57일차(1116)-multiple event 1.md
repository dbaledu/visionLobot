
## 수업목표
- 스레드 분리 및 동기화 (Producer-Consumer 구조)
- 

## 실습파일
-  as1116_1.py_event_thread_mutlple.py


### **주요 설계 특징**

1. **옵저버 패턴 (Observer / Listener Pattern)**:
    - OpenNI 스트림(`VideoStream`)에 콜백 메서드를 등록(`register_new_frame_listener`)하여 새 프레임이 준비될 때 비동기적으로 처리됩니다.
2. **스레드 분리 및 동기화 (Producer-Consumer 구조)**:
    - **생산자(Producer)**: OpenNI 백그라운드 콜백 스레드가 `on_new_*_frame()`을 실행하여 이미지 처리 및 공유 메모리 갱신.
    - **소비자(Consumer)**: 메인 스레드가 `get_image()`를 주기적으로 폴링하여 `cv2.imshow()`로 화면 출력.
    - **동기화**: `threading.Lock`을 통해 이미지 덮어쓰기 도중 읽기로 인한 메모리 깨짐(Tearing/Crash)을 완벽히 차단.
    - 


```
IR 센서 Gain(신호 증폭) 값 조회
IR Gain 값:8  0X8

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:16  0X10
raw mean=249.1, 8bit mean=61.9, saturated=6.13%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:24  0X18
raw mean=250.5, 8bit mean=62.2, saturated=6.14%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:32  0X20
raw mean=262.7, 8bit mean=65.3, saturated=6.20%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:40  0X28
raw mean=262.2, 8bit mean=65.2, saturated=6.19%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:48  0X30
raw mean=250.1, 8bit mean=62.1, saturated=6.12%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:56  0X38
raw mean=261.2, 8bit mean=64.9, saturated=6.17%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:64  0X40
raw mean=250.5, 8bit mean=62.2, saturated=6.12%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:72  0X48
raw mean=250.3, 8bit mean=62.2, saturated=6.12%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:80  0X50
raw mean=262.5, 8bit mean=65.2, saturated=6.24%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:88  0X58
raw mean=262.8, 8bit mean=65.3, saturated=6.21%

IR 센서 Gain(신호 증폭) 값 증가
IR Gain 값:96  0X60
raw mean=250.9, 8bit mean=62.3, saturated=6.15%
```