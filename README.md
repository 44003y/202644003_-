# 202644003
202644003 김예원 중간고사 과제

1_강의자료 정리기
import os
import shutil

SUBJECTS = {
    "정보통신개론": ["정보통신"],
    "알고리즘기초": ["알고리즘"],
    "인공지능기초": ["인공지능", "AI"],
    "자료구조": ["자료구조"],
}

def get_subject(filename):
    for subject, keywords in SUBJECTS.items():
        for kw in keywords:
            if kw in filename:
                return subject
    return "기타"

print("=" * 40)
print("   📁 강의자료 자동 정리기")
print("=" * 40)
print("예) 정보통신개론 1-7주차.pdf")
print("예) 알고리즘기초 1-7주차.hwp\n")

folder = input("정리할 폴더 경로 입력: ").strip()

if not os.path.exists(folder):
    print("❌ 폴더를 찾을 수 없습니다.")
else:
    count = 0
    for filename in os.listdir(folder):
        filepath = os.path.join(folder, filename)
        if os.path.isdir(filepath):
            continue
        subject = get_subject(filename)
        dest = os.path.join(folder, subject)
        os.makedirs(dest, exist_ok=True)
        shutil.move(filepath, os.path.join(dest, filename))
        print(f"  ✅ {filename}  →  {subject}/")
        count += 1
    print(f"\n🎉 완료! {count}개 파일 정리됨")

    2_마감 알리미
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

3_클립보드 히스토리
import pyperclip  # 설치: pip install pyperclip
import time

history = [
    '참고문헌: "ex) DBpia(2025). 인공지능의 이해와 활용."',
    "https://naver.com",
    "https://github.com"
]
last = ""

def show():
    if not history: print("  저장된 내용 없음\n"); return
    print()
    for i, item in enumerate(history):
        preview = item[:55].replace("\n", " ")
        print(f"  [{i+1}] {preview}")
    print()

while True:
    print("=" * 40)
    print("   📋 클립보드 히스토리 저장기")
    print("=" * 40)
    print("  1. 자동 감지 시작 (복사하면 자동저장)")
    print("  2. 목록 보기")
    print("  3. 불러오기 (클립보드에 복사)")
    print("  4. 종료")
    choice = input("\n  선택: ").strip()

    if choice == "1":
        print("\n  🔄 감지 중... 복사하면 자동 저장됩니다.")
        print("  멈추려면 Ctrl+C\n")
        last = pyperclip.paste()
        try:
            while True:
                cur = pyperclip.paste()
                if cur != last and cur.strip():
                    history.insert(0, cur)
                    last = cur
                    print(f"  📌 저장됨: {cur[:50]}")
                time.sleep(1)
        except KeyboardInterrupt:
            print("\n  ✅ 감지 중단\n")

    elif choice == "2":
        show()

    elif choice == "3":
        show()
        if history:
            n = int(input("  불러올 번호: ")) - 1
            pyperclip.copy(history[n])
            print(f"  ✅ [{n+1}]번 클립보드에 복사 완료!\n")

    elif choice == "4":
        print("  👋 종료합니다."); break


input("\nEnter를 누르면 종료합니다.")
