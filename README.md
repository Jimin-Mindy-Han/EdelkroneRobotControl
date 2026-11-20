# Edelkrone Camera Motion Control with Python

Python과 Edelkrone 로컬 HTTP API를 이용하여 카메라 모션 장비를 연결하고 제어한 프로젝트입니다.

장비 검색과 페어링부터 Pan/Tilt/Slide 이동, Keypose 모션, Focus 제어까지 구현하였으며, 각 기능의 실제 장비 동작을 확인했습니다.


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

Python `requests`로 로컬 API에 명령을 전달합니다. 연결된 장비 묶음의 Link ID를 이용하여 `/v1/bundle/{linkID}` 엔드포인트로 이동 명령을 전송합니다.

## 구현 기능

| 기능 | 구현 내용 | 파일 |
| --- | --- | --- |
| 장비 pairing | 무선 장비 검색, pairing, Bundle 연결 및 status 조회, 유선 연결 관련 명령 | `pair.py` |
| 실시간 이동 | Pan/Tilt/Slide 속도 값을 JSON으로 전달하는 `joystickMove` 명령 | `joystick_control.py`, `joystickMove.py`, `joystickMove_slide.py` |
| 입력 기반 제어 | Pygame을 이용한 Pan/Tilt 제어 입력 | `joystickMove_pygame.py` |
| Keypose 모션 | 현재 위치 및 수치 기반 Keypose 저장, 조회, 삭제, 지정 위치 이동 및 반복 이동 | `move.py` |
| 모션 관리 | 지정 시간 이동, 장비 캘리브레이션, 이동 중지 | `move.py`, `calibration.py`, `motionAbort.py` |
| Focus 제어 | `focusManualMove` 명령을 이용한 Focus 이동 및 키보드 입력 제어 | `focusMove.py` |
| 영상 기반 Focus 제어 | 전체 프레임 또는 선택한 피사체 영역의 Laplacian 분산으로 선명도를 측정하고 Focus 이동 명령에 반영 | `webcamFocusAutomationFullFrame.py`, `webcamFocusAutomationSubject.py` |
| 영상 입력 | OpenCV를 이용한 웹캠 영상 수집 및 녹화 | `webcam.py` |

## 재사용 가능한 제어 함수

`joystick_control.py`에는 다른 Python 코드에서 불러올 수 있는 장비 이동 함수가 정리되어 있습니다.

| 함수 | 동작 |
| --- | --- |
| `joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)` | Head Pan/Tilt 이동 명령 |
| `joystickMoveSlide(linkID, slideSpeed)` | Slider 이동 명령 |
| `joystickMove(linkID, panSpeed, tiltSpeed, slideSpeed)` | Pan/Tilt/Slide 이동 명령 |

```python
from joystick_control import joystickMoveHeadPLUS, joystickMoveSlide

# 연결된 장비의 Link ID와 사용할 제어 값을 전달합니다.
joystickMoveHeadPLUS(linkID, panSpeed, tiltSpeed)
joystickMoveSlide(linkID, slideSpeed)
```

각 함수는 `requests.post()`를 사용해 `joystickMove` 명령을 JSON으로 전송합니다.

## 파일 구성

```text
camera_control/
├── pair.py
├── move.py
├── joystick_control.py
├── joystickMove.py
├── joystickMove_pygame.py
├── joystickMove_slide.py
├── focusMove.py
├── motionAbort.py
├── calibration.py
├── webcam.py
├── webcamFocusAutomationFullFrame.py
├── webcamFocusAutomationSubject.py
├── requirements.txt
├── .env.example
└── .gitignore
```

## 실행 환경

- Python
- Edelkrone 로컬 API 서비스 및 Edelkrone Adapter
- Python 패키지: `requests`, `pygame`, `keyboard`, `opencv-python`, `numpy`

```bash
pip install -r requirements.txt
```

연결된 장비의 Link ID를 준비하고, 해당 스크립트에서 사용하는 환경변수를 `.env.example`에 따라 설정합니다. `.env.example`은 변수 이름을 안내하는 파일이며 환경변수를 자동으로 불러오지는 않습니다.

## 구현 및 테스트

Edelkrone 장비를 사용하여 연결, 이동, 모션 및 Focus 제어 기능을 직접 구현하고 실제 장비에서 정상 동작을 확인했습니다.


### Pairing & Motion Test

Python에서 Edelkrone HTTP API를 호출하여 장비 연결 및 페어링을 수행하고, 실제 카메라 Slider, Head의 pan, tilt 의 이동 동작을 확인했습니다.

[▶ 테스트 영상 보기](https://youtu.be/ymi7L_NGuHY)

Python에서 Edelkrone HTTP API를 호출하여, 실제 카메라 Focus 동작을 확인했습니다.

[▶ 테스트 영상 보기](https://youtu.be/3f1UxRr9e_w)
