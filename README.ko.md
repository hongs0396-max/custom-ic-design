# Custom IC Design (0.5 µm CMOS)

[English](README.md)

세종대학교 반도체CAD실험(2025년 2학기)에서 진행한 트랜지스터 레벨 회로 설계와
풀커스텀 레이아웃입니다. 세 프로젝트 모두 개인 작업입니다.

**사용 툴:** Cadence Virtuoso, Siemens Calibre (DRC / LVS / PEX), Synopsys HSPICE

| 프로젝트 | 검증 단계 | 주요 결과 |
|---|---|---|
| [1. DP-TSPC D 플립플롭](#1-dp-tspc-d-플립플롭) | Post-layout | 550 MHz, 지터 17 ps p-p (0.93 %), clk-to-Q 1.76 ns, 7.2 mW, 4,540 µm² |
| [2. 4:1 Serializer](#2-41-serializer) | Schematic | 2 Gb/s, 지터 14.9 ps (2.98 %), 33 mW, 16.5 pJ/bit |
| [3. 로직 셀 레이아웃 (6종)](#3-로직-셀-레이아웃-6종) | Post-layout | DRC/LVS clean, 셀별 프리/포스트 레이아웃 지연 비교 |

스크린샷과 측정 결과만 올렸습니다. 넷리스트, PDK 파일, 공정 파라미터는 포함하지 않습니다.

---

## 1. DP-TSPC D 플립플롭

**목표:** 550 MHz 이상, 지터는 클럭 주기의 1 % 미만 (post-layout, V<sub>DD</sub> = 5 V)

**DP-TSPC를 고른 이유:** 기존 TSPC는 내부 노드를 직렬 PMOS 2개로 충전해야 해서 셋업
타임이 깁니다(논문 [1] 기준 약 0.25 ns). DP-TSPC는 CLK가 Low일 때 내부 노드 두 개를
미리 프리차지하므로, 평가 구간에는 방전 경로만 있으면 됩니다.

### 설계 과정

1. **입력 신호 정리.** 처음에는 CLK·D·Q가 풀스윙에 도달하지 못했습니다. 테이퍼드
   버퍼 체인을 넣고 단간 비율 ×1.5와 ×2.0을 비교했습니다. 이 테스트벤치 부하에서는
   ×1.5가 지연과 PDP 모두 낮았습니다. ×2.0은 커진 트랜지스터의 자기 부하가 구동력
   증가보다 컸습니다.
2. **포스트 레이아웃 아이 다이어그램 기준 사이징.**
   - 평가 속도 개선: Footer MN1 4.8 → 8.0 µm, 입력 MN0 3.2 → 6.0 µm
   - 느린 상승 엣지 개선: 출력 풀업 MP2 3.2 → 11.0 µm
   - 상승 엣지가 두 갈래로 갈라지는 현상 완화: MN2 1.6 → 3.0 µm (논문 [1]의 조건에 따라 MN0는 MN2의 2배 유지)
   - 아이 교차점 중앙 정렬: 출력 스택 MN3/MN4 3.5 µm
3. **남은 갈라짐은 레이아웃으로 해결.** 사이징으로 간격은 줄었지만 지터를 1 % 아래로
   내리지는 못했습니다. MP1·MP2에 멀티핑거를 적용해 갈라짐을 없앴습니다.
4. **레이아웃 원칙:** CLK·D를 먼저 최단 직선 경로로 배선, 게이트 컨택을 최소 간격으로
   붙여 폴리 길이 단축, 다이내믹 노드 주변 쉴딩

### 결과 (post-layout)

| 항목 | 값 |
|---|---|
| 동작 속도 | 550 Mb/s (550 MHz) |
| Clock-to-Q 지연 | 1.76 ns |
| 지터 | 17 ps p-p (주기 1,818 ps의 0.93 %), RMS 7.14 ps |
| 소비 전력 | 7.2 mW (5 V × 1.44 mA) |
| 에너지 효율 | 13.09 pJ/bit |
| 면적 | 57.91 × 78.4 µm = 4,540 µm² |

| 회로도 | 레이아웃 |
|---|---|
| ![schematic](01-dp-tspc-dff/img/schematic.png) | ![layout](01-dp-tspc-dff/img/layout.png) |

| Post-layout 과도 응답 (D / CLK / Q) | 아이 다이어그램과 지터 히스토그램 |
|---|---|
| ![transient](01-dp-tspc-dff/img/post_layout_transient.png) | ![eye](01-dp-tspc-dff/img/eye_jitter.png) |

### 한계

- Clock-to-Q(1.76 ns)가 주기(1.818 ns)의 약 97 %를 차지해 다음 단의 셋업 마진이
  작습니다. 출력 드라이버를 한 단 더 나누면 여유를 확보할 수 있습니다.
- 600 MHz 이상에서는 지터가 1 %를 넘고 아이가 불안정해졌습니다.

---

## 2. 4:1 Serializer

**목표:** 지터 3 % 미만에서 최대 데이터 속도. SK hynix GDDR6 논문 [2]의 송신단 구조를
기반으로 했습니다. **회로도(schematic) 시뮬레이션까지만 진행했고 레이아웃은 없습니다.**

### 설계 과정

- **메인 드라이버와 피드백 EQ 필터 제거.** 버퍼 단 수가 n일 때 전원 노이즈 지터는 n에,
  랜덤 지터는 √n에 비례해 커집니다 [3]. 메인 드라이버를 빼서 경로를 줄이고 전력도
  줄였으며, 프리드라이버가 부하를 직접 구동하도록 했습니다.
- **입력에서 출력 방향으로 한 단씩 최적화:**
  1. *샘플러:* 샘플러 NAND 뒤에 버퍼를 넣어 풀스윙 복원
  2. *Merging NAND:* 직렬 풀다운 NMOS를 두 갈래 병렬 경로로 나누고, PMOS를 크게 잡아
     (비대칭 P/N) 상승·하강 시간 균형
  3. *출력 체인:* 단간 비율을 ×2 대신 ×1.5로 변경 (25.6 µm 대신 12.8 → 19.2 µm).
     이 부하에서는 엣지가 더 가파르고 지터가 낮았습니다.
- **대칭성:** 4개 데이터 경로(D0–D3)에 같은 사이징을 적용해 채널 간 스큐 방지
- **멀티핑거:** 시도했지만 회로도 단계에서는 레이아웃 기생 성분이 반영되지 않아
  차이가 거의 없어서 싱글 핑거로 유지

### 결과 (schematic)

| 항목 | 값 |
|---|---|
| 데이터 속도 | 2 Gb/s |
| 지터 | 14.9 ps (UI의 2.98 %) |
| 소비 전력 | 33.0 mW (5 V × 6.6 mA) |
| 에너지 효율 | 16.5 pJ/bit |

| 샘플러 (4개 중 1개) | Merging NAND와 출력단 |
|---|---|
| ![sampler](02-4to1-serializer/img/sampler_schematic.png) | ![output](02-4to1-serializer/img/output_stage_schematic.png) |

| 2 Gb/s에서 din<0:3> → dout | 아이 다이어그램과 지터 히스토그램 |
|---|---|
| ![transient](02-4to1-serializer/img/transient_2gbps.png) | ![eye](02-4to1-serializer/img/eye_jitter.png) |

### 한계

- 프리 레이아웃 결과입니다. 레이아웃 기생 성분이 들어가면 지연과 지터가 늘어납니다.

---

## 3. 로직 셀 레이아웃 (6종)

NAND2, NOR2, D 래치 2종, 마스터-슬레이브 D 플립플롭 2종
(Type 1: 전송 게이트 기반 16T, Type 2: 트라이스테이트 인버터 기반 20T).
모두 Calibre DRC·LVS를 통과했고, PEX 전후 지연(50 % → 50 %)을 측정했습니다.

| 셀 | 크기 (µm) | 프리 레이아웃 평균 지연 | 포스트 레이아웃 평균 지연 | 증가율 | 최대 속도 (post) |
|---|---|---|---|---|---|
| NAND2 | 18.7 × 23.5 | 199.5 ps | 523 ps | +162 % | 1.91 GHz |
| NOR2 | 18.61 × 29.63 | 97 ps | 335 ps | +245 % | 2.90 GHz |
| D 래치 Type 1 | 34.36 × 23.4 | 331 ps | 985 ps | +197 % | 1.015 GHz |
| D 래치 Type 2 | 38.98 × 23.45 | 324 ps | 915 ps | +182 % | 1.09 GHz |
| DFF Type 1 | 73.4 × 25.5 | 2,530 ps | 5,775 ps | +128 % | 134.75 MHz |
| DFF Type 2 | 78.2 × 23.65 | 2,295 ps | 6,700 ps | +191 % | 105.9 MHz |

게이트와 래치의 최대 속도는 1 / (포스트 레이아웃 평균 지연)입니다. 플립플롭은
Clock-to-Q 지연, 조합 회로 지연, 셋업 타임을 함께 반영했습니다.

| NAND2 | NOR2 | D 래치 Type 1 |
|---|---|---|
| ![nand2](03-cell-layouts/img/nand2.png) | ![nor2](03-cell-layouts/img/nor2.png) | ![dlatch1](03-cell-layouts/img/dlatch_type1.png) |

| D 래치 Type 2 | DFF Type 1 | DFF Type 2 |
|---|---|---|
| ![dlatch2](03-cell-layouts/img/dlatch_type2.png) | ![dff1](03-cell-layouts/img/dff_type1.png) | ![dff2](03-cell-layouts/img/dff_type2.png) |

**후속 분석:** NOR2의 하강 지연이 44 ps에서 270 ps로(+513 %) 6개 셀 중 가장 크게
늘었습니다. 이 결과를 기생 RC 추정으로 다시 확인한 내용은
[parasitic-rc-estimator](https://github.com/hongs0396-max/parasitic-rc-estimator)에 있습니다.

---

## 참고 문헌

1. K.-Y. Chae, H.-J. Ki, I.-C. Hwang and S.-W. Kim, "Double precharge TSPC for high-speed
   dual-modulus prescaler," *IEEE TENCON*, 1999, pp. 609–612.
2. K.-D. Hwang et al., "A 16Gb/s/pin 8Gb GDDR6 DRAM ...," *IEEE ISSCC*, 2018.
3. X. Mo et al., "Design methodologies for low-jitter CMOS clock distribution,"
   *IEEE Open Journal of the Solid-State Circuits Society*, 2021.
