# RTX OneUSB

**Windows에서 듀얼 GPU 언락 준비를 한 실행 파일로. USB와 내장 디스크, 두 가지 설치 방식을 제공합니다.**

RTX OneUSB는 PC·GPU 확인, 필요한 자산 준비, 기존 파일 백업, Windows 준비 파일 생성과 설치를 연결하는 공개 프리뷰입니다. 부팅 후 진단과 독립 비교를 통과하면 사용자가 U로 언락을 요청하고 Windows로 인계합니다. Windows에서 설치 버튼을 누르는 것만으로 언락되지는 않습니다.

**기존 USB Secure Boot ON·OFF 경로에서 한 PC의 듀얼 RTX 3090 언락과 Windows 자동 진입에 성공했고, AUTO 통합본의 컴파일·호스트·회귀·서명 검증을 완료했습니다.** 내장 AUTO EFI도 Secure Boot ON에서 두 카드 언락·Windows 복귀·같은 부팅 벤치마크를 확인했습니다.

## 두 패키지, 같은 자동 판별

| 선택 | 설치 위치 | 다운로드 |
|---|---|---|
| USB용 | 선택한 FAT32 USB | [USB AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-USB-Auto.zip) |
| 내장용 | 내장 ESP, 별도 전용 ESP 권장 | [내장 AUTO](https://github.com/GoatNamYSN/RTX-OneUSB/releases/download/v0.1.0-preview.1/RTX-OneUSB-Internal-Auto.zip) |

둘 다 Secure Boot ON·OFF를 자동 판별합니다. ON에서는 해당 EFI 서명자를 펌웨어가 신뢰해야 합니다. OFF에서는 해당 인증서 등록이 필수는 아닙니다. 설치기는 BIOS 설정이나 키를 자동 변경하지 않습니다. ON·OFF 진단 기준은 각각 저장합니다.

ZIP을 각각 다른 폴더에 풀고 START-HERE.ko.md를 읽으세요. 두 설치 EXE의 파일명이 같으므로 폴더를 구분하세요. 설치 도구는 포맷·파티션 생성·자동 재부팅을 하지 않습니다. 내장 설치의 파일 배치와 부팅 항목 추가는 별도 단계입니다.

## 검증을 어떻게 읽어야 하나요?

기존 ON·OFF 실기 성공과 새 통합본 검증을 함께 제공합니다. 다만 **새 USB AUTO 묶음의 실제 USB 제작·부팅, 최신 두 설치 EXE의 실제 설치, 내장 AUTO의 OFF 실기**는 아직 확인하지 않았습니다. 세부 검증 범위는 아래 연결된 문서에 정리했습니다.

[검증 범위](VALIDATION.ko.md) · [설치·복구 안내](INSTALL-AND-RECOVERY.ko.md) · [English](README.md)

실기 근거는 한 PC의 듀얼 RTX 3090입니다. RTX 20·30·40 계열과 단일·듀얼 처리 코드가 있다는 사실이 모든 모델·PC의 성공을 보장하지는 않습니다. 게임 FPS 향상이나 장기 안정성, Riot Vanguard 등 안티치트 호환을 보장하지 않습니다. Windows 설치 EXE 자체는 Authenticode 미서명이며 EFI 서명과 구분됩니다.

## 포함 자료와 출처

각 ZIP에는 설치 EXE, 도구, 대응 소스·의존성 소스, 공개 인증서, 설치·복구 안내와 체크섬을 포함합니다. 개인 키, NVIDIA 펌웨어 자산, 사용자 BCD·준비 파일·원시 실행 로그는 포함하지 않습니다. 필요한 자산은 대상 PC에서 고정 해시를 확인해 준비합니다.

[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)의 수정 소스를 사용합니다. 각 ZIP의 LICENSE와 NOTICE.md에 라이선스·출처를 보존했습니다. 최초 Windows 듀얼 성공이나 모든 언락 원리의 독자 개발을 주장하지 않습니다.

## BIOS 키 변경 전 USB에 보관

공개 인증서와 복구 안내가 들어 있는 `SecureBoot-Recovery` 폴더를 별도 FAT32 USB에 복사하고 해시를 확인하세요. 개인 키/PFX는 넣지 않습니다. [인증서 제거·기본 키 복원·재등록 안내](SECURE-BOOT-KEY-RECOVERY.ko.md)를 먼저 읽으세요.

각 다운로드에는 대응 소스와 고정된 의존성 소스가 `rtx-oneusb-installer-source.zip`에 포함됩니다. [릴리스 다운로드](https://github.com/GoatNamYSN/RTX-OneUSB/releases/tag/v0.1.0-preview.1) · [SHA256 확인](SHA256SUMS.txt)
