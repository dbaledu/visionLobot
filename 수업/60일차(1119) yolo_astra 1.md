


## 수업목표
- 
- 

## 실습파일

-  as1119_yolo_astra.py


전체 소스
```python
#------------------------------------------
#filename : as1119_yolo_astra.py
#------------------------------------------
#
#
#  ROI 3등분하여 방향 조향까지 체크
#
#
#
#
#
# @dataclass 데코레이터
#   - @dataclass는 Python에서 클래스의 생성자(__init__)와 여러 기본 메서드를 자동으로 만들어 주는 데코레이터
#   - 기본적으로 다음 메서드들을 자동 생성합니다.
#       메서드	    기능
#    __init__()	  객체 생성 및 초기화
#    __repr__()	  객체 출력 문자열
#    __eq__()	  객체 간 값 비교
#    __hash__()	  해시 함수 (설정에 따라 생성)
#
#  yolo.pt 파일 다운로드
#  $ yolo predict model=yolo11n-seg.pt source="https://ultralytics.com/images/bus.jpg"
#
#
# ■ Depth 영상과 Color 영상의 좌표를 서로 일치시키기 위한 기능
#
#    1. sync
#         dev.set_depth_color_sync_enabled(True)
#
#
#    2. IMAGE_REGISTRATION_DEPTH_TO_COLOR
#        dev.set_image_registration_mode(openni2.IMAGE_REGISTRATION_DEPTH_TO_COLOR)
#
#      - 두 렌즈간의 차이가 있어 픽셀 좌표가 일치하지 않는 것을 1:1로 일치하게 보정
#
#
#
# ■ contour 와 edge 비교
#     - contour 는 객체 검출이 가능함. 연결된 선
# 
#  
# 

from cv2 import waitKey
from openni._openni2 import OniPixelFormat
import traceback
from dataclasses import dataclass
import os 
import sys
import threading
import time
import cv2
import numpy as np
from openni import openni2
from openni import _openni2 as c_api
from ultralytics import YOLO


OPENNI_PATH = 'C:/work_jackson/OpenNI_2.3.0.86/samples/bin' 

# Frame 크기
DEFAULT_FRAME_W = 640
DEFAULT_FRAME_H = 480
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
#DEFAULT_MODEL_NAME = 'c:/work_vision/1109_ASTRA/yolo11n-seg.pt'    # 자동으로 다운받음
DEFAULT_MODEL_NAME = os.path.join(BASE_DIR, 'yolo11n-seg.pt')    # 자동으로 다운받음
DEFAULT_IMGSZ = 320   # yolo 이미지 크기
DEFAULT_CONF = 0.40   # 객체 탐지 신뢰도 임계값     탐지를 더 많이 할거면 20
MIN_VALID_MM = 350    # 아스트라 센서 최소 측정 거리 (35cm)
MAX_VALID_MM = 5000   # 아스트라 센서 최대 측정 거리 (5m)
DANGER_DIST_M = 0.8   # 위험 DANGER 거리 (0.8m 이하)
CAUTION_DIST_M = 1.5  # 주의 CAUTION 거리 (1.5m 이하)


# 전방 화면을 3개의 ROI 영역으로 나눔(좌측/중간/우측)
ZONE_Y_TOP = int(DEFAULT_FRAME_H * 0.20)    # 천장 영역 20% 제외
ZONE_Y_BOT = int(DEFAULT_FRAME_H * 0.78)    # 바닥 노면 22% 제외
ZONE_X_SPLIT = [0, DEFAULT_FRAME_W // 3, (DEFAULT_FRAME_W * 2) // 3, DEFAULT_FRAME_W]    # 3등분
ZONE_NAMES =['LEFT','CENTER','RIGHT']


log_level = "error"   # debug

# YOLO 에 의해 탐지된 객체 정보ㅂ
@dataclass   # 클래스의 생성자(__init__)와 여러 기본 메서드를 자동으로 생성 (자바의 롬복 기능과 유사)
class DetectedObject:
    class_id: int           # COCO 데이터셋 클래스 ID
    class_name: str         # 클래스 이름
    confidence: float       # 객체 탐지 임계값 
    bbox: tuple             # Bounding Box 좌표
    mask: np.ndarray        # 객체 모양의 Segmentation 이진 마스크
    distance_m: float       # 유효한 픽셀들의 Median 거리(m 단위)  
    min_distance_m: float   # 유효한 픽셀들 중 가장 가까운 거리(하위 5% 백분위수. m단위 )



# Astra 카메라와 YOLO 모델을 통합 관리하는 클래스 정의
class astraYoloDetecdtor:

    # 인스턴스 변수들 초기화
    def __init__(self,
        model_name: str = DEFAULT_MODEL_NAME,       # yolo 모델명
        imgsz: int = DEFAULT_IMGSZ,                 # yolo 입력 이미지 크기
        conf: float = DEFAULT_CONF,                 # 탐지 신뢰도 입계값
        target_classes: list = None,                # 탐지할 COCO 데이터셋 클래스 ID 목록
        width: int = DEFAULT_FRAME_W,               # 카메라 영상 width
        height: int = DEFAULT_FRAME_H,              # 카메라 영상 height
        openni_bin_path: str = OPENNI_PATH,         # 드라이버 경로     
        mirror_flip: bool = True,                   # 영상 좌/우 반전
        danger_dist_m: float = DANGER_DIST_M,       # 위험 거리 - 빨강  
        caution_dist_m: float = CAUTION_DIST_M      # 주의 거리 - 주황
    ):
        self.model_name = model_name
        self.imgsz = imgsz
        self.conf = conf
        self.target_classes = target_classes
        self.width = width
        self.height = height
        self.openni_bin_path = openni_bin_path
        self.mirror_flip = mirror_flip
        self.danger_dist_m = danger_dist_m
        self.caution_dist_m = caution_dist_m

        # 객체 초기화
        self.model = None          # yolo 모델 객체 
        self.dev = None            # 카메라 장치 객체
        self.depth_stream = None   # depth 스트림 객체
        self.color_stream = None   # color 스트림 객체
        self._is_open = False      # 카메라 및 스트림 객체가 정상적으로 연결되었는지 체크
        self._openni_initialized = False
        self._depth_cb = None
        self._color_cb = None

        # 비동기 이벤트 리스너 동기화
        self._frame_lock = threading.Lock()       
        self._lastest_color = None
        self._lastest_depth = None
        self._lastest_depth_100um = False

        # 백그라운드 YOLO 상태 체크
        self._yolo_ready = False
        self._yolo_error = None
        self._yolo_thread = None

    # with 블럭을 사용하여 자동으로 카메라 장치 연결 및 yolo 모델 생성
    def __enter__(self):
        self.open()
        return self

    # width 블럭 종료 시(예외 처리 포함) 자동으로 스트림, 카메라 리소스를 안전하게 해제
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.close()

    # 드라이버 로딩
    def init_openni2(self):
        self._openni_initialized = True
        if self.openni_bin_path and os.path.exists(self.openni_bin_path):
            os.chdir(self.openni_bin_path)
            openni2.initialize(self.openni_bin_path)
        else:
            openni2.initialize()
        if log_level == 'debug':
            print('init_openni2')



    # 거리별 텍스트 색성(danger, caution, safe)
    def _get_distance_color(self, dist_m):

        if dist_m is None:              
            return (160, 160, 160)        # 측정 불가: gray
        elif dist_m <= self.danger_dist_m:
            return (0, 0, 255)            # danger: red
        elif dist_m <= self.caution_dist_m:
            return (0, 200, 255)          # caution: orange
        else:
            return (0, 220, 0)            # safe: green

    

    # 배경 박스를 먼저 채운 뒤 라벨 텍스트를 그림
    def _draw_text_with_bg(self, img, text, pos, bg_color=(0,0,0),
                           text_color=(255,255,255), scale=0.52):
        x, y = pos
        (tw, th), baseline = cv2.getTextSize(text, cv2.FONT_HERSHEY_SIMPLEX, scale, 1)
        y_top = max(0, y - th - 6)
        cv2.rectangle(img, (x, y_top), (x+tw+8, y+baseline+2), bg_color, -1)
        cv2.putText(img, text, (x+4, y-2), cv2.FONT_HERSHEY_SIMPLEX, scale, text_color, 1, cv2.LINE_AA)
  
  

    # Ultralytics YOLO 모델을 늦게 로딩되는 현상 방지
    def _load_andwarmp_yolo(self):
        try:

            print(f'YOLO 모델{self.model_name} 로딩...')
            from ultralytics import YOLO
            model = YOLO(self.model_name)
            
            # yolo 와 아스트라 카메라 연동에 시간이 너무 오래 걸려 yolo 객체가 동작 준비를 완료할 수 있도록
            # 더미값으로 추론하여 워밍업 준비 완료
            dummy = np.zeros((self.height, self.width, 3), dtype=np.uint8)
            model.predict(dummy, imgsz=self.imgsz, conf=self.conf, verbose=False)
            self.model = model
            self._yolo_ready = True

        except Exception as e:
            self._yolo_error = str(e)
            print('[YOLO Worker] ❌ YOLO 모델 로딩 실패:', e)
            print(traceback.format_exc())

        if log_level == 'debug':
            print('[YOLO Worker] 최종 _yolo_ready 상태:', self._yolo_ready)


    
    def open(self, async_yolo=True):
        if self._is_open:
            return

        try:
            self._open_resources(async_yolo)
        except BaseException:
            self.close()
            raise


    def _open_resources(self, async_yolo=True):
        '''
        카메라 연결, Depth 및 Color 스트림 생성 및 시작,
        Depth-Color H/W 정렬 동기화, 이벤트 리스너 등록, YOLO11 모델 로드

        **Args**
             async_yolo: 객체검출을 위한 스레드 별도 지정 여부
        '''
        if self._is_open:
            return

        #-----------------------
        # yolo 모델 초기화
        #-----------------------
        self._yolo_ready = False
        self._yolo_error = None

        # YOLO 모델을 비동기 데몬 방식으로 로딩
        if async_yolo:
            self._yolo_thread = threading.Thread(target=self._load_andwarmp_yolo, daemon=True) 
            self._yolo_thread.start()
        else:
            self._load_andwarmp_yolo()

        #-----------------------
        # 드라이버 로딩 및 카메라 연결 (재시도 로직 포함)
        #-----------------------            
        self.init_openni2()
        
        max_retries = 3
        for attempt in range(1, max_retries + 1):
            try:
                self.dev = openni2.Device.open_any()
                print(f'[Info] Astra 카메라 장치 연결 성공 (시도 {attempt}/{max_retries})')
                break
            except Exception as e:
                print(f'[Warning] 카메라 디바이스 오픈 실패 (시도 {attempt}/{max_retries}): {e}')
                if attempt < max_retries:
                    print('이전 연결 해제 대기 중 (1초 후 재시도)...')
                    time.sleep(1.0)
                else:
                    raise RuntimeError(
                        "Astra 카메라를 열 수 없습니다.\n"
                        "강제 종료로 인해 이전 프로세스가 카메라 핸들을 잡고 있을 수 있습니다.\n"
                        "1) 작업 관리자에서 python.exe 프로세스를 종료하거나\n"
                        "2) Astra 카메라 USB 케이블을 뺐다가 다시 꽂아주세요."
                    )
        
        #----------------------------------------------
        # depth stream 객체 생성 및 videoMode 설정
        #----------------------------------------------
        if (not self.dev.has_sensor(c_api.OniSensorType.ONI_SENSOR_DEPTH) or 
           not self.dev.has_sensor(c_api.OniSensorType.ONI_SENSOR_COLOR)):
           raise RuntimeError('depth 센서와 color 센서 모두 필요..')

        
        self.depth_stream = self.dev.create_depth_stream()
        self.depth_stream.set_video_mode(c_api.OniVideoMode(
                pixelFormat=c_api.OniPixelFormat.ONI_PIXEL_FORMAT_DEPTH_1_MM,
                resolutionX=self.width,
                resolutionY=self.height,
                fps=30
            ))

        #----------------------------------------------
        # color stream 객체 생성 및 videoMode 설정
        #----------------------------------------------
        self.color_stream = self.dev.create_color_stream()
        self.color_stream.set_video_mode(c_api.OniVideoMode(
                pixelFormat=c_api.OniPixelFormat.ONI_PIXEL_FORMAT_RGB888,
                resolutionX=self.width,
                resolutionY=self.height,
                fps=30
            ))
        

        with self._frame_lock:
            self._lastest_color = None
            self._lastest_depth = None
            self._lastest_depth_100um = False

        #----------------------------------------------
        # 1) 비정상 종료 대비 H/W 안정화 대기 및 스트림 안전 시작 (재시도 로직)
        #----------------------------------------------
        print('[Info] 비정상 종료 대비 센서 안정화 대기 (0.5초)...')
        time.sleep(0.5)

        def _safe_start_stream(stream, stream_name: str, max_retries: int = 3, retry_delay: float = 1.0):
            """비정상 종료로 인해 하드웨어가 잠겼을 가능성을 대비한 start() 재시도 함수"""
            for attempt in range(1, max_retries + 1):
                try:
                    stream.start()
                    print(f'[Info] {stream_name} 스트림 시작 성공 (시도 {attempt}/{max_retries})')
                    return
                except Exception as e:
                    print(f'[Warning] {stream_name}.start() 실패 (시도 {attempt}/{max_retries}): {e}')
                    if attempt < max_retries:
                        print(f'[Info] {stream_name} 스트림 복구 대기 중 ({retry_delay}초 후 재시도)...')
                        try:
                            stream.stop()  # 혹시 남아있는 스트리밍 상태 강제 정지 시도
                        except Exception:
                            pass
                        time.sleep(retry_delay)
                    else:
                        raise RuntimeError(
                            f"{stream_name} 스트림 시작 실패 (최대 {max_retries}회 재시도 초과).\n"
                            "이전 비정상 종료로 인해 Astra 하드웨어 펌웨어가 잠겨있을 수 있습니다.\n"
                            "카메라 USB 케이블을 뺐다가 다시 꽂아주세요."
                        ) from e

        print('[Info] Depth & Color 스트림 안전 시작 중...')
        _safe_start_stream(self.depth_stream, 'Depth')
        _safe_start_stream(self.color_stream, 'Color')

        #----------------------------------------------
        # 2) 스트림 시작 후 Depth-Color 동기화 및 렌즈 정렬 설정
        #    (스트림 동작 상태에서 설정해야 펌웨어 충돌이 없음)
        #----------------------------------------------
        try:
            self.dev.set_depth_color_sync_enabled(True)
            self.dev.set_image_registration_mode(openni2.IMAGE_REGISTRATION_DEPTH_TO_COLOR)
            print('[Info] Depth-Color 동기화 및 Registration 활성화')
        except Exception as e:
            print('[Warning] Depth-Color 동기화/Registration 설정 에러:', e)

        #----------------------------------------------
        # 3) 스트림 활성화 후 비동기 이벤트 핸들러(리스너) 등록
        #----------------------------------------------
        self._depth_cb = self._on_new_depth_frame
        self._color_cb = self._on_new_color_frame
        self.depth_stream.register_new_frame_listener(self._depth_cb)
        self.color_stream.register_new_frame_listener(self._color_cb)

        self._is_open = True
        print('[Info] stream start 정상 완료!')



    def _on_new_color_frame(self, stream):
        '''
        Color 스트림에 새 프레임이 도착했을 때 비동기로 자동 호출되는 콜백

        Args:
                 stream  color 스트림
        returns:
                프레임을을 (h,w,c) 3차원 배열로 변환하고 복사해서 리턴
        '''
        try:
            cf = stream.read_frame()
            raw_rgb = np.frombuffer(cf.get_buffer_as_triplet(), dtype=np.uint8).reshape((cf.height, cf.width, 3)).copy()
        
            with self._frame_lock:
                self._lastest_color = raw_rgb

        except Exception as e:
            print('_on_new_color_frame 에러: ', e)
            print(traceback.format_exc())




    def _on_new_depth_frame(self, stream):
        '''
        Depth 스트림에 새 프레임이 도착했을 때 비동기로 자동 호출되는 콜백

        Args:
                 stream : Depth 스트림
        returns:
                프레임을을  (h,w,c) 3차원 배열로 변환하고 복사해서 리턴
        '''
        try:
            df = stream.read_frame()
            raw_depth = np.frombuffer(df.get_buffer_as_uint16(), dtype=np.uint16).reshape((df.height, df.width)).copy()
            is_100um = (df.videoMode.pixelFormat == c_api.OniPixelFormat.ONI_PIXEL_FORMAT_DEPTH_100_UM)
            
            with self._frame_lock:
                self._lastest_depth = raw_depth
                self._lastest_depth_100um = is_100um

        except Exception as e:
            print('_on_new_depth_frame 에러: ', e)
            print(traceback.format_exc())




    def detect_and_visualize(self, color_bgr:np.ndarray, depth_mm: np.ndarray, show_mask:bool=True):
        '''
          객체 검출

          Args
                  color_bgr
                  depth_mm
                  show_mask

          Returns
                  detections
                  vis_color
                  vis_depth
        '''
        detections = self.detect(color_bgr, depth_mm)
        vis_color, vis_depth = self.visualize(color_bgr, depth_mm, detections, show_mask)
        return detections, vis_color, vis_depth



    def close(self):
        '''
        리스너 객체, color/depth 스트림 정치, 카메라 디바이스 닫기, OpenNI2 언로드
        창을 먼저 화면에서 즉시 닫고, 스트림을 unregister → stop  → close 순서로 안전하게 닫기
        '''
        print('[Info] 리소스 해제 시작...')
        self._is_open = False

        def _cleanup_step(label, action):
            try:
                action()
            except Exception as e:
                print(f'[Cleanup] {label} 오류:', e)

        try:
            cv2.destroyAllWindows()
            cv2.waitKey(1)
        except Exception as e:
            print('[Cleanup] OpenCV 창 해제 오류:', e)

        for stream_name, stream_attr, callback_attr in (
            ('color', 'color_stream', '_color_cb'),
            ('depth', 'depth_stream', '_depth_cb'),
        ):
            stream = getattr(self, stream_attr)
            callback = getattr(self, callback_attr)
            if stream is None:
                continue
            if callback is not None:
                _cleanup_step(
                    f'{stream_name} listener unregister',
                    lambda stream=stream, callback=callback:
                        stream.unregister_new_frame_listener(callback)
                )
            _cleanup_step(f'{stream_name} stream stop', stream.stop)
            _cleanup_step(f'{stream_name} stream close', stream.close)
            setattr(self, stream_attr, None)
            setattr(self, callback_attr, None)

        if self.dev is not None:
            _cleanup_step('device close', self.dev.close)
            self.dev = None

        if self._openni_initialized:
            try:
                openni2.unload()
            except Exception as e:
                print('[Cleanup] OpenNI2 unload 오류:', e)
            else:
                self._openni_initialized = False

        print('모든 리소스 해제 및 종료')


    def read_frames(self, timeout_sec: float=0.05):
        '''
        color 스트림과 depth 스트림에서 frame 정보를 읽음

         Args
            timeout_sec  대기시간

        Returns 
             color_bgr  color 영상 정보
             depth_mm   depth 영상 정보
        '''

        # 아직 장치와 드라이브가 오픈되지 않음
        if not self._is_open:
            raise RuntimeError('스트림 객체가 아직 생성되지 않았습니다.')

        # 데이터 수신시 동기화 에러 때문에 대기시간이 오래 걸려 창이 먹통이 되는 현상 발생
        deadline = time.time() + max(0.0, timeout_sec)
        raw_rgb = None
        raw_depth = None
        is_100um = None

        while True:
            with self._frame_lock:
                # 최신 color, depth 정보로 갱신되었으면 탈출
                # 그렇지 않으면 최신 데이터로 갱신될 때까지 계속 반복
                if self._lastest_color is not None and self._lastest_depth is not None:
                    raw_rgb = self._lastest_color  # copy()를 해야 하는 이유
                    raw_depth = self._lastest_depth
                    is_100um = self._lastest_depth_100um
                    break

            # 데드라인 타임을 넘기면 종료
            if time.time() >= deadline:             # 데드락이 발생하므로 방지하기 위한 코드
                return None, None            
            time.sleep(0.005)

        color_bgr = cv2.cvtColor(raw_rgb, cv2.COLOR_RGB2BGR)

        if is_100um:
            depth_mm = (raw_depth.astype(np.float32)*0.1).astype(np.uint16)
        else:
            depth_mm = raw_depth

        if self.mirror_flip:
            color_bgr = cv2.flip(color_bgr, 1)
            depth_mm = cv2.flip(depth_mm, 1)

        return color_bgr,  depth_mm  



    def detect(self, color_bgr, depth_mm):
        '''
        RGB 영상에 YOLO11n 추론을 실행하고, 검출된 객체의 Segmentation Mask 위치에 해당하는
        depth_mm 값을 사용하여 거리를 계산함.
        
        Args
            color_bgr  color 영상정ㅂ
            depth_mm   depth 영상 정보

        Returns:
            DetectedObject 탐지된 객체 리스트 ( 클래스, 임계값, 마스크, 거리정보)
            
        '''
        # Background에서 YOLO, model 이 준비되지 않으면 빈 리스트를 리턴하여 딜레이 방지
        if not self._yolo_ready or self.model is None:
            return []
        
        h, w = color_bgr.shape[:2]
        # 추론에 사용할 정보
        predict_kwargs = {
            'imgsz': self.imgsz,
            'conf': self.conf,
            'verbose': False
        }

        # 특정 클래스 ID 목록이 지정된 경우에는 해당 객체들만 필터링 추론
        if self.target_classes is not None:
            predict_kwargs['classes'] = self.target_classes
        results = self.model.predict(color_bgr, **predict_kwargs)   # 딕셔너리는 **  튜플은 *

        res = results[0]
        detections = []
        if res.boxes is None or len(res.boxes) == 0:
            return detections
        
        # 탐지된 객체들
        boxes = res.boxes

        # Segmentation 마스크 텐서 추출
        masks_tensor = res.masks.data.cpu().numpy() if res.masks is not None else None

        # 검출된 Bbox 영역 내부의 깊이 데이터를 분석하여 대표 거리 및 최근접 거리를 산출
        for i in range( len(boxes )):

            # 클래스 ID
            cls_id = int(boxes.cls[0].item())
            # 클래스명
            cls_name = self.model.names.get(cls_id, str(cls_id))
            # 임계값
            conf = float(boxes.conf[i].item())

            # bounding box 좌표를 이미지 경걔(0 ~ w-1, 0 ~ h-1) 내부로 이동
            x1, y1, x2, y2 = [int(v) for v in boxes.xyxy[i].tolist()]
            x1, y1 = max(0, x1), max(0, y1)
            x2, y2 = min(w-1, x2), min(h-1, y2)

            # YOLO 출력 마스크 해상도를 원본 카메라 해상도로 변경
            # 마스크 경계가 뭉개지지 않도록 최근접 이웃 보간법(cv2.INTER_NEAREST) 사용
            mask_bool = None
            if masks_tensor is not None and i < len(masks_tensor):
                raw_mask = masks_tensor[i]
                if raw_mask.shape != (h,w):
                    resized_masked = cv2.resize(raw_mask, (w,h), interpolation=cv2.INTER_NEAREST)
                else:
                    resized_masked = raw_mask
                mask_bool = resized_masked > 0.5
            
            # YOLO 마스크, Astra 카메라 Depth
            if mask_bool is not None and np.any(mask_bool):
            # 마스크 정보가 있으면 객체 픽셀들만 추출하여 배경 간섭 차단함
                obj_depths = depth_mm[mask_bool]
            else:
            # 마스크가 없으면 박스 내부 중앙 50% 영역만 사용하여 배경 간섭을 줄임
                bw, bh = max(1, x2 - x1), max(1, y2 - y1)
                cx1, cy1 = x1 + bw // 4, y1 + bh // 4
                cx2, cy2 = max(cx1+1, x2-bw//4), max(cy1+1, y2-bh//4)
                # 2차원 정보를 1차원 정보로 평탄화
                obj_depths = depth_mm[cy1:cy2, cx1:cx2].revel() 

            # 유효한 거리 측정 구간 밖의 노이즈 제거 후 최소 거리 계산
            valid_depths = obj_depths[(obj_depths >= MIN_VALID_MM) & (obj_depths <= MAX_VALID_MM)]

            # 최소 픽셀들의 이상이고개수가 15개 
            if valid_depths.size >= 15:

                # 1) 대표 거리: 중앙값(Median) <- 가장자리 노이즈에 영향을 덜 받음
                dist_m = float(np.median(valid_depths)) / 1000.0

                # 2) 최근접 표면 거리: 하위 5% 백분위수 (돌출 노이즈 억제)
                min_m = float(np.percentile(valid_depths, 5)) / 1000.0
            else:
                dist_m = None
                min_m = None

            # 검출된 객체 정보를 리스트에 저장
            detections.append(DetectedObject(
                class_id=cls_id,
                class_name=cls_name,
                confidence=conf,
                bbox=(x1, y1, x2, y2),
                mask=mask_bool,
                distance_m=dist_m,
                min_distance_m=min_m
            ))
        if log_level == 'debug':    
            print('detect:' , len(detections))
        return detections
        

    #-----------------------------------------------------
    # 지정된 구역내 유효한 거리값들 중 가장 가까운 장애물 거리 측정
    #-----------------------------------------------------
    def get_zone_min_distance_m(self, depth_mm, x1, y1, x2, y2):
        # 지정된 영역(ROI)
        roi = depth_mm[y1:y2, x1:x2]
        # 지정된 ROI 영역에서 유효한 범위의 값을 구함
        valid_mask = (roi >= MIN_VALID_MM) & (roi <= MAX_VALID_MM)
        valid = roi[valid_mask]
        # 노이즈를 제거하기 위해 유효한 픽셀 개수가 25개 이상일 경우에만 처리
        if valid.size < 25:
            return None, None 

        # valid 값을 작은값 ~ 큰값 순으로 해서 작은값부터 5% 까지만 계산.   50%이면 중앙값을 의미함. 
        # 맨 앞쪽의 노이즈 픽셀(1~4%)을 버리면 장애물의 표면중에서 가장 가까운 부분을 알기 쉬움
        robust_min_mm = float(np.percentile(valid, 5))    # 하위 5% 지점의 값
        ys, xs = np.where(valid_mask)                     # 조건을 만족하는 배열 요소의 인덱스를 반환.  NumPy 배열은 (y, x)  OpenCV 는(x, y)
        idx = int(np.argmin(np.abs(valid.astype(np.float32) - robust_min_mm)))  #하위 5% 지점의 값과 가장 가까운 인덱스 
        min_x = x1 + int(xs[idx])    # ROI(관심 영역)의 좌표를 원본 영상 좌표로 변환
        min_y = y1 + int(ys[idx])
        return robust_min_mm / 1000.0, (min_x, min_y)   # Depth 값이 mm 단위이므로 m 단위로 변환


    #-----------------------------------------------------
    # 거리별 색상과 라벨
    #-----------------------------------------------------
    def get_status_color_and_label(self, dist_m):
        if dist_m is None:
            return (160, 160, 150), 'NO DATA'
        
        if dist_m <= DANGER_DIST_M:
            return  (0, 0, 255), 'DANGER'
        elif dist_m <= CAUTION_DIST_M:
            return  (0, 200, 255), 'CAUTION'
        else:
            return  (0, 220, 0), 'SAFE'


    #-----------------------------------------------------
    # 3개의 ROI 영역에 대한 최소 장애물 거리 계산 및 시각화
    #-----------------------------------------------------
    def triple_roi(self, color_bgr, depth_bgr, depth_mm):
            zone_dists = []
            for i, zname in enumerate(ZONE_NAMES):

                # 거리 정보, 픽셀 정보
                x1, x2 = ZONE_X_SPLIT[i], ZONE_X_SPLIT[i+1]                
                dist_m, min_pt = self.get_zone_min_distance_m(depth_mm, x1+4, ZONE_Y_TOP, x2-4, ZONE_Y_BOT)   # 수평으로 3등분하여 각 영역별 ROI내에서 거리, 좌표 걔산
                zone_dists.append(dist_m)

                # 거리에 맞는 색상 정보와 라벨명
                z_color, z_lebel = self.get_status_color_and_label(dist_m)

                for img in (color_bgr, depth_bgr):
                    cv2.rectangle(img, (x1+2, ZONE_Y_TOP), (x2-2, ZONE_Y_BOT), z_color, 2)

                    dist_str =  f'MIN {dist_m}m  ({dist_m*100:.0f} cm)' if dist_m is not None else '---'
                    self._draw_text_with_bg(img, f'{zname}:{z_lebel}', 
                        (x1+10, ZONE_Y_TOP+24), (0,0,0), z_color, 0.3)

                    self._draw_text_with_bg(img, dist_str, 
                        (x1+10, ZONE_Y_TOP+50), (0,0,0), (255,255,255), 0.3)
                    
                    if min_pt is not None:
                        cv2.circle(img, min_pt, 7, z_color, -1)
                        cv2.circle(img, min_pt, 9, (255,255,255), 2)
                # end of for img ==================
            #end of === for i, zname  =======
          
            # 전체 전방 최소 거리 및 '위험', '주의', '주행' 표시
            valid_zones = [d for d in zone_dists if d is not None]
            min_front_m = min(valid_zones) if valid_zones else None
            # DANGER 범위 이하로 판단
            if min_front_m is not None and min_front_m <= DANGER_DIST_M:
                banner_text = f'DANGER {min_front_m:.2f}m ({min_front_m*100:.0f}cm) - STOP'
                cv2.rectangle(color_bgr, (0,0), (self.width-1, self.height-1), (0,0,255), 0)
                banner_bg = (0, 0, 200)
                
            # CAUTION 범위 이하로 판단
            elif min_front_m  is not None and min_front_m <= CAUTION_DIST_M:
                # 앞쪽에 장애물이 있다는 결 인지했기 때문에 좌/우 방향 선택해야됨.
                # 장애물이 없는 방향으로 조향
                l_d = zone_dists[0] if zone_dists[0] is not None else 9.9
                r_d = zone_dists[2] if zone_dists[2] is not None else 9.9
                hint = 'STEER LEFT' if l_d > r_d + 0.2 else ('STEER RIGHT' if r_d > l_d+0.2 else 'SLOW')

                banner_text = f'CAUTION {min_front_m:.2f}m ({min_front_m*100:.0f}cm) - {hint}'
                banner_bg = (0, 140, 220)

            # 앞쪽에 장애물이 없는 상태
            elif min_front_m is not None:
                banner_text = f'CAUTION {min_front_m:.2f}m ({min_front_m*100:.0f}cm) - SAFE'
                banner_bg = (0, 140, 0)

            # 측정 범위를 벗어남
            else:
                banner_text = 'OUT OF RANGE (Valid: 0.35m ~ 5.0m)'
                banner_bg = (80, 80, 80)
            
            cv2.rectangle(color_bgr, (0,0), (self.width, 42),banner_bg, -1)
            self._draw_text_with_bg(color_bgr, banner_text, (12, 28), (0,0,0), (255,255,255), 0.3)


    def visualize(self, 
        color_bgr: np.ndarray, 
        depth_mm: np.ndarray,  
        detections: np.ndarray, 
        show_mask: bool):
        '''
        detection 정보를 바탕으로 시각화
        Segmentation mask, 윤곽선(Contour), 바운딩박스, 클래스/거리 정보

        Args
                color_bgr     color 영상
                depth_mm      depth 영상
                detections    검출된 객체 리스트
                show_mask     segmentation 마스크 출력 여부

        Retruns
                vis_color      color 영상에 검출된 객체 정보와 거리 정보 출력
                vis_depth      거리별로 컬러맵 적용 
        '''
        vis_color = color_bgr.copy()
        seg_overlay = color_bgr.copy()

        # depth  정보를 -~5000mm 기준으로 거리에 따라 COLORMAP=TURBO 컬러맵 적용 (0 ~255)
        #   - 낮은값(0 부근): 어두운 파랑/남색
        #   - 중간~낮은값: 밝은 파랑 -> 청록 -> 초록
        #   - 중간~높은값 : 노랑 -> 주황
        #   - 높은값(255부근) 밝은 빨강 -> 어두운 빨강
        valid_vis = np.where(depth_mm > 0, np.clip(depth_mm, 0, MAX_VALID_MM), 0).astype(np.float32)
        vis_depth = cv2.applyColorMap(
            cv2.convertScaleAbs(valid_vis, alpha=255.0 / float(MAX_VALID_MM)),
            cv2.COLORMAP_TURBO
        )
        # 측정 불가능 픽셀은 어두운 회색처리
        vis_depth[depth_mm == 0] = (30, 30, 30) 

        # Segmentation 마스크 영역 색칠 및 38% 투명도를 적용하려 블렌딩(겹침) 처리
        #   - 박스와 텍스트이 경계를 명확하게 처리
        if show_mask and detections:
            for obj in detections:
                if obj.mask is not None and np.any(obj.mask):
                    seg_overlay[obj.mask] = self._get_distance_color(obj.distance_m)
            vis_color = cv2.addWeighted(seg_overlay, 0.38, vis_color, 0.62, 0)

        # 
        self.triple_roi(vis_color, vis_depth, depth_mm)

        # 블렌딩된 영상 위에 외곽선, 바운딩 박스, 거리 정보를 선명하게 표시
        for obj in detections:
            x1, y1, x2, y2 = obj.bbox

            # 거리 정보에 따른 색상(0.8 이하: 빨강, 1.5m이하:주황, 1.5m이상: 초록)
            color = self._get_distance_color(obj.distance_m)

            # Sementation 마스크 외곽선(contour) 그리기
            if show_mask and obj.mask is not None and np.any(obj.mask):
                contours, _ = cv2.findContours(
                    obj.mask.astype(np.uint8), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE
                )
                cv2.drawContours(vis_color, contours, -1, color, 2)
                cv2.drawContours(vis_depth, contours, -1, (255,255,255), 2)

            # RGB, Depth 화면에 bounding Box 그리기
            cv2.rectangle(vis_color, (x1, y1), (x2, y2), color, 2)
            cv2.rectangle(vis_depth, (x1, y1), (x2, y2), color, 2)

            # 탐지된 객체의 정보 출력
            if obj.distance_m is not None:
                label = f'{obj.class_name} {obj.confidence:.2f} | {obj.distance_m:.2f}m ({obj.distance_m*100}cm)'
                sub_label = f'Min {obj.min_distance_m:.2f}m'
            else:
                label = f'{obj.class_name} {obj.confidence:.2f} | N/A'
                sub_label = None
            self._draw_text_with_bg(vis_color, label, (x1, max(20,y1)), (255,255,255), color)
            self._draw_text_with_bg(vis_depth, label, (x1, max(20,y1)), (20,20,20), color)

            if sub_label is not None and (y2-y1) < 45:
                self._draw_text_with_bg(vis_color, sub_label, (x1+4, y1+22), (20,20,20), color, 0.45)
        return vis_color, vis_depth


    #----------------------------------------------
    #   
    #----------------------------------------------
    def run(self):
        win_name = 'Asrra + YOLO-Seg Distance'
        show_mask = True
        try:
            # with문으로 이미 open()이 실행되지 않았을 경우에만 open 실행
            if not self._is_open:
                self.open(async_yolo=True)

            cv2.namedWindow(win_name, cv2.WINDOW_NORMAL)
            cv2.resizeWindow(win_name, self.width*2, self.height )
            print('--------------------------------')
            print('m : 세그멘테이션 Mask 표시 On/Off')
            print('q / ESC : 앱 종료')
            print('--------------------------------')
            prev_time = time.time()

            # 이벤트 기반 프레임 수신 및 검출/화면 표시 루프 실행
            while True:
                color_bgr, depth_mm = self.read_frames(timeout_sec=0.05)
                # 아직 Astra 카메라로부터 첫 프레임이 도착하지 않았으면 GUI event 루프를 먼저 동작 시킴
                # 카메라 데이터를 처리하면서 싱크를 맞추기 위함
                if color_bgr is None or depth_mm is None:
                    key = cv2.waitKey(1) & 0xFF
                    if key in (27, ord('q'), ord('Q')):
                        print('[Info] 종료 키 감지 (프레임 대기 중)')
                        break
                    continue
                
                # 검출된 객체, RGB 화면, Depth 화면 얻기
                detections, vis_color, vis_depth = self.detect_and_visualize(color_bgr, depth_mm, show_mask=show_mask)
                # 실시간 처리 속도
                now = time.time()
                fps = 1.0 / max(1e-6, now - prev_time)
                prev_time = now
                status_bar = (
                    f'Yolo-Seg({self.model_name}) | FPS {fps:.1f} | '
                    f'Objects:{len(detections)} | Mask {"On" if show_mask else "OFF"}'
                )

                self._draw_text_with_bg(vis_color, status_bar, (10, self.height-12), bg_color=(20,20,20), text_color=(0,255,255), scale=0.48)
                self._draw_text_with_bg(vis_color, "Depth + SEG Contour", (10, 24), bg_color=(20,20,20), text_color=(255,255,255), scale=0.48)

                combined = np.hstack((vis_color, vis_depth))
                cv2.imshow(win_name, combined)
                
                # 키 입력 감지: ESC(27), 소문자 'q'(113), 대문자 'Q'(81)
                key = cv2.waitKey(1) & 0xFF
                if key in (27, ord('q'), ord('Q')):
                    print('[Info] 종료 키(q/ESC) 입력 감지 -> 정상 종료합니다.')
                    break
                elif key in (ord('m'), ord('M')):
                    show_mask = not show_mask
                    print(f"Mask 표시: {'On' if show_mask else 'Off'}")

                #윈도우 창 우측 상단의 [X] 닫기 버튼 감지 (imshow 이후에 체크해야 오작동 없음)
                try:
                    if cv2.getWindowProperty(win_name, cv2.WND_PROP_VISIBLE) < 1:
                        print("[Info] 윈도우 창 [X] 닫기 버튼 감지 -> 앱을 종료합니다.")
                        break
                except Exception:
                    break

        except KeyboardInterrupt:
            print('사용자에 의한 강제 종료(^+C)')
        except Exception as e:
            print('실행 중 error 발생:', e)
            print(traceback.format_exc())

        finally:
            #self.close()
            print('Astra_YOLO 앱 종료')


if __name__ == '__main__':
    # with 문으로 진입하면 자동으로 open()되고, 끝나면 자동으로 close()됩니다.
    # __enter__()  __exit__()
    with astraYoloDetecdtor() as detector:
        detector.run()
       
```



![[Pasted image 20261119124723.png]]


![[Pasted image 20261120091621.png]]



---

### **1. 클래스 다이어그램 (Class Diagram)**

![Mermaid diagram](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0MzIuNTk5OTk5OTk5OTk5OTcgMTAzNi4zIiB3aWR0aD0iNDMyLjU5OTk5OTk5OTk5OTk3IiBoZWlnaHQ9IjEwMzYuMyIgc3R5bGU9Ii0tYmc6I0ZGRkZGRjstLWZnOiMxRTI5M0I7LS1saW5lOiM2NDc0OEI7LS1tdXRlZDojNDc1NTY5Oy0tc3VyZmFjZTojRjhGQUZDOy0tYm9yZGVyOiNDQkQ1RTE7YmFja2dyb3VuZDp2YXIoLS1iZykiPgo8c3R5bGU+CiAgQGltcG9ydCB1cmwoJ2h0dHBzOi8vZm9udHMuZ29vZ2xlYXBpcy5jb20vY3NzMj9mYW1pbHk9SW50ZXI6d2dodEA0MDA7NTAwOzYwMDs3MDAmYW1wO2Rpc3BsYXk9c3dhcCcpOwogIEBpbXBvcnQgdXJsKCdodHRwczovL2ZvbnRzLmdvb2dsZWFwaXMuY29tL2NzczI/ZmFtaWx5PUpldEJyYWlucytNb25vOndnaHRANDAwOzUwMCZhbXA7ZGlzcGxheT1zd2FwJyk7CiAgdGV4dCB7IGZvbnQtZmFtaWx5OiAnSW50ZXInLCBzeXN0ZW0tdWksIHNhbnMtc2VyaWY7IH0KICAubW9ubyB7IGZvbnQtZmFtaWx5OiAnSmV0QnJhaW5zIE1vbm8nLCAnU0YgTW9ubycsICdGaXJhIENvZGUnLCB1aS1tb25vc3BhY2UsIG1vbm9zcGFjZTsgfQogIHN2ZyB7CiAgICAvKiBEZXJpdmVkIGZyb20gLS1iZyBhbmQgLS1mZyAob3ZlcnJpZGFibGUgdmlhIC0tbGluZSwgLS1hY2NlbnQsIGV0Yy4pICovCiAgICAtLV90ZXh0OiAgICAgICAgICB2YXIoLS1mZyk7CiAgICAtLV90ZXh0LXNlYzogICAgICB2YXIoLS1tdXRlZCwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA2MCUsIHZhcigtLWJnKSkpOwogICAgLS1fdGV4dC1tdXRlZDogICAgdmFyKC0tbXV0ZWQsIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgNDAlLCB2YXIoLS1iZykpKTsKICAgIC0tX3RleHQtZmFpbnQ6ICAgIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgMjUlLCB2YXIoLS1iZykpOwogICAgLS1fbGluZTogICAgICAgICAgdmFyKC0tbGluZSwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA1MCUsIHZhcigtLWJnKSkpOwogICAgLS1fYXJyb3c6ICAgICAgICAgdmFyKC0tYWNjZW50LCBjb2xvci1taXgoaW4gc3JnYiwgdmFyKC0tZmcpIDg1JSwgdmFyKC0tYmcpKSk7CiAgICAtLV9ub2RlLWZpbGw6ICAgICB2YXIoLS1zdXJmYWNlLCBjb2xvci1taXgoaW4gc3JnYiwgdmFyKC0tZmcpIDMlLCB2YXIoLS1iZykpKTsKICAgIC0tX25vZGUtc3Ryb2tlOiAgIHZhcigtLWJvcmRlciwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSAyMCUsIHZhcigtLWJnKSkpOwogICAgLS1fZ3JvdXAtZmlsbDogICAgdmFyKC0tYmcpOwogICAgLS1fZ3JvdXAtaGRyOiAgICAgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA1JSwgdmFyKC0tYmcpKTsKICAgIC0tX2lubmVyLXN0cm9rZTogIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgMTIlLCB2YXIoLS1iZykpOwogICAgLS1fa2V5LWJhZGdlOiAgICAgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSAxMCUsIHZhcigtLWJnKSk7CiAgfQo8L3N0eWxlPgo8ZGVmcz4KICA8bWFya2VyIGlkPSJjbHMtaW5oZXJpdCIgbWFya2VyV2lkdGg9IjEyIiBtYXJrZXJIZWlnaHQ9IjEwIiByZWZYPSIxMiIgcmVmWT0iNSIgb3JpZW50PSJhdXRvLXN0YXJ0LXJldmVyc2UiPgogICAgPHBvbHlnb24gcG9pbnRzPSIwIDAsIDEyIDUsIDAgMTAiIGZpbGw9InZhcigtLWJnKSIgc3Ryb2tlPSJ2YXIoLS1fYXJyb3cpIiBzdHJva2Utd2lkdGg9IjEuNSIgLz4KICA8L21hcmtlcj4KICA8bWFya2VyIGlkPSJjbHMtY29tcG9zaXRpb24iIG1hcmtlcldpZHRoPSIxMiIgbWFya2VySGVpZ2h0PSIxMCIgcmVmWD0iMCIgcmVmWT0iNSIgb3JpZW50PSJhdXRvLXN0YXJ0LXJldmVyc2UiPgogICAgPHBvbHlnb24gcG9pbnRzPSI2IDAsIDEyIDUsIDYgMTAsIDAgNSIgZmlsbD0idmFyKC0tX2Fycm93KSIgc3Ryb2tlPSJ2YXIoLS1fYXJyb3cpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPC9tYXJrZXI+CiAgPG1hcmtlciBpZD0iY2xzLWFnZ3JlZ2F0aW9uIiBtYXJrZXJXaWR0aD0iMTIiIG1hcmtlckhlaWdodD0iMTAiIHJlZlg9IjAiIHJlZlk9IjUiIG9yaWVudD0iYXV0by1zdGFydC1yZXZlcnNlIj4KICAgIDxwb2x5Z29uIHBvaW50cz0iNiAwLCAxMiA1LCA2IDEwLCAwIDUiIGZpbGw9InZhcigtLWJnKSIgc3Ryb2tlPSJ2YXIoLS1fYXJyb3cpIiBzdHJva2Utd2lkdGg9IjEuNSIgLz4KICA8L21hcmtlcj4KICA8bWFya2VyIGlkPSJjbHMtYXJyb3ciIG1hcmtlcldpZHRoPSI4IiBtYXJrZXJIZWlnaHQ9IjYiIHJlZlg9IjgiIHJlZlk9IjMiIG9yaWVudD0iYXV0by1zdGFydC1yZXZlcnNlIj4KICAgIDxwb2x5bGluZSBwb2ludHM9IjAgMCwgOCAzLCAwIDYiIGZpbGw9Im5vbmUiIHN0cm9rZT0idmFyKC0tX2Fycm93KSIgc3Ryb2tlLXdpZHRoPSIxLjUiIC8+CiAgPC9tYXJrZXI+CjwvZGVmcz4KPHBvbHlsaW5lIGNsYXNzPSJjbGFzcy1yZWxhdGlvbnNoaXAiIGRhdGEtZnJvbT0iYXN0cmFZb2xvRGV0ZWNkdG9yIiBkYXRhLXRvPSJEZXRlY3RlZE9iamVjdCIgZGF0YS10eXBlPSJkZXBlbmRlbmN5IiBkYXRhLW1hcmtlci1hdD0idG8iIGRhdGEtbGFiZWw9ImNyZWF0ZXMgJmFtcDsgcmV0dXJucyIgcG9pbnRzPSIyMTYuMjk5OTk5OTk5OTk5OTgsNjY4IDIxNi4yOTk5OTk5OTk5OTk5OCw4MDguMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWRhc2hhcnJheT0iNiA0IiBtYXJrZXItZW5kPSJ1cmwoI2Nscy1hcnJvdykiIC8+CjxnIGNsYXNzPSJjbGFzcy1ub2RlIiBkYXRhLWlkPSJEZXRlY3RlZE9iamVjdCIgZGF0YS1sYWJlbD0iRGV0ZWN0ZWRPYmplY3QiPgogIDxyZWN0IHg9IjEzMi4zOTk5OTk5OTk5OTk5OCIgeT0iODA4LjMiIHdpZHRoPSIxNjcuNzk5OTk5OTk5OTk5OTgiIGhlaWdodD0iMTg4IiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ub2RlLWZpbGwpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8cmVjdCB4PSIxMzIuMzk5OTk5OTk5OTk5OTgiIHk9IjgwOC4zIiB3aWR0aD0iMTY3Ljc5OTk5OTk5OTk5OTk4IiBoZWlnaHQ9IjMyIiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ncm91cC1oZHIpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8dGV4dCB4PSIyMTYuMjk5OTk5OTk5OTk5OTUiIHk9IjgyNC4zIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNzAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiIGR5PSI0LjU1Ij5EZXRlY3RlZE9iamVjdDwvdGV4dD4KICA8bGluZSB4MT0iMTMyLjM5OTk5OTk5OTk5OTk4IiB5MT0iODQwLjMiIHgyPSIzMDAuMTk5OTk5OTk5OTk5OTMiIHkyPSI4NDAuMyIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMTQwLjM5OTk5OTk5OTk5OTk4IiB5PSI4NTQuMyIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+Y2xhc3NfaWQ8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPjogPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtbXV0ZWQpIj5pbnQ8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSIxNDAuMzk5OTk5OTk5OTk5OTgiIHk9Ijg3NC4zIiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5jbGFzc19uYW1lPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+c3RyPC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iMTQwLjM5OTk5OTk5OTk5OTk4IiB5PSI4OTQuMyIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+Y29uZmlkZW5jZTwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmZsb2F0PC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iMTQwLjM5OTk5OTk5OTk5OTk4IiB5PSI5MTQuMyIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+YmJveDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPnR1cGxlPC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iMTQwLjM5OTk5OTk5OTk5OTk4IiB5PSI5MzQuMyIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+bWFzazwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPm5kYXJyYXk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSIxNDAuMzk5OTk5OTk5OTk5OTgiIHk9Ijk1NC4zIiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5kaXN0YW5jZV9tPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+ZmxvYXQ8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSIxNDAuMzk5OTk5OTk5OTk5OTgiIHk9Ijk3NC4zIiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5taW5fZGlzdGFuY2VfbTwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmZsb2F0PC90c3Bhbj48L3RleHQ+CiAgPGxpbmUgeDE9IjEzMi4zOTk5OTk5OTk5OTk5OCIgeTE9Ijk4OC4zIiB4Mj0iMzAwLjE5OTk5OTk5OTk5OTkzIiB5Mj0iOTg4LjMiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiAvPgo8L2c+CjxnIGNsYXNzPSJjbGFzcy1ub2RlIiBkYXRhLWlkPSJhc3RyYVlvbG9EZXRlY2R0b3IiIGRhdGEtbGFiZWw9ImFzdHJhWW9sb0RldGVjZHRvciI+CiAgPHJlY3QgeD0iNDAiIHk9IjQwIiB3aWR0aD0iMzUyLjU5OTk5OTk5OTk5OTk3IiBoZWlnaHQ9IjYyOCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHJlY3QgeD0iNDAiIHk9IjQwIiB3aWR0aD0iMzUyLjU5OTk5OTk5OTk5OTk3IiBoZWlnaHQ9IjMyIiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ncm91cC1oZHIpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8dGV4dCB4PSIyMTYuMjk5OTk5OTk5OTk5OTgiIHk9IjU2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNzAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiIGR5PSI0LjU1Ij5hc3RyYVlvbG9EZXRlY2R0b3I8L3RleHQ+CiAgPGxpbmUgeDE9IjQwIiB5MT0iNzIiIHgyPSIzOTIuNTk5OTk5OTk5OTk5OTciIHkyPSI3MiIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iNDgiIHk9Ijg2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPkNvbnRyb2xsZXImZ3Q7Jmd0OzwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPiZsdDsmbHQ7TWFpbjwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIxMDYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4rIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPm1vZGVsX25hbWU8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPjogPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtbXV0ZWQpIj5zdHI8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iMTI2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5pbWdzejwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmludDwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIxNDYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4rIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPmNvbmY8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPjogPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtbXV0ZWQpIj5mbG9hdDwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIxNjYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4rIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPnRhcmdldF9jbGFzc2VzPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+bGlzdDwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIxODYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4rIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPndpZHRoPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+aW50PC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjIwNiIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+aGVpZ2h0PC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+aW50PC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjIyNiIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+ZGFuZ2VyX2Rpc3RfbTwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmZsb2F0PC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjI0NiIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+Y2F1dGlvbl9kaXN0X208L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPjogPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtbXV0ZWQpIj5mbG9hdDwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIyNjYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4tIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPmRldjwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPkRldmljZTwvdHNwYW4+PC90ZXh0PgogIDx0ZXh0IHg9IjQ4IiB5PSIyODYiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4tIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPmRlcHRoX3N0cmVhbTwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPlZpZGVvU3RyZWFtPC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjMwNiIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPi0gPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+Y29sb3Jfc3RyZWFtPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+VmlkZW9TdHJlYW08L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iMzI2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5tb2RlbDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPllPTE88L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iMzQ2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5faXNfb3BlbjwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmJvb2w8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iMzY2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fZnJhbWVfbG9jazwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPkxvY2s8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iMzg2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fbGFzdGVzdF9jb2xvcjwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPm5kYXJyYXk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNDA2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fbGFzdGVzdF9kZXB0aDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPm5kYXJyYXk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNDI2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5feW9sb19yZWFkeTwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+OiA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiPmJvb2w8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNDQ2IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5feW9sb190aHJlYWQ8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPjogPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtbXV0ZWQpIj5UaHJlYWQ8L3RzcGFuPjwvdGV4dD4KICA8bGluZSB4MT0iNDAiIHkxPSI0NjAiIHgyPSIzOTIuNTk5OTk5OTk5OTk5OTciIHkyPSI0NjAiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiAvPgogIDx0ZXh0IHg9IjQ4IiB5PSI0NzQiIGNsYXNzPSJtb25vIiBkeT0iMC4zNWVtIiBmb250LXNpemU9IjExIiBmb250LXdlaWdodD0iNDAwIj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj4rIDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LXNlYykiPm9wZW4oYXN5bmNfeW9sbyk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNDk0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5jbG9zZSgpPC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjUxNCIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+cmVhZF9mcmFtZXModGltZW91dF9zZWMpPC90c3Bhbj48L3RleHQ+CiAgPHRleHQgeD0iNDgiIHk9IjUzNCIgY2xhc3M9Im1vbm8iIGR5PSIwLjM1ZW0iIGZvbnQtc2l6ZT0iMTEiIGZvbnQtd2VpZ2h0PSI0MDAiPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1mYWludCkiPisgPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+ZGV0ZWN0KGNvbG9yX2JnciwgZGVwdGhfbW0pPC90c3Bhbj48dHNwYW4gZmlsbD0idmFyKC0tX3RleHQtZmFpbnQpIj46IDwvdHNwYW4+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LW11dGVkKSI+TGlzdH5EZXRlY3RlZE9iamVjdH48L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNTU0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+KyA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj52aXN1YWxpemUoY29sb3JfYmdyLCBkZXB0aF9tbSwgZGV0ZWN0aW9ucyk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNTc0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fbG9hZF9hbmR3YXJtcF95b2xvKCk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNTk0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fb25fbmV3X2NvbG9yX2ZyYW1lKHN0cmVhbSk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNjE0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fb25fbmV3X2RlcHRoX2ZyYW1lKHN0cmVhbSk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNjM0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fZ2V0X2Rpc3RhbmNlX2NvbG9yKGRpc3RfbSk8L3RzcGFuPjwvdGV4dD4KICA8dGV4dCB4PSI0OCIgeT0iNjU0IiBjbGFzcz0ibW9ubyIgZHk9IjAuMzVlbSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCI+PHRzcGFuIGZpbGw9InZhcigtLV90ZXh0LWZhaW50KSI+LSA8L3RzcGFuPjx0c3BhbiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIj5fZHJhd190ZXh0X3dpdGhfYmcoLi4uKTwvdHNwYW4+PC90ZXh0Pgo8L2c+Cjx0ZXh0IHg9IjE2OC40ODg5OTk5OTk5OTk5OCIgeT0iNzMwLjE1IiBmb250LXNpemU9IjExIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXdlaWdodD0iNDAwIiBmaWxsPSJ2YXIoLS1fdGV4dC1tdXRlZCkiIGR5PSIzLjg0OTk5OTk5OTk5OTk5OTYiPmNyZWF0ZXMgJmFtcDsgcmV0dXJuczwvdGV4dD4KPC9zdmc+)

---

### **2. 클래스별 핵심 역할 및 멤버 구조**

#### **(1) `DetectedObject` (데이터 모델 클래스)**

YOLO에 의해 검출된 객체의 2D 시각 정보와 3D 깊이 센서의 거리 측정 결과를 하나로 묶어 전달하는 **데이터 전송 객체(DTO)**입니다.

|멤버 변수|타입|설명|
|---|---|---|
|`class_id` / `class_name`|`int` / `str`|객체 분류 번호 및 이름 (예: `0` / `'person'`, `'car'`)|
|`confidence`|`float`|검출 신뢰도 확률 (0.0 ~ 1.0)|
|`bbox`|`tuple`|바운딩 박스 좌표 `(x1, y1, x2, y2)`|
|`mask`|`np.ndarray`|인스턴스 세그멘테이션 이진 마스크 (객체 외곽 윤곽)|
|`distance_m`|`float`|객체 영역 내부 깊이값의 **중앙값 (대표 거리)**|
|`min_distance_m`|`float`|객체 영역 중 가장 돌출된 **최근접 표면 거리 (하위 5% 백분위수)**|

---

#### **(2) `astraYoloDetecdtor` (메인 통합 관리 클래스)**

Astra 카메라(RGB-D), 멀티스레드 동기화, YOLO 모델 추론, 거리 계산 및 시각화를 총괄합니다.

##### **① 주요 멤버 변수 (Fields)**

- **하드웨어 및 스트림**:
    - `dev`: Astra 카메라 장치 인스턴스
    - `depth_stream`, `color_stream`: OpenNI2 깊이/컬러 비디오 스트림
    - `_is_open`: 센서 및 드라이버 연결 상태 플래그
- **YOLO 모델 관련**:
    - `model`: Ultralytics YOLO 신경망 모델 객체
    - `model_name`, `imgsz`, `conf`, `target_classes`: 추론 설정값
- **멀티스레드 및 동기화 (Event-Driven)**:
    - `_frame_lock`: 콜백 스레드와 메인 스레드 간 데이터 충돌을 막는 상호 배제 락(`Lock`)
    - `_lastest_color`, `_lastest_depth`: 센서 콜백이 실시간 갱신하는 최신 프레임 버퍼
    - `_yolo_thread`, `_yolo_ready`: YOLO 모델 비동기 로딩 스레드 및 준비 완료 플래그
- **안전 거리 임계값**:
    - `danger_dist_m` (0.8m, 빨강 정지), `caution_dist_m` (1.5m, 주황 주의)

##### **② 주요 메서드 (Methods)**

- **생명주기 관리**:
    - `open(async_yolo=True)`: 카메라 연결, 렌즈 정렬(Registration), 이벤트 리스너 등록 및 백그라운드 YOLO 로딩 시작
    - `close()`: 스트림 정지, 리스너 해제, 디바이스 닫기 및 OpenNI2 언로드
- **비동기 이벤트 핸들러 & 스레드**:
    - `_on_new_color_frame(stream)` / `_on_new_depth_frame(stream)`: 새 프레임 도착 시 자동 호출되어 최신 버퍼 갱신
    - `_load_andwarmp_yolo()`: 백그라운드에서 모델 적재 및 Dummy 이미지 1회 워밍업
- **핵심 처리 파이프라인**:
    - `read_frames(timeout_sec)`: 락을 통해 안전하게 최신 RGB 및 mm 단위 Depth 영상 획득
    - `detect(color_bgr, depth_mm)`: YOLO 추론 →\rightarrow→ 마스크/Bbox 내부 깊이값 필터링 →\rightarrow→ `DetectedObject` 생성
    - `visualize(...)`: Bbox, 세그멘테이션 외곽선, 거리 라벨, 상단 배너를 화면에 렌더링




---

### **2. 전체 시스템 파이프라인 (Processing Pipeline)**

![Mermaid diagram](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NzAuNjAzOTk5OTk5OTk5OSAxNjkwLjc5OTk5OTk5OTk5OTciIHdpZHRoPSI2NzAuNjAzOTk5OTk5OTk5OSIgaGVpZ2h0PSIxNjkwLjc5OTk5OTk5OTk5OTciIHN0eWxlPSItLWJnOiNGRkZGRkY7LS1mZzojMUUyOTNCOy0tbGluZTojNjQ3NDhCOy0tbXV0ZWQ6IzQ3NTU2OTstLXN1cmZhY2U6I0Y4RkFGQzstLWJvcmRlcjojQ0JENUUxO2JhY2tncm91bmQ6dmFyKC0tYmcpIj4KPHN0eWxlPgogIEBpbXBvcnQgdXJsKCdodHRwczovL2ZvbnRzLmdvb2dsZWFwaXMuY29tL2NzczI/ZmFtaWx5PUludGVyOndnaHRANDAwOzUwMDs2MDA7NzAwJmFtcDtkaXNwbGF5PXN3YXAnKTsKICB0ZXh0IHsgZm9udC1mYW1pbHk6ICdJbnRlcicsIHN5c3RlbS11aSwgc2Fucy1zZXJpZjsgfQogIHN2ZyB7CiAgICAvKiBEZXJpdmVkIGZyb20gLS1iZyBhbmQgLS1mZyAob3ZlcnJpZGFibGUgdmlhIC0tbGluZSwgLS1hY2NlbnQsIGV0Yy4pICovCiAgICAtLV90ZXh0OiAgICAgICAgICB2YXIoLS1mZyk7CiAgICAtLV90ZXh0LXNlYzogICAgICB2YXIoLS1tdXRlZCwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA2MCUsIHZhcigtLWJnKSkpOwogICAgLS1fdGV4dC1tdXRlZDogICAgdmFyKC0tbXV0ZWQsIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgNDAlLCB2YXIoLS1iZykpKTsKICAgIC0tX3RleHQtZmFpbnQ6ICAgIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgMjUlLCB2YXIoLS1iZykpOwogICAgLS1fbGluZTogICAgICAgICAgdmFyKC0tbGluZSwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA1MCUsIHZhcigtLWJnKSkpOwogICAgLS1fYXJyb3c6ICAgICAgICAgdmFyKC0tYWNjZW50LCBjb2xvci1taXgoaW4gc3JnYiwgdmFyKC0tZmcpIDg1JSwgdmFyKC0tYmcpKSk7CiAgICAtLV9ub2RlLWZpbGw6ICAgICB2YXIoLS1zdXJmYWNlLCBjb2xvci1taXgoaW4gc3JnYiwgdmFyKC0tZmcpIDMlLCB2YXIoLS1iZykpKTsKICAgIC0tX25vZGUtc3Ryb2tlOiAgIHZhcigtLWJvcmRlciwgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSAyMCUsIHZhcigtLWJnKSkpOwogICAgLS1fZ3JvdXAtZmlsbDogICAgdmFyKC0tYmcpOwogICAgLS1fZ3JvdXAtaGRyOiAgICAgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSA1JSwgdmFyKC0tYmcpKTsKICAgIC0tX2lubmVyLXN0cm9rZTogIGNvbG9yLW1peChpbiBzcmdiLCB2YXIoLS1mZykgMTIlLCB2YXIoLS1iZykpOwogICAgLS1fa2V5LWJhZGdlOiAgICAgY29sb3ItbWl4KGluIHNyZ2IsIHZhcigtLWZnKSAxMCUsIHZhcigtLWJnKSk7CiAgfQo8L3N0eWxlPgo8ZGVmcz4KICA8bWFya2VyIGlkPSJhcnJvd2hlYWQiIG1hcmtlcldpZHRoPSI4IiBtYXJrZXJIZWlnaHQ9IjUiIHJlZlg9IjciIHJlZlk9IjIuNSIgb3JpZW50PSJhdXRvIj4KICAgIDxwb2x5Z29uIHBvaW50cz0iMCAwLCA4IDIuNSwgMCA1IiBmaWxsPSJ2YXIoLS1fYXJyb3cpIiBzdHJva2U9InZhcigtLV9hcnJvdykiIHN0cm9rZS13aWR0aD0iMC43NSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgLz4KICA8L21hcmtlcj4KICA8bWFya2VyIGlkPSJhcnJvd2hlYWQtc3RhcnQiIG1hcmtlcldpZHRoPSI4IiBtYXJrZXJIZWlnaHQ9IjUiIHJlZlg9IjEiIHJlZlk9IjIuNSIgb3JpZW50PSJhdXRvLXN0YXJ0LXJldmVyc2UiPgogICAgPHBvbHlnb24gcG9pbnRzPSI4IDAsIDAgMi41LCA4IDUiIGZpbGw9InZhcigtLV9hcnJvdykiIHN0cm9rZT0idmFyKC0tX2Fycm93KSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiBzdHJva2UtbGluZWpvaW49InJvdW5kIiAvPgogIDwvbWFya2VyPgo8L2RlZnM+CjxnIGNsYXNzPSJzdWJncmFwaCIgZGF0YS1pZD0iUGhhc2UxIiBkYXRhLWxhYmVsPSJbUGhhc2UgMV0g7LSI6riw7ZmUICZhbXA7IOu5hOuPmeq4sCDspIDruYQgKF9fZW50ZXJfXykiPgogIDxyZWN0IHg9IjQwIiB5PSI0MCIgd2lkdGg9IjU3NS45MDMiIGhlaWdodD0iMzE3LjQwMDAwMDAwMDAwMDAzIiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ncm91cC1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHJlY3QgeD0iNDAiIHk9IjQwIiB3aWR0aD0iNTc1LjkwMyIgaGVpZ2h0PSIyOCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtaGRyKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHRleHQgeD0iNTIiIHk9IjU0IiBmb250LXNpemU9IjEyIiBmb250LXdlaWdodD0iNjAwIiBmaWxsPSJ2YXIoLS1fdGV4dC1zZWMpIiBkeT0iNC4xOTk5OTk5OTk5OTk5OTkiPltQaGFzZSAxXSDstIjquLDtmZQgJmFtcDsg67mE64+Z6riwIOykgOu5hCAoX19lbnRlcl9fKTwvdGV4dD4KPC9nPgo8ZyBjbGFzcz0ic3ViZ3JhcGgiIGRhdGEtaWQ9IlBoYXNlMiIgZGF0YS1sYWJlbD0iW1BoYXNlIDJdIO2UhOugiOyehCDruYTrj5nquLAg7IiY7IugIj4KICA8cmVjdCB4PSIyNzUuODE1MDAwMDAwMDAwMDUiIHk9IjQxNy40MDAwMDAwMDAwMDAwMyIgd2lkdGg9IjM1NC43ODg5OTk5OTk5OTk5MyIgaGVpZ2h0PSIyMTUuNjAwMDAwMDAwMDAwMDIiIHJ4PSIwIiByeT0iMCIgZmlsbD0idmFyKC0tX2dyb3VwLWZpbGwpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8cmVjdCB4PSIyNzUuODE1MDAwMDAwMDAwMDUiIHk9IjQxNy40MDAwMDAwMDAwMDAwMyIgd2lkdGg9IjM1NC43ODg5OTk5OTk5OTk5MyIgaGVpZ2h0PSIyOCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtaGRyKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHRleHQgeD0iMjg3LjgxNTAwMDAwMDAwMDA1IiB5PSI0MzEuNDAwMDAwMDAwMDAwMDMiIGZvbnQtc2l6ZT0iMTIiIGZvbnQtd2VpZ2h0PSI2MDAiIGZpbGw9InZhcigtLV90ZXh0LXNlYykiIGR5PSI0LjE5OTk5OTk5OTk5OTk5OSI+W1BoYXNlIDJdIO2UhOugiOyehCDruYTrj5nquLAg7IiY7IugPC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJzdWJncmFwaCIgZGF0YS1pZD0iUGhhc2UzIiBkYXRhLWxhYmVsPSJbUGhhc2UgM10gQUkg6rCd7LK0IOqygOy2nCAmYW1wOyDshLjqt7jrqZjthYzsnbTshZgiPgogIDxyZWN0IHg9IjIwMC4wMTg3NSIgeT0iNjkzIiB3aWR0aD0iMjUxLjA0OSIgaGVpZ2h0PSIxMzAuNyIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDxyZWN0IHg9IjIwMC4wMTg3NSIgeT0iNjkzIiB3aWR0aD0iMjUxLjA0OSIgaGVpZ2h0PSIyOCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtaGRyKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHRleHQgeD0iMjEyLjAxODc1IiB5PSI3MDciIGZvbnQtc2l6ZT0iMTIiIGZvbnQtd2VpZ2h0PSI2MDAiIGZpbGw9InZhcigtLV90ZXh0LXNlYykiIGR5PSI0LjE5OTk5OTk5OTk5OTk5OSI+W1BoYXNlIDNdIEFJIOqwneyytCDqsoDstpwgJmFtcDsg7IS46re466mY7YWM7J207IWYPC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJzdWJncmFwaCIgZGF0YS1pZD0iUGhhc2U0IiBkYXRhLWxhYmVsPSJbUGhhc2UgNF0gM0Qg6rmK7J20IOycte2VqSDrsI8g6rGw66asIOy4oeyglSI+CiAgPHJlY3QgeD0iMTYyLjU5ODI1IiB5PSI4ODMuNyIgd2lkdGg9IjMyNS44OSIgaGVpZ2h0PSIyNDkuNCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDxyZWN0IHg9IjE2Mi41OTgyNSIgeT0iODgzLjciIHdpZHRoPSIzMjUuODkiIGhlaWdodD0iMjgiIHJ4PSIwIiByeT0iMCIgZmlsbD0idmFyKC0tX2dyb3VwLWhkcikiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDx0ZXh0IHg9IjE3NC41OTgyNSIgeT0iODk3LjciIGZvbnQtc2l6ZT0iMTIiIGZvbnQtd2VpZ2h0PSI2MDAiIGZpbGw9InZhcigtLV90ZXh0LXNlYykiIGR5PSI0LjE5OTk5OTk5OTk5OTk5OSI+W1BoYXNlIDRdIDNEIOq5iuydtCDsnLXtlakg67CPIOqxsOumrCDsuKHsoJU8L3RleHQ+CjwvZz4KPGcgY2xhc3M9InN1YmdyYXBoIiBkYXRhLWlkPSJQaGFzZTUiIGRhdGEtbGFiZWw9IltQaGFzZSA1XSDsi5zqsIHtmZQg67CPIO2ZlOuptCDstpzroKUgKHZpc3VhbGl6ZSkiPgogIDxyZWN0IHg9IjEzNy40MDQyNTAwMDAwMDAwNSIgeT0iMTE5My4xIiB3aWR0aD0iMzc2LjI3Nzk5OTk5OTk5OTk2IiBoZWlnaHQ9IjIxNS42MDAwMDAwMDAwMDAwMiIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDxyZWN0IHg9IjEzNy40MDQyNTAwMDAwMDAwNSIgeT0iMTE5My4xIiB3aWR0aD0iMzc2LjI3Nzk5OTk5OTk5OTk2IiBoZWlnaHQ9IjI4IiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ncm91cC1oZHIpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8dGV4dCB4PSIxNDkuNDA0MjUwMDAwMDAwMDUiIHk9IjEyMDcuMSIgZm9udC1zaXplPSIxMiIgZm9udC13ZWlnaHQ9IjYwMCIgZmlsbD0idmFyKC0tX3RleHQtc2VjKSIgZHk9IjQuMTk5OTk5OTk5OTk5OTk5Ij5bUGhhc2UgNV0g7Iuc6rCB7ZmUIOuwjyDtmZTrqbQg7Lac66ClICh2aXN1YWxpemUpPC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJzdWJncmFwaCIgZGF0YS1pZD0iUGhhc2U2IiBkYXRhLWxhYmVsPSJbUGhhc2UgNl0g7JWI7KCEIOyekOybkCDtlbTsoJwgKF9fZXhpdF9fKSI+CiAgPHJlY3QgeD0iODQuMDUyMjUwMDAwMDAwMDQiIHk9IjE1MzYuOTk5OTk5OTk5OTk5OCIgd2lkdGg9IjQ4Mi45ODE5OTk5OTk5OTk5IiBoZWlnaHQ9IjExMy44MDAwMDAwMDAwMDAwMSIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDxyZWN0IHg9Ijg0LjA1MjI1MDAwMDAwMDA0IiB5PSIxNTM2Ljk5OTk5OTk5OTk5OTgiIHdpZHRoPSI0ODIuOTgxOTk5OTk5OTk5OSIgaGVpZ2h0PSIyOCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fZ3JvdXAtaGRyKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjEiIC8+CiAgPHRleHQgeD0iOTYuMDUyMjUwMDAwMDAwMDQiIHk9IjE1NTAuOTk5OTk5OTk5OTk5OCIgZm9udC1zaXplPSIxMiIgZm9udC13ZWlnaHQ9IjYwMCIgZmlsbD0idmFyKC0tX3RleHQtc2VjKSIgZHk9IjQuMTk5OTk5OTk5OTk5OTk5Ij5bUGhhc2UgNl0g7JWI7KCEIOyekOybkCDtlbTsoJwgKF9fZXhpdF9fKTwvdGV4dD4KPC9nPgo8cG9seWxpbmUgY2xhc3M9ImVkZ2UiIGRhdGEtZnJvbT0iRCIgZGF0YS10bz0iRSIgZGF0YS1zdHlsZT0ic29saWQiIGRhdGEtYXJyb3ctc3RhcnQ9ImZhbHNlIiBkYXRhLWFycm93LWVuZD0idHJ1ZSIgcG9pbnRzPSI0NjguNTE5LDM0MS40MDAwMDAwMDAwMDAwMyA0NjguNTE5LDM5OS40MDAwMDAwMDAwMDAwMyA0NTMuMjA5NSwzOTkuNDAwMDAwMDAwMDAwMDMgNDUzLjIwOTUwMDAwMDAwMDA1LDQ2MS40MDAwMDAwMDAwMDAwMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgbWFya2VyLWVuZD0idXJsKCNhcnJvd2hlYWQpIiAvPgo8cG9seWxpbmUgY2xhc3M9ImVkZ2UiIGRhdGEtZnJvbT0iRiIgZGF0YS10bz0iRyIgZGF0YS1zdHlsZT0ic29saWQiIGRhdGEtYXJyb3ctc3RhcnQ9ImZhbHNlIiBkYXRhLWFycm93LWVuZD0idHJ1ZSIgcG9pbnRzPSI0NTMuMjA5NTAwMDAwMDAwMDUsNjE3IDQ1My4yMDk1LDY3NSAzNjIuMDUxNDE2NjY2NjY2Nyw2NzUgMzYyLjA1MTQxNjY2NjY2NjcsNzM3IiBmaWxsPSJub25lIiBzdHJva2U9InZhcigtLV9saW5lKSIgc3Ryb2tlLXdpZHRoPSIxIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiIC8+Cjxwb2x5bGluZSBjbGFzcz0iZWRnZSIgZGF0YS1mcm9tPSJHIiBkYXRhLXRvPSJIIiBkYXRhLXN0eWxlPSJzb2xpZCIgZGF0YS1hcnJvdy1zdGFydD0iZmFsc2UiIGRhdGEtYXJyb3ctZW5kPSJ0cnVlIiBwb2ludHM9IjMyNS41NDMyNSw4MDcuNyAzMjUuNTQzMjUsOTI3LjciIGZpbGw9Im5vbmUiIHN0cm9rZT0idmFyKC0tX2xpbmUpIiBzdHJva2Utd2lkdGg9IjEiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIgLz4KPHBvbHlsaW5lIGNsYXNzPSJlZGdlIiBkYXRhLWZyb209IkkiIGRhdGEtdG89IkoiIGRhdGEtc3R5bGU9InNvbGlkIiBkYXRhLWFycm93LXN0YXJ0PSJmYWxzZSIgZGF0YS1hcnJvdy1lbmQ9InRydWUiIHBvaW50cz0iMzI1LjU0MzI1LDExMTcuMTAwMDAwMDAwMDAwMSAzMjUuNTQzMjUwMDAwMDAwMDYsMTIzNy4xIiBmaWxsPSJub25lIiBzdHJva2U9InZhcigtLV9saW5lKSIgc3Ryb2tlLXdpZHRoPSIxIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiIC8+Cjxwb2x5bGluZSBjbGFzcz0iZWRnZSIgZGF0YS1mcm9tPSJLIiBkYXRhLXRvPSJMIiBkYXRhLXN0eWxlPSJzb2xpZCIgZGF0YS1hcnJvdy1zdGFydD0iZmFsc2UiIGRhdGEtYXJyb3ctZW5kPSJ0cnVlIiBkYXRhLWxhYmVsPSLsooXro4wg6rCQ7KeAIiBwb2ludHM9IjMyNS41NDMyNTAwMDAwMDAwNiwxMzkyLjY5OTk5OTk5OTk5OTggMzI1LjU0MzI1LDE1ODAuOTk5OTk5OTk5OTk5OCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgbWFya2VyLWVuZD0idXJsKCNhcnJvd2hlYWQpIiAvPgo8cG9seWxpbmUgY2xhc3M9ImVkZ2UiIGRhdGEtZnJvbT0iQiIgZGF0YS10bz0iRyIgZGF0YS1zdHlsZT0iZG90dGVkIiBkYXRhLWFycm93LXN0YXJ0PSJmYWxzZSIgZGF0YS1hcnJvdy1lbmQ9InRydWUiIGRhdGEtbGFiZWw9IuuhnOuUqSDsmYTro4wg7ZSM656Y6re4Cl95b2xvX3JlYWR5PVRydWUiIHBvaW50cz0iMTgyLjU2NzUsMjM5LjYwMDAwMDAwMDAwMDAyIDE4Mi41Njc1LDU5Mi40MDAwMDAwMDAwMDAxIDE5Ny44NzcsNTkyLjQwMDAwMDAwMDAwMDEgMTk3Ljg3Nyw2NzUgMjg5LjAzNTA4MzMzMzMzMzQsNjc1IDI4OS4wMzUwODMzMzMzMzMzLDczNyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWRhc2hhcnJheT0iNCA0IiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiIC8+Cjxwb2x5bGluZSBjbGFzcz0iZWRnZSIgZGF0YS1mcm9tPSJBIiBkYXRhLXRvPSJCIiBkYXRhLXN0eWxlPSJzb2xpZCIgZGF0YS1hcnJvdy1zdGFydD0iZmFsc2UiIGRhdGEtYXJyb3ctZW5kPSJ0cnVlIiBwb2ludHM9IjMyNS41NDMyNSwxMzcuOCAzMjUuNTQzMjUsMTYxLjggMTgyLjU2NzUsMTYxLjggMTgyLjU2NzUsMTg1LjgiIGZpbGw9Im5vbmUiIHN0cm9rZT0idmFyKC0tX2xpbmUpIiBzdHJva2Utd2lkdGg9IjEiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIgLz4KPHBvbHlsaW5lIGNsYXNzPSJlZGdlIiBkYXRhLWZyb209IkEiIGRhdGEtdG89IkMiIGRhdGEtc3R5bGU9InNvbGlkIiBkYXRhLWFycm93LXN0YXJ0PSJmYWxzZSIgZGF0YS1hcnJvdy1lbmQ9InRydWUiIHBvaW50cz0iMzI1LjU0MzI1LDEzNy44IDMyNS41NDMyNSwxNjEuOCA0NjguNTE5LDE2MS44IDQ2OC41MTksMTg1LjgiIGZpbGw9Im5vbmUiIHN0cm9rZT0idmFyKC0tX2xpbmUpIiBzdHJva2Utd2lkdGg9IjEiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIgLz4KPHBvbHlsaW5lIGNsYXNzPSJlZGdlIiBkYXRhLWZyb209IkMiIGRhdGEtdG89IkQiIGRhdGEtc3R5bGU9InNvbGlkIiBkYXRhLWFycm93LXN0YXJ0PSJmYWxzZSIgZGF0YS1hcnJvdy1lbmQ9InRydWUiIHBvaW50cz0iNDY4LjUxOSwyMzkuNjAwMDAwMDAwMDAwMDIgNDY4LjUxOSwyODcuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgbWFya2VyLWVuZD0idXJsKCNhcnJvd2hlYWQpIiAvPgo8cG9seWxpbmUgY2xhc3M9ImVkZ2UiIGRhdGEtZnJvbT0iRSIgZGF0YS10bz0iRiIgZGF0YS1zdHlsZT0ic29saWQiIGRhdGEtYXJyb3ctc3RhcnQ9ImZhbHNlIiBkYXRhLWFycm93LWVuZD0idHJ1ZSIgcG9pbnRzPSI0NTMuMjA5NTAwMDAwMDAwMDUsNTE1LjIgNDUzLjIwOTUwMDAwMDAwMDA1LDU2My4yIiBmaWxsPSJub25lIiBzdHJva2U9InZhcigtLV9saW5lKSIgc3Ryb2tlLXdpZHRoPSIxIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiIC8+Cjxwb2x5bGluZSBjbGFzcz0iZWRnZSIgZGF0YS1mcm9tPSJIIiBkYXRhLXRvPSJJIiBkYXRhLXN0eWxlPSJzb2xpZCIgZGF0YS1hcnJvdy1zdGFydD0iZmFsc2UiIGRhdGEtYXJyb3ctZW5kPSJ0cnVlIiBwb2ludHM9IjMyNS41NDMyNSw5OTguNDAwMDAwMDAwMDAwMSAzMjUuNTQzMjUsMTA0Ni40IiBmaWxsPSJub25lIiBzdHJva2U9InZhcigtLV9saW5lKSIgc3Ryb2tlLXdpZHRoPSIxIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiIC8+Cjxwb2x5bGluZSBjbGFzcz0iZWRnZSIgZGF0YS1mcm9tPSJKIiBkYXRhLXRvPSJLIiBkYXRhLXN0eWxlPSJzb2xpZCIgZGF0YS1hcnJvdy1zdGFydD0iZmFsc2UiIGRhdGEtYXJyb3ctZW5kPSJ0cnVlIiBwb2ludHM9IjMyNS41NDMyNTAwMDAwMDAwNiwxMjkwLjg5OTk5OTk5OTk5OTkgMzI1LjU0MzI1MDAwMDAwMDA2LDEzMzguODk5OTk5OTk5OTk5OSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ2YXIoLS1fbGluZSkiIHN0cm9rZS13aWR0aD0iMSIgbWFya2VyLWVuZD0idXJsKCNhcnJvd2hlYWQpIiAvPgo8ZyBjbGFzcz0iZWRnZS1sYWJlbCIgZGF0YS1mcm9tPSJLIiBkYXRhLXRvPSJMIiBkYXRhLWxhYmVsPSLsooXro4wg6rCQ7KeAIj4KICA8cmVjdCB4PSIyOTIuMDQzMjUiIHk9IjE0NTcuNjk5OTk5OTk5OTk5OCIgd2lkdGg9IjY2Ljk1MiIgaGVpZ2h0PSIzMC4zIiByeD0iMiIgcnk9IjIiIGZpbGw9InZhcigtLWJnKSIgc3Ryb2tlPSJ2YXIoLS1faW5uZXItc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIxIiAvPgogIDx0ZXh0IHg9IjMyNS41MTkyNSIgeT0iMTQ3Mi44NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCIgZmlsbD0idmFyKC0tX3RleHQtc2VjKSIgZHk9IjMuODQ5OTk5OTk5OTk5OTk5NiI+7KKF66OMIOqwkOyngDwvdGV4dD4KPC9nPgo8ZyBjbGFzcz0iZWRnZS1sYWJlbCIgZGF0YS1mcm9tPSJCIiBkYXRhLXRvPSJHIiBkYXRhLWxhYmVsPSLroZzrlKkg7JmE66OMIO2UjOuemOq3uApfeW9sb19yZWFkeT1UcnVlIj4KICA8cmVjdCB4PSIxNDMuODc3IiB5PSI1OTkuNDAwMDAwMDAwMDAwMSIgd2lkdGg9IjEwNy45MzgiIGhlaWdodD0iNDQuNiIgcng9IjIiIHJ5PSIyIiBmaWxsPSJ2YXIoLS1iZykiIHN0cm9rZT0idmFyKC0tX2lubmVyLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMSIgLz4KICA8dGV4dCB4PSIxOTcuODQ2IiB5PSI2MjEuNyIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMSIgZm9udC13ZWlnaHQ9IjQwMCIgZmlsbD0idmFyKC0tX3RleHQtc2VjKSI+PHRzcGFuIHg9IjE5Ny44NDYiIGR5PSItMy4zMDAwMDAwMDAwMDAwMDA3Ij7roZzrlKkg7JmE66OMIO2UjOuemOq3uDwvdHNwYW4+PHRzcGFuIHg9IjE5Ny44NDYiIGR5PSIxNC4zIj5feW9sb19yZWFkeT1UcnVlPC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IkEiIGRhdGEtbGFiZWw9IkNvbnRleHQgTWFuYWdlciDsp4TsnoUKKHdpdGggYXN0cmFZb2xvRGV0ZWNkdG9yKSIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIyMzAuODM4NzUwMDAwMDAwMDMiIHk9Ijg0IiB3aWR0aD0iMTg5LjQwODk5OTk5OTk5OTk2IiBoZWlnaHQ9IjUzLjgwMDAwMDAwMDAwMDAwNCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMzI1LjU0MzI1IiB5PSIxMTAuOSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iLTMuOTAwMDAwMDAwMDAwMDAxMiI+Q29udGV4dCBNYW5hZ2VyIOynhOyehTwvdHNwYW4+PHRzcGFuIHg9IjMyNS41NDMyNSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+KHdpdGggYXN0cmFZb2xvRGV0ZWNkdG9yKTwvdHNwYW4+PC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJub2RlIiBkYXRhLWlkPSJCIiBkYXRhLWxhYmVsPSJXb3JrZXIgVGhyZWFkOiBZT0xPIOu5hOuPmeq4sCDroZzrk5wKKOqwgOykkey5mCDsoIHsnqwgKyBEdW1teSAx7ZqMIOybjOuwjeyXhSkiIGRhdGEtc2hhcGU9InJlY3RhbmdsZSI+CiAgPHJlY3QgeD0iNTYiIHk9IjE4NS44IiB3aWR0aD0iMjUzLjEzNDk5OTk5OTk5OTk2IiBoZWlnaHQ9IjUzLjgwMDAwMDAwMDAwMDAwNCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMTgyLjU2NzUiIHk9IjIxMi43MDAwMDAwMDAwMDAwMiIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iMTgyLjU2NzUiIGR5PSItMy45MDAwMDAwMDAwMDAwMDEyIj5Xb3JrZXIgVGhyZWFkOiBZT0xPIOu5hOuPmeq4sCDroZzrk5w8L3RzcGFuPjx0c3BhbiB4PSIxODIuNTY3NSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+KOqwgOykkey5mCDsoIHsnqwgKyBEdW1teSAx7ZqMIOybjOuwjeyXhSk8L3RzcGFuPjwvdGV4dD4KPC9nPgo8ZyBjbGFzcz0ibm9kZSIgZGF0YS1pZD0iQyIgZGF0YS1sYWJlbD0iTWFpbiBUaHJlYWQ6IOy5tOuplOudvCDrsI8g7Iqk7Yq466a8IOyYpO2UiAooRGVwdGggJmFtcDsgQ29sb3IgNjQweDQ4MCBAIDMwZnBzKSIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIzMzcuMTM1IiB5PSIxODUuOCIgd2lkdGg9IjI2Mi43NjgwMDAwMDAwMDAwMyIgaGVpZ2h0PSI1My44MDAwMDAwMDAwMDAwMDQiIHJ4PSIwIiByeT0iMCIgZmlsbD0idmFyKC0tX25vZGUtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiAvPgogIDx0ZXh0IHg9IjQ2OC41MTkiIHk9IjIxMi43MDAwMDAwMDAwMDAwMiIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iNDY4LjUxOSIgZHk9Ii0zLjkwMDAwMDAwMDAwMDAwMTIiPk1haW4gVGhyZWFkOiDsubTrqZTrnbwg67CPIOyKpO2KuOumvCDsmKTtlIg8L3RzcGFuPjx0c3BhbiB4PSI0NjguNTE5IiBkeT0iMTYuOTAwMDAwMDAwMDAwMDAyIj4oRGVwdGggJmFtcDsgQ29sb3IgNjQweDQ4MCBAIDMwZnBzKTwvdHNwYW4+PC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJub2RlIiBkYXRhLWlkPSJEIiBkYXRhLWxhYmVsPSJEZXB0aC10by1Db2xvciBIL1cg64+Z6riw7ZmUCiZhbXA7IOu5hOuPmeq4sCDsnbTrsqTtirgg66as7Iqk64SIIOuTseuhnSIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIzNTcuODgzMDAwMDAwMDAwMDQiIHk9IjI4Ny42IiB3aWR0aD0iMjIxLjI3MTk5OTk5OTk5OTk2IiBoZWlnaHQ9IjUzLjgwMDAwMDAwMDAwMDAwNCIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iNDY4LjUxOSIgeT0iMzE0LjUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTMiIGZvbnQtd2VpZ2h0PSI1MDAiIGZpbGw9InZhcigtLV90ZXh0KSI+PHRzcGFuIHg9IjQ2OC41MTkiIGR5PSItMy45MDAwMDAwMDAwMDAwMDEyIj5EZXB0aC10by1Db2xvciBIL1cg64+Z6riw7ZmUPC90c3Bhbj48dHNwYW4geD0iNDY4LjUxOSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+JmFtcDsg67mE64+Z6riwIOydtOuypO2KuCDrpqzsiqTrhIgg65Ox66GdPC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IkUiIGRhdGEtbGFiZWw9Ik9wZW5OSTIgQy1UaHJlYWQg7L2c67CxCihfb25fbmV3X2NvbG9yX2ZyYW1lIC8gX29uX25ld19kZXB0aF9mcmFtZSkiIGRhdGEtc2hhcGU9InJlY3RhbmdsZSI+CiAgPHJlY3QgeD0iMjkxLjgxNTAwMDAwMDAwMDA1IiB5PSI0NjEuNDAwMDAwMDAwMDAwMDMiIHdpZHRoPSIzMjIuNzg4OTk5OTk5OTk5OTMiIGhlaWdodD0iNTMuODAwMDAwMDAwMDAwMDA0IiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ub2RlLWZpbGwpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMC43NSIgLz4KICA8dGV4dCB4PSI0NTMuMjA5NTAwMDAwMDAwMDUiIHk9IjQ4OC4zIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNTAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiPjx0c3BhbiB4PSI0NTMuMjA5NTAwMDAwMDAwMDUiIGR5PSItMy45MDAwMDAwMDAwMDAwMDEyIj5PcGVuTkkyIEMtVGhyZWFkIOy9nOuwsTwvdHNwYW4+PHRzcGFuIHg9IjQ1My4yMDk1MDAwMDAwMDAwNSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+KF9vbl9uZXdfY29sb3JfZnJhbWUgLyBfb25fbmV3X2RlcHRoX2ZyYW1lKTwvdHNwYW4+PC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJub2RlIiBkYXRhLWlkPSJGIiBkYXRhLWxhYmVsPSJNdXRleCBMb2NrIOq4sOuwmCDstZzsi6Ag7ZSE66CI7J6EIOqwseyLoAoocmVhZF9mcmFtZXMgLSZndDsgQkdSIOy7rOufrCAmYW1wOyBtbSBEZXB0aCkiIGRhdGEtc2hhcGU9InJlY3RhbmdsZSI+CiAgPHJlY3QgeD0iMzIwLjcxNDAwMDAwMDAwMDA2IiB5PSI1NjMuMiIgd2lkdGg9IjI2NC45OTEiIGhlaWdodD0iNTMuODAwMDAwMDAwMDAwMDA0IiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ub2RlLWZpbGwpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMC43NSIgLz4KICA8dGV4dCB4PSI0NTMuMjA5NTAwMDAwMDAwMDUiIHk9IjU5MC4xIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNTAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiPjx0c3BhbiB4PSI0NTMuMjA5NTAwMDAwMDAwMDUiIGR5PSItMy45MDAwMDAwMDAwMDAwMDEyIj5NdXRleCBMb2NrIOq4sOuwmCDstZzsi6Ag7ZSE66CI7J6EIOqwseyLoDwvdHNwYW4+PHRzcGFuIHg9IjQ1My4yMDk1MDAwMDAwMDAwNSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+KHJlYWRfZnJhbWVzIC0mZ3Q7IEJHUiDsu6zrn6wgJmFtcDsgbW0gRGVwdGgpPC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IkciIGRhdGEtbGFiZWw9IllPTE8xMS1zZWcg7LaU66GgIChkZXRlY3QpCi0gQm91bmRpbmcgQm94ICh4MSwgeTEsIHgyLCB5MikKLSDtlL3shYAg64uo7JyEIEJpbmFyeSBNYXNrIOy2lOy2nCIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIyMTYuMDE4NzUiIHk9IjczNyIgd2lkdGg9IjIxOS4wNDkiIGhlaWdodD0iNzAuNyIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMzI1LjU0MzI1IiB5PSI3NzIuMzUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTMiIGZvbnQtd2VpZ2h0PSI1MDAiIGZpbGw9InZhcigtLV90ZXh0KSI+PHRzcGFuIHg9IjMyNS41NDMyNSIgZHk9Ii0xMi4zNTAwMDAwMDAwMDAwMDEiPllPTE8xMS1zZWcg7LaU66GgIChkZXRlY3QpPC90c3Bhbj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iMTYuOTAwMDAwMDAwMDAwMDAyIj4tIEJvdW5kaW5nIEJveCAoeDEsIHkxLCB4MiwgeTIpPC90c3Bhbj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iMTYuOTAwMDAwMDAwMDAwMDAyIj4tIO2UveyFgCDri6jsnIQgQmluYXJ5IE1hc2sg7LaU7LacPC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IkgiIGRhdGEtbGFiZWw9IuqwneyytCDsmIHsl60g646B7IqkIO2VhO2EsOungQotIE1hc2sg64K067aAKOuYkOuKlCBCYm94IOykkeyVmSkg7ZS97IWA66eMIOy2lOy2nAotIOycoO2aqCDrspTsnIQoMC4zNW1+NS4wbSkg7ZWE7YSw66eBIiBkYXRhLXNoYXBlPSJyZWN0YW5nbGUiPgogIDxyZWN0IHg9IjE3OC41OTgyNSIgeT0iOTI3LjciIHdpZHRoPSIyOTMuODkiIGhlaWdodD0iNzAuNyIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMzI1LjU0MzI1IiB5PSI5NjMuMDUwMDAwMDAwMDAwMSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iLTEyLjM1MDAwMDAwMDAwMDAwMSI+6rCd7LK0IOyYgeyXrSDrjoHsiqQg7ZWE7YSw66eBPC90c3Bhbj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iMTYuOTAwMDAwMDAwMDAwMDAyIj4tIE1hc2sg64K067aAKOuYkOuKlCBCYm94IOykkeyVmSkg7ZS97IWA66eMIOy2lOy2nDwvdHNwYW4+PHRzcGFuIHg9IjMyNS41NDMyNSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+LSDsnKDtmqgg67KU7JyEKDAuMzVtfjUuMG0pIO2VhO2EsOungTwvdHNwYW4+PC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJub2RlIiBkYXRhLWlkPSJJIiBkYXRhLWxhYmVsPSLqsbDrpqwg7IKw7LacICjrhbjsnbTspogg7Ja17KCcKQotIOuMgO2RnCDqsbDrpqw6IOykkeyVmeqwkiAoTWVkaWFuKQotIOy1nOq3vOygkSDqsbDrpqw6IO2VmOychCA1JSDrsLHrtoTsnITsiJgiIGRhdGEtc2hhcGU9InJlY3RhbmdsZSI+CiAgPHJlY3QgeD0iMjA2LjAxNTI1IiB5PSIxMDQ2LjQiIHdpZHRoPSIyMzkuMDU1OTk5OTk5OTk5OTgiIGhlaWdodD0iNzAuNyIgcng9IjAiIHJ5PSIwIiBmaWxsPSJ2YXIoLS1fbm9kZS1maWxsKSIgc3Ryb2tlPSJ2YXIoLS1fbm9kZS1zdHJva2UpIiBzdHJva2Utd2lkdGg9IjAuNzUiIC8+CiAgPHRleHQgeD0iMzI1LjU0MzI1IiB5PSIxMDgxLjc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNTAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiPjx0c3BhbiB4PSIzMjUuNTQzMjUiIGR5PSItMTIuMzUwMDAwMDAwMDAwMDAxIj7qsbDrpqwg7IKw7LacICjrhbjsnbTspogg7Ja17KCcKTwvdHNwYW4+PHRzcGFuIHg9IjMyNS41NDMyNSIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+LSDrjIDtkZwg6rGw66asOiDspJHslZnqsJIgKE1lZGlhbik8L3RzcGFuPjx0c3BhbiB4PSIzMjUuNTQzMjUiIGR5PSIxNi45MDAwMDAwMDAwMDAwMDIiPi0g7LWc6re87KCRIOqxsOumrDog7ZWY7JyEIDUlIOuwseu2hOychOyImDwvdHNwYW4+PC90ZXh0Pgo8L2c+CjxnIGNsYXNzPSJub2RlIiBkYXRhLWlkPSJKIiBkYXRhLWxhYmVsPSLsnITtl5jrj4Trs4Qg7IOJ7IOBIEJib3ggJmFtcDsg66eI7Iqk7YGsIENvbnRvdXIg66CM642U66eBCuqxsOumrCDrnbzrsqgg67CPIOyDgeuLqCDsg4Htg5zrsJQoRlBTLCDqsJ3ssrTsiJgpIOyYpOuyhOugiOydtCIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIxNTMuNDA0MjUwMDAwMDAwMDUiIHk9IjEyMzcuMSIgd2lkdGg9IjM0NC4yNzc5OTk5OTk5OTk5NiIgaGVpZ2h0PSI1My44MDAwMDAwMDAwMDAwMDQiIHJ4PSIwIiByeT0iMCIgZmlsbD0idmFyKC0tX25vZGUtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiAvPgogIDx0ZXh0IHg9IjMyNS41NDMyNTAwMDAwMDAwNiIgeT0iMTI2NCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iMzI1LjU0MzI1MDAwMDAwMDA2IiBkeT0iLTMuOTAwMDAwMDAwMDAwMDAxMiI+7JyE7ZeY64+E67OEIOyDieyDgSBCYm94ICZhbXA7IOuniOyKpO2BrCBDb250b3VyIOugjOuNlOungTwvdHNwYW4+PHRzcGFuIHg9IjMyNS41NDMyNTAwMDAwMDAwNiIgZHk9IjE2LjkwMDAwMDAwMDAwMDAwMiI+6rGw66asIOudvOuyqCDrsI8g7IOB64uoIOyDge2DnOuwlChGUFMsIOqwneyytOyImCkg7Jik67KE66CI7J20PC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IksiIGRhdGEtbGFiZWw9Ik9wZW5DViDtmZTrqbQg7ZGc7IucIChjdjIuaW1zaG93KQrtgqTrs7Trk5wocS9FU0MvbSkg67CPIOuniOyasOyKpCBbWF0g67KE7Yq8IOqwkOyngCIgZGF0YS1zaGFwZT0icmVjdGFuZ2xlIj4KICA8cmVjdCB4PSIxODAuNDUwNzUwMDAwMDAwMDYiIHk9IjEzMzguODk5OTk5OTk5OTk5OSIgd2lkdGg9IjI5MC4xODQ5OTk5OTk5OTk5NSIgaGVpZ2h0PSI1My44MDAwMDAwMDAwMDAwMDQiIHJ4PSIwIiByeT0iMCIgZmlsbD0idmFyKC0tX25vZGUtZmlsbCkiIHN0cm9rZT0idmFyKC0tX25vZGUtc3Ryb2tlKSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiAvPgogIDx0ZXh0IHg9IjMyNS41NDMyNTAwMDAwMDAwNiIgeT0iMTM2NS44IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEzIiBmb250LXdlaWdodD0iNTAwIiBmaWxsPSJ2YXIoLS1fdGV4dCkiPjx0c3BhbiB4PSIzMjUuNTQzMjUwMDAwMDAwMDYiIGR5PSItMy45MDAwMDAwMDAwMDAwMDEyIj5PcGVuQ1Yg7ZmU66m0IO2RnOyLnCAoY3YyLmltc2hvdyk8L3RzcGFuPjx0c3BhbiB4PSIzMjUuNTQzMjUwMDAwMDAwMDYiIGR5PSIxNi45MDAwMDAwMDAwMDAwMDIiPu2CpOuztOuTnChxL0VTQy9tKSDrsI8g66eI7Jqw7IqkIFtYXSDrsoTtirwg6rCQ7KeAPC90c3Bhbj48L3RleHQ+CjwvZz4KPGcgY2xhc3M9Im5vZGUiIGRhdGEtaWQ9IkwiIGRhdGEtbGFiZWw9InNlbGYuY2xvc2UoKSDsnpDrj5kg7JmE7KO8CihMaXN0ZW5lciDtlbTsoJwgLSZndDsgU3RyZWFtIFN0b3AvQ2xvc2UgLSZndDsgRGV2aWNlIENsb3NlIC0mZ3Q7IE9wZW5OSSBVbmxvYWQpIiBkYXRhLXNoYXBlPSJyZWN0YW5nbGUiPgogIDxyZWN0IHg9IjEwMC4wNTIyNTAwMDAwMDAwNCIgeT0iMTU4MC45OTk5OTk5OTk5OTk4IiB3aWR0aD0iNDUwLjk4MTk5OTk5OTk5OTkiIGhlaWdodD0iNTMuODAwMDAwMDAwMDAwMDA0IiByeD0iMCIgcnk9IjAiIGZpbGw9InZhcigtLV9ub2RlLWZpbGwpIiBzdHJva2U9InZhcigtLV9ub2RlLXN0cm9rZSkiIHN0cm9rZS13aWR0aD0iMC43NSIgLz4KICA8dGV4dCB4PSIzMjUuNTQzMjUiIHk9IjE2MDcuODk5OTk5OTk5OTk5OSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMyIgZm9udC13ZWlnaHQ9IjUwMCIgZmlsbD0idmFyKC0tX3RleHQpIj48dHNwYW4geD0iMzI1LjU0MzI1IiBkeT0iLTMuOTAwMDAwMDAwMDAwMDAxMiI+c2VsZi5jbG9zZSgpIOyekOuPmSDsmYTso7w8L3RzcGFuPjx0c3BhbiB4PSIzMjUuNTQzMjUiIGR5PSIxNi45MDAwMDAwMDAwMDAwMDIiPihMaXN0ZW5lciDtlbTsoJwgLSZndDsgU3RyZWFtIFN0b3AvQ2xvc2UgLSZndDsgRGV2aWNlIENsb3NlIC0mZ3Q7IE9wZW5OSSBVbmxvYWQpPC90c3Bhbj48L3RleHQ+CjwvZz4KPC9zdmc+)

---

### **3. 파이프라인 단계별 세부 동작**

#### **Phase 1. 초기화 및 비동기 준비 (Line 199~320)**

1. **백그라운드 스레드**: `_load_andwarmp_yolo()`가 가중치 파일(`yolo11n-seg.pt`)을 불러오고, 더미(Dummy) 이미지로 사전에 1회 추론(Warm-up)하여 첫 프레임 연산 지연(Cold Start)을 방지합니다.
2. **카메라 오픈**: OpenNI2를 초기화하고 Depth 및 Color 스트림을 30fps 모드로 시작합니다. (비정상 종료 대비 0.5초 안정화 및 3회 재시도 로직 적용)
3. **하드웨어 렌즈 정렬(Registration)**: 물리적으로 떨어져 있는 RGB 렌즈와 Depth 렌즈의 광축 차이를 보정하여 픽셀 좌표계를 1:1로 일치시킵니다.

#### **Phase 2. 이벤트 기반 프레임 취득 (Line 323~360, Line 440~470)**

1. 카메라 센서가 새 프레임을 감지하면 OpenNI2 C-Thread가 `_on_new_color_frame`, `_on_new_depth_frame` 콜백을 즉시 실행합니다.
2. `threading.Lock()`을 사용하여 메인 루프와 충돌 없이 항상 가장 최신의 BGR 컬러 영상과 mm 단위 uint16 Depth 배열을 공유 버퍼에 갱신합니다.

#### **Phase 3. 2D AI 인스턴스 세그멘테이션 (Line 475~545)**

1. YOLO 모델이 준비되기 전(`_yolo_ready = False`)에는 카메라 영상만 먼저 부드럽게 출력하여 멈춤 현상을 없앱니다.
2. 모델 준비 완료 후, 실시간 BGR 영상에서 타겟 객체(보행자, 차량 등)를 탐지하고 사각형 박스(Bbox) 및 객체 모양 그대로의 2차원 이진 마스크(`mask_bool`)를 추출합니다.

#### **Phase 4. 3D 공간 깊이 융합 및 거리 측정 (Line 520~560)**

1. **마스크 기반 ROI 깊이 추출**:
    - 세그멘테이션 마스크가 참(`True`)인 픽셀 좌표의 깊이값만 가져오므로, 객체 뒤편의 벽이나 도로 노면이 섞여 거리가 왜곡되는 문제를 원천 차단합니다.
    - (마스크가 없는 경우 Bbox 내부 중앙 50% 영역을 샘플링하여 대체)
2. **이상치 및 노이즈 필터링**:
    - Astra 센서 유효 측정 구간(0.35m ~ 5.0m) 밖의 노이즈 픽셀을 제거합니다.
3. **통계적 거리 산출**:
    - **대표 거리 (`distance_m`)**: 중앙값(`Median`)을 사용하여 외곽 노이즈에 안정적인 거리 측정
    - **돌출 최근접 거리 (`min_distance_m`)**: 단순 최솟값 대신 **하위 5% 백분위수**를 취해 센서 스펙클 튐 노이즈를 거르고 가장 가까운 표면 거리를 산출

#### **Phase 5. 시각화 및 UI 출력 (Line 580~650, Line 717~780)**

1. **위험도별 컬러 코딩**: 0.8m 이하 빨간색(DANGER), 1.5m 이하 주황색(CAUTION), 그 이상 초록색(SAFE)으로 Bbox와 윤곽선을 표시합니다.
2. **세그멘테이션 윤곽선(Contour)** 및 라벨(`person 0.92 | 1.35m (135cm)`) 렌더링.
3. 컬러 영상과 Depth 영상을 좌우 수평 병합(`np.hstack`)하여 실시간 FPS와 객체 수를 하단 상태바에 출력합니다.
4. 키보드(`q`/`ESC` 종료, `m` 마스크 온오프) 및 마우스 창 닫기(`[X]`) 버튼 이벤트를 실시간 감지합니다.

#### **Phase 6. 안전 자원 해제 (Line 391~450)**

- `with` 문을 빠져나갈 때 `__exit__()`가 자동으로 `close()`를 호출합니다.
- **`Listener 해제` →\rightarrow→ `Stream Stop` →\rightarrow→ `Stream Close` →\rightarrow→ `Device Close` →\rightarrow→ `OpenNI2 Unload`**를 개별 `try-except`로 완전히 격리 실행하여, 어떠한 상황에서도 USB 디바이스가 잠기지 않고 100% 안전하게 닫히도록 보장합니다.