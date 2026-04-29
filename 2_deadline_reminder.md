# 📅 과제 마감일 알리미

과제 및 시험 마감일을 CSV 파일로 관리하고, D-day를 색상 아이콘으로 표시해주는 도구입니다.

## 사전 준비

- Python 3.x 설치 필요 (추가 라이브러리 없음)
- `tasks.csv` 파일은 첫 실행 시 자동 생성됩니다

## 실행 방법

아래 코드를 `2_deadline_reminder.py`로 저장 후 실행:

```bash
python 2_deadline_reminder.py
```

## D-day 아이콘 기준

| 아이콘 | 기준 |
|--------|------|
| 🚨 | 오늘 마감 (D-0) |
| 🔴 | 2일 이내 (D-1 ~ D-2) |
| 🟡 | 5일 이내 (D-3 ~ D-5) |
| 🟢 | 6일 이상 남음 |

## 코드

```python
import csv, os
from datetime import date

FILE = "tasks.csv"

def load():
    if not os.path.exists(FILE): return []
    with open(FILE, "r", encoding="utf-8") as f:
        return list(csv.DictReader(f))

def save(tasks):
    with open(FILE, "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=["과목", "마감일", "할일", "완료"])
        w.writeheader(); w.writerows(tasks)

def show(tasks):
    today = date.today()
    pending = sorted([t for t in tasks if t["완료"]=="N"], key=lambda t: t["마감일"])
    if not pending: print("  ✅ 남은 과제 없음!\n"); return
    print(f"\n  오늘: {today}\n")
    for i, t in enumerate(pending):
        d = (date.fromisoformat(t["마감일"]) - today).days
        icon = "🚨" if d==0 else "🔴" if d<=2 else "🟡" if d<=5 else "🟢"
        print(f"  {icon} [{i+1}] {t['과목']}  마감: {t['마감일']}  (D-{d})")
        print(f"       할일: {t['할일']}\n")

tasks = load()

# 예시 데이터 (처음 실행 시 자동 추가)
if not tasks:
    tasks = [{"과목":"인공지능 기초 중간고사","마감일":"2026-04-29",
              "할일":"AI Agent를 활용한 나만의 컴퓨터 활용도구 만들기","완료":"N"}]
    save(tasks)

while True:
    print("=" * 40)
    print("   📅 과제 마감일 알리미")
    print("=" * 40)
    print("  1. 목록 보기")
    print("  2. 과제 추가")
    print("  3. 완료 처리")
    print("  4. 종료")
    choice = input("\n  선택: ").strip()

    if choice == "1":
        show(tasks)
    elif choice == "2":
        s = input("  과목명: ")
        d = input("  마감일 (예: 2026-04-29): ")
        c = input("  할일: ")
        tasks.append({"과목":s,"마감일":d,"할일":c,"완료":"N"})
        save(tasks); print("  ✅ 추가 완료!\n")
    elif choice == "3":
        show(tasks)
        n = int(input("  완료할 번호: ")) - 1
        pending = [t for t in tasks if t["완료"]=="N"]
        pending[n]["완료"] = "Y"; save(tasks); print("  ✅ 완료 처리!\n")
    elif choice == "4":
        print("  👋 종료합니다."); break
```

## 사용 예시

```
  1. 목록 보기 선택 시:

  오늘: 2026-04-29

  🚨 [1] 인공지능 기초 중간고사  마감: 2026-04-29  (D-0)
       할일: AI Agent를 활용한 나만의 컴퓨터 활용도구 만들기
```

## 데이터 파일 (`tasks.csv`) 구조

```
과목,마감일,할일,완료
인공지능 기초 중간고사,2026-04-29,AI Agent를 활용한 나만의 컴퓨터 활용도구 만들기,N
```
