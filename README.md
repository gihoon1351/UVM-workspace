# SystemVerilog / UVM 실습 workspace

SystemVerilog 기본 테스트벤치와 객체 지향 프로그래밍부터 UVM, RAM, SPI, I2C,
AXI4-Lite GPIO 및 CAN 검증까지 단계별 실습 코드를 보관합니다.
각 프로젝트는 같은 모듈명과 top 이름을 사용할 수 있으므로 **프로젝트별로 따로 컴파일**합니다.

## 프로젝트 안내

| 폴더 / README | 내용 |
|---|---|
| [0605_helloWorld](0605_helloWorld/README.md) | UVM Hello World와 SystemVerilog 다형성 |
| [260604_adder](260604_adder/README.md) | 조합 가산기와 기본 directed 테스트벤치 |
| [260604_OOP_SV_Test](260604_OOP_SV_Test/README.md) | 객체 지향 SystemVerilog RAM 검증 실습 |
| [0605_adder_uvm_test](0605_adder_uvm_test/README.md) | 조합 가산기 UVM 기본 구성 |
| [0608_clk_adder_uvm](0608_clk_adder_uvm/README.md) | 클록 가산기 UVM 및 analysis port 연결 |
| [0609_ram](0609_ram/README.md) | 단일 파일 RAM UVM 검증 |
| [0610_ram](0610_ram/README.md) | 파일 분리형 RAM UVM과 기능 coverage |
| [0614_spi](0614_spi/README.md) | SPI master/slave 양방향 UVM 검증 |
| [0615_I2C](0615_I2C/README.md) | I2C master/slave UVM 및 시계 주변 RTL |
| [0625_AXI](0625_AXI/README.md) | AXI4-Lite GPIO UVM 검증 |
| [0826_AXI_LITE](0826_AXI_LITE/README.md) | AXI4-Lite UVM 작성 중 템플릿 |
| [261019_can](261019_can/README.md) | 표준 CAN UVM, 오류/복구/타이밍/리셋 검증 및 별도 closure 기록 |

권장 학습 흐름은 기본 조합 회로/클래스 → UVM 가산기 → RAM → 파일 분리와 coverage →
SPI/I2C/AXI → CAN입니다. 폴더의 날짜 문자열만으로 완성도나 실행 성공 여부를 판단하지 마세요.
`0826_AXI_LITE`는 작성 중 초안이며, I2C 등에는 현재 소스의 확인할 점이 개별 README에 기록돼 있습니다.

## 공통 실행 환경

- Linux 및 Synopsys VCS, UVM 1.2. `vcs`가 PATH에 있어야 기존 Makefile을 사용할 수 있습니다.
- 라이선스 서버 접근 및 프로젝트 폴더의 쓰기 권한이 필요합니다.
- Verdi GUI는 X11 display를 사용할 수 있는 세션에서 실행합니다.
- `$fsdbDumpfile`/`$fsdbDumpvars`를 사용하는 초기 예제는 Verdi의 FSDB PLI 연동이 필요합니다.
  Verdi 설치에 맞는 환경(`VERDI_HOME` 및 필요한 PLI 옵션)을 사용하세요.
  `-kdb`는 소스 debug DB 생성 옵션이며, 모든 설치에서 FSDB 연동을 단독으로 보장하지 않습니다.
- 기존 예제의 `make`/`make compile`/`make comp` 의미는 서로 다릅니다. 각 폴더 README를 확인하세요.

```bash
cd 0614_spi
make comp
make TEST=spi_random_test SEED=42
```

일반적인 UVM 컴파일 순서는 RTL → interface → package → top입니다.
package에서 include한 클래스 파일은 컴파일 목록에 다시 넣지 않습니다.
실행 파일 재사용 시에는 해당 프로젝트의 실제 test 클래스 이름을 지정합니다.

```bash
./simv +UVM_TESTNAME=spi_random_test +ntb_random_seed=42
```

## CAN 검증 실행

```bash
cd 261019_can
make regression
```

CAN은 이 대화에서 실제 VCS 검증을 실행한 프로젝트입니다. 정의한 기능/cross와 assertion 달성률,
실제 코드 coverage, 검증 범위 및 남은 도달성 분석은 다음 문서를 기준으로 확인하세요.

- [CAN 실행/구조/결과](261019_can/README.md)
- [CAN coverage closure와 남은 항목](261019_can/COVERAGE_CLOSURE.md)

기능 coverage 100%가 LINE/COND/TOGGLE/FSM/BRANCH 전체 100%를 의미하지는 않습니다.
`build/`의 보고서/로그는 로컬 실행 산출물이므로 GitHub에 업로드되지 않습니다. 실행 후 생성됩니다.
나머지 프로젝트 README는 2026-12-08 기준 소스 검토 문서이며, 이번 문서화 작업에서 재실행한 결과가 아닙니다.

## 공통 자료와 스크립트

| 파일 | 용도 |
|---|---|
| [uvm_init.sh](uvm_init.sh) | 이름 prefix에 맞는 UVM 파일/package/top/Makefile 뼈대 생성 |
| [UVM_GPIO_report.docx](UVM_GPIO_report.docx) | GPIO 검증 관련 기존 보고서 |
| [make_doc.py](make_doc.py), [make_doc2.py](make_doc2.py) | GPIO DOCX 문서 생성 코드 |

```bash
# 기존 파일을 확인한 뒤, 새 프로젝트용 별도 디렉터리에 실행
bash uvm_init.sh uart ./new_uart
```

생성된 템플릿에는 RTL/파일 목록/신호/테스트 구현을 채워야 합니다.
문서 생성 스크립트에는 작성 당시 경로가 포함될 수 있으므로 실행 전에 출력 경로를 확인하세요.

## 저장소에 포함하는 파일

RTL, 테스트벤치, Makefile, 스크립트 및 설명 문서를 보관합니다.
실행 파일, waveform, coverage DB, 로그, 임시 편집 파일 등은 각 `.gitignore`에 따라 제외됩니다.
`verdiLog/`는 도구 로그 디렉터리이며 학습 프로젝트가 아닙니다.
`.git`, `.aws`, `.codex`, `.agents` 같은 메타데이터·인증·실행 환경 디렉터리에는 프로젝트 README를 만들지 않습니다.
