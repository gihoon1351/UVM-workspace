# UVM Hello World와 SystemVerilog 다형성

UVM phase와 로그 매크로를 익히는 첫 예제 및 클래스 상속·다형성 예제입니다. 두 예제는 서로 독립된 top으로 실행합니다.

## 구성과 검증 흐름

- `helloWorld.sv`: `hello_test`에서 build/connect/run/report phase를 출력합니다. `test_uvm`이 `run_test("hello_test")`를 호출합니다.
- `tb_weapon.sv`: `weapon`을 상속한 `M16`, `AUG`, `K2`의 `virtual shot()`을 부모 핸들로 호출합니다.
- DUT나 scoreboard/covergroup은 없으며 UVM 실행 흐름과 동적 메서드 선택을 학습합니다.

## 주요 소스

- [`helloWorld.sv`](helloWorld.sv)
- [`tb_weapon.sv`](tb_weapon.sv)

## 실행

프로젝트 폴더에서 실행합니다. VCS가 PATH에 있고 UVM/FSDB 환경이 준비돼 있어야 합니다.

```bash
cd 0605_helloWorld
vcs -full64 -sverilog -ntb_opts uvm-1.2 helloWorld.sv -top test_uvm -o simv_hello
./simv_hello +UVM_TESTNAME=hello_test

vcs -full64 -sverilog tb_weapon.sv -top tb_weapon -o simv_weapon
./simv_weapon
```

## 현재 상태와 확인할 점

`hello_test`는 로그 동작을 보여주기 위해 UVM_WARNING과 UVM_ERROR를 의도적으로 발생시킵니다. 이 예제를 ERROR=0인 DUT 회귀 테스트로 해석하면 안 됩니다.

2026-12-08 기준 소스와 Makefile을 읽어 정리했습니다. 이번 문서화 작업에서 이 프로젝트의 시뮬레이션을 새로 실행하지 않았으며, PASS 횟수나 coverage 달성률을 새로 인증하지 않습니다.

[전체 workspace 안내](../README.md)
