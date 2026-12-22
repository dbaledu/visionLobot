



- [Orbbec 3D 카메라](https://www.orbbec.com/kr/home/?utm_source=chatgpt.com)
- 색상 정보뿐 아니라 **픽셀별 거리(Depth) **정보도 획득 가능
- **Orbbec(오르벡, 오브벡)**은 중국의 3D 비전 및 AI 카메라 전문 기업
- Astra : ==구조광 기반 3D 깊이 카메라


**핵심 차이점**

- 일반 RGB 카메라: 물체의 색상과 형태를 촬영
- Orbbec 3D 카메라: 색상 정보뿐 아니라 픽셀별 거리(Depth) 정보도 획득 가능


#### 구성요소

![[1109_03.png]]

주요 구성 요소는 다음과 같습니다.

| 구성 요소            | 역할                    |               |       |
| ---------------- | --------------------- | ------------- | ----- |
| **RGB Camera**   | 일반 **컬러** 영상 촬영       |               | 칼라    |
| **IR Projector** | **적외선 패턴**을 물체에 투사    | Infrared(적외선) | IR 패턴 |
| **IR Camera**    | 물체에 반사된 적외선 **패턴 촬영** |               | IR 수신 |
| Depth Processor  | 거리(Depth) 계산          |               |       |
| USB Interface    | PC 또는 Jetson으로 데이터 전송 |               |       |
| Microphone       | 마이크 2개 내장. 음성 명령 수집   |               |       |


#### 자율주행 로봇에서의 활용

현재 공부하고 있는 Jetson Nano 및 AMR/AGV 분야와도 관련이 깊습니다.

| 활용 분야  | 역할                    |
| ------ | --------------------- |
| 거리 측정  | 카메라와 장애물 사이의 거리 계산    |
| 장애물 감지 | 사람, 물체, 벽 등의 3D 위치 파악 |
| SLAM   | 주변 환경의 3D 정보 수집       |
| 로봇 주행  | 장애물 회피 및 경로 계획        |
| 객체 인식  | RGB 영상과 Depth 정보 결합   |

#### **구조광(Structured Light)**

알려진 패턴의 빛을 물체에 투사하고, 그 패턴이 표면에서 어떻게 변형되는지를 카메라로 관찰해 3D 형상을 복원하는 기술

**기본원리**

평평한 벽에 줄무늬 패턴을 쏘면 줄무늬가 직선으로 보이지만, 굴곡이 있는 물체에 쏘면 줄무늬가 휘어져 보입니다. 이 **변형된 정도**를 분석하면 각 지점의 깊이(거리)를 계산할 수 있습니다.

- 프로젝터(광원)와 카메라 사이의 거리(baseline)를 알고 있고
- 프로젝터가 쏜 패턴의 특정 점이 카메라 영상의 어느 위치에 나타나는지 찾으면
- 두 시선이 만나는 각도로부터 그 점의 3D 좌표를 구할 수 있습니다.


**IR 프로젝터**


**IR 카메라**
- 적외선 센서가 촬영한 흑백 영상
- RGB 카메라는 조명과 색상에 영향을 많이 받지만, IR 영상은 적외선 반사 특성을 이용하므로 다른 방식의 영상 분석이 가능
	- OpenCV로 밝기, 윤곽선, 특징점 분석
	- 사람의 실루엣이나 움직임 감지
- IR Projector

**Depth를 측정하는 원리**

1. IR Projector: 적외선 패턴(점 형태의 스페클 패턴)을 물체에 투사합니다.
2. IR Camera: 물체에 반사된 적외선 패턴을 촬영합니다.
3. Depth Processor(ASIC): 기준 패턴과 촬영된 패턴을 비교합니다.
4. Depth 계산: 삼각측량 원리를 이용해 각 픽셀의 거리를 계산합니다.


IR Projector + IR Camera + Depth Processor


## Astra 카메라 연결과 속성 제어
 

#### 카메라 연결




#### 파이프라인
- 이벤트 핸들러 방식
- polling 방식


![[openni2_flowchart_merged.png]]



### **2. 단계별 파이프라인 상세 설명**

|단계|파이프라인 작업|코드 예시 (`OpenNI2`)|역할 및 주의점|
|---|---|---|---|
|**① 초기화**|드라이버 및 C 코어 라이브러리 로드|`openni2.initialize(OPENNI_PATH)`|센서 드라이버(`OpenNI2/Drivers`) 인식|
|**② 디바이스 오픈**|물리적 카메라와 통신 채널 열기|`device = openni2.Device.open_any()`|USB 포트에 연결된 Astra 카메라 오픈|
|**③ 스트림 생성**|특정 센서(Color, Depth, IR) 스트림 객체 생성|`color_stream = device.create_color_stream()`|컬러 센서 또는 깊이 센서 전용 채널 확보|
|**④ 모드 설정 & 시작**|해상도, FPS, 픽셀 포맷 세팅 후 전송 시작|`color_stream.set_video_mode(...)`  <br>`color_stream.start()`|카메라 하드웨어에 비디오 전송 트리거|
|**⑤ 프레임 수신**|스트림으로부터 이미지 프레임 캡처|**폴링**: `wait_for_any_stream()` + `read_frame()`  <br>**이벤트**: `on_new_frame(stream)`|데이터 도착 감지 및 원시 버퍼 수신|
|**⑥ 데이터 변환 및 처리**|C 버퍼 → 파이썬 데이터/영상 처리|`buffer = frame.get_buffer_as_triplet()` 또는  <br>`np.frombuffer()` → `cv2.imshow()`|OpenCV/NumPy 연동 및 비전 알고리즘 적용|
|**⑦ 리소스 정리**|역순으로 안전하게 해제|`stream.stop()` → `stream.close()` →  <br>`device.close()` → `openni2.unload()`|메모리 누수 및 USB 장치 락(Lock) 방지|



**파이프라인** (polling 방식)

```
 openni2.initialize()    
        OpenNI2 라이브러리 초기화
    ↓
 device.has_sensor(c_api.OniSensorType.ONI_SENSOR_DEPTH)
        센서 확인: Depth 센서 지원 여부 확인
    ↓
 depth_stream = device.create_depth_stream()
        스트림 생성: Depth 데이터를 받을 통로 생성 
    ↓
 depth_stream.start()
        스트림 시작: 카메라의 Depth 데이터 수집 시작
    ↓
 frame = stream.read_frame()
        프레임 수신(읽기): 하나의 Depth 프레임 가져오기
    ↓
 frame.get_buffer_as_uint16()
         픽셀 데이터 추출: 픽셀별 거리값 추출(uint16)
    ↓
 depth_stream.stop()     : 스트림 중지. 데이터 수집 중단(비활성화). 다시 start() 가능
 depth_stream.close()    : 스트림 자원 해제(스트림 객체 종료). 다시 재생성 필요. 버퍼, 네이티브 메모리 등 모두 관련 자원 해제
         스트림 및 리스너 해제 : 메모리 누수(Memory Leak) 방지
    ↓
 device.close()
 openni2.unload()
         장치 및 SDK 종료
```


![[openni03.png]]


```
 USB 연결
        전원 공급 및 USB 장치 인식(VID/PID)
     ↓
 openni2.initialize()                     
        OpenNI2 라이브러리 초기화   
     ↓
 device = openni2.Device.open_any()                           장치 연결
 print(device.get_device_info())                              장치 정보.속성 확인
 device.has_sensor(c_api.OniSensorType.ONI_SENSOR_DEPTH)      센서 확인
        센서 확인: Depth 센서 지원 여부 확인
    ↓
 depth_stream = device.create_depth_stream()                  스트림 생성          
        스트림 생성: Depth 데이터를 받을 통로 생성 
    ↓
 depth_stream.start()                                          스트림 시작
        스트림 시작: 카메라의 Depth 데이터 수집 시작
        센서 활성화 및 프레임 데이터 전송 시작
    ↓
 frame = stream.read_frame()                                   프레임 수신
        프레임 수신(읽기): 하나의 Depth 프레임 가져오기
        read_frame() 또는 Callback으로 프레임 획득
    ↓
 frame.get_buffer_as_uint16()
         픽셀 데이터 추출: 픽셀별 거리값 추출(uint16)
    ↓
 depth_stream.unregister_new_frame_listener(on_new_frame)
 depth_stream.stop()
 depth_stream.close()
         스트림 및 리스너 해제 
    ↓
 device.close()
 openni2.unload()
         장치 및 SDK 종료
         
```




#### Gain, Exposure 속성 제어

다만 Orbbec 공식 문서의 최신 모델 기준 범위는 다음과 같이 모델별로 다릅니다.

|모델|IR Gain|IR Exposure|
|---|---|---|
|Gemini 335/336|16~248|1~165,000 μs|
|Gemini 335L/336L|16~248|1~199,000 μs|
|Gemini 2|0~248|0~199,000 μs|

1. IR / Depth 센서 (OpenNI2 프로퍼티 기반)

구형 Astra의 IR 및 깊이 센서는 Orbbec 자체 ASIC과 OpenNI2 인터페이스를 통해 제어합니다. [[1](https://github.com/orbbec/ros_astra_camera), [2](https://www.orbbec.com/products/structured-light-camera/astra-series/)]

- **IR Exposure (노출 시간)**
    
    - **단위.** 마이크로초(μs)
    - **범위.** 약 **1 ~ 33,000 μs** (30fps 구동 기준 최대 약 33.3ms, 기기 펌웨어 및 프레임레이트 설정에 따라 최대 ~166,000 μs까지 허용되나 33ms 초과 시 FPS가 저하됩니다)
    - **주의사항.** ROS 드라이버(`set_ir_exposure`) 등에서 너무 큰 값을 입력하면 프레임 드랍이나 드라이버 멈춤 현상이 발생할 수 있으므로 먼저 `get_ir_exposure`로 기본값을 확인한 뒤 조절해야 합니다. [[1](https://www.orbbec.com/docs/g330-depth-from-hdr-imaging/), [2](https://forums.openmv.io/t/exposure-and-gain-control/1137), [3](https://github.com/orbbec/ros_astra_camera)]
    

- **IR Gain (게인)**
    - **단위.** 내부 레지스터 정수값 (16진수 또는 10진수)
    - **범위.** **8 ~ 96** (`0x0008` ~ `0x0060`)
    - **주의사항.** 구형 Astra 펌웨어에서는 기본값(보통 0x0008~0x0010 부근)에서 값을 올려도 특정 환경 외에는 화질이나 유효 깊이 거리에 큰 변화가 없거나 노이즈만 증가할 수 있습니다. [[1](https://3dclub.orbbec3d.com/t/gain-control-for-astra/245), [2](https://www.orbbec.com/docs/g330-depth-from-hdr-imaging/)]

