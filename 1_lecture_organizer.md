# 📁 강의자료 자동 정리기

파일명에 포함된 과목 키워드를 감지해 자동으로 폴더별로 분류해주는 도구입니다.

## 사전 준비

- Python 3.x 설치 필요 (추가 라이브러리 없음)

## 지원 과목 키워드

| 폴더명 | 인식 키워드 |
|--------|------------|
| 정보통신개론 | `정보통신` |
| 알고리즘기초 | `알고리즘` |
| 인공지능기초 | `인공지능`, `AI` |
| 자료구조 | `자료구조` |
| 기타 | (위 키워드 없는 파일) |

## 실행 방법

아래 코드를 `1_lecture_organizer.py`로 저장 후 실행:

```bash
python 1_lecture_organizer.py
```

## 코드

```python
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

input("\nEnter를 누르면 종료합니다.")
```

## 사용 예시

```
정리할 폴더 경로 입력: C:\Users\홍길동\Downloads\강의자료

  ✅ 인공지능 1주차.pdf  →  인공지능기초/
  ✅ 알고리즘기초 3주차.hwp  →  알고리즘기초/
  ✅ 정보통신개론 중간고사.pdf  →  정보통신개론/

🎉 완료! 3개 파일 정리됨
```

## 과목 추가 방법

`SUBJECTS` 딕셔너리에 새 항목을 추가하면 됩니다:

```python
SUBJECTS = {
    ...
    "운영체제": ["운영체제", "OS"],   # 추가 예시
}
```
