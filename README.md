# STM32 기반 반도체 소자 검사기용 과전류 감지 및 보호 제어 시스템

## 프로젝트 소개

STM32를 이용하여 모의 전류 센싱 신호를 실시간으로 측정하고, 과전류 발생 시 PWM 출력을 차단하는 보호 제어 시스템이다.

## 개발 환경

- MCU: STM32F103RB
- Board: Nucleo-F103RB
- IDE: VS Code + PlatformIO
- Configuration: STM32CubeMX
- Simulation: Proteus 8.17
- Measurement: Analog Discovery 2

## 주요 사양

| 항목 | 설정 |
|---|---|
| SYSCLK | 64 MHz |
| ADC1 | PA0, 12 bit, 1 kHz |
| ADC Clock | 10.667 MHz |
| TIM3 | PSC = 63, ARR = 999 |
| TIM1 PWM | PA8, 20 kHz |
| PWM 설정 | PSC = 0, ARR = 3199 |
| USART2 | 115200 bps, 8N1 |
| DMA | DMA1 Channel 1, Circular Mode |
| GPIO | PA5, PB1 |
| 과전류 기준 | ADC 1241, 약 10 mA |

## 시스템 데이터 흐름

AD2 Wavegen → ADC1 → DMA → 과전류 판단 → PWM 및 GPIO 제어 → UART 상태 출력

TIM3의 TRGO를 이용하여 1 ms마다 ADC 변환을 시작하며, DMA 콜백에서 취득된 데이터를 처리한다.

## 동작 조건

| 구분 | 정상 상태 | 과전류 상태 |
|---|---|---|
| 모의 전류 | 10 mA 미만 | 10 mA 이상 |
| PWM | 20 kHz, 50% | 출력 차단 |
| LED | OFF | ON |
| UART | NORMAL | OVERCURRENT |

입력 신호가 정상 범위로 돌아오면 PWM 출력을 복구한다.

## 구현 및 검증

- Proteus를 이용한 정상 및 과전류 동작 확인
- Nucleo-F103RB 실보드 구동
- AD2를 이용한 PWM 주파수 및 ADC 샘플링 주기 측정
- UART를 이용한 ADC, 전압, 모의 전류 및 보호 상태 확인

## 실행 방법

1. VS Code에서 PlatformIO 프로젝트를 연다.
2. Build를 실행하여 펌웨어를 생성한다.
3. Nucleo-F103RB에 펌웨어를 업로드한다.
4. Serial Monitor를 115200 bps로 설정한다.
5. AD2 Wavegen을 PA0에 연결하고 입력 전압을 변경한다.

Proteus 시뮬레이션에서는 빌드 후 생성된 firmware.elf를 MCU의 Program File로 지정한다.

## 프로젝트 한계

실제 반도체 소자 대신 AD2로 전류 센싱 신호를 모의 생성하였다. 실제 소자에 대한 보호 성능은 검증하지 않았으며, ADC 기준 전압에 따른 환산 오차가 존재할 수 있다.

## 시연 영상

https://youtu.be/eWnNZ3uvnxQ

## 참고자료 및 기반 예제

- https://github.com/sckim/Stm32NucleoF103RB
- 04_ADC_DMA_TimTrigger
- 05_TIM_PWM

수업 예제를 기반으로 ADC 단일 채널 설정, PWM 제어, 과전류 판단, GPIO 경고 및 UART 출력 기능을 수정·추가하였다. 기존 라이브러리의 저작권 및 라이선스 표기를 유지하였다.