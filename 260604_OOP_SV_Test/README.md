# 객체 지향 SystemVerilog RAM 검증 실습

UVM 이전 단계로, 직접 만든 transaction/tester 클래스와 virtual interface를 사용해 RAM을 검증하는 실습입니다.

## 구성과 검증 흐름

- `ram.sv`: 256×8-bit RAM. 클록 상승 에지에 쓰기 또는 동기식 읽기를 수행합니다.
- `tb_ram.sv`: `ram_intf`, 랜덤 필드가 있는 `transcation`(원본 철자), `tester`, `tester_child`, `tb_ram`이 한 파일에 있습니다.
- 자식 클래스가 `result()`와 `test_run()`을 재정의하고 PASS/FAIL을 집계합니다.
- top은 `IU.test_run(1000)`으로 랜덤 주소/데이터 쓰기→읽기를 1000회 시도합니다.

## 주요 소스

- [`ram.sv`](ram.sv)
- [`tb_ram.sv`](tb_ram.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 260604_OOP_SV_Test
vcs -full64 -sverilog ram.sv tb_ram.sv -top tb_ram -o simv
./simv
```

## 현재 상태와 확인할 점

읽기 결과는 DUT의 nonblocking assignment 이후에 유효해집니다. 현재 tester가 같은 posedge에서 값을 읽으므로 race/이전 데이터 관측 가능성을 확인해야 합니다. 실행 종료에 `$stop`을 사용하므로 시뮬레이터가 interactive 상태로 들어갈 수 있습니다. covergroup은 구현돼 있지 않습니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
