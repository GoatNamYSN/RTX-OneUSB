# RTX OneUSB 공개 프리뷰

> **롤·Riot Vanguard:** Secure Boot ON에서도 호환을 보장하지 않습니다. 테스트에서 부팅 정책·장치 검증 오류가 관측됐습니다. 순정 Windows로 부팅해도 추가 인증서는 제거되지 않습니다. 설치 전 [Vanguard 경고](USER-GUIDE.ko.md#롤과-riot-vanguard)를 확인하세요.

USB용과 내장용 두 패키지를 제공합니다. 둘 다 Secure Boot ON·OFF를 자동 판별합니다.

- 기존 USB ON·OFF 경로에서 한 PC의 듀얼 RTX 3090 언락과 Windows 자동 진입에 성공했습니다.
- 내장 AUTO EFI는 ON에서 두 카드 언락·Windows 복귀·벤치마크를 확인했습니다.
- USB·내장 AUTO 통합본은 컴파일·호스트·회귀·서명 검증을 완료했습니다. 이번 포장은 검증된 실행 파일을 그대로 유지합니다.
- 새 USB AUTO의 실제 제작·부팅, 최신 설치 EXE의 실제 설치, 내장 AUTO OFF 실기는 아직 확인하지 않았습니다.

[USB AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-USB-Auto.zip) · [내장 AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-Internal-Auto.zip) · [검증 범위](VALIDATION.ko.md) · [설치·복구](INSTALL-AND-RECOVERY.ko.md)

ON은 EFI 서명자의 펌웨어 신뢰가 필요합니다. BIOS 설정·키를 자동 변경하지 않으며 게임 안티치트 호환을 보장하지 않습니다. 대응 소스·안내·공개 인증서는 각 ZIP에 포함합니다.
