

# 보드별 특징 비교

| 보드               | CPU/플랫폼        | AI 가속        | 주요 목적    |
| ---------------- | -------------- | ------------ | -------- |
| Jetson Nano      | ARM Cortex-A57 | NVIDIA GPU   | AI 비전    |
| Raspberry Pi 5   | Cortex-A76     | 별도 가속기 추가 가능 | 범용 컴퓨팅   |
| Orange Pi 5 Plus | RK3588         | 6 TOPS NPU   | AI 비전    |
| Radxa ROCK 5B    | RK3588         | 6 TOPS NPU   | AI Edge  |
| Qualcomm RB5     | Kryo 585       | DSP/NPU/GPU  | 로봇 AI    |
| TI TDA4VM        | Cortex-A72     | 8 TOPS       | 자율주행 비전  |
| NXP i.MX 8M Plus | Cortex-A53     | 2.3 TOPS     | 산업용 AI   |
| STM32 Nucleo     | Cortex-M       | 모델별 상이       | 실시간 제어   |
| ESP32            | MCU            | 일부 모델 NPU 등  | 센서 및 IoT |



개발키트 - 잭슨나노 p3450
NVIDIA 모델 **P3450**은 **NVIDIA Jetson Nano Developer Kit (4GB 모델)**
- 무선 랜카드 연결 . 방열팬 연결
- 하드웨어 버전 + 리눅스 버전 맞춰야 함 <- 최신 버전을 사용할 수 있는 건 아님
- 우분투 18 사용.(22는 사용못함) -> - 잿팩 설치 -> - 라이브러리 설치
- 이미지 다운받아서 SD카드에 올림

### Jetson Nano P3450 보드 구성

![[jackson01.png]]

![[jackson02.png]]

![[Pasted image 20261221101758.png]]

![[jackson03.png]]

#### 보드 주요 구성 요소

|구성 요소|역할|자율주행 활용|
|---|---|---|
|CPU|ARM Cortex-A57 쿼드코어|Python, ROS 실행|
|GPU|128-core Maxwell GPU|OpenCV, CUDA, YOLO|
|RAM|4GB LPDDR4|영상 및 AI 모델 처리|
|microSD|운영체제 및 데이터 저장|Ubuntu, JetPack|
|CSI 카메라|MIPI 카메라 입력|전방 카메라|
|USB 3.0|외부 USB 장치 연결|USB 카메라|
|HDMI|모니터 출력|영상 및 결과 확인|
|Ethernet|유선 네트워크|ROS 통신, 원격 접속|
|40핀 헤더|GPIO 및 통신 인터페이스|센서, 모터 제어|
|Fan Header|냉각팬 제어|온도 관리|


#### 윈도우 개발환경 구축

```shell
# 파이썬 3.6 설치 확인
py -0p

# 설치안되어 있다면 3.6 버전 설치
py install 3.6


# 가상환경 생성
py -3.6 -m venv C:\work_vision\jetson_dev

:# 활성화
C:\work_vision\jetson_dev\Scripts\activate

# pip 업데이트
python -m pip install --upgrade "pip<22"

# 패키지 설치
pip install numpy==1.19.5
pip install torch==1.8.1+cu102 torchvision==0.9.1+cu102 -f https://download.pytorch.org/whl/torch_stable.html
pip install opencv-python==4.1.1.26
pip install Pillow

# 설치 확인
python --version
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
python -c "import cv2; print(cv2.__version__)"

# 가상환경 종료
deactivate

```


### python  버전별 기능

`multiprocessing.shared_memory`는 **Python 3.8부터 추가된 기능**입니다.


- 변경 전: `self._frame_seq = ctx.Value('Q', 0)`
- 변경 후: `self._frame_seq = ctx.Value(ctypes.c_uint64, 0)`


- **`COLORMAP_TURBO` 버전 호환 처리** (L767-L771)
    - `getattr(cv2, 'COLORMAP_TURBO', cv2.COLORMAP_JET)`로 변경해 OpenCV 4.1 이상에서는 `COLORMAP_TURBO`를, 미만 버전에서는 `COLORMAP_JET`을 사용하도록 했습니다.
- **`cv2.findContours` 반환값 호환 처리** (L790-L792)
    - OpenCV 3.x는 `(image, contours, hierarchy)` 3개, 4.x는 `(contours, hierarchy)` 2개를 반환하므로 `[-2]` 인덱싱으로 두 버전 모두에서 에러 없이 `contours`만 가져오도록 함께 보완했습니다.


-----------

## **Jetson Nano 개발 환경**


JetPack 에 설치된 라이브러리

- JetPack      4.6.1
- L4T          R32.7.1
- Python      3.6.9
- CUDA       10.2
- nvcc         10.2                                               NVIDIA (R) Cuda compiler driver
- PyTorch     1.8.0
- Torchvision 0.9.0
- NumPy      1.19.5
- OpenCV    4.1.1
- TensorRT   8.2.1.8

추가로 설치해야할 라이브러리
- OpenNI2 / Astra
- YOLO5


**JetPack**

- L4T(Linux for Tegra) 및 JetPack 기반 시스템의 버전 정보
- Jetson Nano의 운영체제와 NVIDIA BSP(Board Support Package) 버전을 확인


##### 실제 설치 상태 확인

확인 명령

```shell

# 0. JetPack 버전
cat /etc/nv_tegra_release   # dpkg -l | grep nvidia-jetpack

# 1. python
python3 --version

# 2. nvcc
nvcc --version

# 3. PyTorch
python3 -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"

# 4. torchvision
python3 -c "import torchvision; print(torchvision.__version__)"

# 5. numpy
python3 -c "import numpy; print(numpy.__version__)"

# 6. OpenCV
python3 -c "import cv2; print(cv2.__version__)"

# 7. TensorRT
python3 -c "import tensorrt as trt; print(trt.__version__)"

# 8. OpenNI2
python3 -c "import openni; print(openni.__file__)"

```

실행 결과
```shell

# 0. JetPack 버전
cat /etc/nv_tegra_release   # dpkg -l | grep nvidia-jetpack
R32 (release), REVISION: 7.1, GCID: 29818004, BOARD: t210ref, EABI: aarch64, DATE: Sat Feb 19 17:05:08 UTC 2022

# 1. python
$ python3 --version
Python 3.6.9

# 2. nvcc
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2021 NVIDIA Corporation
Built on Sun_Feb_28_22:34:44_PST_2021
Cuda compilation tools, release 10.2, V10.2.300
Build cuda_10.2_r440.TC440_70.29663091_0

# 3. PyTorch
$ python3 -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"

1.8.0
True

# 4. torchvision
$ python3 -c "import torchvision; print(torchvision.__version__)"
0.9.0

# 5. numpy
nvidia@nvidia:~$ python3 -c "import numpy; print(numpy.__version__)"
1.19.5

# 6. OpenCV
$ python3 -c "import cv2; print(cv2.__version__)"
4.1.1

# 7. TensorRT
$ python3 -c "import tensorrt as trt; print(trt.__version__)"
8.2.1.8


# 8. OpenNI2
$ python3 -c "import openni; print(openni.__file__)"
/home/nvidia/.local/lib/python3.6/site-packages/openni/__init__.py

```



```shell

# **Jetson에 NVIDIA JetPack 메타 패키지가 설치되어 있는지 확인**
$ dpkg -l | grep nvidia-jetpack

```


##### YOLO 설치

###### **가장 중요한 선택: YOLO 모델**

현재 환경에서 추천하는 구성은 다음과 같습니다.

| 모델          | Python 3.6 환경           | 권장  |
| ----------- | ----------------------- | --- |
| YOLOv5n     | 구형 소스 호환 구성 가능          | 추천  |
| YOLOv5s     | 구형 소스 호환 구성 가능          | 가능  |
| YOLOv7-tiny | 별도 의존성 및 호환성 조정 필요      | 검토  |
| YOLO11n-seg | 최신 환경 의존성 때문에 직접 실행 어려움 | 비추천 |

기존에 Windows에서 사용하던 `yolo11n-seg.pt`를 그대로 가져와 실행하는 것보다는 우선 YOLOv5n으로 GPU 추론을 검증하는 편이 좋습니다.

```shell
cd ~/astra

git clone --branch v6.1 \
https://github.com/ultralytics/yolov5.git yolov5

cd yolo5

# YOLOv5n 모델 다운로드
wget https://github.com/ultralytics/yolov5/releases/download/v6.1/yolov5n.pt

python3 -m pip install \
"PyYAML==5.3.1" \
"tqdm==4.64.0" \
"matplotlib==3.3.0" \
"pandas==1.1.4" \
"seaborn==0.11.0" \
"requests==2.23.0" \
"Pillow==8.4.0"
```

```shell
# pandas , request, yaml. tqdm, matplotlib, seaborn설치
C:\home\nvidia\jetson_dev\Scripts\python -m pip install pandas==1.1.5 requests==2.27.1 PyYAML==5.4.1 tqdm==4.62.3 matplotlib==3.3.4 seaborn==0.11.2

# 설치된 패키지 목록 확인
python3 -m pip list

```


yolo5에 필요한 패키지
```
# pip install -r requirements.txt

# Base ----------------------------------------
matplotlib>=3.2.2
numpy>=1.18.5
#opencv-python>=4.1.2
Pillow>=7.1.2
PyYAML>=5.3.1
requests>=2.23.0
scipy>=1.4.1
#torch>=1.7.0
#torchvision>=0.8.1
tqdm>=4.41.0

# Logging -------------------------------------
tensorboard>=2.4.1
# wandb

# Plotting ------------------------------------
pandas>=1.1.4
seaborn>=0.11.0

# Export --------------------------------------
# coremltools>=4.1  # CoreML export
# onnx>=1.9.0  # ONNX export
# onnx-simplifier>=0.3.6  # ONNX simplifier
# scikit-learn==0.19.2  # CoreML quantization
# tensorflow>=2.4.1  # TFLite export
# tensorflowjs>=3.9.0  # TF.js export

# Extras --------------------------------------
# albumentations>=1.0.3
# Cython  # for pycocotools https://github.com/cocodataset/cocoapi/issues/172
# pycocotools>=2.0  # COCO mAP
# roboflow
thop  # FLOPs computation
```

##### **GPU 추론 테스트**

`test_yolo.py`

실제 카메라 영상이 아닌 임의 텐서를 사용합니다. 우선 모델 로딩과 GPU 추론을 확인하는 용도
```python
import torch

print("PyTorch:", torch.__version__)
print("CUDA:", torch.cuda.is_available())

model = torch.hub.load(
    './',
    'custom',
    path='yolov5n.pt',
    source='local'
)

model.eval()
model.to('cuda')

print("YOLOv5n GPU loading success!")

# 임의 영상 입력
img = torch.rand(1, 3, 320, 320).cuda()

with torch.no_grad():
    output = model(img)

print("Inference success!")
print("Device:", output[0].device)
```


##### JetPack 버전 확인
```shell
$ cat /etc/nv_tegra_release
# R32 (release), REVISION: 7.1, GCID: 29818004, BOARD: t210ref, EABI: aarch64, DATE: Sat Feb 19 17:05:08 UTC 2022
```

R32.7.4이면 L4T 32.7.4이며, JetPack 4.6.4에 해당합니다.

|L4T 버전|JetPack 버전|
|---|---|
|R32.4.3|JetPack 4.3.1|
|R32.5.1|JetPack 4.5.1|
|R32.6.1|JetPack 4.6|
|R32.6.2|JetPack 4.6.1|
|R32.7.1|JetPack 4.6.2|
|R32.7.2|JetPack 4.6.3|
|R32.7.3|JetPack 4.6.3|
|R32.7.4|JetPack 4.6.4|


----------------


- Jetson은 ARM 기반 MCU가 아니라 Linux가 실행되는 ARM 기반 임베디드 컴퓨터이므로, 일반 PC와 마찬가지로 C 컴파일러를 설치하고 사용할 수 있습니다.
- Jetson 보드에서 C언어 개발을 한다면 **GCC(GNU Compiler)를 가장 먼저 사용하는 것을 추천합니다.**


### **Jetson에서 사용할 수 있는** C 컴파일러 종류

- **GCC(GNU compiler Collection)**
- Clang / LLVM
- NVCC(NVIDA CUDA Compiler)
- ARM64 Cross GCC

![[c01.png|622]]


#### 파이썬 버전별 차이

확인한 세 스크립트(`astra_yolo_event.py`, `astra_yolo_hybrid.py`, `astra_yolo_map_realtime.py`)는 **문법 자체는 Python 3.6.8과 3.11.9에서 모두 파싱됐습니다.** 다만 문법 검사만 통과했다고 실행까지 호환되는 것은 아닙니다.

| 구분                           | `astra 폴더`                                                                                               | `1109_ASTRA 폴더`                                                                                                                                |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `astra_yolo_event.py`        | `shared_memory`와 `dataclasses`를 선택적으로 불러오고, 없으면 `RawArray` 등으로 대체하는 코드가 있습니다. Python 3.6/3.7을 고려한 형태입니다. | `multiprocessing.shared_memory`와 `dataclasses`를 바로 import합니다. `shared_memory`는 Python 3.8부터 표준 라이브러리에 있으므로 **Python 3.6.9에서는 그대로 실행할 수 없습니다.** |
| `astra_yolo_hybrid.py`       | 일반 클래스를 사용합니다.                                                                                           | `dataclass`를 사용합니다. `dataclasses`는 Python 3.7부터 표준 라이브러리에 포함됩니다.                                                                               |
| YOLO 방식                      | YOLOv5 Hub와 `yolov5n.pt`를 사용합니다.                                                                         | `ultralytics.YOLO`와 `yolo11n-loco.pt`를 사용합니다. Python 버전뿐 아니라 PyTorch·Ultralytics 버전도 맞춰야 합니다.                                                  |
| `astra_yolo_map_realtime.py` | `ThreadingHTTPServer`가 없는 Python을 위한 대체 코드가 있습니다.                                                        | 같은 대체 코드가 있어 이 기능은 3.6도 고려한 것으로 보입니다.                                                                                                          |


#### yolo 실행하다가 에러

```
Downloading https://ultralytics.com/assets/Arial.ttf to /home/nvidia/.config/Ultralytics/Arial.ttf... YOLO 모델 로딩 실패: HTTP Error 308: Permanent Redirect
```

**원인** 
이 오류는 YOLO 모델 자체의 문제가 아니라 **Ultralytics가 실행에 필요한 Arial.ttf 폰트를 다운로드하는 과정에서 HTTP 308 리다이렉트 오류가 발생한 것**입니다

**해결책**
폰트 직접 설치
```shell
# 폰트 저장 폴더 생성
mkdir -p /home/nvidia/.config/Ultralytics

# wget으로 폰트 다운로드
wget -O /home/nvidia/.config/Ultralytics/Arial.ttf \
https://github.com/ultralytics/assets/releases/download/v0.0.0/Arial.ttf

# 다운로드 확인
ls -lh /home/nvidia/.config/Ultralytics/Arial.ttf
```


JetSON에서 실행결과

python3 astra/astra_yolo_map_realtime.py

```
[headless] FPS:1.7 | Front:2.99m (SAFE) | Obj:0 | A* TURN LEFT(-35)deg
[headless] FPS:2.5 | Front:2.66m (SAFE) | Obj:0 | A* TURN LEFT(-35)deg
[headless] FPS:2.8 | Front:2.66m (SAFE) | Obj:0 | A* TURN LEFT(-35)deg
Fusing layers...
[headless] FPS:1.8 | Front:2.62m (SAFE) | Obj:0 | A* TURN LEFT(-35)deg
[headless] FPS:2.3 | Front:2.64m (SAFE) | Obj:0 | A* TURN LEFT(-35)deg
Model Summary: 213 layers, 1867405 parameters, 0 gradients, 4.5 GFLOPs
Adding AutoShape...
pt load: (29.1초)
[headless] FPS:4.6 | Front:0.88m (CAUTION) | Obj:0 | A* TURN LEFT(-22)deg
[headless] FPS:3.9 | Front:0.89m (CAUTION) | Obj:0 | A* GO STRAIGHT(-6)deg
YOLO 모델 로딩 및 워밍업 완료! (30.9초)
[headless] FPS:1.1 | Front:2.46m (SAFE) | Obj:0 | A* GO STRAIGHT(+11)deg
[headless] FPS:1.0 | Front:1.35m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:1.2 | Front:1.36m (CAUTION) | Obj:0 | NO PATH (STOP)
[headless] FPS:0.9 | Front:1.34m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:1.1 | Front:1.35m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:0.9 | Front:1.35m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:1.0 | Front:1.37m (CAUTION) | Obj:0 | A* TURN RIGHT(+35)deg
[headless] FPS:1.0 | Front:1.37m (CAUTION) | Obj:0 | A* TURN RIGHT(+35)deg

```

CUDA 디바이스 사용으로 처리
```
nvidia@nvidia:~$ python3 astra/astra_yolo_map_realtime.py
BASE_DIR /home/nvidia/astra
YOLO 모델 /home/nvidia/astra/yolov5n.pt 로딩...
BASE_DIR /home/nvidia/astra
[AstraEventProc pid=15602 thread=MainThread] [카메라 프로세스] 시작 PID=15602
Warning: USB events thread - failed to set priority. This might cause loss of data...
YOLO 추론 장치: cuda:0
================================================================
Astra 2D 맵 A* 시작[모드:headless | 녹화:OFF]
 - 화면 출력 없고 로그(log)만 출력 : headless 모드
=================================================================
[headless] FPS:11.1 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:7.9 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:4.9 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:8.8 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:11.7 | Front:0.95m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:11.9 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:11.7 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:8.8 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:8.5 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:9.6 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:8.9 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:10.2 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:7.9 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:9.0 | Front:0.94m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:6.6 | Front:0.95m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:6.5 | Front:0.95m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
YOLOv5 🚀 2026-12-2 torch 1.8.0 CUDA:0 (NVIDIA Tegra X1, 3964.1015625MB)

[headless] FPS:0.1 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:12.1 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:11.2 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:13.2 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
Fusing layers...
[headless] FPS:14.7 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg
[headless] FPS:15.0 | Front:0.96m (CAUTION) | Obj:0 | A* GO STRAIGHT(+0)deg

```