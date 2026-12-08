# SPI master/slave 양방향 UVM 검증

SPI master와 slave를 연결하고 양방향 송수신 결과를 scoreboard에서 비교합니다. 지정 패턴과 랜덤 전송 및 데이터 조합 cross coverage를 포함합니다.

## 구성과 검증 흐름

- `rtl/spi_uvm.sv`가 `spi_master`와 `spi_slave_top`을 SCLK/MOSI/MISO/SS로 연결합니다.
- `tb/tb_top.sv`: CPOL=0, CPHA=0, clk_div=24로 고정합니다. 다른 SPI mode/divider 검증을 의미하지 않습니다.
- seq_item에는 master/slave 송신 데이터와 관측 수신 데이터가 있습니다.
- monitor가 start와 master_done을 기준으로 송수신 값을 수집합니다.
- scoreboard는 master_tx==slave_rx, slave_tx==master_rx를 검사합니다.
- coverage는 양쪽 송신 데이터를 00, 01..7F, 80..FE, FF로 분류하고 4×4=16개 cross bin을 샘플링합니다.
- `spi_random_test`: 20개 랜덤 전송. `spi_directed_test`: 지정 패턴. `spi_full_cov_test`: 지정 패턴 후 랜덤 5000개.

## 주요 소스

- [`rtl/spi_master.sv`](rtl/spi_master.sv)
- [`rtl/spi_slave_top.sv`](rtl/spi_slave_top.sv)
- [`rtl/spi_uvm.sv`](rtl/spi_uvm.sv)
- [`tb/spi_agent.sv`](tb/spi_agent.sv)
- [`tb/spi_coverage.sv`](tb/spi_coverage.sv)
- [`tb/spi_driver.sv`](tb/spi_driver.sv)
- [`tb/spi_env.sv`](tb/spi_env.sv)
- [`tb/spi_if.sv`](tb/spi_if.sv)
- [`tb/spi_monitor.sv`](tb/spi_monitor.sv)
- [`tb/spi_pkg.sv`](tb/spi_pkg.sv)
- [`tb/spi_scoreboard.sv`](tb/spi_scoreboard.sv)
- [`tb/spi_seq_item.sv`](tb/spi_seq_item.sv)
- [`tb/spi_sequence.sv`](tb/spi_sequence.sv)
- [`tb/spi_test.sv`](tb/spi_test.sv)
- [`tb/tb_top.sv`](tb/tb_top.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0614_spi
make comp
make                            # spi_full_cov_test
make TEST=spi_random_test SEED=42
make TEST=spi_directed_test
./simv +UVM_TESTNAME=spi_full_cov_test +ntb_random_seed=1
```

## 현재 상태와 확인할 점

5000개 랜덤 전송은 코드에 설정된 횟수이며 coverage 100%를 보장하는 실행 결과가 아닙니다. `s_if` lookup 오류가 나면 top의 config_db set 경로와 driver/monitor get 경로를 확인하세요. FSDB 파형에는 Verdi 연동이 필요합니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
