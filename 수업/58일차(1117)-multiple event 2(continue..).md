

## 수업목표
- 스레드 분리 및 동기화 (Producer-Consumer 구조)
- 

## 실습파일
- as1116_1.py_event_thread_mutlple.py




### **2. 클래스 상세 명세**

#### **① `DepthStreamListener` (as1116_1.py_event_thread_mutlple.py#L75-L172)**

IR 카메라의 Depth 스트림에서 전달되는 원시 16비트 거리 데이터를 수신하고 가공하는 리스너 클래스입니다.

- **속성 (Attributes)**:
    - `- lock: threading.Lock`: 백그라운드 콜백 스레드와 메인 스레드 간의 공유 변수 동시 접근 방지를 위한 뮤텍스(Mutex).
    - `- latest_depth_img: Optional[numpy.ndarray]`: 처리 완료된 최신 8비트 컬러맵 Depth 이미지(BGR 3채널).
    - `- frame_count: int`: 수신된 Depth 프레임 누적 카운터.
- **메서드 (Operations)**:
    - `+ __init__()`: 인스턴스 초기화.
    - `+ on_new_depth_frame(stream: openni2.VideoStream) -> void`:
        - 새 Depth 프레임 도착 시 OpenNI 백그라운드 스레드에서 호출되는 콜백.
        - 16비트 raw 버퍼를 2D 배열로 변환 후 좌우 반전(Mirroring).
        - 해상도 단위 정규화(100µm →\rightarrow→ 1mm).
        - 화면 중앙점 거리 측정 및 0(노이즈/결측)일 경우 5×55 \times 55×5 ROI 중앙값(Median) 보정.
        - 0~4,000mm 거리를 `cv2.COLORMAP_JET` 컬러맵(무지개색)으로 시각화 및 십자선/거리 텍스트 오버레이.
        - `with self.lock:` 블록을 통해 스레드 안전하게 `latest_depth_img` 갱신.
    - `+ get_image() -> Optional[numpy.ndarray]`:
        - 메인 스레드에서 화면 렌더링을 위해 호출.
        - Race Condition을 방지하기 위해 `self.lock` 획득 후 `.copy()` 복사본을 반환.

---

#### **② `ColorStreamListener` (as1116_1.py_event_thread_mutlple.py#L175-L226)**

RGB 컬러 스트림에서 전달되는 원시 색상 데이터를 수신하고 가공하는 리스너 클래스입니다.

- **속성 (Attributes)**:
    - `- lock: threading.Lock`: 컬러 이미지 버퍼 동기화용 뮤텍스(Mutex).
    - `- latest_color_img: Optional[numpy.ndarray]`: 처리 완료된 최신 BGR 이미지.
    - `- frame_count: int`: 수신된 Color 프레임 누적 카운터.
- **메서드 (Operations)**:
    - `+ __init__()`: 인스턴스 초기화.
    - `+ on_new_color_frame(stream: openni2.VideoStream) -> void`:
        - 새 Color 프레임 도착 시 백그라운드 스레드에서 호출되는 콜백.
        - RGB888 형식 검증 후 triplet 버퍼를 3차원 (H,W,3)(H, W, 3)(H,W,3) 배열로 변환.
        - RGB →\rightarrow→ BGR 색상 공간 변환 및 좌우 반전.
        - 중앙 십자선 및 프레임 번호 텍스트 오버레이.
        - `with self.lock:` 블록 내에서 `latest_color_img` 갱신.
    - `+ get_image() -> Optional[numpy.ndarray]`:
        - 메인 스레드에서 호출하여 복사본(`.copy()`) 반환.

---

### **3. 주요 설계 특징**

1. **옵저버 패턴 (Observer / Listener Pattern)**:
    - OpenNI 스트림(`VideoStream`)에 콜백 메서드를 등록(`register_new_frame_listener`)하여 새 프레임이 준비될 때 비동기적으로 처리됩니다.
2. **스레드 분리 및 동기화 (Producer-Consumer 구조)**:
    - **생산자(Producer)**: OpenNI 백그라운드 콜백 스레드가 `on_new_*_frame()`을 실행하여 이미지 처리 및 공유 메모리 갱신.
    - **소비자(Consumer)**: 메인 스레드가 `get_image()`를 주기적으로 폴링하여 `cv2.imshow()`로 화면 출력.
    - **동기화**: `threading.Lock`을 통해 이미지 덮어쓰기 도중 읽기로 인한 메모리 깨짐(Tearing/Crash)을 완벽히 차단.



![[Pasted image 20261118091408.png]]

왼쪽 : RGB   오른쪽 : depth를 cv2.COLORMAP_JET으로 변환하여 출력

```
# -------------------------------------------------------------
#  픽셀 값 범위 (uint8)  매핑되는 색상                      depth
# -------------------------------------------------------------
#    0 (최솟값)        진한 파란색 (Dark blue)                0
#   64 부근            청록색 (Cyan)                      1000
#  128 (중간값)        초록색 ~ 노란색 (Green ~ Yellow)    2000
#  192 부근            주황색 (Orange)                    3000
#  255 (최댓값)        진한 빨간색 (Dark Red)              4000  
#---------------------------------------------------------------
```

