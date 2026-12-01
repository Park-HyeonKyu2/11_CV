# 11_CV

컴퓨터 비전을 OpenCV 기초부터 YOLO 객체 탐지, 세그멘테이션까지 공부한 기록입니다.

## 목차
| 구분 | 내용 |
|---|---|
| `1_컴퓨터 비전.ipynb` | 컴퓨터 비전 개요 |
| `2_OpenCV/` | OpenCV 실습 스크립트 28개: 이미지·영상·카메라 입출력, 마우스 이벤트, 산술·블렌딩, 히스토그램, HSV, ROI, 이진화, 변환(이동·원근), 명함 스캔, 블러링, 모폴로지, 레이블링, 윤곽선·다각형 |
| `2_Object Detection.ipynb` | YOLO11s 객체 탐지 (VOC2007 학습, 결과는 `runs/detect/voc2007_yolo11s/`) |
| `3_이안류 CCTV 데이터셋.ipynb` | 이안류 CCTV 데이터셋 활용 |
| `4_Segmentation.ipynb` | 세그멘테이션 |

## 환경
Python 3.x, OpenCV (`opencv-python`), Ultralytics (YOLO11)

```bash
pip install opencv-python ultralytics
```

## 참고
모델 가중치(`*.pt`)는 용량이 커서 저장소에서 제외하는 것을 권장합니다. 필요하면 Ultralytics가 자동으로 내려받습니다.
