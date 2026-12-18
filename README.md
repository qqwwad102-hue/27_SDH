# RV32I Multi-Cycle CPU (SystemVerilog)

SystemVerilog로 구현한 **RISC-V RV32I 기반 멀티사이클 CPU 설계 프로젝트**입니다. 명령어 실행을 여러 클럭 사이클로 나누고, FSM 기반 제어부를 이용해 데이터패스의 동작을 단계별로 제어하는 구조를 학습하고 구현하는 것을 목표로 합니다.

> **프로젝트 상태:** 이 문서는 포트폴리오용 초안입니다. 실제 RTL의 지원 명령어, FSM 상태 이름, 메모리 구성과 검증 결과를 확인한 뒤 아래 항목을 수정해 주세요.

## 1. Project Overview

- **ISA:** RISC-V RV32I (32-bit integer base ISA)
- **Hardware Description Language:** SystemVerilog
- **Architecture:** Multi-cycle datapath + FSM controller
- **Development / Verification Tools:** Synopsys VCS, Verdi
- **Key Topics:** Instruction decoding, immediate generation, ALU, register file, memory access, PC updates, branch/jump control

## 2. Architecture

CPU는 명령어 실행을 여러 단계로 분리합니다. 제어부는 현재 상태와 명령어 종류에 따라 제어 신호를 생성하고, 데이터패스는 해당 단계에 필요한 연산을 수행합니다.

| Component | Description |
|---|---|
| Program Counter (PC) | 현재 명령어 주소 관리 및 다음 PC 선택 |
| Instruction Memory | 명령어 읽기 |
| Control Unit (FSM) | 단계별 제어 신호 생성 |
| Immediate Generator | 명령어 형식에 따른 immediate 생성 |
| Register File | 범용 레지스터 읽기 및 쓰기 |
| ALU | 산술·논리 연산 및 주소 계산 |
| Data Memory | Load / Store 데이터 접근 |
| Intermediate Registers | 사이클 사이에 필요한 값 보관 (실제 구현에 맞게 조정) |

## 3. Multi-Cycle Execution

대표적인 실행 단계는 다음과 같습니다. **실제 설계의 상태명과 상태 전이는 RTL을 기준으로 업데이트해야 합니다.**

1. **FETCH:** PC를 이용해 명령어를 가져옵니다.
2. **DECODE:** Opcode 및 레지스터/즉시값 필드를 해석합니다.
3. **EXECUTE:** ALU 연산, 유효 주소 계산 또는 분기 조건 평가를 수행합니다.
4. **MEMORY:** 필요한 명령어에 대해 데이터 메모리에 접근합니다.
5. **WRITEBACK:** 필요한 결과를 레지스터 파일에 기록합니다.

단일 사이클 구조에서 한 번에 수행하던 작업을 여러 클럭으로 나누기 때문에 클럭 주기를 단축하고 ALU 등 하드웨어를 시간적으로 재사용할 수 있습니다. 다만 명령어당 사이클 수(CPI)는 증가할 수 있고, 전체 실행 성능은 CPI와 클럭 주기를 함께 고려해야 합니다.

## 4. Instruction Set

현재 프로젝트에서 확인 또는 구현 중인 주요 명령어 범주입니다. **모든 RV32I 명령어가 구현되었다는 의미는 아닙니다.**

| Category | Examples | Implementation Status |
|---|---|---|
| Arithmetic / Logic | ADD, SUB, ADDI 등 | RTL 확인 필요 |
| Upper Immediate | LUI | RTL 확인 필요 |
| Load / Store | LW, SW 등 | RTL 확인 필요 |
| Branch | BEQ, BNE, BLT 등 | RTL 확인 필요 |
| Jump | JAL, JALR | RTL 확인 필요 |

## 5. Verification

다음 기능을 중심으로 시뮬레이션과 파형 분석을 진행하거나 결과를 정리할 수 있습니다.

- 명령어 Fetch 및 PC 업데이트
- 명령어 Decode와 제어 신호 확인
- Register File 읽기/쓰기
- ALU 연산 및 Immediate 처리
- Load / Store 메모리 접근
- Branch / Jump 및 함수 호출 시 제어 흐름
- C 코드에서 생성한 어셈블리/디스어셈블리와 CPU 실행 결과 비교

### Example: LUI

```assembly
lui sp, 0x10000
```

해당 명령어는 `0x10000137`로 인코딩되며, 실행 후 `x2(sp)`에는 `0x10000000`(10진수 `268435456`)이 기록됩니다.

### Simulation Results

> 여기에 실제 VCS 실행 로그, Verdi 파형 이미지, 통과한 테스트 수와 측정한 클럭 주기 등을 추가하세요. 측정되지 않은 수치는 기재하지 않습니다.

## 6. Repository Structure

실제 저장소의 파일명과 폴더에 맞게 수정하세요.

```text
RV32I-MultiCycle-CPU/
├── README.md
├── rtl/          # CPU RTL modules
├── tb/           # Testbench
├── sim/          # Simulation scripts / configurations
└── docs/         # Architecture diagrams and waveforms
```

## 7. How to Run

사용 중인 VCS 컴파일 스크립트 또는 파일 목록이 확정되면 실행 명령어를 여기에 추가하세요.

1. RTL 및 Testbench 파일을 준비합니다.
2. VCS로 컴파일하고 시뮬레이션합니다.
3. 로그와 Verdi 파형에서 PC, FSM 상태, 제어 신호, 레지스터 및 메모리 변화를 확인합니다.

## 8. What I Learned

- FSM을 이용한 단계별 명령어 실행 제어
- 데이터패스와 제어부 간 인터페이스 설계
- PC 및 분기/점프 경로 검증
- 레지스터 및 메모리의 클럭 타이밍 분석
- C 코드, RISC-V 어셈블리, RTL 실행 결과의 연결

## 9. Future Improvements

- 지원 명령어 및 예외 처리 범위 명확화
- 자동화된 self-checking testbench 보강
- 명령어별 CPI 및 최대 동작 주파수 측정
- 단일 사이클 구현과 면적·성능 비교

---

**Note:** 정확한 지원 명령어 목록과 시뮬레이션 수치는 최종 RTL 및 검증 결과를 기준으로 업데이트해야 합니다.
