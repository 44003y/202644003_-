# 📋 클립보드 히스토리 저장기

복사한 텍스트를 자동으로 감지하여 목록으로 저장하고, 원할 때 다시 불러올 수 있는 도구입니다.

## 사전 준비

Python 3.x 및 `pyperclip` 라이브러리가 필요합니다:

```bash
pip install pyperclip
```

> **Linux 사용자** 추가 설치 필요:
> ```bash
> sudo apt-get install xclip
> # 또는
> sudo apt-get install xdotool
> ```

## 실행 방법

아래 코드를 `3_clipboard_history.py`로 저장 후 실행:

```bash
python 3_clipboard_history.py
```

## 코드

```python
import pyperclip  # 설치: pip install pyperclip
import time

history = [
    '참고문헌: "DBpia(2025). 인공지능의 이해와 활용."',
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
```

## 사용 예시

```
  1. 자동 감지 시작 선택 시:

  🔄 감지 중... 복사하면 자동 저장됩니다.
  멈추려면 Ctrl+C

  📌 저장됨: https://www.example.com
  📌 저장됨: 오늘 할 일: 알고리즘 과제 제출
```

## 참고 사항

- 히스토리는 프로그램 종료 시 초기화됩니다 (메모리 저장)
- 영구 저장이 필요하면 `history` 목록을 파일로 저장하는 코드를 추가하세요
- 자동 감지 중단: `Ctrl+C`
