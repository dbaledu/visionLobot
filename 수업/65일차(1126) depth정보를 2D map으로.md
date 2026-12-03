





## 수업목표
- 
- 

## 실습파일

- astra_yolo_event.py  <- as1123_event.py 파일명 변경하고 as1123_2_teacher.py에서 import 변경
- astra_yolo_hybrid.py   <-   as1123_2_teacher.py  파일명 변경




![[2D 지도 설정 및 로봇 안전 개념도.png]]


저레벨 통신  : MCU과 센서간의 통신. 데이터시트 참조해야 함
고레벨 통신 : HTTP



## 개발환경 버전 맞추기

**Jetson Nano  p3450 + JetPack 4.x + Python 3.6.9 + Astra + YOLO 환경을 실제 실행 가능한 구성으로 정리하고 설치 순서까지 안내**

![[Pasted image 20261126160346.png|751]]

##### Jetson Nano (p3450) 환경
![[Pasted image 20261126161405.png|505]]


파이썬 버전 에러

COLORMAP_TURBO는 OpenCV 4.5.2부터 추가되었습니다.   
    -> COLORMAP_JET 으로 변경

ThreadingHTTPServer 
     ->  내장 클래스를 사용할 수 없으면 `ThreadingMixIn`과 `HTTPServer`로 대체합니

Jetson Nano  p3450


tenserRT를 사용하면 pt파일을 변환하고 fps가 5~10 프레임 정도 올라갈 수 있음

dataclasses 사용 못함




------------

가중치 파일 최적화

