


## 수업목표

-  OpenCV만으로 카메라 제어하기 - 거리와 장애물 파악하여 방향선택
- 

## 실습파일

- as1118_1.py




![[Pasted image 20261118153519.png]]

전체소스
```python
#------------------------------------------
#filename : as1118_1.py
#------------------------------------------
#
# asstr + Opencv + YOLO
#
#

import traceback
import ctypes
import os
import threading
import cv2
import numpy as np
from openni import openni2
from openni import _openni2 as c_api

OPENNI_PATH = 'C:/work_jackson/OpenNI_2.3.0.86/samples/bin' 

# Frame 크기
FRAME_W = 640
FRAME_H = 480

# Astra 센서 거리 측정 범위(mm 단위)
MIN_VALID_MM = 350    # 35cm (초근접 사각지대 노이즈 제외)  -> H/W 센서 사용! ( 초음파...)
MAX_VALID_MM = 5000   # 5m (원거리 노이즈 제외)  

# 전방 위험 / 주의 거리 기준(m 단위)
DANGER_DIST_M = 0.8   # 0.8m 이하 -> 빨간색 위험(STOP)
CAUTION_DIST_M = 1.5  # 1.5m 이하 -> 노락색 주의(SLOW)

# 전방 화면을 3개의 ROI 영역으로 나눔(좌측/중간/우측)
ZONE_Y_TOP = int(FRAME_H * 0.20)    # 천장 영역 20% 제외
ZONE_Y_BOT = int(FRAME_H * 0.78)    # 바닥 노면 22% 제외
ZONE_X_SPLIT = [0, FRAME_W // 3, (FRAME_W * 2) // 3, FRAME_W]    # 3등분
ZONE_NAMES =['LEFT','CENTER','RIGHT']

def init_openni2():
    if os.path.exists(OPENNI_PATH):
        os.chdir(OPENNI_PATH)
        openni2.initialize(OPENNI_PATH)
    else:
        openni2.initialize()

# 지정된 구역내 유효한 거리값들 중 가장 가까운 장애물 거리 측정
def get_zone_min_distance_m(depth_mm, x1, y1, x2, y2):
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


def get_status_color_and_label(dist_m):
    if dist_m is None:
        return (160, 160, 150), 'NO DATA'
    
    if dist_m <= DANGER_DIST_M:
        return  (0, 0, 255), 'DANGER'
    elif dist_m <= CAUTION_DIST_M:
        return  (0, 200, 255), 'CAUTION'
    else:
        return  (0, 220, 0), 'SAFE'


#----------------------------
# 화면 위에 텍스트 출력
#----------------------------
def draw_text_outline(img, text, pos, scale=0.55, color=(255,255,255), thickness=2):
    # 텍스트를 선명하게 출력하기 위해 이중으로
    cv2.putText(img, text, pos, cv2.FONT_HERSHEY_SIMPLEX ,scale, (0,0,0), thickness+2, cv2.LINE_AA)
    cv2.putText(img, text, pos, cv2.FONT_HERSHEY_SIMPLEX ,scale, color, thickness, cv2.LINE_AA)

def color_new_frame(stream):
    pass

def depth_new_frame(stream):
    pass

#----------------------------
# Main 루프
#----------------------------
def main():

    init_openni2()
    dev = None
    depth_stream = None
    color_stream = None

    try:
        dev = openni2.Device.open_any()
        # depth stream 시작
        if not dev.has_sensor(c_api.OniSensorType.ONI_SENSOR_DEPTH):
            print("depth sensor 에러")
            return
        
        depth_stream = dev.create_depth_stream()
        depth_stream.set_video_mode(c_api.OniVideoMode(
                pixelFormat=c_api.OniPixelFormat.ONI_PIXEL_FORMAT_DEPTH_1_MM,
                resolutionX=FRAME_W,
                resolutionY=FRAME_H,
                fps=30
            ))
        depth_stream.start()

        # color stream 시작
        if dev.has_sensor(c_api.OniSensorType.ONI_SENSOR_COLOR):
            color_stream = dev.create_color_stream()
            if color_stream is not None:
                color_stream.set_video_mode(c_api.OniVideoMode(
                        pixelFormat=c_api.OniPixelFormat.ONI_PIXEL_FORMAT_RGB888,
                        resolutionX=FRAME_W,
                        resolutionY=FRAME_H,
                        fps=30
                    ))
                color_stream.start()
            else:
                print('color 센서 에러.. Depth 센서 단독 실행')

        # RGB 영상과 Depth 영상의 픽셀 좌표를 맞추기 위해 렌즈 센서 촬영 시간을 동기화함.
        try:
            dev.set_depth_color_sync_enabled(True)
            dev.set_image_registration_mode(openni2.IMAGE_REGISTRATION_DEPTH_TO_COLOR)
        except Exception as e:
            print('Depth to Color H/W 동기화 미지원')
            
        win_name = 'Vehicle distance( Left:RGB | right:EPTH)'
        cv2.namedWindow(win_name, cv2.WINDOW_NORMAL)
        cv2.resizeWindow(win_name, FRAME_W*2  if color_stream else FRAME_W, FRAME_H)
        print('앱 종료:q, ESC')

        while True:
            df = depth_stream.read_frame()
            d_buf = df.get_buffer_as_uint16()
            d_arr = np.frombuffer(d_buf, dtype=np.uint16).reshape((df.height, df.width)).copy()
            # 데이터 포맷이 ONI_PIXEL_FORMAT_DEPTH_100_UM 이면 mm으로 변경
            if df.videoMode.pixelFormat == c_api.OniPixelFormat.ONI_PIXEL_FORMAT_DEPTH_100_UM:
                d_arr = (d_arr.astype(np.flost32)*0.1).astype(np.uint16)
            # 좌/우 반전 시킴
            d_arr = cv2.flip(d_arr, 1)
            # 유효한 픽셀 값들을 색상 정보(COLORMAP_TURBO) 적용 - 0~5ㅡ 범위 사용
            valid_vis = np.where(d_arr>0, np.clip(d_arr, 0, MAX_VALID_MM), 0).astype(np.float32)
            depth_bgr = cv2.applyColorMap(
                cv2.convertScaleAbs(valid_vis, alpha=255.0 / float(MAX_VALID_MM)),
                cv2.COLORMAP_TURBO
            )
            # 측정 불가: 사각지대, 유리, 적외선 반사 실패 -> 어두운 회색 처리(H/W 처리 필요 1)
            depth_bgr[d_arr == 0] = (30, 30, 30)
      
            # color 프레임 정보 읽기
            if color_stream is not None:
                cf = color_stream.read_frame()
                c_buf = cf.get_buffer_as_triplet()
                rgb = np.frombuffer(c_buf, dtype=np.uint8).reshape(cf.height, cf.width,3).copy()
                color_bgr = cv2.cvtColor(rgb, cv2.COLOR_RGB2BGR)
                color_bgr = cv2.flip(color_bgr, 1)
            else:
                color_bgr = depth_bgr.copy()
            
            # 3개의 ROI 영역에 대한 최소 장애물 거리 계산 및 시각화
            zone_dists = []
            for i, zname in enumerate(ZONE_NAMES):

                # 거리 정보, 픽셀 정보
                x1, x2 = ZONE_X_SPLIT[i], ZONE_X_SPLIT[i+1]                
                dist_m, min_pt = get_zone_min_distance_m(d_arr, x1+4, ZONE_Y_TOP, x2-4, ZONE_Y_BOT)   # 수평으로 3등분하여 각 영역별 ROI내에서 거리, 좌표 걔산
                zone_dists.append(dist_m)

                # 거리에 맞는 색상 정보와 라벨명
                z_color, z_lebel = get_status_color_and_label(dist_m)

                for img in (color_bgr, depth_bgr):
                    cv2.rectangle(img, (x1+2, ZONE_Y_TOP), (x2-2, ZONE_Y_BOT), z_color, 2)

                    dist_str =  f'MIN {dist_m}m  ({dist_m*100:.0f} cm)' if dist_m is not None else '---'
                    draw_text_outline(img, f'{zname}:{z_lebel}', 
                        (x1+10, ZONE_Y_TOP+24), 0.50, z_color, 2)

                    draw_text_outline(img, dist_str, 
                        (x1+10, ZONE_Y_TOP+50), 0.50, (255,255,255), 2)
                    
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
                cv2.rectangle(color_bgr, (0,0), (FRAME_W-1, FRAME_H-1), (0,0,255), 0)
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
            
            cv2.rectangle(color_bgr, (0,0), (FRAME_W, 42),banner_bg, -1)
            draw_text_outline(color_bgr, banner_text, (12, 28), 0.62, (255,255,255), 2)

            # RGB, Depth 영상 출력 및 키 입력 처리
            draw_text_outline(depth_bgr, '0.35,(blue) -> 5.0m(Red)', (12, 28), 0.55, (255,255,255), 2)

            combined  = np.vstack((color_bgr, depth_bgr)) if color_stream is not None else depth_bgr

            cv2.imshow(win_name, combined)
            key = cv2.waitKey(1) & 0xFF
            if key == 27 or key == ord('q') :
                break

        # end of === while ===================
            
    except KeyboardInterrupt:
        print('프로그램 강제 종료함.')
    except Exception as e :
        print('실행중 에러 발생: ', e)
        print(traceback.format_exc())
    finally:
        if color_stream is not None:
            try:
                color_stream.stop()
            except Exception as e:
                print('color stream stop():', e)
            color_stream.close()
        if depth_stream is not None:
            try:
                depth_stream.stop()
            except Exception as e:
                print('depth_stream stop():', e)
            depth_stream.close()

        if dev is not None:
            dev.close()

        openni2.unload()
        cv2.destroyAllWindows()
        print('모든 리소스 해제 및 종료')
            

if __name__ == '__main__':
    main()    
```


**파이프라인**
![[Pasted image 20261119092247.png]]

---

### **3. 파이프라인 상세 단계**

#### **Step 1. 센서 및 환경 초기화 (Line 97~142)**

1. **OpenNI2 드라이버 초기화**: 지정 경로(`C:/work_jackson/...`) 또는 기본 환경에서 초기화
2. **스트림 생성**:
    - **Depth Stream**: 640×480, 30fps, 1mm 단위 픽셀 포맷
    - **Color Stream**: 640×480, 30fps, RGB888 포맷
3. **RGB-Depth 하드웨어 동기화**: `set_image_registration_mode`를 통해 두 센서 간의 좌표계 및 촬영 타이밍 정렬

#### **Step 2. 프레임 획득 및 전처리 (Line 144~171)**

1. **Depth 데이터 변환**:
    - 버퍼를 `uint16` 2D 배열(`d_arr`)로 변환하고 좌우 반전(`cv2.flip`)
    - 유효 거리(`0.35m ~ 5.0m`)를 정규화하여 `cv2.COLORMAP_TURBO` 컬러맵으로 시각화 영상 생성 (측정 불가/사각지대 영역은 어두운 회색 처리)
2. **Color 데이터 변환**:
    - RGB 버퍼를 BGR로 변환하고 동일하게 좌우 반전

#### **Step 3. ROI 분할 및 강건한(Robust) 거리 측정 (Line 46~64, Line 173~198)**

1. **오인식 방지 영역 필터링**:
    - 천장(상단 20%) 및 바닥 노면(하단 22%)을 관심 영역(ROI)에서 제외하여 바닥을 장애물로 착각하는 문제 방지
2. **가로 3등분 구역화**:
    - `LEFT` (0~~213px), `CENTER` (213~~426px), `RIGHT` (426~640px)
3. **노이즈 억제 거리 계산 (`get_zone_min_distance_m`)**:
    - 유효 픽셀이 25개 미만인 경우 노이즈로 간주하고 무시
    - 단순 최솟값(`min`) 대신 **하위 5% 백분위수(`np.percentile(valid, 5)`)**를 계산하여 센서 노이즈 튐 현상을 방지하고, 실제 장애물 표면 중 가장 가까운 거리 및 좌표 반환

#### **Step 4. 위험도 판단 및 주행 가이드 로직 (Line 200~232)**

1. **DANGER (최소 거리 ≤ 0.8m)**:
    - 적색 배너 표시 및 긴급 정지(`STOP`) 지시
2. **CAUTION (0.8m < 최소 거리 ≤ 1.5m)**:
    - 주황색 배너 표시
    - 좌측(LEFT)과 우측(RIGHT) 구역의 거리를 비교하여 0.2m 이상 더 여유 있는 공간으로 회피 지시 (`STEER LEFT` 또는 `STEER RIGHT`, 차이가 적으면 `SLOW`)
3. **SAFE (최소 거리 > 1.5m)**:
    - 녹색 배너 표시
4. **OUT OF RANGE**:
    - 유효 측정 범위 내에 데이터가 없는 경우 회색 배너 표시

#### **Step 5. 화면 오버레이 및 출력 (Line 233~242)**

- RGB 및 Depth 영상 각각에 구역 박스, 구역별 상태 텍스트, 최근접 지점 원형 마커 표시
- 상단 배너를 합성한 RGB 영상과 Depth 영상을 수직 병합(`np.vstack`)하여 한 윈도우에 동시 출력

#### **Step 6. 안전 종료 및 자원 해제 (Line 251~270)**

- 스트림 정지(`stop`), 스트림 및 디바이스 닫기(`close`), OpenNI2 메모리 언로드(`openni2.unload`)를 안전하게 수행하여 리소스 누수 방지