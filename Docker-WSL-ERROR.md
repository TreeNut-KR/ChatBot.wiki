## WSL 오류 해결 방법: `REGDB_E_CLASSNOTREG` 및 `Exit Code 0xffffffff` 에러 해결

이 문서는 `wsl --install` 명령어 실행 시 발생하는 "클래스가 등록되지 않았습니다" 오류 및 오류 코드 `Wsl/CallMsi/Install/REGDB_E_CLASSNOTREG`와 `exit code: 4294967295 (0xffffffff)` 오류를 해결하기 위한 방법을 안내합니다. 특히 WSL 업데이트 시 발생하는 오류 메시지인 `wsl update failed: exit code: 4294967295`를 해결하는 방법을 포함하고 있습니다.

### 선행적으로 해볼 방법들

### 1. **Windows 기능에서 WSL 및 가상 머신 플랫폼 활성화**

WSL 설치가 실패하거나 업데이트 중 문제가 발생할 때, Windows 기능에서 WSL 및 가상 머신 플랫폼이 제대로 활성화되지 않았을 수 있습니다. 다음 단계를 통해 확인하고 활성화합니다.

1. **Windows 검색창**에 "Windows 기능 켜기/끄기"를 입력하고 실행합니다.
2. **Windows Subsystem for Linux**와 **가상 머신 플랫폼(Virtual Machine Platform)** 옵션을 체크합니다.
3. 확인을 누르고 **컴퓨터를 재부팅**합니다.

### 2. **PowerShell에서 DISM 및 SFC 도구 사용**

Windows 시스템 파일 손상으로 인해 WSL 설치에 문제가 발생할 수 있습니다. `DISM`과 `SFC` 명령어를 사용해 손상된 파일을 복구합니다.

1. **PowerShell**을 **관리자 권한**으로 실행합니다.
2. 다음 명령어를 입력하여 이미지 상태를 복구합니다:

   ```bash
   dism /online /cleanup-image /restorehealth
   ```

3. 그다음 `sfc` 명령어를 실행하여 시스템 파일을 스캔하고 복구합니다:

   ```bash
   sfc /scannow
   ```

4. 시스템이 복구되면 **컴퓨터를 재부팅**합니다.

### 3. **WSL 설치 상태 확인 및 복구**

PowerShell을 통해 WSL의 상태를 확인하고, 필요할 경우 다시 설치를 시도합니다.

1. **PowerShell**을 **관리자 권한**으로 실행합니다.
2. 다음 명령어를 실행하여 WSL이 설치되어 있는지 확인합니다:

   ```bash
   wsl --list --verbose
   ```

3. 설치된 WSL 버전이 표시되지 않거나 오류가 발생한다면, 다음 명령어로 설치를 다시 시도합니다:

   ```bash
   wsl --install
   ```

### 4. **레지스트리 확인 및 복구**

오류 코드 `REGDB_E_CLASSNOTREG`은 레지스트리 문제일 수 있습니다. 다음 단계를 통해 레지스트리 설정을 확인하고 수정할 수 있습니다.

1. **Windows 검색창**에 "레지스트리 편집기"를 입력하고 실행합니다.
2. `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\wsl.exe` 경로가 존재하는지 확인합니다.
3. 만약 경로가 없거나 wsl.exe에 대한 잘못된 설정이 있다면, 해당 경로를 추가하거나 수정합니다.

### 5. **Windows 업데이트 확인**

Windows가 최신 상태로 업데이트되지 않았다면 WSL 설치가 실패할 수 있습니다. 다음 단계를 통해 Windows 업데이트를 확인하고 진행합니다.

1. **설정** > **Windows 업데이트**로 이동합니다.
2. 사용 가능한 업데이트가 있으면 설치하고, **컴퓨터를 재부팅**합니다.

---

## WSL2 수동 설치 및 문제 해결

위의 선행 단계들을 시도한 후에도 여전히 문제가 발생한다면, 아래의 방법을 통해 WSL2를 수동으로 설치하고 문제를 해결할 수 있습니다.

### 1. **WSL2 수동 설치 패키지 다운로드**

아래 링크를 통해 WSL2 설치 파일을 수동으로 다운로드합니다.

[WSL 2.2.4.0 설치 패키지 다운로드](https://objects.githubusercontent.com/github-production-release-asset-2e65be/55626935/d25d863b-7f75-4bba-a1ca-5f0f0b482438?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20241012%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20241012T195000Z&X-Amz-Expires=300&X-Amz-Signature=1723be8e13d5619cfa3941e7a41c5489bee895d6f8993dae00e885bc17fe09c0&X-Amz-SignedHeaders=host&response-content-disposition=attachment%3B%20filename%3Dwsl.2.2.4.0.x64.msi&response-content-type=application%2Foctet-stream)

### 2. **WSL 설치 패키지 실행**

- 다운로드한 `wsl.2.2.4.0.x64.msi` 파일을 실행하여 WSL을 설치합니다.
- 설치 과정은 자동으로 진행되며, 완료되면 성공 메시지를 확인할 수 있습니다.

### 3. **WSL 활성화**

설치가 완료된 후, PowerShell을 관리자 권한으로 실행하여 WSL을 활성화합니다.

```bash
wsl --set-default-version 2
```

### 4. **WSL이 제대로 설치되었는지 확인**

다음 명령어를 입력하여 WSL 설치 상태를 확인합니다.

```bash
wsl --list --verbose
```

### 5. **컴퓨터 재부팅**

모든 설치 과정이 끝난 후, 컴퓨터를 재부팅하여 변경 사항을 적용합니다.

### 6. **Docker와 WSL 문제 해결 확인**

Docker Desktop 또는 WSL 기반 애플리케이션을 실행하여 WSL이 정상적으로 작동하는지 확인합니다. 문제가 해결되지 않았다면 Docker의 WSL 통합 설정을 확인하거나, 추가적인 Windows 기능을 활성화할 필요가 있을 수 있습니다.

---

위 단계를 통해 대부분의 WSL 오류는 해결될 수 있으며, 특히 `exit code: 4294967295` 및 `REGDB_E_CLASSNOTREG` 관련 문제를 해결하는 데 도움이 될 것입니다.

------
------

## Docker Desktop - Virtual Machine Platform not enabled

Virtual Machine Platform is not enabled. Enable it using the following PowerShell script (in an administrative PowerShell) and then restart your computer before using Docker Desktop:

Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```
Virtual Machine Platform not enabled
```

Docker Desktop에서 "Virtual Machine Platform not enabled" 메시지를 해결하기 위해 다음 단계를 따라 해보세요:

1. **PowerShell을 관리자 권한으로 열기**:
   - 시작 메뉴를 오른쪽 클릭하고 "Windows PowerShell (관리자)" 또는 "Windows Terminal (관리자)"를 선택합니다.

2. **명령어 실행**:
   - PowerShell 창에서 다음 명령어를 입력하고 Enter 키를 누릅니다:

     ```powershell
     Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
     ```

3. **컴퓨터 재시작**:
   - 명령어가 성공적으로 완료되면, 변경 사항을 적용하기 위해 컴퓨터를 재 시작합니다.

4. **Docker Desktop 확인**:
   - 컴퓨터가 재 시작된 후 Docker Desktop를 다시 열어 문제가 해결되었는지 확인합니다.
