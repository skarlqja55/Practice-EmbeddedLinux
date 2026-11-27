# LED/KEY 문자 디바이스

Raspberry Pi의 GPIO LED와 버튼을 `/dev/ledkey`를 통해 제어하는 실습입니다. 앱에서 `write()`로 LED 패턴을 보내고 `read()`로 버튼 상태를 읽습니다. 드라이버 등록 후 사용자 프로그램이 장치 파일을 열어야 두 계층이 연결됩니다.

## 코드 흐름

| 구성 | 동작 |
|---|---|
| 디바이스 계층 | `register_chrdev()`로 문자 디바이스 등록, `file_operations`의 `.read`·`.write`로 요청 전달 |
| GPIO 계층 | LED 출력을 갱신하고 KEY 입력을 읽음 |
| 사용자 메모리 | 검토판은 `copy_from_user()`와 `copy_to_user()`로 8개 상태의 배열을 전달하고 잘못된 길이와 복사 실패를 검사 |
| 종료 | 등록 해제와 GPIO 자원 정리 |

수업 기반 코드에서 제가 수정한 대상으로 기록된 파일은 `ary_ledkey_dev.c`입니다. 앱은 그대로 사용했고 Makefile에서 대상 이름을 조정했습니다. 첨부 검토판에는 AI 보완이 포함되어 있으며, 분리형 프로젝트의 최종 소스 및 원본 대비 diff는 별도 확인이 필요합니다.

## 빌드 및 검증

수업에서 사용한 보드와 일치하는 커널 빌드 트리, 보드용 최종 Kbuild와 해당 프로젝트의 사용 권한이 있는 소스를 준비합니다. 커널 모듈과 보드의 `uname -r`이 일치하는지 확인합니다.

```bash
make KDIR=/path/to/kernel/build MODULE_DIR=/path/to/final/module
```

실물에서 모듈을 적재한 뒤 `dmesg`로 등록 여부를 보고, `/dev/ledkey`의 major와 minor가 사용 중인 드라이버·앱과 같은지 확인합니다. 앱으로 LED 패턴을 쓰고 버튼을 입력한 뒤 `read()` 값과 LED 상태를 비교합니다. 마지막에 앱을 종료하고 모듈을 내립니다.

이번 정리에서는 검토본을 읽어 동작과 출처를 확인했습니다. 최종 커널 모듈 빌드·적재와 GPIO 시험은 **NOT_RUN**입니다.
