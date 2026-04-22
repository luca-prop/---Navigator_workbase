# 기회점수 AOS, DOS

- **AOS**
    
    ### **📊 페르소나별 AOS (기회 지수) 산출 결과**
    
    | 구분 | 페르소나 (역할) | 중요도 (I) | 만족도 (S) | **AOS 결과 (I×(1−S/5))** | 순위 |
    | --- | --- | --- | --- | --- | --- |
    | **핵심** | **김민수** (개발자) | 5 | 2 | **3.0** | **공동 1위** |
    | **핵심** | **이지혜** (의사) | 5 | 2 | **3.0** | **공동 1위** |
    | **확장** | **윤서연** (세무사) | 4 | 2 | **2.4** | **공동 3위** |
    | **핵심** | **정아름** (직장인) | 4 | 2 | **2.4** | **공동 3위** |
    | **핵심** | **박성호** (중개사) | 4 | 3 | **1.6** | 공동 5위 |
    | **핵심** | **최준호** (투자자) | 4 | 3 | **1.6** | 공동 5위 |
    | **극단** | **퀀트 킴** (분석가) | 4 | 3 | **1.6** | 공동 5위 |
    | **극단** | **박 노인** (원주민) | 4 | 3 | **1.6** | 공동 5위 |
    | **확장** | **강동원** (임대인) | 3 | 4 | **0.6** | 9위 |
    | **확장** | **H 건설사** (수주팀) | 3 | 4 | **0.6** | 10위 |
    | **비활성** | **나도박** (단타족) | 2 | 4 | **0.4** | 11위 |
    | **비활성** | **임 소장** (중개사) | 5 | 5 | **0.0** | 12위 |
    
    Sheets로 내보내기
    
    ---
    
    ```jsx
    ### **💡 AOS 결과 분석 및 전략적 시사점**
    
    ### **1. 최우선 공략 (AOS 3.0): 김민수 & 이지혜**
    
    - **분석**: 중요도는 최고(5)인 반면, 기존 대체재(엑셀, 단톡방 등)에 대한 만족도는 매우 낮음(2).
    - **전략**: 이들의 **'시간 빈곤'**과 **'신뢰 결여'**를 해결하는 것이 비즈니스 성공의 핵심입니다. **[역방향 필터링]** 기능은 이 점수를 즉각적으로 낮춰줄 수 있는 강력한 무기입니다.
    
    ### **2. 확장 기회 (AOS 2.4): 윤서연 & 정아름**
    
    - **분석**: 전문적인 상담 리포트가 필요한 세무사와 일반 아파트와의 비교가 절실한 직장인 그룹입니다.
    - **전략**: **[1:1 대조 대시보드]**와 **[워터마크 분석 리포트]** 기능을 통해 핵심 타겟(Core)에서 확장 타겟(Adjacent)으로 시장을 넓히는 가교 역할을 수행합니다.
    
    ### **3. 시장의 장벽 (AOS 0.0): 임 소장**
    
    - **분석**: 중요도는 높으나 현재의 폐쇄적 영업 방식에 대한 만족도가 극도로 높아(5), 플랫폼 도입 의사가 전혀 없는 상태입니다.
    - **전략**: 이들을 설득하기보다는 **박성호(AOS 1.6)**와 같은 젊고 깨어있는 중개사를 먼저 포섭하여 데이터 무결성을 증명하는 **비치헤드 전략**이 유효합니다.
    
    결과적으로 **AOS 2.4 이상의 상위 4인**을 위한 기능을 MVP(최소 기능 제품)의 핵심 스펙으로 확정하는 것이 가장 효율적인 자원 배분 전략이 될 것입니다.
    
    ```
    
    ### **2. 🗂️ 기회 발굴 매트릭스 (Opportunity Matrix)**
    
    - **X축 (가로)**: 현재 대체 솔루션에 대한 **만족도 (Satisfaction)**
    - **Y축 (세로)**: 목표 달성을 위한 **중요도 (Importance)**
    - **Bubble (크기)**: **AOS 기회 지수** (숫자가 클수록 공략 우선순위가 높음)
    
    |  | **[ 1사분면 ] 핵심 기회 영역**
    (High Importance / Low Satisfaction) | **[ 2사분면 ] 경쟁 및 유지 영역**
    (High Importance / High Satisfaction) |
    | --- | --- | --- |
    | **High**
    **Importance**
    (중요도 4~5) | **가장 강력한 페인포인트가 존재하는 MVP 타겟**
    • **김민수** (AOS 3.0) 🟢 *가장 큼*
    • **이지혜** (AOS 3.0) 🟢 *가장 큼*
    • **윤서연** (AOS 2.4) 🟡 *큼*
    • **정아름** (AOS 2.4) 🟡 *큼* | **기존 솔루션이 부분적으로 워킹하나 차별화가 필요한 영역**
    • **박성호** (AOS 1.6) 🟠 *중간*
    • **최준호** (AOS 1.6) 🟠 *중간*
    • **퀀트 킴** (AOS 1.6) 🟠 *중간*
    • **박 노인** (AOS 1.6) 🟠 *중간*
    • 임 소장 (AOS 0.0) 🔴 *기회 없음* |
    | **Low**
    **Importance**
    (중요도 1~3) | **[ 3사분면 ] 니치 / 후순위 영역**
    (Low Importance / Low Satisfaction)
    현재 이 영역에 해당하는 페르소나는 없습니다.
    *(문제 해결에 대한 니즈 자체가 낮은 그룹)* | **[ 4사분면 ] 과잉 충족 / 비핵심 영역**
    (Low Importance / High Satisfaction)
    **기존 솔루션으로 충분히 만족 중이므로 리소스 투입 최소화**
    • 강동원 (AOS 0.6) ⚪ *작음*
    • H 건설사 (AOS 0.6) ⚪ *작음*
    • 나도박 (AOS 0.4) ⚪ *매우 작음* |
    |  | **Low Satisfaction** (만족도 1~2) | **High Satisfaction** (만족도 3~5) |
    
    ```jsx
    ### **💡 매트릭스 기반 전략적 시사점**
    
    결과적으로 당사의 [재개발 의사결정 Navigator]는 자원을 분산시키지 않고 **제1사분면(핵심 기회 영역)**에 위치한 **김민수, 이지혜, 윤서연, 정아름** 4인방의 문제를 해결하는 데 초기 제품 개발(MVP) 역량을 100% 집중해야 합니다. 이들의 불만족(시간 낭비, 정보 불신)을 해소할 때 가장 높은 수익 창출(SOM)이 가능합니다.
    ```
    

- **DOS**
    
    요청하신 **DOS (Discovered Opportunity Score)** 산출과 이를 활용한 **AOS vs DOS 매트릭스** 분석 결과를 정리해 드립니다.
    
    DOS 산출을 위한 **Market Relevance(시장 파급력, TAM %)**는 이전에 분석한 SAM(유효 시장 30~50만 명)과 SOM(핵심 타겟 1,500~3,000명)의 비중, 그리고 제품 확장성을 종합하여 0.1 ~ 0.9 사이의 가중치로 추정 및 적용했습니다.
    
    ---
    
    ### **1. DOS(Discovered Opportunity Score) 산출 결과**
    
    ### **📊 1. DOS (발견된 기회 점수) 산출 결과**
    
    > **계산식:** `DOS = (Importance - Satisfaction) × Market Relevance(TAM %)`
    > 
    
    | 페르소나 (역할) | 주요 Pain (문제) | I (중요도) | S (만족도) | Market Relevance (시장 파급력) | **DOS 산출** |
    | --- | --- | --- | --- | --- | --- |
    | **김민수** (Core) | 분석 시간 부족 (수작업 노가다) | 5 | 2 | **0.9** (SAM 대다수의 공통 니즈) | (5-2) × 0.9 = **2.7** |
    | **이지혜** (Core) | 정보 비대칭 및 데이터 불신 | 5 | 2 | **0.9** (정비사업 투자 시장 전체의 핵심 문제) | (5-2) × 0.9 = **2.7** |
    | **정아름** (Core) | 대안(기축)과의 비교 분석 불가 | 4 | 2 | **0.8** (일반 부동산 투자자로의 확장성 큼) | (4-2) × 0.8 = **1.6** |
    | **최준호** (Core) | 자본 맞춤형 역방향 필터 부재 | 4 | 3 | **0.8** (의사결정 툴로서의 범용성) | (4-3) × 0.8 = **0.8** |
    | **윤서연** (Adjacent) | 객관적 상담 리포트 지표 부재 | 4 | 2 | **0.4** (세무/컨설팅 등 B2B 니치 마켓) | (4-2) × 0.4 = **0.8** |
    | **박성호** (Core) | 브리핑 툴 및 진성 매수자 부재 | 4 | 3 | **0.6** (공급망 락인을 위한 핵심 B2B 시장) | (4-3) × 0.6 = **0.6** |
    | **박 노인** (Extreme) | 디지털 소외로 인한 가치 파악 불가 | 4 | 3 | **0.3** (고령층 원주민 한정, 유료화 전환 낮음) | (4-3) × 0.3 = **0.3** |
    | **퀀트 킴** (Extreme) | Raw 데이터 연동 및 가공 갈증 | 4 | 3 | **0.2** (극소수 파워 유저 및 퀀트 투자자) | (4-3) × 0.2 = **0.2** |
    | **임 소장** (Non-user) | 플랫폼의 정보 독점 침해 적대감 | 5 | 5 | **0.2** (시장 혁신을 거부하는 소수 보수층) | (5-5) × 0.2 = **0.0** |
    | **강동원** (Adjacent) | 초기 노후도 탐색 데이터 부족 | 3 | 4 | **0.5** (초기 탐색용으로 경쟁사 이미 점유율 높음) | (3-4) × 0.5 = **-0.5** |
    | **H 건설사** (Adjacent) | 실시간 매물 및 조합 민심 파악 | 3 | 4 | **0.2** (극소수 엔터프라이즈 B2B) | (3-4) × 0.2 = **-0.2** |
    | **나도박** (Non-user) | 분석 도구보다 카더라 정보 선호 | 2 | 4 | **0.1** (당사 타겟과 정반대의 투기성 유저) | (2-4) × 0.1 = **-0.2** |
    
    Sheets로 내보내기
    
    ---
    
    ### **📈 2. AOS vs DOS 기회 매트릭스**
    
    도출된 AOS(고객 체감 중요도)와 DOS(시장 파급력)를 기준으로 전략적 사분면(Quadrant)을 구성했습니다.
    
    ```mermaid
    flowchart TD
    
    %% === 상단 (High AOS) ===
    subgraph HighAOS["High AOS (Strong Need)"]
    direction LR
    Q2["💡 Q2. 개선기회 (Niche)<br>High AOS / Low DOS"]:::q2
    Q1["🔥 Q1. 혁신기회 (Core Target)<br>High AOS / High DOS"]:::q1
    end
    
    %% === 하단 (Low AOS) ===
    subgraph LowAOS["Low AOS (Weak Need)"]
    direction LR
    Q4["🚫 Q4. 과잉투자 (Avoid)<br>Low AOS / Low DOS"]:::q4
    Q3["⚙️ Q3. 유지관리 (Scale-up)<br>Low AOS / High DOS"]:::q3
    end
    
    Q2 --> Q4
    Q1 --> Q3
    
    %% === 스타일 ===
    classDef q1 fill:#FFE0B2,stroke:#E65100,stroke-width:1.5px;
    classDef q2 fill:#E0F7FA,stroke:#00796B,stroke-width:1.5px;
    classDef q3 fill:#E8EAF6,stroke:#283593,stroke-width:1.5px;
    classDef q4 fill:#F5F5F5,stroke:#424242,stroke-width:1.5px;
    classDef axis fill:none,stroke:none,color:#555,font-size:11px,font-weight:bold;
    ```
    
    ---
    
    ### **📋 3. 매트릭스 기반 전략 도출 테이블**
    
    | Pain / Goal (해결 과제) | AOS | DOS | Quadrant | 페르소나 | 전략 및 시사점 |
    | --- | --- | --- | --- | --- | --- |
    | **분석 시간 단축 (역방향 필터링)** | 3.0 | 2.7 | **Q1** | **Core** (김민수) | **[타겟팅 1순위]** PMF 달성을 위한 절대적 MVP 기능. 모든 개발 리소스를 우선 투입해야 함. |
    | **정보 비대칭 해소 (Verified 뱃지)** | 3.0 | 2.7 | **Q1** | **Core** (이지혜) | **[타겟팅 1순위]** 시장의 신뢰를 확보하는 핵심 해자(Moat). 오프라인 중개사 연계 필수. |
    | **대안 비교 (1:1 대조 대시보드)** | 2.4 | 1.6 | **Q1** | **Core** (정아름) | **[시장 확장 1순위]** 재개발 투자에 한정되지 않고, 일반 아파트 투자자를 끌어오는 핵심 후크(Hook) 기능. |
    | **상담용 객관적 지표 (B2B 리포트)** | 2.4 | 0.8 | **Q2** | **Adjacent** (윤서연) | **[수익성 개선 기회]** 대중적 확산성은 낮으나 지불 의사(WTP)가 높은 니치 타겟용 고단가 기능으로 기획. |
    | **진성 매수자 매칭 (브리핑 툴)** | 1.6 | 0.6 | **Q3** | **Core B2B** (박성호) | **[락인 및 유지관리]** 고객의 Pain은 상대적으로 낮게 체감되나, 플랫폼의 생존(데이터 공급)을 위해 유지·강화해야 할 공급망 전략. |
    | **맞춤형 시나리오 필터 (탐색 최적화)** | 1.6 | 0.8 | **Q3** | **Core** (최준호) | **[유지관리]** Q1의 혁신 기능들이 안정화된 이후 기능 편의성을 돕기 위해 고도화. |
    | **Raw Data 연동 및 API 제공** | 1.6 | 0.2 | **Q4** | **Extreme** (퀀트 킴) | **[과잉 투자 방지]** 소수의 파워유저를 위한 고비용 개발이므로 초기 단계에서는 보류. |
    | **초기 노후도 탐색 및 행정 모니터링** | 0.6 | -0.5 | **Q4** | **Adjacent** | **[보류/경쟁 회피]** 이미 경쟁사(부동산플래닛, 얼마집 등)가 장악한 영역이므로 자원 투입 배제. |
    
    ### **💡 결론 인사이트**
    
    DOS 분석 결과, [개인화 프롭테크: 재개발 의사결정 Navigator]의 가장 강력한 비즈니스 기회(Q1)는 명확히 **"시간 빈곤을 해결하는 초개인화 필터링"**과 **"신뢰할 수 있는 데이터의 시각화"**에 있습니다. Q1 영역을 완벽하게 구현한 뒤, Q3(공급자 B2B 락인)로 서비스 규모를 스케일업(Scale-up)하는 것이 가장 이상적인 제품 로드맵입니다.
    

- **AOS-DOS Combined Matrix 시각화**
    
    앞서 도출한 **AOS(고객 체감 중요도)**와 **DOS(시장 파급력 기회)** 데이터를 바탕으로, 전략적 의사결정을 돕는 2가지 형태의 Mermaid 시각화 차트를 제공해 드립니다.
    
    ### 📊 1. AOS-DOS 분면 차트 (Quadrant Chart)
    
    각 해결 과제(기능)들이 매트릭스 상 어느 위치에 분포하는지 직관적인 좌표 점으로 보여주는 차트입니다. 우상단(Q1)에 위치할수록 최우선 개발 대상입니다.
    
    ```mermaid
    quadrantChart
        title AOS-DOS Combined Opportunity Matrix
        x-axis "Low DOS (시장 파급력 낮음)" --> "High DOS (시장 파급력 높음)"
        y-axis "Low AOS (고객 체감 니즈 낮음)" --> "High AOS (고객 체감 니즈 높음)"
        quadrant-1 "🔥 Q1. 혁신기회 (Core Target)"
        quadrant-2 "💡 Q2. 개선기회 (Niche)"
        quadrant-3 "🚫 Q4. 과잉투자 (Avoid)"
        quadrant-4 "⚙️ Q3. 유지관리 (Scale-up)"
        
        "역방향 필터링 (김민수)": [0.85, 0.90]
        "Verified 뱃지 (이지혜)": [0.90, 0.85]
        "1:1 대안 비교 (정아름)": [0.70, 0.75]
        "상담용 B2B 리포트 (윤서연)": [0.35, 0.75]
        "맞춤형 시나리오 (최준호)": [0.65, 0.45]
        "진성 매수자 매칭 (박성호)": [0.60, 0.35]
        "Raw Data & API (퀀트 킴)": [0.25, 0.40]
        "초기 노후도 탐색 (강동원)": [0.10, 0.15]
    ```
    
    ---
    
    ### 🗂️ 2. 상세 전략 블록 차트 (Flowchart Matrix)
    
    각 사분면(Quadrant)별 핵심 타겟과 과제를 텍스트 구조로 명확하게 보여주는 요약형 차트입니다.
    
    ```mermaid
    flowchart TD
    
    %% === 상단 (High AOS) ===
    subgraph High_AOS ["High AOS (고객 체감 니즈 강함)"]
        direction LR
        Q2["<b>💡 Q2. 개선기회 (Niche Target)</b><br><span style='font-size:12px; font-weight:normal;'>High AOS / Low DOS</span><br><br><div style='text-align:left; font-size:13px; font-weight:normal; line-height:1.6;'>• B2B 상담 리포트 <span style='color:#00796B'>(윤서연 | AOS 2.4 / DOS 0.8)</span></div>"]:::q2
        
        Q1["<b>🔥 Q1. 혁신기회 (Core Target)</b><br><span style='font-size:12px; font-weight:normal;'>High AOS / High DOS</span><br><br><div style='text-align:left; font-size:13px; font-weight:normal; line-height:1.6;'>• 맞춤 역방향 필터 <span style='color:#E65100'>(김민수 | AOS 3.0 / DOS 2.7)</span><br>• 매물 검증 뱃지 <span style='color:#E65100'>(이지혜 | AOS 3.0 / DOS 2.7)</span><br>• 아파트 1:1 비교 <span style='color:#E65100'>(정아름 | AOS 2.4 / DOS 1.6)</span></div>"]:::q1
    end
    
    %% === 하단 (Low AOS) ===
    subgraph Low_AOS ["Low AOS (고객 체감 니즈 약함)"]
        direction LR
        Q4["<b>🚫 Q4. 과잉투자 (Avoid)</b><br><span style='font-size:12px; font-weight:normal;'>Low AOS / Low DOS</span><br><br><div style='text-align:left; font-size:13px; font-weight:normal; line-height:1.6;'>• Raw Data API <span style='color:#616161'>(퀀트 킴 | AOS 1.6 / DOS 0.2)</span><br>• 노후도 탐색 <span style='color:#616161'>(강동원 | AOS 0.6 / DOS -0.5)</span><br>• 행정 모니터링 <span style='color:#616161'>(H건설사 | AOS 0.6 / DOS -0.2)</span></div>"]:::q4
        
        Q3["<b>⚙️ Q3. 유지관리 (Scale-up)</b><br><span style='font-size:12px; font-weight:normal;'>Low AOS / High DOS</span><br><br><div style='text-align:left; font-size:13px; font-weight:normal; line-height:1.6;'>• 시나리오 필터 <span style='color:#283593'>(최준호 | AOS 1.6 / DOS 0.8)</span><br>• B2B 고객 매칭 <span style='color:#283593'>(박성호 | AOS 1.6 / DOS 0.6)</span></div>"]:::q3
    end
    
    %% === 구조 연결 ===
    Q2 --- Q1
    Q4 --- Q3
    High_AOS --- Low_AOS
    
    %% === 스타일링 ===
    classDef q1 fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#000;
    classDef q2 fill:#E0F7FA,stroke:#00796B,stroke-width:2px,color:#000;
    classDef q3 fill:#E8EAF6,stroke:#283593,stroke-width:2px,color:#000;
    classDef q4 fill:#F5F5F5,stroke:#757575,stroke-width:2px,color:#000;
    classDef default font-weight:bold;
    ```
    
    ### 💡 시각화 기반 프로덕트 전략(Roadmap) 요약
    
    1. **MVP 집중 (Q1)**: 차트 우상단(Q1)에 몰려있는 핵심 페르소나 3인의 문제(**역방향 필터링, 데이터 검증 뱃지, 1:1 기회비용 대조**)를 해결하는 것이 이번 비즈니스의 승패를 가릅니다.
    2. **Phase 2 확장 (Q3)**: 초기 유저가 확보되면, 우하단(Q3)의 **진성 매수자 매칭** 기능을 통해 중개사들의 공급 락인(Lock-in)을 강화하여 시장 점유율을 넓힙니다.
    3. **투자 보류 (Q4)**: 좌하단(Q4)의 노후도 탐색이나 Raw Data 제공 등은 투자 대비 시장 파급력이 낮으므로 초기 백로그(Backlog)에서 과감히 제외하는 것이 바람직합니다.