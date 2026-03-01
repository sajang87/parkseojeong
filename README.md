# 🎖️ 나의 리더십 페르소나 테스트

ARMY MBTI로 나의 군인 DNA를 발견하는 심리 테스트입니다.
20가지 일상 시나리오로 S/A · T/I · R/F · H/C 4가지 축을 분석하여
16가지 리더십 유형 코드와 맞춤 육군 병과를 추천합니다.

## 📁 파일 구조

```
army-persona-test/
├── index.html   # 골격 (HTML 구조)
├── style.css    # 스타일 (디자인·레이아웃)
├── app.js       # 동작 (질문 데이터·결과 로직)
└── README.md
```

## 🚀 배포 방법

### GitHub Pages
1. 이 폴더를 GitHub 저장소에 푸시
2. Settings → Pages → Branch: main / (root) → Save
3. `https://<username>.github.io/<repo>/` 로 접속

### Netlify
1. GitHub 저장소 연결 또는 폴더 드래그앤드롭
2. Build command: (없음), Publish directory: `.`
3. 자동 배포 완료

### Vercel
```bash
npx vercel --prod
```

## 🧬 유형 코드 구조

| 축 | 좌 | 우 |
|---|---|---|
| S/A | 기획형 (Strategy) | 실행형 (Action) |
| T/I | 협력형 (Team) | 자립형 (Independent) |
| R/F | 정도형 (Rule) | 적응형 (Flexible) |
| H/C | 공감형 (Heart) | 분석형 (Cold) |

총 **16가지** 유형 코드 (STRC, AIRF, ATRC 등)

## 🏅 추천 병과 범위

전투병과 · 기술병과 · 행정병과 · 특수병과 — 총 21개 병과
