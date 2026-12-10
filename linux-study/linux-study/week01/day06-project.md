# 1주차 토요일 - 미니 프로젝트: 회사 서버 폴더 정리

## 📌 상황
> 신입 서버 관리자로 입사. 선배가 "서버 폴더 정리하고, 비밀번호가 아무 데나 적힌 파일이 있는지 찾아 줘"라고 부탁함.

1주차에 배운 명령어만으로 해결하는 과제.

## 🛠️ 사용한 명령어
| 명령어 | 용도 |
| --- | --- |
| `cd`, `ls`, `ls -a` | 이동, 목록 보기 (숨김 파일 포함) |
| `mkdir`, `rmdir` | 폴더 만들기, 빈 폴더 지우기 |
| `echo "글" > 파일` | 파일 만들고 내용 쓰기 |
| `cat` | 파일 내용 보기 |
| `mv`, `cp`, `rm` | 이동, 복사, 삭제 |
| `grep -r` | 폴더 전체에서 글자 찾기 |

## ✏️ 실습 과정

### 1. 회사 폴더 구조 만들기
```bash
mkdir ~/company
mkdir company/logs company/config company/backup
```
```
company
├── logs
├── config
└── backup
```

### 2. 서버 파일 만들기
```bash
echo "login success jun"  > company/logs/access.log
echo "login failed admin" > company/logs/error.log
echo "server=web01"       > company/config/app.conf
echo "password=qwer1234"  > company/config/.db.conf   # 숨김 파일
```

### 3. 숨겨진 비밀번호 찾기
```bash
grep -r "password" ~/company/config/
# company/config/.db.conf:password=qwer1234
```

### 4. 백업 후 원본 삭제
```bash
cp ~/company/config/.db.conf ~/company/backup/
rm ~/company/config/.db.conf
grep -r "password" ~/company/config/   # 아무것도 안 나오면 성공
```

## 🚧 막혔던 부분과 해결
**문제**: `mkdir company/logs cofig backup` → `cofig`, `backup`이 집 폴더에 생김

**원인**: `mkdir`은 띄어쓰기로 나뉜 이름마다 따로 폴더를 만든다. `company/`는 첫 번째 이름에만 적용됨.

**해결**: 잘못 만든 폴더는 `rmdir`로 지우고, 각 이름 앞에 경로를 붙임
```bash
rmdir ~/cofig ~/backup
mkdir company/logs company/config company/backup
```

## 💡 느낀 점
비밀번호 파일을 backup으로 옮겨도, **아무나 backup 폴더를 열 수 있으면 똑같이 위험하다.**
→ "나만 볼 수 있게" 막는 방법이 필요 → 2주차 **권한**으로 이어짐
