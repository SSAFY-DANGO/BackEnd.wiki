# IoT

## Device

- Raspberry Pi (4 Model B Rev 1.2) - Web Cam 2개
- Arduino (UNO R3) - 초음파 센서

## 냉장고 Mock
<img src="https://github.com/SSAFY-DANGO/wiki/assets/48426244/d4566bd7-8379-41db-9058-631a19bce0e5" width="270" height="480" />

- Web Cam: 상단의 이미지에서 주황색 박스로 표시되었습니다. (2개)

- 초음파 센서: 상단의 이미지에서 초록색 박스로 표시되었습니다.

## Flow Chart

![IoT-Flow Chart](https://github.com/SSAFY-DANGO/wiki/assets/48426244/82f1b181-aa98-476f-bdf8-bafe63bcb8c3)

## Arduino
<img src="https://github.com/SSAFY-DANGO/BackEnd/assets/48426244/01362b13-67e6-45ac-a2d5-6c1202ce6d05" width="325" height="219" />

### 초음파 센서

- 냉장고 신선칸의 열림/닫힘 상태를 파악하기 위하여 사용하였습니다.
- 측정 과정에서 정확한 값이 나오지 않은 경우(값이 튐)가 발생하여, 문열림/닫힘 판단 값 범위를 조절하는 과정이 있었습니다.

## Raspberry Pi

### WebCam

- 식재료 입/출입 과정의 촬영을 위하여 사용하였습니다.
- 신선칸의 위쪽과 뒤쪽을 촬영하여, 전체적인 식재료와 쌓인 식재료의 모습을 촬영하였습니다.

### Kafka

- 디바이스의 증가에 따른 확장을 염두에 두어 사용하였습니다.
- publisher로 3가지의 메세지를 전달하였습니다.
    - 문열림 상태 정보: Status, DeviceId, DateTime
    - 위쪽의 카메라 Frame: Frame, DeviceId, DateTime
    - 뒤쪽의 카메라 Frame: Frame, DeviceId, DateTime