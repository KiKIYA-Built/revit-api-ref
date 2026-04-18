# Revit API 레퍼런스 — PWA 웹앱

## 📱 iPhone/iPad에서 앱처럼 사용하기

1. Safari로 사이트 열기
2. 하단 공유 버튼(□↑) 탭
3. **"홈 화면에 추가"** 선택
4. → 앱 아이콘이 생기고 전체화면으로 실행됩니다

---

## 🚀 GitHub Pages로 배포 (5분)

### 1단계: GitHub 저장소 만들기
- github.com 접속 → New repository
- 저장소 이름: `revit-api-ref` (원하는 이름)
- Public 선택 → Create repository

### 2단계: 파일 업로드
방법 A — GitHub 웹에서 직접 업로드:
```
저장소 페이지 → "uploading an existing file" 클릭
→ 이 폴더의 모든 파일 드래그 앤 드롭
→ Commit changes
```

방법 B — Git 사용:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/[사용자명]/revit-api-ref.git
git push -u origin main
```

### 3단계: GitHub Pages 활성화
- 저장소 → Settings → Pages
- Source: **GitHub Actions** 선택
- → 자동으로 배포됩니다!

### 4단계: 주소 확인
`https://[사용자명].github.io/revit-api-ref/`

---

## ⚙️ 아이콘 파일 생성

`icon-192.png`와 `icon-512.png`가 필요합니다.
아래 Python 스크립트로 간단히 생성 가능합니다:

```python
# generate_icons.py
from PIL import Image, ImageDraw, ImageFont
import os

def make_icon(size, filename):
    img = Image.new('RGB', (size, size), '#0d0f14')
    draw = ImageDraw.Draw(img)
    # 배경 원
    margin = size // 8
    draw.ellipse([margin, margin, size-margin, size-margin], fill='#161920')
    # 텍스트
    font_size = size // 4
    try:
        font = ImageFont.truetype("arial.ttf", font_size)
    except:
        font = ImageFont.load_default()
    text = "R"
    bbox = draw.textbbox((0, 0), text, font=font)
    w, h = bbox[2]-bbox[0], bbox[3]-bbox[1]
    draw.text(((size-w)//2, (size-h)//2 - size//16), text, fill='#4f9cf9', font=font)
    img.save(filename)
    print(f"생성됨: {filename}")

make_icon(192, 'icon-192.png')
make_icon(512, 'icon-512.png')
```

또는 https://favicon.io 에서 텍스트로 아이콘 무료 생성 가능합니다.

---

## 📁 파일 구조
```
revit-api-ref/
├── index.html          ← 메인 앱 (모든 기능 포함)
├── sw.js               ← 서비스 워커 (오프라인 지원)
├── manifest.json       ← PWA 설정
├── icon-192.png        ← 앱 아이콘 (직접 생성 필요)
├── icon-512.png        ← 앱 아이콘 (직접 생성 필요)
└── .github/
    └── workflows/
        └── deploy.yml  ← GitHub Pages 자동 배포
```

---

## 🔑 AI 기능 설정

앱 실행 후 → 설정 탭 → 프로바이더 선택 → API 키 입력:

| 프로바이더 | API 키 형식 | 발급 주소 |
|---|---|---|
| Anthropic (Claude) | `sk-ant-api03-...` | console.anthropic.com |
| OpenAI (GPT) | `sk-proj-...` | platform.openai.com/api-keys |
| Google (Gemini) | `AIza...` | aistudio.google.com/apikey |

> API 키는 브라우저 localStorage에만 저장됩니다.

---

## ➕ API 항목 추가 방법

`index.html` 내 `const DB=[...]` 배열에 추가:

```javascript
{
  m:"메서드명",
  cl:"클래스명",
  ns:"Autodesk.Revit.DB",
  cat:"카테고리명",   // 기존 카테고리 사용 시 색상 자동 적용
  tp:"메서드",        // 클래스/메서드/인터페이스/패턴/열거형
  ko:"한국어 설명",
  en:"English description",
  kw:["검색","키워드"],
  ex:`코드 예시\n여러 줄 가능`,
  pm:"파라미터 설명",
},
```
