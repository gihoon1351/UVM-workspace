# AXI4-Lite UVM 작성 중 템플릿

32-bit AXI4-Lite 레지스터 slave용 UVM 환경을 작성하던 실습 초안입니다. 완성된 검증 환경으로 분류하지 않습니다.

## 구성과 검증 흐름

- `rtl/axi_template_v1_0.v`, `rtl/axi_template_v1_0_S00_AXI.v`: AXI slave template RTL.
- `tb/tb_AXI4_LITE.sv`: interface, item, sequence, driver 초안과 top.
- read/write, 주소, data, strobe, BRESP/RRESP 필드를 정의하고 AXI handshake task를 작성 중입니다.
- monitor, scoreboard, agent, env, test 클래스 본문은 비어 있습니다.
- clock 생성과 DUT 인스턴스 연결이 top에 없습니다. Makefile도 없습니다.

## 주요 소스

- [`rtl/axi_template_v1_0.v`](rtl/axi_template_v1_0.v)
- [`rtl/axi_template_v1_0_S00_AXI.v`](rtl/axi_template_v1_0_S00_AXI.v)
- [`tb/tb_AXI4_LITE.sv`](tb/tb_AXI4_LITE.sv)

## 현재 상태와 확인할 점

현재 상태에서 정상 실행할 수 있는 검증 명령은 제공하지 않습니다. 먼저 다음을 정리해야 합니다.

1. `DATA_WIDTH`/`ADDR_WIDTH`는 매크로로 정의했지만 사용 시 backtick이 빠진 곳이 있습니다. parameter 또는 매크로 중 하나로 통일합니다.
2. drv_cb의 `Writevalid`를 선언된 `wvalid`와 맞춥니다.
3. `get_type_name` 호출 괄호 및 driver의 미선언 `rdata` 대상 등을 수정합니다.
4. 비어 있는 UVM 구성 요소, factory 등록, 생성/연결 phase를 구현합니다.
5. 클록·리셋·DUT·virtual interface를 top에 연결합니다.

완성된 AXI 관련 구조는 `../0625_AXI/README.md`를 참고하세요. 이번 작업은 README 작성이며 초안 코드는 변경하지 않았습니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
