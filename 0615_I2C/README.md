# I2C master/slave UVM 및 시계 주변 RTL

오픈드레인 SDA 버스에서 I2C master와 주소 0x12의 slave가 단일 바이트 WRITE/READ를 수행하는 검증 코드와, 시계용 주변 RTL을 함께 보관합니다.

## 구성과 검증 흐름

- `rtl/i2c_master.sv`: master top 및 하위 제어 로직.
- `rtl/i2c_slave_watch_top.sv`: 시계 top과 UVM top에서 사용하는 `i2c_slave` 모듈이 함께 정의돼 있습니다.
- watch datapath/control, FND, button debounce는 시계 응용 RTL입니다. UVM의 `tb_top`은 master와 `i2c_slave`를 직접 인스턴스화합니다.
- `tb/tb_top.sv`: SDA pullup과 양쪽 open-drain 구동, slave 주소 7'h12.
- scoreboard는 주소 ACK, WRITE 시 slave_rx==wdata, READ 시 master_rdata==slave_tx를 검사합니다.
- `i2c_random_test`는 1000개 item, `i2c_directed_test`는 경계/교번 패턴을 실행하도록 정의돼 있습니다.
- coverage에는 R/W, write data, read response, 주소 ACK coverpoint가 있습니다. 현재 cross 선언은 없습니다.
- `tb/i2c_slave_bfm.sv`는 별도 참고 BFM이며 현재 top/Makefile에서 사용하지 않습니다. BFM의 기본 주소는 0x50으로 실제 top과 다릅니다.

## 주요 소스

- [`rtl/button_debounce.sv`](rtl/button_debounce.sv)
- [`rtl/fnd_controller.sv`](rtl/fnd_controller.sv)
- [`rtl/i2c_demo_top.sv`](rtl/i2c_demo_top.sv)
- [`rtl/i2c_master.sv`](rtl/i2c_master.sv)
- [`rtl/i2c_slave_watch_top.sv`](rtl/i2c_slave_watch_top.sv)
- [`rtl/i2c_watch_control_unit.sv`](rtl/i2c_watch_control_unit.sv)
- [`rtl/watch_datapath.sv`](rtl/watch_datapath.sv)
- [`tb/i2c_agent.sv`](tb/i2c_agent.sv)
- [`tb/i2c_coverage.sv`](tb/i2c_coverage.sv)
- [`tb/i2c_driver.sv`](tb/i2c_driver.sv)
- [`tb/i2c_env.sv`](tb/i2c_env.sv)
- [`tb/i2c_if.sv`](tb/i2c_if.sv)
- [`tb/i2c_monitor.sv`](tb/i2c_monitor.sv)
- [`tb/i2c_pkg.sv`](tb/i2c_pkg.sv)
- [`tb/i2c_scoreboard.sv`](tb/i2c_scoreboard.sv)
- [`tb/i2c_seq_item.sv`](tb/i2c_seq_item.sv)
- [`tb/i2c_sequence.sv`](tb/i2c_sequence.sv)
- [`tb/i2c_slave_bfm.sv`](tb/i2c_slave_bfm.sv)
- [`tb/i2c_test.sv`](tb/i2c_test.sv)
- [`tb/tb_top.sv`](tb/tb_top.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0615_I2C
# 먼저 아래 필드명 불일치를 확인·수정한 뒤 실행
make comp
make                            # i2c_random_test
make TEST=i2c_directed_test SEED=1
./simv +UVM_TESTNAME=i2c_random_test +ntb_random_seed=42
```

## 현재 상태와 확인할 점

현재 `i2c_coverage.sv`의 `cp_rdata`는 `tr.slave_resp`를 참조하지만 item에는 해당 필드가 없고 `slave_tx`, `rdata`가 있습니다. 의도한 관측값으로 이름을 통일해야 합니다. 따라서 위 명령은 수정 후 사용 예시입니다. 추가로 virtual interface의 config_db scope와 lookup 경로를 확인하세요. 문서화 작업에서 이 코드를 고치거나 새로 통과시킨 것은 아닙니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
