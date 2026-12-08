## 홍승지 · Hong Seungji

반도체 설계 직무(풀커스텀 회로·레이아웃, RTL 설계·검증)를 준비하고 있습니다.
세종대학교 전자정보통신공학과를 졸업했고(2026.08, 공학사), 현재 대한상공회의소
KCC AI 시스템반도체 설계 과정(2026.07 ~ 2027.02)에서 RTL·검증·FPGA·임베디드
프로젝트를 진행하고 있습니다.

📧 hongs0396@gmail.com

---

### 🔬 풀커스텀 회로 · 레이아웃

| 저장소 | 내용 | 툴 |
|---|---|---|
| [custom-ic-design](https://github.com/hongs0396-max/custom-ic-design) | 0.5 µm CMOS · DP-TSPC D 플립플롭(포스트 레이아웃 550 MHz, 지터 0.93 %), 2 Gb/s 4:1 Serializer(지터 2.98 %), 로직 셀 6종 레이아웃 | Virtuoso, Calibre, HSPICE |
| [parasitic-rc-estimator](https://github.com/hongs0396-max/parasitic-rc-estimator) | 셀 레이아웃의 Pre/Post-layout 지연 이상치(NOR2 하강 +513 %)를 기생 RC 추정으로 재검토한 Python 도구 | Python |

### 🧮 RTL 설계 · 가속기

| 저장소 | 내용 | 툴 |
|---|---|---|
| [vit-systolic-array](https://github.com/hongs0396-max/vit-systolic-array) | ViT 어텐션 Q×Kᵀ용 8×8 Output-Stationary Systolic Array (3인 팀 중 어레이 코어 담당). MAC 1개 대비 COMPUTE 51.76배 / 전체 28.1배 | Verilog |

### ✅ 검증 (UVM)

| 저장소 | 내용 | 툴 |
|---|---|---|
| [fifo-uvm](https://github.com/hongs0396-max/fifo-uvm) | 기존 Verilog TB의 자기참조 판정을 독립 큐 기준 모델로 바꾼 FIFO UVM 환경. pass 829 / fail 0, 이전에 검증되지 않던 플래그 검사 632건 확보 | SystemVerilog, UVM, VCS |

### 🔌 FPGA · 버스 인터페이스

| 저장소 | 내용 | 툴 |
|---|---|---|
| [axi_spi_master_slave](https://github.com/hongs0396-max/axi_spi_master_slave) | MicroBlaze에서 C 코드로 제어하는 AXI4-Lite SPI Master IP와, 수신 프레임을 FND에 표시하는 SPI Slave. 시뮬레이션 자동 판정 전 항목 PASS, Basys3 보드 동작 확인 | Verilog, Vivado, MicroBlaze |

### 🚗 임베디드

| 저장소 | 내용 | 툴 |
|---|---|---|
| [stm32_rc_car](https://github.com/hongs0396-max/stm32_rc_car) | 스마트폰 앱으로 조종하는 블루투스 RC카. UART 인터럽트 → FreeRTOS Queue → 모터 상태 머신 구조 (2인 팀 중 수동 주행 차 담당) | C, STM32, FreeRTOS |

---

### 🛠 사용 툴

- **회로·레이아웃:** Cadence Virtuoso, Siemens Calibre (DRC/LVS/PEX), Synopsys HSPICE, OrCAD/PSpice
- **RTL·검증:** Verilog, SystemVerilog/UVM, Synopsys VCS, Xilinx Vivado, Intel Quartus, ModelSim
- **SW·임베디드:** C/C++, Python, STM32

<details>
<summary>English</summary>

I'm preparing for semiconductor design roles (full-custom circuits and layout, RTL design
and verification). B.E. in Electronic Information and Communication Engineering, Sejong
University (Aug 2026). Currently in the KCC AI System Semiconductor Design program
(Jul 2026 – Feb 2027), working on RTL, verification, FPGA and embedded projects.

| Area | Repository | Summary |
|---|---|---|
| Custom IC / layout | [custom-ic-design](https://github.com/hongs0396-max/custom-ic-design) | 0.5 µm CMOS DP-TSPC DFF (post-layout 550 MHz, 0.93 % jitter), 2 Gb/s 4:1 serializer, six cell layouts |
| Custom IC / layout | [parasitic-rc-estimator](https://github.com/hongs0396-max/parasitic-rc-estimator) | Python tool re-checking a pre- vs. post-layout delay outlier with a parasitic RC estimate |
| RTL / accelerator | [vit-systolic-array](https://github.com/hongs0396-max/vit-systolic-array) | 8×8 output-stationary systolic array for ViT Q×Kᵀ (my part of a 3-person project) |
| Verification | [fifo-uvm](https://github.com/hongs0396-max/fifo-uvm) | UVM environment for a FIFO with an independent queue reference model; 829 pass / 0 fail |
| FPGA / bus interface | [axi_spi_master_slave](https://github.com/hongs0396-max/axi_spi_master_slave) | AXI4-Lite SPI master IP driven from MicroBlaze C code, and an SPI slave that shows frames on the 7-segment display; tested on Basys3 |
| Embedded | [stm32_rc_car](https://github.com/hongs0396-max/stm32_rc_car) | Bluetooth RC car: UART interrupt → FreeRTOS queues → motor state machine (my car of a 2-person project) |

</details>
