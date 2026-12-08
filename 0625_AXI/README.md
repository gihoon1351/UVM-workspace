# AXI4-Lite GPIO UVM 검증

AXI4-Lite로 GPIO 방향과 출력을 설정하고 출력 레지스터 readback 및 외부 입력 핀 값을 확인하는 프로젝트입니다.

## 구성과 검증 흐름

- `rtl/gpio_v1_0.v`: AXI wrapper와 GPIO 연결.
- `rtl/gpio_v1_0_S00_AXI.v`: AXI 채널, 레지스터 decode, 바이트 쓰기 및 GPIO 제어.
- `tb/gpio_if.sv`: 32-bit data/4-bit address AXI 신호와 외부 핀 구동 신호, drv_cb/mon_cb.
- driver는 방향/출력 레지스터 쓰기, 외부 입력 설정, IDR/ODR 읽기를 수행합니다.
- scoreboard는 BRESP=OKAY, ODR write/read 일치, 입력 모드 핀의 IDR 값을 마스크해서 비교합니다.
- sequence 파일은 directed/random 시나리오를 제공하며 full test는 directed 후 random 1000개를 실행하도록 구성돼 있습니다.
- coverage는 CR 방향, ODR 패턴, 외부 입력 패턴 및 CR×ODR cross입니다. CR=전체 입력일 때 일부 ODR 조합은 ignore_bins로 명시돼 있습니다.

## 레지스터 맵

| Byte 주소 | 이름 | 의미 |
|---|---|---|
| 0x0 | CR | 하위 8-bit 방향: 1=출력, 0=입력 |
| 0x4 | IDR | GPIO 입력 값 읽기 |
| 0x8 | ODR | 출력 데이터 쓰기/읽기 |
| 0xC | slv_reg3 | RTL의 추가 레지스터 |

## 주요 소스

- [`rtl/gpio_v1_0.v`](rtl/gpio_v1_0.v)
- [`rtl/gpio_v1_0_S00_AXI.v`](rtl/gpio_v1_0_S00_AXI.v)
- [`tb/gpio_agent.sv`](tb/gpio_agent.sv)
- [`tb/gpio_coverage.sv`](tb/gpio_coverage.sv)
- [`tb/gpio_driver.sv`](tb/gpio_driver.sv)
- [`tb/gpio_env.sv`](tb/gpio_env.sv)
- [`tb/gpio_if.sv`](tb/gpio_if.sv)
- [`tb/gpio_monitor.sv`](tb/gpio_monitor.sv)
- [`tb/gpio_pkg.sv`](tb/gpio_pkg.sv)
- [`tb/gpio_scoreboard.sv`](tb/gpio_scoreboard.sv)
- [`tb/gpio_seq_item.sv`](tb/gpio_seq_item.sv)
- [`tb/gpio_sequence.sv`](tb/gpio_sequence.sv)
- [`tb/gpio_test.sv`](tb/gpio_test.sv)
- [`tb/tb_top.sv`](tb/tb_top.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0625_AXI
make comp
make                            # gpio_full_cov_test
make TEST=gpio_directed_test
make TEST=gpio_random_test SEED=42 INFO_LEVEL=UVM_HIGH
./simv +UVM_TESTNAME=gpio_full_cov_test +ntb_random_seed=1
```

## 현재 상태와 확인할 점

workspace 루트의 `UVM_GPIO_report.docx`, `make_doc.py`, `make_doc2.py`는 이 프로젝트 관련 보고서/생성 코드입니다. 보고서에 적힌 과거 결과와 현재 소스에 대한 재실행 결과는 구분해야 합니다. 이번 README 작성에서는 회귀를 재실행하지 않았습니다. `m_if` lookup 문제가 있으면 config_db scope를 확인하세요.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
