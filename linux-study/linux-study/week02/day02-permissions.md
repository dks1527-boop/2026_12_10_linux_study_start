# 2주차 화요일 - 파일 권한 (chmod, chown)

## 📌 이어지는 문제
1주차에 백업한 `~/company/backup/.db.conf`(비밀번호 파일)를 **다른 사용자도 읽을 수 있는 상태**였다. 이걸 막는다.

## 📖 배운 개념

### 권한 읽는 법
```
-  rw-  rw-  r--   jun jun  .db.conf
│  │    │    │
│  주인  그룹  나머지
종류(- 파일, d 폴더)
```
- 주인 jun → 읽기 ✅ 쓰기 ✅ 실행 ❌
- 그룹 jun → 읽기 ✅ 쓰기 ✅ 실행 ❌
- 나머지 → 읽기 ✅ → **dev1도, 해커도 비밀번호를 볼 수 있음** ❗

### 권한을 숫자로
| r | w | x | - |
| --- | --- | --- | --- |
| 4 | 2 | 1 | 0 |

| 숫자 | 모양 | 언제 |
| --- | --- | --- |
| 600 | `rw-------` | 나만 읽고 쓰기 (비밀번호 파일) |
| 644 | `rw-r--r--` | 일반 파일 |
| 755 | `rwxr-xr-x` | 프로그램, 폴더 |

## ✏️ 실습

### 비밀번호 파일 잠그기
```bash
ls -la ~/company/backup    # -rw-rw-r-- (664)
chmod 600 ~/company/backup/.db.conf
ls -la ~/company/backup    # -rw------- (600)
```

### 주인을 바꾸면 어떻게 될까? (직접 해 본 실험)
```bash
echo "password=test" > /tmp/test.conf
chmod 600 /tmp/test.conf
sudo chown dev1:jun /tmp/test.conf

cat /tmp/test.conf          # jun → Permission denied
su - dev1
cat /tmp/test.conf          # dev1 → 읽기 성공
sudo cat /tmp/test.conf     # dev1 → "I'm sorry dev1. I'm afraid I can't do that"
exit

sudo rm /tmp/test.conf      # 정리
```

## 💡 발견한 것
1. 파일을 **만든 사람이 아니라 지금 주인**이 중요하다.
2. dev1은 `sudo` 그룹이 아니라서 관리자 명령이 거절된다 → 월요일에 배운 그룹이 실제로 작동하는 모습.
3. **root는 권한을 무시한다.** `sudo cat`이면 600 파일도 읽힌다.
   → 해커가 일반 계정으로 들어온 뒤 root가 되려는 이유 = **권한 상승**
