# GPG 키 생성 및 Git 연동 가이드

이 문서는 GPG 키를 생성하고 Git과 연동하는 과정을 단계별로 안내합니다.

## 1. GPG 설치
### 1.1 Windows OS
GPG(GNU Privacy Guard)가 설치되어 있지 않다면 [GPG 다운로드 링크](https://gpg4win.org/thanks-for-download.html)에서 설치합니다.

![image](https://github.com/user-attachments/assets/80bfc761-1159-480e-bd05-4b7f693a3b48)

### 1.2 Ubuntu OS(x64)
터미널에 아래와 같은 명령어 입렵
```sh
sudo apt update
sudo apt install gnupg -y
sudo apt install kleopatra -y
```

## 2. GPG 키 생성

### 2.1. GPG 키 생성 명령어 실행

```sh
gpg --full-generate-key
```

### 2.2. 키 종류 선택

```plaintext
원하는 키 종류를 선택하십시오.
 (1) RSA 및 RSA
 (2) DSA와 엘가말
 (3) DSA(부호만)
 (4) RSA(부호만)
 (9) ECC(서명 및 암호화) *기본값*
 (10) ECC(부호만)
 (14) 카드의 기존 키
당신의 선택은? 1
```

### 2.3. 키 크기 설정

```plaintext
RSA 키의 길이는 1024비트에서 4096비트 사이일 수 있습니다.
어떤 키 크기를 원하십니까? (3072) 4096
```

### 2.4. 키 유효 기간 설정

```plaintext
키가 얼마나 오래 유효해야 하는지 지정하십시오.
 0 = 키가 만료되지 않음
 <n> = 키가 n일 후에 만료됨
 <N>W = 키가 n주 후에 만료됨
 <N>M = 키가 n개월 후에 만료됨
 <n>y = 키가 n년 후에 만료됨
키는 유효합니까? (0) 0
키가 전혀 만료되지 않음
맞습니까? (y/N) y
```

### 2.5. 사용자 ID 설정

```plaintext
실명: [본인의 이름]
메일 주소: [본인의 이메일]
주석:
이 USER-ID를 선택했습니다.
 "[본인의 이름] <[본인의 이메일]>"
(N)ame, (C)omment, (E)mail 또는 (O)kay/(Q)uit? o
```

## 3. Git에 GPG 키 추가

### 3.1. Github GPG 키 등록
![image](https://github.com/user-attachments/assets/8aa276c8-658e-4429-ae58-c91370dd895d)

- 계정의 프로필에 설정을 클릭.

![image](https://github.com/user-attachments/assets/ee226972-890b-480c-bfa5-4f6d94bb7980)

- 설정창에서 SSH and GPG keys 클릭.

![image](https://github.com/user-attachments/assets/45e11f02-83fb-43a9-8026-089f7dc5a4ba)

- 해당 페이지에서 New GPG key 클릭.

![image](https://github.com/user-attachments/assets/25040b8c-27fa-41b3-9800-5052b0234e8d)

- 타이틀에는 원하는 이름 설정(현재 PC의 이름으로 설정하는 것이 일반적입니다).
- Key에는 GPG 키를 만들 때 사용한 이메일을 가지고 아래와 같은 명령어 사용:
```sh
gpg --armor --export [본인의 이메일]
```

그런 뒤 출력된 값을 -----BEGIN PGP PUBLIC KEY BLOCK-----부터 -----END PGP PUBLIC KEY BLOCK-----까지 포함한 모두 복사하여 Key 부분에 삽입 후 Add GPG key 버튼을 누르면 완료됩니다.

```sh
-----BEGIN PGP PUBLIC KEY BLOCK-----
SAJJIDFQ12JMIKDN1IN218UI

...

1H2J8HE8120EKOK0OK
-----END PGP PUBLIC KEY BLOCK-----
```
- 무조건 -----BEGIN PGP PUBLIC KEY BLOCK-----와 -----END PGP PUBLIC KEY BLOCK-----를 포함한 모든 값을 추가

### 3.2. GPG 키 설정
```sh
gpg --list-secret-keys --keyid-format LONG
```

출력 예시:
```plaintext
sec   rsa4096/[키 ID] [날짜] [SC]
      [키 해시]
uid                 [ultimate] [본인의 이름] <[본인의 이메일]>
ssb   rsa4096/[서브 키 ID] [날짜] [E]
```

```sh
git config --global user.signingkey [키 ID]
```

### 3.3. GPG 프로그램 경로 설정

```sh
git config --global gpg.program "C:\Program Files (x86)\GnuPG\bin\gpg.exe"
```

### 3.4. 커밋 서명 활성화

```sh
git config --global commit.gpgSign true
```

### 3.5. VSCODE git 이메일 수정
- 명령어 사용: VSCode의 터미널에서 다음 명령어를 입력하여 이메일을 변경할 수 있습니다.
```bash
git config --global user.email "your_email@example.com"
git config --global user.name "Your Name"
```
이 명령어는 전역 설정으로, 모든 Git 저장소에서 해당 이메일을 사용하게 됩니다.

- 저장소별 설정: 특정 저장소에서만 이메일을 변경하고 싶다면, 해당 저장소의 디렉토리로 이동한 후 다음 명령어를 사용합니다.
```bash
git config user.email "[본인의 이메일]"
```

## 4. 커밋 서명 테스트

```sh
git commit -S -m "Your commit message"
```

# 문제 해결

## 1. GPG 에이전트 재시작

```sh
gpgconf --kill gpg-agent
gpgconf --launch gpg-agent
```

## 2. 환경 변수 설정

```sh
$env:GPG_TTY=(Get-Host).UI.RawUI.WindowTitle
```

## 3. GPG 키 다시 가져오기

```sh
gpg --import "path/to/your/private/key"
```

## 4. 테스트 파일로 서명 확인

```sh
echo "test" > testfile.txt
gpg --clearsign testfile.txt
```

이 문서를 참고하여 GPG 키를 생성하고 Git에 연동하여 안전하게 커밋을 서명할 수 있습니다.
