# 2주차 수요일 - root, sudo, 그리고 로그 분석

## 📖 배운 개념
| 항목 | 내용 |
| --- | --- |
| root | 최고 관리자. 프롬프트가 `#`. 권한을 무시함 |
| `sudo 명령어` | 명령 **하나만** root 권한으로 실행 |
| `sudo -i` / `exit` | root로 변신 / 복귀 |
| `/etc/shadow` | 비밀번호 해시 저장. root만 볼 수 있음 |
| sudo 기록 | 누가, 언제, 무슨 명령을 했는지 **전부 남는다** |

## ✏️ 실습: 로그에서 내가 한 일 추적하기

### 1단계 - dev1 관련 sudo 기록 뽑기
```bash
sudo journalctl | grep "dev1" | grep -i "sudo"
```
```
02:40 jun : TTY=pts/0 ; PWD=/home/jun ; USER=root ; COMMAND=/usr/sbin/adduser dev1
02:44 jun : ... COMMAND=/usr/sbin/usermod -aG ... dev1
02:45 jun : ... COMMAND=/usr/sbin/usermod -aG ... dev1
02:46 jun : ... COMMAND=/usr/sbin/usermod -aG devteam dev1
03:34 jun : ... COMMAND=/usr/bin/chown dev1:jun /tmp/test.conf
```

### 2단계 - 공통점과 차이점 찾기
- **5줄 전부 같은 것**: `jun`, `TTY=pts/0`, `PWD=/home/jun`, `USER=root` → 이걸로 걸러도 그대로 5줄 (의미 없음)
- **일부만 같은 것**: `usermod` (3번) → 이걸로 걸러야 좁혀진다

### 3단계 - 하나 더 걸러서 좁히기
```bash
sudo journalctl | grep "dev1" | grep -i "sudo" | grep "usermod"
```
→ 예상대로 **정확히 3줄** 출력. 마지막 grep의 검색어(`usermod`)만 빨갛게 강조됨.

## 🔍 grep `-i` 옵션 정리
`-i` = ignore case (대소문자 무시)

| 언제 | 붙일까? |
| --- | --- |
| 로그 메시지처럼 대소문자가 불확실할 때 (`NOT in sudoers`) | ✅ 붙이기 |
| 사용자 이름처럼 정확한 글자를 찾을 때 (`dev1` vs `Dev1`) | ❌ 빼기 |

리눅스는 `dev1`과 `Dev1`을 **다른 사용자**로 본다. 해커가 `Root`처럼 헷갈리는 계정을 만들기도 하므로, 무조건 `-i`를 붙이면 오히려 구분이 안 된다.

## 💡 배운 점
- `|`(파이프)로 grep을 이어 붙이면 원하는 줄만 남길 수 있다.
- 좁힐 때는 **일부 줄에만 있는 단어**를 골라야 효과가 있다.
- 이 방식이 보안관제 로그 분석, 모의해킹 정보 수집의 기본이다.

## ⏭️ 다음
2주차 목요일 - 특수 권한 (SetUID)
