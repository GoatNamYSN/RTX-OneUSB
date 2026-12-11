# Secure Boot 인증서 보관·제거·재등록

**BIOS 키를 바꾸기 전에, 이 안내와 이 패키지의 공개 인증서를 별도 FAT32 USB에 저장하세요.** 내장 ESP에 설치했더라도 Windows가 부팅되지 않을 때 BIOS에서 인증서 파일을 읽을 수 있도록 준비합니다. 포맷이나 기존 USB 파일 덮어쓰기는 필요하지 않습니다. 공간과 파일 시스템을 먼저 확인하세요.

## USB에 보관할 것

패키지의 `SecureBoot-Recovery` 폴더 전체를 USB에 복사합니다. 공개 인증서 `SecureBoot-Signer.cer`, 인증서 식별 정보 `CERTIFICATE-IDENTITY.json`, 한·영 복구 안내, `SHA256SUMS.txt`가 들어 있습니다. PC에도 같은 사본을 보존하세요. 복사 후 인증서의 SHA256이 아래 값과 일치하는지 확인합니다.

BIOS가 내보내기를 지원하면 **변경 전 해당 PC의 PK·KEK·db·dbx**도 날짜를 구분해 별도로 보관하세요. 이미 사용자 인증서가 추가된 현재 키 목록은 공장 기본 키 백업이 아닙니다. 제조사·보드 모델·BIOS 버전과 변경 전 메뉴 사진도 함께 보관합니다. 다른 PC의 키 목록을 복원용으로 사용하지 않습니다.

**개인 키·PFX·P12·서명 암호는 USB에 넣지 마세요.** BIOS 등록에는 공개 인증서만 필요합니다. 개인 키는 새 EFI에 서명하는 용도이고, 이미 서명된 EFI를 다시 실행하기 위한 등록에는 필요하지 않습니다. 공개 인증서 파일을 USB에서 지워도 BIOS에 등록된 인증서가 제거되지는 않습니다.

## 제거할 항목과 보존할 항목

| 항목 | 처리 |
|---|---|
| RTX OneUSB를 위해 직접 추가한 인증서 | `db`에서 아래 인증서 지문과 일치하는 항목만 제거 대상으로 판단 |
| PK, KEK, 기존 Microsoft·제조사 인증서 | 임의 삭제·교체하지 않음 |
| dbx(차단 목록) | 사용자 인증서를 제거하려고 삭제하거나 오래된 백업으로 되돌리지 않음 |

이 배포본의 공개 인증서:

- Subject: `CN=RTX OneUSB Local EFI Signing 2026`
- DER 인증서 SHA256: `3e83ad7bd8be1033200c250c7d6b6412574fa68d80b559935b781ee2f41bd969`
- 인증서 지문 SHA1: `3AD73BAD6F6DCEFA8262C5DEB041474FF69D39E8`

파일명이나 Subject만 같다고 같은 키로 판단하지 마세요. BIOS에서 보여주는 값이 SHA1 지문인지 SHA256인지 확인해 같은 종류끼리 비교합니다. 인증서를 갱신한 다른 배포본은 값이 다를 수 있으므로 항상 사용하는 EFI와 함께 제공된 인증서·서명 기록을 기준으로 합니다. 이 안내 작성 과정에서 실제 BIOS의 등록 목록을 다시 읽은 것은 아닙니다.

## 순정 Windows 부팅 정책으로 돌아가려면

1. 기본 Windows Boot Manager로 정상 진입할 수 있는지 확인하고 위 USB 사본을 준비합니다. BitLocker/장치 암호화가 켜져 있다면 복구 수단을 본인이 확보하고, 키 변경에 앞서 Microsoft·제조사의 보호 일시 중지 절차를 확인하세요. 인증서 파일은 BitLocker 복구 키가 아닙니다. 복구 키를 공개 로그나 지원 요청에 붙이지 않습니다.
2. 보드 설명서의 Secure Boot → Key Management에서 `db` 항목을 확인합니다. 메뉴 위치와 지원 기능은 모델·BIOS마다 다릅니다.
3. **개별 인증서 삭제가 지원되고 지문을 확인할 수 있을 때만** 해당 항목을 제거합니다. `Delete db`가 인증서 하나가 아니라 전체 db 삭제일 수 있으므로 구분할 수 없으면 진행하지 않습니다.
4. 개별 삭제가 지원되지 않거나 공장 정책 복원이 목적이라면, 제조사가 해당 모델에 안내한 **공장 기본 키 복원** 절차를 따릅니다. 이 작업은 다른 사용자 추가 키에도 영향을 줄 수 있습니다. 기본 키는 펌웨어 버전에 따라 오래될 수 있으므로 이후 Windows의 Secure Boot 업데이트 상태도 확인합니다.
5. `Delete all Secure Boot keys`, `Clear Secure Boot Keys`, `Reset to Setup Mode`를 **복원이 끝난 상태로 착각하지 마세요.** 제조사 절차에 삭제 후 기본 키 설치가 포함된 경우에도 전체 절차를 완료해야 합니다. 단순 전체 삭제만으로 마치거나 PK를 사용자 키로 교체하지 않습니다.
6. 언락 항목을 거치지 않고 Windows Boot Manager로 부팅해 `msinfo32`의 BIOS 모드 UEFI와 보안 부팅 상태를 확인합니다. 키 제거만으로 현재 실행 중인 GPU 상태가 초기화되는 것은 아닙니다. 게임·안티치트 통과는 별도 문제이며 보장하지 않습니다.

## 나중에 다시 등록하려면

1. 사용하려는 EFI에 대응하는 USB의 공개 인증서와 위 지문을 확인합니다.
2. BIOS에서 기존 PK·KEK·db·dbx를 보존한 채, 제조사가 지원하는 **db에 추가(Append)** 기능으로 해당 공개 인증서만 등록합니다. Replace/Overwrite로 전체 db를 교체하거나 PK·KEK에 넣지 않습니다.
3. 이 파일은 DER 형식 `.cer`입니다. BIOS가 다른 형식을 요구하면 제조사의 지원 형식과 변환 방법을 확인하세요. 확장자만 `.esl`로 바꾸면 변환되지 않습니다.
4. Secure Boot ON 상태와 등록 항목을 확인합니다. Windows 인증서 저장소에 넣는 것만으로 BIOS의 db에 등록되지는 않습니다.
5. AUTO 도구의 ON·OFF 준비·진단 기준은 별도입니다. 상태나 키 정책 변경 때문에 재준비·재진단을 요구하면 정해진 절차를 다시 수행하고 거부 검사를 건너뛰지 않습니다. OFF 실행은 해당 인증서 등록을 요구하지 않지만 설치기가 Secure Boot를 자동으로 끄지는 않습니다.

부팅되지 않으면 추가 키 삭제를 멈추고 제조사의 키 복원 안내에 따라 Windows Boot Manager 진입을 우선합니다. 이 USB 사본만으로 모든 펌웨어·부팅 장애를 복구할 수 있는 것은 아닙니다. 설치 파일 제거, 부팅 항목 제거, BIOS 신뢰 인증서 제거는 별도 작업입니다.

## 공식 참고

- [Microsoft: PK·KEK·db·dbx 역할](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-secure-boot-key-creation-and-management-guidance?view=windows-11)
- [ASUS: Secure Boot와 기본 키 복원](https://www.asus.com/us/support/faq/1050047/) — 모델별 메뉴를 확인하고 다른 모델의 화면을 그대로 적용하지 마세요.
- [Microsoft: Secure Boot 변경과 BitLocker 복구](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/preboot-recovery-screen)
