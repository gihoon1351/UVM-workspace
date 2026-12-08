# 조합 가산기와 기본 directed 테스트벤치

8-bit 입력 두 개를 더해 9-bit 합을 출력하는 조합 가산기 실습입니다. UVM을 사용하지 않습니다.

## 구성과 검증 흐름

- `adder.sv`: `assign y = a + b`인 조합 회로.
- `tb_adder.sv`: (0,0), (10,20), (30,20), (8,1), (99,100)을 차례로 구동하고 결과를 출력합니다.
- `$fsdbDumpfile` / `$fsdbDumpvars`로 파형 저장을 요청합니다.
- 자동 PASS/FAIL scoreboard나 기능 coverage는 없습니다.

## 주요 소스

- [`adder.sv`](adder.sv)
- [`tb_adder.sv`](tb_adder.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 260604_adder
# 아래의 인스턴스 선언 문제를 수정한 뒤 사용할 컴파일 예시
vcs -full64 -sverilog -timescale=1ns/1ps -debug_access+all -kdb -lca \
    adder.sv tb_adder.sv -top tb_adder -o simv
./simv
```

## 현재 상태와 확인할 점

현재 `tb_adder.sv`에는 `adder(...)`에 인스턴스 이름이 빠져 있습니다. 사용자 모듈 인스턴스를 `adder dut (...)`처럼 정리해야 합니다. 따라서 위 명령은 수정 후 실행 예시이며, 현재 코드가 컴파일·통과했다고 확인한 결과가 아닙니다. FSDB 관련 환경은 루트 README를 참고하세요.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
