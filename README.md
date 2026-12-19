# 파이프 드림 게임보이판 한글패치

게임보이용 **Pipe Dream 일본판**의 한글패치입니다. 시작 메뉴, 암호 입력, 난이도·음악 선택, 플레이 중 표시, 결과표와 최고 점수 화면을 한글화했습니다.

## 적용 방법

1. [릴리스](https://github.com/kimjh-eclipse/pipe-dream-gb-korean-patch/releases/latest)에서 패치 ZIP을 내려받아 압축을 풉니다.
2. CRC32가 `D8B4AEA4`인 32,768바이트 일본판 `.gb` 파일을 준비합니다.
3. IPS 패처에서 `Pipe Dream (Japan) Korean.ips`를 적용하고 새 파일로 저장합니다. 한글판은 65,536바이트이며 CRC32는 `183F1DD0`입니다.

패치 ZIP에는 IPS 패치, 한국어 안내문과 갈무리7 글꼴의 SIL Open Font License 1.1 안내가 들어 있습니다.

Gambatte와 mGBA에서 부팅을 확인했고, PyBoy에서 1인 플레이, 암호 입력 화면, 결과 화면과 타이틀 복귀를 확인했습니다. 제목 로고와 암호는 원판 표기를 사용하며 일부 짧은 안내는 영어로 표시됩니다.

[이클립스의 개발 일지 배포 글](https://blog.naver.com/free21k/224522579169)
