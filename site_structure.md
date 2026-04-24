# AI 컴포넌트 허브 — 사이트 구조도

```mermaid
graph TD
    A["🏠 index.html<br/>AI 컴포넌트 허브<br/>- 검색 인터페이스<br/>- 추천 프롬프트<br/>- 3가지 진입로"]
    
    A -->|템플릿 탐색| B["📋 browse.html?type=template<br/>템플릿 탐색<br/>- 유형 필터: Template only<br/>- 솔루션 필터<br/>- 카테고리 필터<br/>- 검색"]
    
    A -->|컴포넌트 탐색| C["🔍 browse.html<br/>컴포넌트 탐색<br/>- 유형 필터: Component only<br/>- 2D/3D 필터<br/>- 솔루션 필터<br/>- 검색"]
    
    A -->|AI 생성기| E["✦ generator.html<br/>AI 화면 생성<br/>- 자연어 프롬프트 입력<br/>- AI 기반 레이아웃 생성"]
    
    B -->|템플릿 선택| D["🖼️ detail.html?type=template<br/>템플릿 상세보기<br/>- 미리보기 / 스펙 / 연관"]
    
    C -->|컴포넌트 선택| D
    
    D -->|뒤로| B
    D -->|뒤로| C
    
    D -->|AI 생성| E
    
    F["📊 components 배열"]
    
    G["🎨 데이터 소스"]
    G -->|3D 이미지| G1["images/power/<br/>images/CCTV/<br/>images/HVAC/<br/>images/Equipment/<br/>..."]
    G -->|Template 이미지| G2["images/Solution Template/<br/>IBSILON / eCOBIT /<br/>REBIT / LOBIT / ..."]
    G -->|2D 배경 이미지| G3["images/2D_background/"]
    G -->|2D 심볼 이미지| G4["images/2D_symbol/<br/>SY, 배지, 포인터,<br/>아이콘, 레이블"]
    
    B --> F
    C --> F
    D --> F
    
    F -.->|로드| G
    
    H["🔧 필터 & 검색"]
    H -->|유형| H1["Template / Component"]
    H -->|차원| H2["2D / 3D"]
    H -->|솔루션| H3["IBSILON / eCOBIT /<br/>REBIT / SABIT / LOBIT /..."]
    H -->|카테고리| H4["panel / chart / grid /<br/>sym2d / background /..."]
    H -->|검색어| H5["Name / Tags / Solution"]
    
    B -.-> H
    C -.-> H
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fce4ec
    style F fill:#f1f8e9
    style G fill:#ede7f6
    style H fill:#fff9c4
```

## 📑 페이지별 상세

### 1️⃣ **index.html (홈)**
- 타이틀: "AI 컴포넌트 허브"
- 검색 바: 자연어 프롬프트 입력
- 추천 프롬프트 칩
- 3가지 진입 경로:
  - 템플릿 탐색 → `browse.html?type=template`
  - 컴포넌트 탐색 → `browse.html`
  - AI 생성기 → `generator.html`

### 2️⃣ **browse.html (탐색 페이지)**
**템플릿 모드** (`?type=template`)
- 5개 Solution Template (IBSILON, eCOBIT, REBIT, SABIT, LOBIT...)
- 100+ 실제 대시보드 이미지
- 필터: 솔루션, 카테고리

**컴포넌트 모드** (기본)
- 3D 컴포넌트: 500+ 이미지 (Power, CCTV, HVAC, Equipment, Sensor...)
- 2D 심볼: 50+ (SY 심볼, 배지, 포인터, 아이콘)
- 2D 배경: 25+ 이미지
- 필터: 솔루션, 2D/3D, 카테고리, 검색

### 3️⃣ **detail.html (상세보기)**
- 네비게이션:
  - 템플릿에서 온 경우 → "홈 > **템플릿 탐색** > 선택항목"
  - 컴포넌트에서 온 경우 → "홈 > **컴포넌트 탐색** > 선택항목"
- 3개 탭: 미리보기, 스펙, 연관 컴포넌트
- 다운로드 & AI 생성 버튼

### 4️⃣ **generator.html (AI 생성기)**
- 자연어 프롬프트 입력 → AI 화면 생성
- 생성된 결과 미리보기

---

## 🗂️ 데이터 구조 (browse.html)

```
components = [
  // 3D 컴포넌트 (1000~)
  {
    id: 1000+,
    name: '...',
    sol: 'IBSILON' | 'eCOBIT' | ...,
    solKey: 'ibsilon' | 'ecobit' | ...,
    dim: '3D',
    type: 'component',
    cat: 'power' | 'cctv' | 'equipment' | ...,
    imgSrc: 'images/power/...',
    tags: [...]
  },
  
  // Solution Template (5000~)
  {
    id: 5000+,
    name: '...',
    sol: 'IBSILON',
    dim: '2D',
    type: 'template',
    cat: 'panel',
    imgSrc: 'images/Solution Template/...',
    imgStyle: 'cover'
  },
  
  // 2D 배경 (8000~)
  {
    id: 8000+,
    imgSrc: 'images/2D_background/...',
    cat: 'bg2d'
  },
  
  // 2D 심볼 (9000~)
  {
    id: 9000+,
    name: 'SY 상태 심볼 100px — 01' | '...',
    dim: '2D',
    cat: 'sym2d',
    imgSrc: 'images/2D_symbol/...'
  }
]
```

---

## 🔄 네비게이션 플로우

```
홈 (index.html)
├── 템플릿 탐색
│   ├── browse.html?type=template
│   ├── 템플릿 선택
│   └── detail.html?type=template
│       ├── 뒤로 → browse.html?type=template
│       └── AI 생성 → generator.html
│
├── 컴포넌트 탐색
│   ├── browse.html
│   ├── 컴포넌트 선택
│   └── detail.html
│       ├── 뒤로 → browse.html
│       └── AI 생성 → generator.html
│
└── AI 생성기
    └── generator.html
```

---

## 📊 필터링 체계

| 필터 | 값 | 적용 | 비고 |
|------|-----|------|------|
| **유형** | Template / Component | 둘 다 | 선택 시 한쪽만 표시 |
| **차원** | 2D / 3D | Component only | 템플릿은 자동 필터 |
| **솔루션** | IBSILON, eCOBIT, REBIT, SABIT, LOBIT... | 둘 다 | 다중 선택 불가 |
| **카테고리** | panel, chart, grid, sym2d, background... | 둘 다 | 다중 선택 불가 |
| **검색** | 자유 입력 | 둘 다 | Name, Tags, Solution 검색 |
