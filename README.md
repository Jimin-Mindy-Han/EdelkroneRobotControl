# Edelkrone Camera Motion Control System with Python

Python과 Edelkrone 로컬 HTTP API를 이용해 카메라 모션 장비를 연결 & 제어

장비 검색, 페어링, Pan/Tilt/Slide 이동, Keypose 기반 동작 제어, Focus 제어까지 구현 완료

## 제어 구조

```text
Python 제어 코드
    │ HTTP 요청 (JSON)
    ▼
Edelkrone Local API (127.0.0.1:32222/v1)
    │
    ▼
Edelkrone 장비
    ├── Head: Pan / Tilt
    ├── Slider: Slide
    └── Focus: Focus 제어
```

Python `requests`로 로컬 API에 명령 전달 -> 연결된 장비 bundle의 Link ID를 통해 `/v1/bundle/{linkID}` 엔드포인트로 이동 명령을 전송

## 기능

| 기능 | 구현 내용 | 파일 |
| --- | --- | --- |
| 장비 pairing | 무선 장비 검색, pairing, Bundle 연결 및 status 조회 | `pair.py` |
| 실시간 이동 | Pan/Tilt/Slide 속도 값을 JSON으로 전달. `joystickMove` 명령 | `joystick_control.py` |
| 입력 기반 제어 | Pygame을 이용한 Pan/Tilt 제어 입력 | `joystickMove_pygame.py` |
| Keypose 모션 | Keypose(현재 위치 및 각도) 저장, 조회, 삭제, 지정 위치 이동, 반복 이동 | `move.py` |
| 모션 관리 | 지정된 시간동안 이동, 장비 캘리브레이션, 동작 정지 | `move.py`, `calibration.py`, `motionAbort.py` |
| Focus 제어 | `focusManualMove` 명령으로 Focus 이동 및 키보드 입력 제어 | `focusMove.py` |
| 영상 기반 Focus 제어 | 전체 프레임 또는 선택한 피사체 영역의 Laplacian 분산으로 선명도를 측정하고 Focus 이동 명령에 반영 | `webcamFocusAutomationFullFrame.py`, `webcamFocusAutomationSubject.py` |
| 영상 입력 | OpenCV를 이용한 웹캠 영상 수집 및 녹화 | `webcam.py` |

## 제어 함수 모듈

`joystick_control.py`

| 함수 | 동작 |
| --- | --- |
| `joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)` | Head Pan/Tilt 이동 명령 |
| `joystickMoveSlide(linkID, slideSpeed)` | Slider 혹은 Dolly 이동 명령 |
| `joystickMove(linkID, panSpeed, tiltSpeed, slideSpeed)` | Pan/Tilt/Slide 이동 명령 |

`requests.post()`를 사용해 `joystickMove` 명령을 JSON으로 전송

## 실행 환경

- Python
- Edelkrone 로컬 API 서비스
- Edelkrone Adapter
  
```bash
pip install requests pygame keyboard opencv-python numpy
```

## 구현 및 테스트

Python에서 Edelkrone HTTP API를 호출하여 장비 연결 및 페어링을 수행 후 

실제 카메라 Dolly, Head의 pan, tilt 의 이동 동작을 확인한 결과.

[▶ 테스트 영상 보기](https://youtu.be/ymi7L_NGuHY)

Python에서 Edelkrone HTTP API를 호출하여 두 인물 사이의 카메라 Focus keypose 동작 제어 결과

[▶ 테스트 영상 보기](https://youtu.be/3f1UxRr9e_w)
