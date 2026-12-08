# 조합 가산기 UVM 기본 구성

8-bit 조합 가산기를 대상으로 sequence, driver, monitor, scoreboard, agent, env, test의 연결을 학습합니다.

## 구성과 검증 흐름

- `rtl/adder.sv`: 두 8-bit 입력의 9-bit 합.
- `tb/tb_adder.sv`: interface와 모든 UVM 클래스를 한 파일에 정의합니다.
- `adder_seq`가 100회 랜덤 item을 생성하고 driver가 interface 입력을 구동합니다.
- monitor가 입력과 출력을 수집하고 scoreboard가 `a + b == y`를 비교합니다.
- `adder_agent` 안의 generic sequencer와 driver를 연결하고, env에서 monitor analysis port를 scoreboard에 연결합니다.
- 별도 covergroup/cross coverage는 없습니다.

## 주요 소스

- [`rtl/adder.sv`](rtl/adder.sv)
- [`tb/tb_adder.sv`](tb/tb_adder.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0605_adder_uvm_test
vcs -full64 -sverilog -ntb_opts uvm-1.2 -timescale=1ns/1ps \
    -debug_access+all -kdb -lca rtl/adder.sv tb/tb_adder.sv -top tb_adder -o simv
./simv +UVM_TESTNAME=adder_test
```

## 현재 상태와 확인할 점

이 폴더에는 Makefile이 없습니다. top의 파형 덤프는 FSDB 환경이 필요합니다. 100회는 sequence 생성 횟수이며, monitor가 관측하는 횟수와 자동으로 같다고 가정하지 마세요.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
