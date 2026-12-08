# 파일 분리형 RAM UVM과 기능 coverage

RAM 검증 구성 요소를 파일별로 분리하고, 메모리 reference model 및 동작×주소 cross coverage를 추가한 프로젝트입니다.

## 구성과 검증 흐름

- `rtl/ram.sv`: ADDR_WIDTH=8, DATA_WIDTH=8이 기본인 parameterized RAM.
- `tb/ram_pkg.sv`: item → sequence → driver/monitor → agent → scoreboard/coverage → env/test 순서로 클래스 파일을 묶습니다.
- `ram_sequence.sv`: 쓰기/읽기 helper, write 후 read 시퀀스, 랜덤 시퀀스를 정의합니다.
- `ram_random_test`는 50개 item을 실행합니다.
- scoreboard는 메모리 모델과 written 플래그를 유지해 기록되지 않은 주소 읽기를 skip합니다.
- coverage: read/write, 주소 5범위, write data 일부 범위, `cx_op_addr`(2×5=10 bins). 데이터의 `data_etc` bin은 현재 AB..FE이며 모든 중간값을 포함하는 bin은 아닙니다.

## 주요 소스

- [`rtl/ram.sv`](rtl/ram.sv)
- [`simv.cst/testcases/extracted_r_1_p_2_inconsistent_constraints.sv`](simv.cst/testcases/extracted_r_1_p_2_inconsistent_constraints.sv)
- [`tb/ram_agent.sv`](tb/ram_agent.sv)
- [`tb/ram_coverage.sv`](tb/ram_coverage.sv)
- [`tb/ram_driver.sv`](tb/ram_driver.sv)
- [`tb/ram_env.sv`](tb/ram_env.sv)
- [`tb/ram_if.sv`](tb/ram_if.sv)
- [`tb/ram_monitor.sv`](tb/ram_monitor.sv)
- [`tb/ram_pkg.sv`](tb/ram_pkg.sv)
- [`tb/ram_scoreboard.sv`](tb/ram_scoreboard.sv)
- [`tb/ram_seq_item.sv`](tb/ram_seq_item.sv)
- [`tb/ram_sequence.sv`](tb/ram_sequence.sv)
- [`tb/ram_test.sv`](tb/ram_test.sv)
- [`tb/tb_top.sv`](tb/tb_top.sv)
- [`tb/template.sv`](tb/template.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0610_ram
make comp
make                            # 기본 ram_random_test
make TEST=ram_random_test SEED=42 INFO_LEVEL=UVM_HIGH
./simv +UVM_TESTNAME=ram_random_test +ntb_random_seed=42
```

## 현재 상태와 확인할 점

`tb_top.sv`의 `run_test("ram_test")`와 실제 클래스 이름이 다릅니다. Makefile은 `+UVM_TESTNAME=ram_random_test`를 전달해 이를 선택합니다. 실행 파일을 직접 돌릴 때도 plusarg를 지정하세요. `template.sv`는 참고용이며 package와 중복 컴파일하지 마세요. 커버리지 달성률은 실제 로그/DB로 확인해야 합니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
