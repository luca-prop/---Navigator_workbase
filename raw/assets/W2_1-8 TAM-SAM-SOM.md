graph TD
    %% 1단계: TAM
    TAM["<b>TAM: 국내 프롭테크 전체 시장</b><br/>(약 1.6조 원 / 글로벌 74조 원 규모)"]

    %% 2단계: SAM
    TAM --> SAM["<b>SAM: 정비사업 데이터 분석 시장</b><br/>(고관여 투자자 약 30~50만 명)"]

    %% 3단계: 세그먼트 분석 (수평 배열)
    SAM --> Segments
    
    subgraph Segments ["시장 세그먼트 (2x2 Matrix)"]
        direction LR
        A["<b>[A] 정보 추종형</b><br/>커뮤니티 의존"]
        B["<b>[B] 네트워크형 (B2B)</b><br/>현장 중개사 락인"]
        C["<b>[C] 스마트 비기너 (B2C)</b><br/>데이터 기반 실전투자"]
        D["<b>[D] 퀀트 / 파워유저</b><br/>고도화 시뮬레이션"]
    end

    %% 전략적 연결: Two-Track 비치헤드
    B -- "현장 매물/데이터 공급" --> Platform["<b>정비사업 특화 플랫폼 (MVP)</b><br/>역방향 필터링 & 기회비용 시각화"]
    C -- "유료 구독 & 진성 리드" --> Platform
    
    %% 4단계: SOM
    Platform --> SOM["<b>SOM: 1년차 비치헤드 시장</b><br/>(유료 유저 100명 / 연 7,560만 원)"]

    %% 스타일링
    style TAM fill:#f5f5f5,stroke:#333,stroke-width:2px
    style SAM fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Segments fill:transparent,stroke:#999,stroke-dasharray: 5 5
    style B fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style C fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Platform fill:#ede7f6,stroke:#4527a0,stroke-width:2px
    style SOM fill:#fce4ec,stroke:#c2185b,stroke-width:3px