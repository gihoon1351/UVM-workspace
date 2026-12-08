# 클록 가산기 UVM 및 analysis port 연결

클록과 active-low reset이 있는 가산기를 검증하며, 여러 subscriber/component로 transaction을 전달하는 구조를 학습합니다.

## 구성과 검증 흐름

- `rtl/adder.sv`: posedge에서 합을 등록하고 `rst_n=0`일 때 출력을 0으로 초기화합니다.
- `tb/tb_adder.sv`: interface, sequence item, sequence, driver, monitor, scoreboard, agent/env/test와 top을 포함합니다.
- `adder_component1`, `adder_component2`, `adder_subscriber`도 정의되어 analysis 전달 예제로 사용됩니다.
- driver/monitor는 reset 해제를 기다리고 클록에 맞춰 입력과 출력을 주고받습니다.
- `adder_test`는 `seq.loop_count=10`으로 실행합니다. 별도 covergroup은 없습니다.

## 주요 소스

- [`rtl/adder.sv`](rtl/adder.sv)
- [`tb/tb_adder.sv`](tb/tb_adder.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0608_clk_adder_uvm
make compile                    # 컴파일만 (기본 make도 compile 타깃)
make simv                       # 컴파일 + 실행
# 이미 컴파일한 뒤 재실행
./simv +UVM_TESTNAME=adder_test +ntb_random_seed=1234
```

## 현재 상태와 확인할 점

Makefile은 기본 로그 상세도를 UVM_DEBUG로 지정합니다. 가산기의 등록 지연과 monitor의 샘플링 클록을 함께 확인하세요. 파형을 사용하려면 FSDB/Verdi 연동 환경이 필요합니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
