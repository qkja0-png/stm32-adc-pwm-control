# ADC 입력 기반 PWM 및 상태 표시 제어기

## 1. 프로젝트 개요

제공된 `04_ADC_DMA_TimTrigger` 예제를 기반으로,
아날로그 입력에 따라 PWM 듀티와 LED 상태를 제어하는 프로젝트이다.

- PA0 입력을 PWM 듀티와 LED 제어에 사용한다.
- PA1은 원본 예제의 두 번째 ADC 채널로 유지한다.
- ADC 결과는 DMA 원형 버퍼에 저장한다.
- UART로 ADC 값, 설정한 PWM 듀티, LED 상태를 출력한다.

## 2. 개발 환경 및 주변장치 설정

| 항목 | 설정 |
|---|---|
| 실보드 대상 | NUCLEO-F103RB / STM32F103RBT6 |
| 시뮬레이션 대상 | Proteus / STM32F103C8 |
| 개발 도구 | VS Code + PlatformIO, STM32CubeMX |
| 프레임워크 | STM32Cube HAL |
| 시스템 클럭 | HSI / 2 × PLL 16 = 64 MHz |
| ADC1 | PA0·PA1, 12비트, 2채널 스캔 |
| ADC 트리거 | TIM3 TRGO, PSC=63, ARR=999, 채널당 1 kHz |
| DMA | DMA1 Channel 1, Circular, Half Word |
| PWM | TIM1 CH1 / PA8, PSC=0, ARR=3199, 목표 20 kHz |
| 상태 LED | PA5 / LD2 |
| UART | USART2, PA2 TX / PA3 RX, 115200 bps, 8N1 |
| 추가 선택 장치 | DMA, GPIO |

## 3. 동작 및 연결

TIM3 → ADC1의 2채널 변환 → DMA 원형 저장
→ 32샘플 평균 계산 → PWM·LED 제어 및 UART 상태 출력

- PA0: 0~3.3 V 범위의 아날로그 입력
- PA1: 두 번째 아날로그 입력. 사용하지 않는 시험에서는 GND에 연결
- PA8: PWM 측정
- PA5: 입력값이 2048 이상이면 LED 켜짐
- 외부 신호원·측정기와 보드의 GND를 공통 연결

UART 표시의 PWM 값은 소프트웨어가 설정한 듀티이며,
실제 파형의 듀티는 별도 측정이 필요하다.

## 4. 설정 계산

- TIM3 트리거 주파수:
  64,000,000 / ((63 + 1) × (999 + 1)) = 1,000 Hz
- TIM1 PWM 주파수:
  64,000,000 / ((0 + 1) × (3199 + 1)) = 20,000 Hz
- PWM 비교값:
  ADC 평균값 × 3200 / 4095
- DMA 전체 버퍼:
  2채널 × 32스캔 × 2개 절반 = 128개 데이터
- 평균 갱신 간격:
  32스캔 / 1,000 Hz = 약 32 ms

각 채널은 1 ms마다 샘플링하지만,
평균값이 갱신되는 간격은 약 32 ms이다.
위 주파수는 설정된 명목 클럭 기준 계산값이며 실측값이 아니다.

## 5. 구현 및 검증 결과

| 검증 항목 | 결과 |
|---|---|
| 실보드 입력 변경 | AD2 Wavegen으로 PA0 입력을 1 V에서 2 V로 올렸을 때 UART 설정 듀티가 약 32.7%에서 62.8%로 바뀌고 LD2가 켜졌다. |
| UART 상태 출력 | 실보드의 USB 가상 COM 포트에서 ADC 평균값, PWM 설정 듀티, LED 상태 출력이 약 1초 간격으로 갱신되는 것을 확인했다. |
| 실보드 PWM | AD2로 PA8을 측정했다. 주기는 약 50 µs(20 kHz), 2 V 입력에서 HIGH 듀티는 약 62.0%였다. |
| 실보드 ADC 트리거 | TIM3 업데이트마다 PB0를 토글했다. PB0의 인접한 상승·하강 에지 간격은 995.3 µs였다. |
| Proteus PWM | 주기는 약 50 µs였다. UART 설정 듀티가 25.0%일 때 스코프로 읽은 HIGH 듀티는 약 75%였다. 반전 원인은 확인하지 못했다. |

### 개발 중 오류 및 해결

- 증상: 사용자 코드를 수정한 뒤 여러 함수에서 컴파일 오류 발생
- 원인: 닫는 중괄호 누락
- 조치: 코드 블록을 올바르게 닫은 후 다시 빌드
- 확인: 빌드 성공

## 6. 빌드 및 시연

### 실보드

1. PlatformIO의 `nucleo_f103rb` 환경에서 Build와 Upload를 실행한다.
2. USART2 상태 출력은 ST-LINK 가상 COM 포트를 선택해 115200 bps, 8N1로 확인한다.
3. AD2 Wavegen W1을 PA0에 연결하고 보드와 AD2의 GND를 공통 연결한다. 입력을 1 V에서 2 V로 바꿔 UART 출력과 LD2 상태를 확인한다.
4. AD2 스코프로 PA8의 PWM 파형과 PB0의 TIM3 업데이트 간격을 각각 측정한다.

### Proteus

1. PlatformIO의 `proteus_f103c8` 환경에서 Build를 실행한다.
2. `STM32F103R_ArduinoPinmap.pdsprj`를 열고 STM32F103C8의 Program File에 `.pio/build/proteus_f103c8/firmware.elf`를 지정한다.
3. 시뮬레이션을 실행하고 RV1을 조절하며 가상 터미널 출력과 스코프 채널 A의 PWM 파형을 확인한다.

[STM32 실물 보드 및 Proteus 시연 영상](https://youtu.be/ssfC0ijlZOQ)

공개 방식: 일부 공개

## 7. 기반 예제 및 참고

- 기반 예제: 제공된 `04_ADC_DMA_TimTrigger`
- 원본 설명: [README_example.md](README_example.md)
- 추가한 기능: TIM1 PWM, ADC 연동 듀티 제어,
  LD2 상태 표시, UART 표시 변경
- 원본 코드와 라이브러리의 저작권·라이선스 표시를 유지한다.
