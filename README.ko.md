# RTX OneUSB

**Windows에서 듀얼 GPU 언락 준비를 한 실행 파일로. USB와 내장 디스크, 두 가지 설치 방식을 제공합니다.**

> **롤·Riot Vanguard 경고:** 호환성을 보장하지 않습니다. Secure Boot가 켜져 있고 EFI 서명이 정상이어도 Vanguard가 부팅 정책을 거부할 수 있습니다. 테스트 중 `VAN: STATUS_SB_POLICY`와 `VAN: RESTRICTION: 3`가 관측됐습니다. 순정 Windows로 부팅하거나 USB를 빼도 BIOS에 추가한 인증서는 남습니다. 롤의 안정적인 이용이 필수라면 기존 정상 구성을 유지하고, 이 도구와의 호환을 전제로 설치하지 마세요. [Vanguard 경고·복구 안내](USER-GUIDE.ko.md#롤과-riot-vanguard)를 먼저 읽으세요.

RTX OneUSB는 PC·GPU 확인, 필요한 자산 준비, 기존 파일 백업, Windows 준비 파일 생성과 설치를 연결하는 공개 프리뷰입니다. 부팅 후 진단과 독립 비교를 통과하면 사용자가 U로 언락을 요청하고 Windows로 인계합니다. Windows에서 설치 버튼을 누르는 것만으로 언락되지는 않습니다.

**처음 사용한다면 [상세 사용 안내](USER-GUIDE.ko.md)를 먼저 읽으세요.** 패키지 선택·사전 준비·인증서·설치·첫 진단·U 입력·결과 해석·오류 복구·제거까지 설명합니다. [English guide](USER-GUIDE.md).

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

프로젝트 팀이 직접 검증한 환경은 듀얼 RTX 3090 데스크톱 한 대입니다. 아래에 다른 사용자가 보고한 결과도 별도로 수록했습니다. RTX 20·30·40 계열과 단일·듀얼 처리 코드가 있다는 사실이 모든 모델·PC의 성공을 보장하지는 않습니다. 게임 FPS 향상이나 장기 안정성, Riot Vanguard 등 안티치트 호환을 보장하지 않습니다. Windows 설치 EXE 자체는 Authenticode 미서명이며 EFI 서명과 구분됩니다.

## 포함 자료와 출처

각 ZIP에는 설치 EXE, 도구, 대응 소스·의존성 소스, 공개 인증서, 설치·복구 안내와 체크섬을 포함합니다. 개인 키, NVIDIA 펌웨어 자산, 사용자 BCD·준비 파일·원시 실행 로그는 포함하지 않습니다. 필요한 자산은 대상 PC에서 고정 해시를 확인해 준비합니다.

[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)의 수정 소스를 사용합니다. 각 ZIP의 LICENSE와 NOTICE.md에 라이선스·출처를 보존했습니다. 최초 Windows 듀얼 성공이나 모든 언락 원리의 독자 개발을 주장하지 않습니다.

## BIOS 키 변경 전 USB에 보관

공개 인증서와 복구 안내가 들어 있는 `SecureBoot-Recovery` 폴더를 별도 FAT32 USB에 복사하고 해시를 확인하세요. 개인 키/PFX는 넣지 않습니다. [인증서 제거·기본 키 복원·재등록 안내](SECURE-BOOT-KEY-RECOVERY.ko.md)를 먼저 읽으세요.

각 다운로드에는 대응 소스와 고정된 의존성 소스가 `rtx-oneusb-installer-source.zip`에 포함됩니다. [릴리스 다운로드](https://github.com/GoatNamYSN/RTX-OneUSB/releases/tag/v0.1.0-preview.1) · [SHA256 확인](SHA256SUMS.txt)

## 현재 제공하는 기능

| 기능 | 현재 동작 |
|---|---|
| Windows 설치 | Setup EXE 실행에 별도 Python·컴파일러 설치 불필요 |
| USB 준비 | 기존 FAT32 USB 백업·복사·해시 확인. 포맷하지 않음 |
| 내장 준비 | 기존 ESP에 검증 후 파일 배치, 부팅 등록은 별도. 파티션 생성하지 않음 |
| Secure Boot AUTO | ON/OFF 판별과 별도 기준 유지. 키 등록·BIOS 변경하지 않음 |
| 화면 카드 선택 | 해제·Windows 인계 순서를 위한 선택. 게임용 GPU 설정과 다름 |
| 실제 언락 | UEFI 진단·비교 후 U로 요청 |
| 내장 제거 | 영수증과 일치하는 전용 파일·항목 대상. 실제 제거 실기는 미검증 |
| 업데이트·상시 적용 | 정식 제자리 업데이트·원클릭 이전 버전 복원·매 부팅 무인 적용은 없음 |

EFI는 Microsoft 서명이 아닌 자체 서명을 사용합니다. 공개 인증서를 펌웨어가 신뢰하는 것과 안티치트가 허용하는 것은 별개입니다. Windows 설치 EXE의 Authenticode 미서명과도 구분하세요.

## 실측 결과와 한계

### 프로젝트 팀 실측 · 듀얼 RTX 3090

| RTX 3090 | 12월 11일 기본 성능 수준 | 11월 14일 USB 언락 후 | 차이 |
|---|---:|---:|---:|
| x4 | 68.34 TFLOPS | 123.36 TFLOPS | +80.5% |
| x16 | 70.00 TFLOPS | 122.18 TFLOPS | +74.6% |

같은 Windows 11 PC에서 동일한 벤치마크 실행 파일, 드라이버 621.24, 전력 제한 285W, CUDA/cuBLAS 12.6을 사용했습니다. FP16 텐서 행렬곱(4096×4096, FP32 누산)의 카드별 3회 중앙값입니다. 기본 성능은 사용자가 언락을 적용하지 않았다고 확인한 부팅에서 측정했습니다. x16의 시작 시 GPU 사용률과 VRAM은 기본 측정에서 10%·4,984MiB, USB 언락 측정에서 0%·2,059MiB였습니다. 사용자 실사용에서도 모델 학습과 추론이 모두 빨라졌으며, 해당 작업의 시간·처리량은 따로 기록하지 않았습니다.

별도 내장 설치 실험에서는 Secure Boot ON에서 x4 123.48 TFLOPS, 화면 x16 122.19 TFLOPS를 기록했습니다.

### 사용자 제보 · 듀얼 RTX 3090, USB AUTO

사용자 한 분이 공개 프리뷰 `v0.1.0-preview.1`을 Windows 11, 드라이버 621.47, Secure Boot OFF에서 테스트했습니다. USB 없이 전원을 켜서 기준값을 측정했고, USB로 언락한 뒤 두 카드에서 `all_verified=true`를 확인했다고 보고했습니다. 아래는 제보자가 같은 날 PyTorch로 각 카드를 3회 측정한 중앙값입니다. 프로젝트 팀은 이 제보의 원시 로그를 직접 검토하지 않았습니다.

| 행렬곱 (TFLOPS) | GPU 0 기본 → 언락 | GPU 1 기본 → 언락 |
|---|---:|---:|
| FP16 | 56.57 → 107.14 | 69.06 → 116.43 |
| BF16 | 59.38 → 100.80 | 69.51 → 117.91 |
| TF32 | 28.78 → 47.21 | 34.77 → 58.82 |
| 일반 FP32 | 19.51 → 19.25 | 25.31 → 24.96 |

이 환경에서 밀집 텐서 행렬곱은 **1.64~1.89배**였습니다. 반면에 제보자가 시험한 IQ4_XS 양자화 MoE 모델의 디코드는 69.4 → 68.3토큰/초였고, LTX-2.5 INT8 영상 생성의 예열 후 실행 시간은 24.3초 → 25.4초(언락 후 3회 중앙값)였습니다. 이 두 작업에서는 속도 향상이 관찰되지 않았습니다. 이 측정값은 데스크톱 RTX 3090 두 장에서 나온 결과입니다.

**RTX 3080 Laptop GPU — 커뮤니티 성공 제보.** 프로젝트 운영자는 별도 댓글인 “this work on 3080 mobile”을 언락에 성공했다는 뜻으로 해석했습니다. 해당 댓글에는 노트북 모델명, 실행 로그, 벤치마크 수치가 없습니다.

### 사용 시 주의사항

- **BCD 설정 변경으로 거부될 때** — 제보자는 `field=key-removed`로 반복 거부됐습니다. Windows 부팅 구성이 의도한 상태인지 먼저 확인하세요. 이 사례에서는 대상 PC의 Windows에서 같은 USB의 `Prepare-USB.ps1`을 다시 실행해 현재 BCD 기준을 수집한 뒤 두 카드의 검증을 통과했습니다. 변경 이유를 모르면 기존 기록을 보존하고 원인부터 확인하세요.
- **화면 카드의 VRAM이 거의 찼을 때** — 추론 엔진이 모니터 연결 카드의 VRAM 24.5GB 중 약 23.7GB를 점유한 상태에서 `0x116` 블루스크린이 한 번 발생했다는 제보입니다. 같은 구성이라면 우선 엔진의 VRAM 사용량을 낮추거나 연산을 보조 카드로 옮기세요. 한 건의 관찰만으로 원인이나 안전한 VRAM 임계값을 확정할 수 없습니다.

## 안내 문서

- [단계별 사용·결과 해석·실패 복구](USER-GUIDE.ko.md)
- [기존 설치·복구 요약](INSTALL-AND-RECOVERY.ko.md)
- [인증서 제거·기본 키 복원·재등록](SECURE-BOOT-KEY-RECOVERY.ko.md)
- [실기 확인 항목과 미검증 항목](VALIDATION.ko.md)

상세 웹 안내는 기존 다운로드 안의 문서를 보충합니다. 실행 파일과 다운로드 ZIP은 그대로이며, 이 설명 추가가 새 기능 구현이나 새 실기 검증을 뜻하지 않습니다.
