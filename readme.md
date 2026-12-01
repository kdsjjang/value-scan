# ValueScan — AI 물품 가치 & 중고 시세 측정

사진 한 장으로 물품의 외관 상태 등급과 국내 중고 실거래 적정 시세를 즉시 산출하고, 당근마켓 판매글 자동 작성부터 향후 6개월 시세 전망까지 제공하는 AI 비전 감정 웹 서비스입니다.

🔗 **서비스 바로가기:** [https://kdsjjang.github.io/value-scan/](https://kdsjjang.github.io/value-scan/)

---

## 주요 기능

* **AI 비전 정밀 감정**
  * 스마트폰, 콘솔 게임기, PC 주요 부품(그래픽카드 등), 음향기기 및 생활용품 사진을 업로드하면 외관 보존도, 시장 수요도, 가격 방어력을 분석해 상태 등급(S ~ A 등급)과 적정 시세를 산출합니다.
* **향후 6개월 시세 추이 예측**
  * 최근 3개월간의 국내 중고 거래 실거래가 변동 추이를 반영해 향후 6개월간의 예상 시세 흐름을 차트로 시각화합니다.
* **당근마켓 직거래 브릿지**
  * AI 검수 내역과 희망 판매가가 정리된 판매글을 원클릭으로 클립보드에 복사하고 당근마켓으로 바로 연결합니다.
* **공식 AI 디지털 감정서 & 감정 기록장**
  * 무결성 검증 해시와 세부 진단 점수가 포함된 디지털 감정서를 발급·저장할 수 있으며, 브라우저 내장 스토리지(`localStorage`)를 통해 최근 감정 기록을 자동으로 관리합니다.

---

## 기술 스택

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript, Chart.js
* **AI & API Proxy:** Google Gemini Vision API, Cloudflare Workers (API 키 보호 및 리전 라우팅 처리)
* **Deployment:** GitHub Pages

---

## 프로젝트 구조

```text
value-scan/
├── index.html      # 메인 UI, 이미지 압축 처리, 시세 차트 및 감정 로직
└── README.md       # 프로젝트 소개 문서
