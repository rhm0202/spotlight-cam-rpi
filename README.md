# Spotlight Cam — Raspberry Pi

> [Spotlight Cam](https://github.com/rhm0202/spotlight-cam)의 라즈베리파이 측 코드.
> PC가 계산한 서보 각도를 받아 팬·틸트 카메라를 움직이고, 카메라 영상은 MediaMTX(WebRTC)로 송출한다.

**팀: Anywhere Studio** · 한국기술교육대학교 졸업작품

---

## 역할

| 기능 | 설명 |
|---|---|
| 모터 제어 | PC(`spotlight_core.py`)가 PID로 계산한 절대 각도를 WebSocket으로 받아 팬·틸트 서보 구동 |
| 영상 송출 | MediaMTX가 카메라 영상을 WebRTC(WHEP)로 송출 (이 서버는 영상을 다루지 않음) |

| 포트 | 프로세스 | 용도 |
|---|---|---|
| 8000 | MediaMTX | WebRTC(WHEP) 영상 |
| 8765 | `rpi_server.py` | 서보 제어 WebSocket |

```
[Camera] → MediaMTX ──WebRTC(WHEP)──▶ PC (Electron 앱)
[Servo]  ← PCA9685 ← rpi_server.py ◀──WebSocket── PC (spotlight_core.py)
```

---

## 하드웨어

| 항목 | 사양 |
|---|---|
| 보드 | Raspberry Pi 4 |
| 카메라 | Raspberry Pi Camera Module |
| 모터 드라이버 | PCA9685 I2C 16채널 PWM 보닛 (Adafruit) |
| 서보 채널 | Pan: CH0 / Tilt: CH1 (Tilt 20°~160° 제한) |

---

## 프로젝트 구조

```
├── Server/
│   └── rpi_server.py            # 제어 WebSocket 서버 진입점 (:8765)
├── modules/
│   ├── motor_module_pca9685.py  # PCA9685 기반 Pan/Tilt 서보 제어
│   ├── camera_module.py         # picamera2 캡처 모듈 (WebRTC 전환 이전 방식, 현재 서버에서 미사용)
│   ├── logger.py                # 공통 로거 (RotatingFileHandler)
│   └── legacy/                  # 구버전 모터 모듈 (RPi.GPIO, pigpio)
├── active/run.sh                # 서버 실행 스크립트
└── setup/
    ├── install.sh               # 가상환경 생성 + 의존성 설치
    └── requirements.txt
```

---

## 설치 및 실행

```bash
# 사전 조건: sudo raspi-config → Interface Options → I2C → Enable
bash setup/install.sh   # 가상환경 + 패키지 설치
bash active/run.sh      # rpi_server.py 실행
```

영상 송출을 위해 MediaMTX를 별도로 설치하고 카메라 스트림(`cam`)을 설정해야 한다.

---

## 통신 프로토콜 (PC → RPi)

```json
{ "type": "servo_angle", "pan_angle": 95.0, "tilt_angle": 88.5 }
```

절대 각도를 받아 서보를 목표 각도까지 보간 이동시킨다. 구버전 델타 보정 명령(`{"tracking":"on","control":{...}}`)도 하위 호환으로 처리한다.

---

## 주요 모듈

### `PanTiltController`
- PCA9685 I2C PWM으로 서보 2축 제어
- 축별 워커 스레드가 목표 각도까지 보간 이동 (3°/스텝) → 카메라 움직임을 부드럽게
- `handle_command()`로 JSON 명령 파싱 및 구동

### 서보 제어 방식 변천
RPi.GPIO 소프트 PWM → pigpio 하드웨어 PWM → **PCA9685 I2C PWM** (지터 개선). 이전 구현은 `modules/legacy/`에 보관.

---

## 관련 레포지토리

- PC 앱 / 제어 서버: [spotlight-cam](https://github.com/rhm0202/spotlight-cam)
