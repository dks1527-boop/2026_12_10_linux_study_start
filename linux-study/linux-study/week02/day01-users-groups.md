# 2주차 월요일 - 사용자와 그룹 만들기

## 📌 왜 배우나
회사 서버에는 개발자, 관리자, 외주 직원 등 여러 사람이 들어온다. 리눅스는 **사람마다 계정**을 주고 비슷한 사람끼리 **그룹**으로 묶어 관리한다.
해커도 서버에 들어가면 제일 먼저 "나는 누구고, 무슨 그룹이고, 뭘 할 수 있지?"를 확인한다.

## 📖 배운 개념
```bash
id
# uid=1000(jun) gid=1000(jun) groups=1000(jun),4(adm),27(sudo)...
```
| 부분 | 뜻 |
| --- | --- |
| `uid=1000(jun)` | 사용자 번호와 이름 |
| `gid=1000(jun)` | 기본 그룹 |
| `groups=...` | 속한 모든 그룹 (`sudo` 그룹이면 관리자 명령 가능) |

- `/etc/passwd` → 사용자 목록
- `/etc/group` → 그룹 목록
- `passwd-`, `group-`, `shadow-` → 바로 전 상태의 **자동 백업본** (보안 점검 시 같이 확인)

## 🛠️ 사용한 명령어
| 명령어 | 용도 |
| --- | --- |
| `whoami`, `id`, `groups` | 나는 누구, 무슨 그룹 |
| `sudo adduser dev1` | 사용자 만들기 |
| `su - dev1` / `exit` | 사용자 바꾸기 / 돌아오기 |
| `sudo groupadd devteam` | 그룹 만들기 |
| `sudo usermod -aG devteam dev1` | 그룹에 추가 (`-a` 꼭 붙이기!) |

## ✏️ 실습
```bash
sudo adduser dev1
id dev1
grep "dev1" /etc/passwd

su - dev1
whoami      # dev1
pwd         # /home/dev1
exit

sudo groupadd devteam
sudo usermod -aG devteam dev1
grep "devteam" /etc/group
# devteam:x:1002:dev1
```

## ⚠️ 주의
`usermod -G`만 쓰고 `-a`(append)를 빼면 **기존 그룹이 전부 지워지고** 새 그룹만 남는다.
