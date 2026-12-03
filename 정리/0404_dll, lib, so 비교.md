
- dll : dynamic linking library
- lib : 윈도우 정적 라이브러리
- so : shared Object


![[1109_01.png|530]]

## Linux와 Windows의 라이브러리 확장자 정리

| 구분       | Windows                       | Linux                                                       |                 |
| -------- | ----------------------------- | ----------------------------------------------------------- | --------------- |
| 실행 파일    | `.exe`                        | 실행 권한이 있는 바이너리                                              |                 |
| 동적 라이브러리 | `.dll` (Dynamic Link Library) | `.so` (shared object)<br>`/usr/lib`, `/usr/local/lib` 등에 저장 | 프로그램 실행 단계에서 사용 |
| 정적 라이브러리 | `.lib` (Library)              | `.a`                                                        | 개발 및 링크 단계에서 사용 |
| 헤더 파일    | `.h`, `.hpp`                  | `.h`, `.hpp`                                                |                 |

