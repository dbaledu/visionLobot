

FiftyOne SDK를 이용해서 YOLO 객체 검출(Object Detection) 프로젝트를 진행하려면, 처음부터 YOLO 모델을 학습하기보다는 다음 순서로 공부하는 것을 추천합니다.

핵심은 세 가지 기술의 역할을 구분하는 것입니다.

1. FiftyOne: 데이터셋을 다운로드하고 탐색·분석·정제하는 도구
2. YOLO: 이미지에서 객체를 검출하고 학습하는 딥러닝 모델
3. COCO 또는 LOCO 데이터셋: YOLO 학습과 검증에 사용하는 이미지 및 정답 라벨
    

참고로 질문의 `loco`가 `COCO` 데이터셋을 의미하는 것인지, 별도의 `LOCO` 데이터셋을 의미하는 것인지 확인이 필요합니다. 우선 COCO를 기준으로 학습 로드맵을 설명하겠습니다.

## 1. 전체 학습 로드맵

자율주행·AMR 객체 검출 프로젝트를 목표로 한다면 다음 6단계로 진행하는 것이 좋습니다.

1. 1단계. FiftyOne 기초
    
    - Dataset과 Sample 구조
    - Dataset Zoo
    - `foz.load_zoo_dataset()`
    - FiftyOne App으로 이미지 탐색
    - 라벨과 메타데이터 확인
    
2. 2단계. 객체 검출 데이터 이해
    
    - COCO 데이터셋 구조
    - Bounding Box와 Class
    - Ground Truth와 Prediction
    - Train / Validation / Test
    - 잘못된 라벨과 중복 이미지 찾기
    
3. 3단계. YOLO 기초
    
    - YOLO 모델 구조와 추론
    - Confidence와 IoU
    - NMS
    - Precision / Recall / mAP
    - YOLO 사전학습 모델 사용
    
4. 4단계. FiftyOne + YOLO 연동
    
    - YOLO 모델 로딩
    - FiftyOne Dataset에 예측 결과 저장
    - Ground Truth와 Prediction 비교
    - 오검출과 미검출 분석
        
    
5. 5단계. Fine-tuning
    
    - 사용자 정의 데이터셋 준비
    - FiftyOne으로 데이터 정제
    - YOLO 형식으로 Export
    - YOLO 모델 Fine-tuning
    - 학습 결과 평가
    
6. 6단계. 자율주행 객체 검출 프로젝트
    
    - 차량, 보행자, 자전거 검출
    - 검출 결과 영상 시각화
    - 영상 프레임별 객체 추적
    - Astra Depth와 YOLO 연동
    - 객체별 거리 계산


