# 단일 파일 RAM UVM 검증

256×8-bit 동기식 RAM을 대상으로 랜덤 읽기/쓰기와 메모리 reference model 비교를 구현한 초기 UVM 실습입니다.

## 구성과 검증 흐름

- `rtl/ram.sv`: `we=1`이면 쓰기, `we=0`이면 등록된 읽기 결과를 갱신합니다.
- `tb/tb_ram.sv`: `ram_intf`, `ram_sequence_item`과 모든 UVM 구성 요소를 한 파일에 정의합니다.
- `ram_sequence`가 주소·쓰기 데이터·we를 랜덤 생성합니다. `ram_test` 설정은 500개 item입니다.
- scoreboard는 write를 reference memory에 반영하고 read를 `===`로 비교합니다.
- pass/fail/total transaction을 report phase에서 출력합니다. 별도 covergroup은 없습니다.

## 주요 소스

- [`rtl/ram.sv`](rtl/ram.sv)
- [`tb/tb_ram.sv`](tb/tb_ram.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0609_ram
make compile
make simv
./simv +UVM_TESTNAME=ram_test +ntb_random_seed=1234
```

## 현재 상태와 확인할 점

코드의 로그 문구에는 loop_count=10이 남아 있지만 실제 대입값은 500입니다. RAM과 reference memory에 초기값이 없고 미기록 주소 읽기 분리가 없으므로, X끼리의 `===` 일치가 의미 있는 데이터 검증으로 집계되지 않는지 확인해야 합니다. 개선된 분리형 예제는 `../0610_ram/`을 참고하세요.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
