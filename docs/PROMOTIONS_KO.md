# 20개 문파 400개 무공 승급 목록과 누적 계산 안내

## 1. 경험치 비용과 승급 구조

- 각 문파는 무료 입문 표식 1개, 주력 무학 6개, 내공과 호신 6개, 기동과 보조 6개, 최종 무학 1개로 정확히 20개 승급을 가집니다(전체 400개).
- 무료 입문 표식에는 `This Promotion is free`가 부여되어 유료 승급 횟수에 포함되지 않습니다.
- Unciv `5.0.7` `UnitPromotions.kt` 기준 유료 승급 n회의 다음 비용은 수정치 없이 `10 * n`입니다. 유료 승급 19회(분기 18개 + 최종 무학 1개)의 누적 경험치는 `10 + 20 + ... + 190 = 1,900 XP`입니다.
- 분기별 6개 승급은 초성과 대성이 모두 누적 적용됩니다. 최종 무학은 세 분기의 마지막 대성 3종을 모두(AND) 습득해야 해금됩니다.
- 참고 밸런스 제안: 이번 버전은 명세에 따라 기본 경험치 비용 산식을 유지했습니다. 만약 일반 속도에서 1,900 XP 도달이 지나치게 느리게 느껴진다면, 추후 별도 옵션 모드로 수련 시설 시작 경험치를 늘리거나 문파원 전투 경험치 획득 배율을 조정하는 방안을 검토할 수 있습니다.

## 2. 누적 계산 예시

### 예시 1: 마교(`WH HeavenlyDemon`) 전체 20개 습득 시 주요 누적치
- 주력 무학 누적: 턴당 1회 추가 공격(천마권법 초성), 공격 +250%(천마권법 +30%/+50%, 천마검법 +60%/+110%), 근접 부대 상대 +110%(천마장법 +45%/+65%).
- 내공과 호신 누적: 휴식 회복 +25(천마심법 +10/+15), 적 처치 시 체력 30 회복 및 부상 페널티 제거(1단계), 상시 전투력 +270%(천마기결 +45%/+65%, 천마강기 +60%/+100%).
- 기동과 보조 누적: 시야 +1, 이동력 +1, ZOC 무시(천마유령보), 원거리 방어 +110%(천마잠영술 +45%/+65%), 협공 보너스 +230%(천마군림보 +90%/+140%).
- 최종 무학 `천마신공` 추가: 상시 전투력 +160%(총 상시 +430%, 공격 시 합계 +680%), 공격 후 이동 가능, 적 처치 시 체력 50 추가 회복(처치 회복 합계 80).

### 예시 2: 혈교(`WH BloodCult`) 처치 회복 누적
- `혈기공` 초성(처치 회복 30) + `혈기공` 대성(처치 회복 30) + 최종 무학 `혈신대법`(처치 회복 50) = 적 전투 부대 처치 시 총 체력 110 회복(사실상 매 처치마다 완전 회복) 및 1단계부터 1회 추가 공격.

### 예시 3: 녹림(`WH Greenwood`) 약탈 수입 배율
- Unciv 엔진은 약탈 수입 보너스를 곱연산으로 적용합니다. 국가 특성 `[+100]%`(2.0배)와 최종 무학 `녹림패왕공`의 `[+75]%`(1.75배)가 곱해져 정확히 기본의 3.5배(+250%)가 됩니다.

## 3. 문파별 전체 승급 400개 목록

### 소림사 (`WH Shaolin`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Shaolin Initiate` | 소림사 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Shaolin M1T1` | 소림사 나한권 초성 | `WH Shaolin Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Shaolin M1T2` | 소림사 나한권 대성 | `WH Shaolin M1T1` | `[+50]% Strength <when attacking>; Before engaging in combat performs an extra ranged attack with [40]% of melee combat strength` |
| 주력 무학 | `WH Shaolin M2T1` | 소림사 대력금강수 초성 | `WH Shaolin M1T2` | `[+45]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Shaolin M2T2` | 소림사 대력금강수 대성 | `WH Shaolin M2T1` | `[+65]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Shaolin M3T1` | 소림사 백보신권 초성 | `WH Shaolin M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Shaolin M3T2` | 소림사 백보신권 대성 | `WH Shaolin M3T1` | `[+110]% Strength <vs cities>` |
| 내공과 호신 | `WH Shaolin I1T1` | 소림사 호신강기 초성 | `WH Shaolin Initiate` | `[+30]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Shaolin I1T2` | 소림사 호신강기 대성 | `WH Shaolin I1T1` | `[+50]% Strength <vs [Ranged] units> <when defending>; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Shaolin I2T1` | 소림사 금강불괴신공 초성 | `WH Shaolin I1T2` | `[+45]% Strength <when defending>` |
| 내공과 호신 | `WH Shaolin I2T2` | 소림사 금강불괴신공 대성 | `WH Shaolin I2T1` | `[+65]% Strength <when defending>` |
| 내공과 호신 | `WH Shaolin I3T1` | 소림사 세수경 초성 | `WH Shaolin I2T2` | `[+20] HP when healing` |
| 내공과 호신 | `WH Shaolin I3T2` | 소림사 세수경 대성 | `WH Shaolin I3T1` | `[+30] HP when healing` |
| 기동과 보조 | `WH Shaolin S1T1` | 소림사 금강부동신법 초성 | `WH Shaolin Initiate` | `[+30]% Strength <when defending>` |
| 기동과 보조 | `WH Shaolin S1T2` | 소림사 금강부동신법 대성 | `WH Shaolin S1T1` | `[+50]% Strength <when defending>; No damage penalty for wounded units` |
| 기동과 보조 | `WH Shaolin S2T1` | 소림사 일위도강 초성 | `WH Shaolin S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Shaolin S2T2` | 소림사 일위도강 대성 | `WH Shaolin S2T1` | `Eliminates combat penalty for attacking over a river` |
| 기동과 보조 | `WH Shaolin S3T1` | 소림사 사자후 초성 | `WH Shaolin S2T2` | `[+60]% Strength <vs [Mounted] units>` |
| 기동과 보조 | `WH Shaolin S3T2` | 소림사 사자후 대성 | `WH Shaolin S3T1` | `[+120]% Strength <vs [Mounted] units>` |
| 최종 무학 | `WH Shaolin Ultimate` | 소림사 역근경 | `WH Shaolin M3T2, WH Shaolin I3T2, WH Shaolin S3T2` (3종 AND) | `[+160]% Strength; [+35] HP when healing; All healing effects doubled; Only available <for units with [WH Shaolin M3T2]>; Only available <for units with [WH Shaolin I3T2]>; Only available <for units with [WH Shaolin S3T2]>` |

### 무당파 (`WH Wudang`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Wudang Initiate` | 무당파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Wudang M1T1` | 무당파 면장 초성 | `WH Wudang Initiate` | `[+30]% Strength <when defending>` |
| 주력 무학 | `WH Wudang M1T2` | 무당파 면장 대성 | `WH Wudang M1T1` | `[+50]% Strength <when defending>; Can move after attacking` |
| 주력 무학 | `WH Wudang M2T1` | 무당파 태극권 초성 | `WH Wudang M1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Wudang M2T2` | 무당파 태극권 대성 | `WH Wudang M2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Wudang M3T1` | 무당파 태극검법 초성 | `WH Wudang M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Wudang M3T2` | 무당파 태극검법 대성 | `WH Wudang M3T1` | `[+100]% Strength <when attacking>` |
| 내공과 호신 | `WH Wudang I1T1` | 무당파 태극기공 초성 | `WH Wudang Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Wudang I1T2` | 무당파 태극기공 대성 | `WH Wudang I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Wudang I2T1` | 무당파 양의심법 초성 | `WH Wudang I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Wudang I2T2` | 무당파 양의심법 대성 | `WH Wudang I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Wudang I3T1` | 무당파 순양무극공 초성 | `WH Wudang I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH Wudang I3T2` | 무당파 순양무극공 대성 | `WH Wudang I3T1` | `[+110]% Strength <when defending>` |
| 기동과 보조 | `WH Wudang S1T1` | 무당파 구궁보 초성 | `WH Wudang Initiate` | `[+50]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Wudang S1T2` | 무당파 구궁보 대성 | `WH Wudang S1T1` | `[+80]% to Flank Attack bonuses; [+1] Movement` |
| 기동과 보조 | `WH Wudang S2T1` | 무당파 제운종 초성 | `WH Wudang S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Wudang S2T2` | 무당파 제운종 대성 | `WH Wudang S2T1` | `[+1] Movement` |
| 기동과 보조 | `WH Wudang S3T1` | 무당파 진무칠절진 초성 | `WH Wudang S2T2` | `[+60]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Wudang S3T2` | 무당파 진무칠절진 대성 | `WH Wudang S3T1` | `[+100]% Strength <vs [Ranged] units> <when defending>` |
| 최종 무학 | `WH Wudang Ultimate` | 무당파 태극혜검 | `WH Wudang M3T2, WH Wudang I3T2, WH Wudang S3T2` (3종 AND) | `[+160]% Strength <when defending>; [+100]% Strength <when attacking>; Can move after attacking; [1] additional attacks per turn; All healing effects doubled; Only available <for units with [WH Wudang M3T2]>; Only available <for units with [WH Wudang I3T2]>; Only available <for units with [WH Wudang S3T2]>` |

### 화산파 (`WH Huashan`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Huashan Initiate` | 화산파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Huashan M1T1` | 화산파 육합검법 초성 | `WH Huashan Initiate` | `[+30]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH Huashan M1T2` | 화산파 육합검법 대성 | `WH Huashan M1T1` | `[+50]% Strength <when attacking>` |
| 주력 무학 | `WH Huashan M2T1` | 화산파 낙영검법 초성 | `WH Huashan M1T2` | `[+45]% Strength <when attacking>` |
| 주력 무학 | `WH Huashan M2T2` | 화산파 낙영검법 대성 | `WH Huashan M2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Huashan M3T1` | 화산파 매화영롱검 초성 | `WH Huashan M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Huashan M3T2` | 화산파 매화영롱검 대성 | `WH Huashan M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Huashan I1T1` | 화산파 육합공 초성 | `WH Huashan Initiate` | `[+50]% XP gained from combat` |
| 내공과 호신 | `WH Huashan I1T2` | 화산파 육합공 대성 | `WH Huashan I1T1` | `[+100]% XP gained from combat; Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH Huashan I2T1` | 화산파 매화기공 초성 | `WH Huashan I1T2` | `[+15] HP when healing` |
| 내공과 호신 | `WH Huashan I2T2` | 화산파 매화기공 대성 | `WH Huashan I2T1` | `[+20] HP when healing` |
| 내공과 호신 | `WH Huashan I3T1` | 화산파 자하신공 초성 | `WH Huashan I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Huashan I3T2` | 화산파 자하신공 대성 | `WH Huashan I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Huashan S1T1` | 화산파 오행매화보 초성 | `WH Huashan Initiate` | `[+50]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Huashan S1T2` | 화산파 오행매화보 대성 | `WH Huashan S1T1` | `[+80]% to Flank Attack bonuses; Can move after attacking` |
| 기동과 보조 | `WH Huashan S2T1` | 화산파 암향표 초성 | `WH Huashan S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Huashan S2T2` | 화산파 암향표 대성 | `WH Huashan S2T1` | `[+1] Movement` |
| 기동과 보조 | `WH Huashan S3T1` | 화산파 태을미리보 초성 | `WH Huashan S2T2` | `[+60]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Huashan S3T2` | 화산파 태을미리보 대성 | `WH Huashan S3T1` | `[+100]% Strength <vs [Melee] units> <when defending>` |
| 최종 무학 | `WH Huashan Ultimate` | 화산파 이십사수매화검법 | `WH Huashan M3T2, WH Huashan I3T2, WH Huashan S3T2` (3종 AND) | `[+160]% Strength <when attacking>; [1] additional attacks per turn; No damage penalty for wounded units; Only available <for units with [WH Huashan M3T2]>; Only available <for units with [WH Huashan I3T2]>; Only available <for units with [WH Huashan S3T2]>` |

### 종남파 (`WH Zhongnan`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Zhongnan Initiate` | 종남파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Zhongnan M1T1` | 종남파 장괘장권구식 초성 | `WH Zhongnan Initiate` | `[+30]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Zhongnan M1T2` | 종남파 장괘장권구식 대성 | `WH Zhongnan M1T1` | `[+50]% Strength <vs [Melee] units>; [1] additional attacks per turn` |
| 주력 무학 | `WH Zhongnan M2T1` | 종남파 유운검법 초성 | `WH Zhongnan M1T2` | `[+45]% Strength <when defending>` |
| 주력 무학 | `WH Zhongnan M2T2` | 종남파 유운검법 대성 | `WH Zhongnan M2T1` | `[+65]% Strength <when defending>` |
| 주력 무학 | `WH Zhongnan M3T1` | 종남파 낙뢰구검 초성 | `WH Zhongnan M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Zhongnan M3T2` | 종남파 낙뢰구검 대성 | `WH Zhongnan M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Zhongnan I1T1` | 종남파 정심토납 초성 | `WH Zhongnan Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Zhongnan I1T2` | 종남파 정심토납 대성 | `WH Zhongnan I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Zhongnan I2T1` | 종남파 현문축기 초성 | `WH Zhongnan I1T2` | `[+50]% XP gained from combat` |
| 내공과 호신 | `WH Zhongnan I2T2` | 종남파 현문축기 대성 | `WH Zhongnan I2T1` | `[+100]% XP gained from combat` |
| 내공과 호신 | `WH Zhongnan I3T1` | 종남파 은하천강신공 초성 | `WH Zhongnan I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Zhongnan I3T2` | 종남파 은하천강신공 대성 | `WH Zhongnan I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Zhongnan S1T1` | 종남파 월녀보 초성 | `WH Zhongnan Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Zhongnan S1T2` | 종남파 월녀보 대성 | `WH Zhongnan S1T1` | `[+50]% Strength <vs [Melee] units> <when defending>; Can move after attacking` |
| 기동과 보조 | `WH Zhongnan S2T1` | 종남파 유운비수 초성 | `WH Zhongnan S1T2` | `[+45]% Strength <vs [Wounded] units>` |
| 기동과 보조 | `WH Zhongnan S2T2` | 종남파 유운비수 대성 | `WH Zhongnan S2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 기동과 보조 | `WH Zhongnan S3T1` | 종남파 천둔장법 초성 | `WH Zhongnan S2T2` | `[+60]% Strength <vs [Mounted] units>` |
| 기동과 보조 | `WH Zhongnan S3T2` | 종남파 천둔장법 대성 | `WH Zhongnan S3T1` | `[+120]% Strength <vs [Mounted] units>` |
| 최종 무학 | `WH Zhongnan Ultimate` | 종남파 천하삼십육검법 | `WH Zhongnan M3T2, WH Zhongnan I3T2, WH Zhongnan S3T2` (3종 AND) | `[+130]% Strength; [+100]% Strength <when defending>; [+150]% to Flank Attack bonuses; No damage penalty for wounded units; Only available <for units with [WH Zhongnan M3T2]>; Only available <for units with [WH Zhongnan I3T2]>; Only available <for units with [WH Zhongnan S3T2]>` |

### 공동파 (`WH Kongtong`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Kongtong Initiate` | 공동파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Kongtong M1T1` | 공동파 복마검법 초성 | `WH Kongtong Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Kongtong M1T2` | 공동파 복마검법 대성 | `WH Kongtong M1T1` | `[+50]% Strength <when attacking>; Before engaging in combat performs an extra ranged attack with [50]% of melee combat strength` |
| 주력 무학 | `WH Kongtong M2T1` | 공동파 복마대력수 초성 | `WH Kongtong M1T2` | `[+45]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Kongtong M2T2` | 공동파 복마대력수 대성 | `WH Kongtong M2T1` | `[+65]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Kongtong M3T1` | 공동파 광성이십사단공 초성 | `WH Kongtong M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Kongtong M3T2` | 공동파 광성이십사단공 대성 | `WH Kongtong M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Kongtong I1T1` | 공동파 양의축기 초성 | `WH Kongtong Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Kongtong I1T2` | 공동파 양의축기 대성 | `WH Kongtong I1T1` | `[+15] HP when healing; No damage penalty for wounded units` |
| 내공과 호신 | `WH Kongtong I2T1` | 공동파 복마신공 초성 | `WH Kongtong I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Kongtong I2T2` | 공동파 복마신공 대성 | `WH Kongtong I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Kongtong I3T1` | 공동파 칠상조화결 초성 | `WH Kongtong I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH Kongtong I3T2` | 공동파 칠상조화결 대성 | `WH Kongtong I3T1` | `[+100]% Strength <when defending>` |
| 기동과 보조 | `WH Kongtong S1T1` | 공동파 복마보 초성 | `WH Kongtong Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Kongtong S1T2` | 공동파 복마보 대성 | `WH Kongtong S1T1` | `[+1] Movement; Ignores terrain cost` |
| 기동과 보조 | `WH Kongtong S2T1` | 공동파 관혼팔담진 초성 | `WH Kongtong S1T2` | `[+45]% Strength <when defending>` |
| 기동과 보조 | `WH Kongtong S2T2` | 공동파 관혼팔담진 대성 | `WH Kongtong S2T1` | `[+65]% Strength <when defending>` |
| 기동과 보조 | `WH Kongtong S3T1` | 공동파 내경관통 초성 | `WH Kongtong S2T2` | `[+60]% Strength <vs cities>` |
| 기동과 보조 | `WH Kongtong S3T2` | 공동파 내경관통 대성 | `WH Kongtong S3T1` | `[+120]% Strength <vs cities>` |
| 최종 무학 | `WH Kongtong Ultimate` | 공동파 칠상권 | `WH Kongtong M3T2, WH Kongtong I3T2, WH Kongtong S3T2` (3종 AND) | `[+180]% Strength <when attacking>; [+130]% Strength <vs [Wounded] units>; [1] additional attacks per turn; Heals [30] damage if it kills a unit; Only available <for units with [WH Kongtong M3T2]>; Only available <for units with [WH Kongtong I3T2]>; Only available <for units with [WH Kongtong S3T2]>` |

### 곤륜파 (`WH Kunlun`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Kunlun Initiate` | 곤륜파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Kunlun M1T1` | 곤륜파 운학장 초성 | `WH Kunlun Initiate` | `[+30]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Kunlun M1T2` | 곤륜파 운학장 대성 | `WH Kunlun M1T1` | `[+50]% Strength <vs [Melee] units>; [1] additional attacks per turn` |
| 주력 무학 | `WH Kunlun M2T1` | 곤륜파 용호풍운조 초성 | `WH Kunlun M1T2` | `[+45]% Strength <when fighting in [Rough terrain] tiles>` |
| 주력 무학 | `WH Kunlun M2T2` | 곤륜파 용호풍운조 대성 | `WH Kunlun M2T1` | `[+65]% Strength <when fighting in [Rough terrain] tiles>` |
| 주력 무학 | `WH Kunlun M3T1` | 곤륜파 용무선회각 초성 | `WH Kunlun M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Kunlun M3T2` | 곤륜파 용무선회각 대성 | `WH Kunlun M3T1` | `[+100]% Strength <when attacking>` |
| 내공과 호신 | `WH Kunlun I1T1` | 곤륜파 옥심귀일공 초성 | `WH Kunlun Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Kunlun I1T2` | 곤륜파 옥심귀일공 대성 | `WH Kunlun I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Kunlun I2T1` | 곤륜파 상청무상신공 초성 | `WH Kunlun I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Kunlun I2T2` | 곤륜파 상청무상신공 대성 | `WH Kunlun I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Kunlun I3T1` | 곤륜파 운룡호신강기 초성 | `WH Kunlun I2T2` | `[+60]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Kunlun I3T2` | 곤륜파 운룡호신강기 대성 | `WH Kunlun I3T1` | `[+100]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH Kunlun S1T1` | 곤륜파 운해비영 초성 | `WH Kunlun Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Kunlun S1T2` | 곤륜파 운해비영 대성 | `WH Kunlun S1T1` | `[+1] Movement; Ignores terrain cost` |
| 기동과 보조 | `WH Kunlun S2T1` | 곤륜파 운룡대팔식 초성 | `WH Kunlun S1T2` | `Double movement in [Hill]` |
| 기동과 보조 | `WH Kunlun S2T2` | 곤륜파 운룡대팔식 대성 | `WH Kunlun S2T1` | `[+65]% Strength <when fighting in [Rough terrain] tiles> <when attacking>` |
| 기동과 보조 | `WH Kunlun S3T1` | 곤륜파 용봉대구식 초성 | `WH Kunlun S2T2` | `[+90]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Kunlun S3T2` | 곤륜파 용봉대구식 대성 | `WH Kunlun S3T1` | `[+140]% to Flank Attack bonuses` |
| 최종 무학 | `WH Kunlun Ultimate` | 곤륜파 태허도룡검법 | `WH Kunlun M3T2, WH Kunlun I3T2, WH Kunlun S3T2` (3종 AND) | `[+160]% Strength <when fighting in [Rough terrain] tiles>; [+100]% Strength <when attacking>; Eliminates combat penalty for attacking over a river; Can move after attacking; Only available <for units with [WH Kunlun M3T2]>; Only available <for units with [WH Kunlun I3T2]>; Only available <for units with [WH Kunlun S3T2]>` |

### 아미파 (`WH Emei`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Emei Initiate` | 아미파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Emei M1T1` | 아미파 복호권 초성 | `WH Emei Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Emei M1T2` | 아미파 복호권 대성 | `WH Emei M1T1` | `[+50]% Strength <when attacking>; Heals [30] damage if it kills a unit` |
| 주력 무학 | `WH Emei M2T1` | 아미파 표설천운장 초성 | `WH Emei M1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Emei M2T2` | 아미파 표설천운장 대성 | `WH Emei M2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Emei M3T1` | 아미파 대라수미혜검 초성 | `WH Emei M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Emei M3T2` | 아미파 대라수미혜검 대성 | `WH Emei M3T1` | `[+100]% Strength <when attacking>` |
| 내공과 호신 | `WH Emei I1T1` | 아미파 대정신공 초성 | `WH Emei Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Emei I1T2` | 아미파 대정신공 대성 | `WH Emei I1T1` | `[+15] HP when healing; All adjacent units heal [+15] HP when healing` |
| 내공과 호신 | `WH Emei I2T1` | 아미파 무상금광신공 초성 | `WH Emei I1T2` | `[+45]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Emei I2T2` | 아미파 무상금광신공 대성 | `WH Emei I2T1` | `[+65]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Emei I3T1` | 아미파 관음금정신공 초성 | `WH Emei I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH Emei I3T2` | 아미파 관음금정신공 대성 | `WH Emei I3T1` | `[+110]% Strength <when defending>` |
| 기동과 보조 | `WH Emei S1T1` | 아미파 탄금지 초성 | `WH Emei Initiate` | `[+30]% Strength <vs [Wounded] units>` |
| 기동과 보조 | `WH Emei S1T2` | 아미파 탄금지 대성 | `WH Emei S1T1` | `[+50]% Strength <vs [Wounded] units>; Unit will heal every turn, even if it performs an action` |
| 기동과 보조 | `WH Emei S2T1` | 아미파 구전환영보 초성 | `WH Emei S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Emei S2T2` | 아미파 구전환영보 대성 | `WH Emei S2T1` | `[+1] Movement` |
| 기동과 보조 | `WH Emei S3T1` | 아미파 비상련화 초성 | `WH Emei S2T2` | `[+60]% Strength <when attacking>` |
| 기동과 보조 | `WH Emei S3T2` | 아미파 비상련화 대성 | `WH Emei S3T1` | `[+100]% Strength <vs [Melee] units> <when defending>` |
| 최종 무학 | `WH Emei Ultimate` | 아미파 불광보조 | `WH Emei M3T2, WH Emei I3T2, WH Emei S3T2` (3종 AND) | `[+130]% Strength; [+35] HP when healing; All adjacent units heal [+30] HP when healing; All healing effects doubled; Only available <for units with [WH Emei M3T2]>; Only available <for units with [WH Emei I3T2]>; Only available <for units with [WH Emei S3T2]>` |

### 청성파 (`WH Qingcheng`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Qingcheng Initiate` | 청성파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Qingcheng M1T1` | 청성파 송풍검법 초성 | `WH Qingcheng Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Qingcheng M1T2` | 청성파 송풍검법 대성 | `WH Qingcheng M1T1` | `[+50]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH Qingcheng M2T1` | 청성파 청풍검법 초성 | `WH Qingcheng M1T2` | `[+70]% to Flank Attack bonuses` |
| 주력 무학 | `WH Qingcheng M2T2` | 청성파 청풍검법 대성 | `WH Qingcheng M2T1` | `[+100]% to Flank Attack bonuses` |
| 주력 무학 | `WH Qingcheng M3T1` | 청성파 최심장 초성 | `WH Qingcheng M2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Qingcheng M3T2` | 청성파 최심장 대성 | `WH Qingcheng M3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH Qingcheng I1T1` | 청성파 청명심법 초성 | `WH Qingcheng Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Qingcheng I1T2` | 청성파 청명심법 대성 | `WH Qingcheng I1T1` | `[+15] HP when healing; Withdraws before melee combat` |
| 내공과 호신 | `WH Qingcheng I2T1` | 청성파 대라무위신공 초성 | `WH Qingcheng I1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 내공과 호신 | `WH Qingcheng I2T2` | 청성파 대라무위신공 대성 | `WH Qingcheng I2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 내공과 호신 | `WH Qingcheng I3T1` | 청성파 만상귀일신공 초성 | `WH Qingcheng I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Qingcheng I3T2` | 청성파 만상귀일신공 대성 | `WH Qingcheng I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Qingcheng S1T1` | 청성파 비류보 초성 | `WH Qingcheng Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Qingcheng S1T2` | 청성파 비류보 대성 | `WH Qingcheng S1T1` | `[+1] Movement; Ignores Zone of Control` |
| 기동과 보조 | `WH Qingcheng S2T1` | 청성파 세류표 초성 | `WH Qingcheng S1T2` | `Double movement in [Forest]` |
| 기동과 보조 | `WH Qingcheng S2T2` | 청성파 세류표 대성 | `WH Qingcheng S2T1` | `Double movement in [Jungle]` |
| 기동과 보조 | `WH Qingcheng S3T1` | 청성파 환환미종보 초성 | `WH Qingcheng S2T2` | `[+60]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Qingcheng S3T2` | 청성파 환환미종보 대성 | `WH Qingcheng S3T1` | `Ignores Zone of Control; [+100]% Strength <vs [Melee] units> <when defending>` |
| 최종 무학 | `WH Qingcheng Ultimate` | 청성파 청운적하검법 | `WH Qingcheng M3T2, WH Qingcheng I3T2, WH Qingcheng S3T2` (3종 AND) | `[+160]% Strength <when attacking>; [+1] Movement; Can move after attacking; All tiles cost 1 movement; Only available <for units with [WH Qingcheng M3T2]>; Only available <for units with [WH Qingcheng I3T2]>; Only available <for units with [WH Qingcheng S3T2]>` |

### 점창파 (`WH Diancang`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Diancang Initiate` | 점창파 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Diancang M1T1` | 점창파 기봉검법 초성 | `WH Diancang Initiate` | `[+30]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH Diancang M1T2` | 점창파 기봉검법 대성 | `WH Diancang M1T1` | `[+50]% Strength <when attacking>` |
| 주력 무학 | `WH Diancang M2T1` | 점창파 분광삼십육검 초성 | `WH Diancang M1T2` | `[+45]% Strength <when attacking>` |
| 주력 무학 | `WH Diancang M2T2` | 점창파 분광삼십육검 대성 | `WH Diancang M2T1` | `[+65]% Strength <when attacking>` |
| 주력 무학 | `WH Diancang M3T1` | 점창파 회풍무류검법 초성 | `WH Diancang M2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Diancang M3T2` | 점창파 회풍무류검법 대성 | `WH Diancang M3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH Diancang I1T1` | 점창파 점창심법 초성 | `WH Diancang Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Diancang I1T2` | 점창파 점창심법 대성 | `WH Diancang I1T1` | `[+15] HP when healing; Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH Diancang I2T1` | 점창파 관일심결 초성 | `WH Diancang I1T2` | `[+50]% XP gained from combat` |
| 내공과 호신 | `WH Diancang I2T2` | 점창파 관일심결 대성 | `WH Diancang I2T1` | `[+100]% XP gained from combat` |
| 내공과 호신 | `WH Diancang I3T1` | 점창파 사일진기 초성 | `WH Diancang I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Diancang I3T2` | 점창파 사일진기 대성 | `WH Diancang I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Diancang S1T1` | 점창파 추풍보 초성 | `WH Diancang Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Diancang S1T2` | 점창파 추풍보 대성 | `WH Diancang S1T1` | `[+1] Movement; Can move after attacking` |
| 기동과 보조 | `WH Diancang S2T1` | 점창파 응안결 초성 | `WH Diancang S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Diancang S2T2` | 점창파 응안결 대성 | `WH Diancang S2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 기동과 보조 | `WH Diancang S3T1` | 점창파 응비신법 초성 | `WH Diancang S2T2` | `[+90]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Diancang S3T2` | 점창파 응비신법 대성 | `WH Diancang S3T1` | `[+140]% to Flank Attack bonuses` |
| 최종 무학 | `WH Diancang Ultimate` | 점창파 사일검법 | `WH Diancang M3T2, WH Diancang I3T2, WH Diancang S3T2` (3종 AND) | `[+200]% Strength <vs [Wounded] units>; [+130]% Strength <when attacking>; Ignores Zone of Control; Only available <for units with [WH Diancang M3T2]>; Only available <for units with [WH Diancang I3T2]>; Only available <for units with [WH Diancang S3T2]>` |

### 개방 (`WH Beggars`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Beggars Initiate` | 개방 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Beggars M1T1` | 개방 쇄비권 초성 | `WH Beggars Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Beggars M1T2` | 개방 쇄비권 대성 | `WH Beggars M1T1` | `[+50]% Strength <when attacking>; Heals [30] damage if it kills a unit` |
| 주력 무학 | `WH Beggars M2T1` | 개방 취팔선권 초성 | `WH Beggars M1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Beggars M2T2` | 개방 취팔선권 대성 | `WH Beggars M2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Beggars M3T1` | 개방 용음십이수 초성 | `WH Beggars M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Beggars M3T2` | 개방 용음십이수 대성 | `WH Beggars M3T1` | `[+100]% Strength <when attacking>` |
| 내공과 호신 | `WH Beggars I1T1` | 개방 개방토납 초성 | `WH Beggars Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Beggars I1T2` | 개방 개방토납 대성 | `WH Beggars I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Beggars I2T1` | 개방 항룡심결 초성 | `WH Beggars I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Beggars I2T2` | 개방 항룡심결 대성 | `WH Beggars I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Beggars I3T1` | 개방 유룡호체공 초성 | `WH Beggars I2T2` | `[+60]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Beggars I3T2` | 개방 유룡호체공 대성 | `WH Beggars I3T1` | `[+100]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH Beggars S1T1` | 개방 유랑보 초성 | `WH Beggars Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Beggars S1T2` | 개방 유랑보 대성 | `WH Beggars S1T1` | `[+1] Movement; Ignores terrain cost` |
| 기동과 보조 | `WH Beggars S2T1` | 개방 타구진 초성 | `WH Beggars S1T2` | `[+70]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Beggars S2T2` | 개방 타구진 대성 | `WH Beggars S2T1` | `[+100]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Beggars S3T1` | 개방 타구봉법 초성 | `WH Beggars S2T2` | `[+60]% Strength <vs [Mounted] units>` |
| 기동과 보조 | `WH Beggars S3T2` | 개방 타구봉법 대성 | `WH Beggars S3T1` | `[+120]% Strength <vs [Mounted] units>` |
| 최종 무학 | `WH Beggars Ultimate` | 개방 항룡십팔장 | `WH Beggars M3T2, WH Beggars I3T2, WH Beggars S3T2` (3종 AND) | `[+160]% Strength; [-50]% maintenance costs; [1] additional attacks per turn; No damage penalty for wounded units; Only available <for units with [WH Beggars M3T2]>; Only available <for units with [WH Beggars I3T2]>; Only available <for units with [WH Beggars S3T2]>` |

### 남궁세가 (`WH Nangong`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Nangong Initiate` | 남궁세가 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Nangong M1T1` | 남궁세가 철검십식 초성 | `WH Nangong Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Nangong M1T2` | 남궁세가 철검십식 대성 | `WH Nangong M1T1` | `[+50]% Strength <when attacking>; Before engaging in combat performs an extra ranged attack with [50]% of melee combat strength` |
| 주력 무학 | `WH Nangong M2T1` | 남궁세가 대연검법 초성 | `WH Nangong M1T2` | `[+45]% Strength <when attacking>` |
| 주력 무학 | `WH Nangong M2T2` | 남궁세가 대연검법 대성 | `WH Nangong M2T1` | `[+65]% Strength <when attacking>` |
| 주력 무학 | `WH Nangong M3T1` | 남궁세가 창궁무애검법 초성 | `WH Nangong M2T2` | `[+60]% Strength` |
| 주력 무학 | `WH Nangong M3T2` | 남궁세가 창궁무애검법 대성 | `WH Nangong M3T1` | `[+100]% Strength` |
| 내공과 호신 | `WH Nangong I1T1` | 남궁세가 창궁대연신공 초성 | `WH Nangong Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Nangong I1T2` | 남궁세가 창궁대연신공 대성 | `WH Nangong I1T1` | `[+15] HP when healing; No damage penalty for wounded units` |
| 내공과 호신 | `WH Nangong I2T1` | 남궁세가 천뢰기 초성 | `WH Nangong I1T2` | `[+45]% Strength <vs [Melee] units>` |
| 내공과 호신 | `WH Nangong I2T2` | 남궁세가 천뢰기 대성 | `WH Nangong I2T1` | `[+65]% Strength <vs [Melee] units>` |
| 내공과 호신 | `WH Nangong I3T1` | 남궁세가 천뢰제왕신공 초성 | `WH Nangong I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Nangong I3T2` | 남궁세가 천뢰제왕신공 대성 | `WH Nangong I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Nangong S1T1` | 남궁세가 천풍신법 초성 | `WH Nangong Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Nangong S1T2` | 남궁세가 천풍신법 대성 | `WH Nangong S1T1` | `[+1] Movement; Can move after attacking` |
| 기동과 보조 | `WH Nangong S2T1` | 남궁세가 천리호정 초성 | `WH Nangong S1T2` | `[-30]% maintenance costs` |
| 기동과 보조 | `WH Nangong S2T2` | 남궁세가 천리호정 대성 | `WH Nangong S2T1` | `[+20] HP when healing` |
| 기동과 보조 | `WH Nangong S3T1` | 남궁세가 무한보 초성 | `WH Nangong S2T2` | `[+60]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Nangong S3T2` | 남궁세가 무한보 대성 | `WH Nangong S3T1` | `[+100]% Strength <vs [Melee] units> <when defending>` |
| 최종 무학 | `WH Nangong Ultimate` | 남궁세가 제왕검형 | `WH Nangong M3T2, WH Nangong I3T2, WH Nangong S3T2` (3종 AND) | `[+180]% Strength; [1] additional attacks per turn; Heals [30] damage if it kills a unit; Only available <for units with [WH Nangong M3T2]>; Only available <for units with [WH Nangong I3T2]>; Only available <for units with [WH Nangong S3T2]>` |

### 사천당가 (`WH Tang`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Tang Initiate` | 사천당가 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Tang M1T1` | 사천당가 우모침 초성 | `WH Tang Initiate` | `[+30]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH Tang M1T2` | 사천당가 우모침 대성 | `WH Tang M1T1` | `[+50]% Strength <when attacking>` |
| 주력 무학 | `WH Tang M2T1` | 사천당가 수전 초성 | `WH Tang M1T2` | `[+45]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Tang M2T2` | 사천당가 수전 대성 | `WH Tang M2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Tang M3T1` | 사천당가 폭우이화침 초성 | `WH Tang M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Tang M3T2` | 사천당가 폭우이화침 대성 | `WH Tang M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Tang I1T1` | 사천당가 독기토납 초성 | `WH Tang Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Tang I1T2` | 사천당가 독기토납 대성 | `WH Tang I1T1` | `[+15] HP when healing; Withdraws before melee combat` |
| 내공과 호신 | `WH Tang I2T1` | 사천당가 독맥순환 초성 | `WH Tang I1T2` | `[+45]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH Tang I2T2` | 사천당가 독맥순환 대성 | `WH Tang I2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH Tang I3T1` | 사천당가 만독호체 초성 | `WH Tang I2T2` | `[+60]% Strength <vs [Melee] units> <when defending>` |
| 내공과 호신 | `WH Tang I3T2` | 사천당가 만독호체 대성 | `WH Tang I3T1` | `[+100]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Tang S1T1` | 사천당가 용독술 초성 | `WH Tang Initiate` | `[+30]% Strength <when attacking>` |
| 기동과 보조 | `WH Tang S1T2` | 사천당가 용독술 대성 | `WH Tang S1T1` | `[+50]% Strength <when attacking>; Ranged attacks may be performed over obstacles` |
| 기동과 보조 | `WH Tang S2T1` | 사천당가 금침술 초성 | `WH Tang S1T2` | `[+15] HP when healing` |
| 기동과 보조 | `WH Tang S2T2` | 사천당가 금침술 대성 | `WH Tang S2T1` | `All adjacent units heal [+15] HP when healing` |
| 기동과 보조 | `WH Tang S3T1` | 사천당가 허공섭물 초성 | `WH Tang S2T2` | `[+1] Sight` |
| 기동과 보조 | `WH Tang S3T2` | 사천당가 허공섭물 대성 | `WH Tang S3T1` | `[+1] Movement; [+100]% Strength <when attacking>` |
| 최종 무학 | `WH Tang Ultimate` | 사천당가 만천화우 | `WH Tang M3T2, WH Tang I3T2, WH Tang S3T2` (3종 AND) | `[+1] Range; [+160]% Strength <when attacking>; Can move after attacking; Only available <for units with [WH Tang M3T2]>; Only available <for units with [WH Tang I3T2]>; Only available <for units with [WH Tang S3T2]>` |

### 하북팽가 (`WH Peng`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Peng Initiate` | 하북팽가 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Peng M1T1` | 하북팽가 파갑추 초성 | `WH Peng Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Peng M1T2` | 하북팽가 파갑추 대성 | `WH Peng M1T1` | `[+50]% Strength <when attacking>; Before engaging in combat performs an extra ranged attack with [50]% of melee combat strength` |
| 주력 무학 | `WH Peng M2T1` | 하북팽가 건곤연환탈백도 초성 | `WH Peng M1T2` | `[+45]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Peng M2T2` | 하북팽가 건곤연환탈백도 대성 | `WH Peng M2T1` | `[+65]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Peng M3T1` | 하북팽가 오호단문도 초성 | `WH Peng M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Peng M3T2` | 하북팽가 오호단문도 대성 | `WH Peng M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Peng I1T1` | 하북팽가 건곤미허신공 초성 | `WH Peng Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Peng I1T2` | 하북팽가 건곤미허신공 대성 | `WH Peng I1T1` | `[+15] HP when healing; Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH Peng I2T1` | 하북팽가 혼원벽력신공 초성 | `WH Peng I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Peng I2T2` | 하북팽가 혼원벽력신공 대성 | `WH Peng I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Peng I3T1` | 하북팽가 철혈호체공 초성 | `WH Peng I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH Peng I3T2` | 하북팽가 철혈호체공 대성 | `WH Peng I3T1` | `[+100]% Strength <when defending>` |
| 기동과 보조 | `WH Peng S1T1` | 하북팽가 혼원보 초성 | `WH Peng Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Peng S1T2` | 하북팽가 혼원보 대성 | `WH Peng S1T1` | `[+1] Movement; Eliminates combat penalty for attacking over a river` |
| 기동과 보조 | `WH Peng S2T1` | 하북팽가 미허신보 초성 | `WH Peng S1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Peng S2T2` | 하북팽가 미허신보 대성 | `WH Peng S2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Peng S3T1` | 하북팽가 어기신풍 초성 | `WH Peng S2T2` | `[+90]% to Flank Attack bonuses` |
| 기동과 보조 | `WH Peng S3T2` | 하북팽가 어기신풍 대성 | `WH Peng S3T1` | `[+140]% to Flank Attack bonuses` |
| 최종 무학 | `WH Peng Ultimate` | 하북팽가 혼원벽력도 | `WH Peng M3T2, WH Peng I3T2, WH Peng S3T2` (3종 AND) | `[+200]% Strength <vs cities>; [+130]% Strength <when attacking>; [1] additional attacks per turn; No damage penalty for wounded units; Only available <for units with [WH Peng M3T2]>; Only available <for units with [WH Peng I3T2]>; Only available <for units with [WH Peng S3T2]>` |

### 제갈세가 (`WH Zhuge`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Zhuge Initiate` | 제갈세가 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Zhuge M1T1` | 제갈세가 판관필법 초성 | `WH Zhuge Initiate` | `[+30]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH Zhuge M1T2` | 제갈세가 판관필법 대성 | `WH Zhuge M1T1` | `[+50]% Strength <vs [Wounded] units>; Before engaging in combat performs an extra ranged attack with [40]% of melee combat strength` |
| 주력 무학 | `WH Zhuge M2T1` | 제갈세가 회풍무궁선법 초성 | `WH Zhuge M1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Zhuge M2T2` | 제갈세가 회풍무궁선법 대성 | `WH Zhuge M2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 주력 무학 | `WH Zhuge M3T1` | 제갈세가 삼법오행검진 초성 | `WH Zhuge M2T2` | `[+90]% to Flank Attack bonuses` |
| 주력 무학 | `WH Zhuge M3T2` | 제갈세가 삼법오행검진 대성 | `WH Zhuge M3T1` | `[+140]% to Flank Attack bonuses` |
| 내공과 호신 | `WH Zhuge I1T1` | 제갈세가 현원전단신공 초성 | `WH Zhuge Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Zhuge I1T2` | 제갈세가 현원전단신공 대성 | `WH Zhuge I1T1` | `[+15] HP when healing; [+25]% Strength bonus for [{Military} {other}] units within [1] tiles` |
| 내공과 호신 | `WH Zhuge I2T1` | 제갈세가 보화신공 초성 | `WH Zhuge I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH Zhuge I2T2` | 제갈세가 보화신공 대성 | `WH Zhuge I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH Zhuge I3T1` | 제갈세가 구운열염관 초성 | `WH Zhuge I2T2` | `[+60]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Zhuge I3T2` | 제갈세가 구운열염관 대성 | `WH Zhuge I3T1` | `[+110]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH Zhuge S1T1` | 제갈세가 천기미리보 초성 | `WH Zhuge Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Zhuge S1T2` | 제갈세가 천기미리보 대성 | `WH Zhuge S1T1` | `[+1] Movement; Ignores terrain cost` |
| 기동과 보조 | `WH Zhuge S2T1` | 제갈세가 천기신행 초성 | `WH Zhuge S1T2` | `[+1] Sight` |
| 기동과 보조 | `WH Zhuge S2T2` | 제갈세가 천기신행 대성 | `WH Zhuge S2T1` | `Eliminates combat penalty for attacking over a river` |
| 기동과 보조 | `WH Zhuge S3T1` | 제갈세가 기문둔갑 초성 | `WH Zhuge S2T2` | `[+60]% Strength <when defending> <within [1] tiles of a [City center]>` |
| 기동과 보조 | `WH Zhuge S3T2` | 제갈세가 기문둔갑 대성 | `WH Zhuge S3T1` | `[+120]% Strength <when defending> <within [1] tiles of a [City center]>` |
| 최종 무학 | `WH Zhuge Ultimate` | 제갈세가 팔진도 극의 | `WH Zhuge M3T2, WH Zhuge I3T2, WH Zhuge S3T2` (3종 AND) | `[+100]% Strength; [+60]% Strength bonus for [{Military} {other}] units within [1] tiles; Unit will heal every turn, even if it performs an action; Only available <for units with [WH Zhuge M3T2]>; Only available <for units with [WH Zhuge I3T2]>; Only available <for units with [WH Zhuge S3T2]>` |

### 모용세가 (`WH Murong`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Murong Initiate` | 모용세가 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Murong M1T1` | 모용세가 건곤파섬검 초성 | `WH Murong Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Murong M1T2` | 모용세가 건곤파섬검 대성 | `WH Murong M1T1` | `[+50]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH Murong M2T1` | 모용세가 건곤백절검해 초성 | `WH Murong M1T2` | `[+45]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Murong M2T2` | 모용세가 건곤백절검해 대성 | `WH Murong M2T1` | `[+65]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH Murong M3T1` | 모용세가 백가무학 초성 | `WH Murong M2T2` | `[+60]% Strength <vs [Mounted] units>` |
| 주력 무학 | `WH Murong M3T2` | 모용세가 백가무학 대성 | `WH Murong M3T1` | `[+120]% Strength <vs [Mounted] units>` |
| 내공과 호신 | `WH Murong I1T1` | 모용세가 건곤무양신공 초성 | `WH Murong Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Murong I1T2` | 모용세가 건곤무양신공 대성 | `WH Murong I1T1` | `[+15] HP when healing; Withdraws before melee combat` |
| 내공과 호신 | `WH Murong I2T1` | 모용세가 이화접목 초성 | `WH Murong I1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 내공과 호신 | `WH Murong I2T2` | 모용세가 이화접목 대성 | `WH Murong I2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 내공과 호신 | `WH Murong I3T1` | 모용세가 호신강기 초성 | `WH Murong I2T2` | `[+60]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH Murong I3T2` | 모용세가 호신강기 대성 | `WH Murong I3T1` | `[+100]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH Murong S1T1` | 모용세가 일엽락 초성 | `WH Murong Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Murong S1T2` | 모용세가 일엽락 대성 | `WH Murong S1T1` | `[+1] Movement; Can move after attacking` |
| 기동과 보조 | `WH Murong S2T1` | 모용세가 이형환위 초성 | `WH Murong S1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Murong S2T2` | 모용세가 이형환위 대성 | `WH Murong S2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH Murong S3T1` | 모용세가 연자신법 초성 | `WH Murong S2T2` | `[+60]% Strength <when defending>` |
| 기동과 보조 | `WH Murong S3T2` | 모용세가 연자신법 대성 | `WH Murong S3T1` | `[+100]% Strength <when defending>` |
| 최종 무학 | `WH Murong Ultimate` | 모용세가 두전성이 | `WH Murong M3T2, WH Murong I3T2, WH Murong S3T2` (3종 AND) | `[+180]% Strength <when defending>; [+130]% Strength <vs [Melee] units> <when defending>; [+100]% Strength <when attacking>; No damage penalty for wounded units; Only available <for units with [WH Murong M3T2]>; Only available <for units with [WH Murong I3T2]>; Only available <for units with [WH Murong S3T2]>` |

### 마교 (`WH HeavenlyDemon`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH HeavenlyDemon Initiate` | 마교 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH HeavenlyDemon M1T1` | 마교 천마권법 초성 | `WH HeavenlyDemon Initiate` | `[+30]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH HeavenlyDemon M1T2` | 마교 천마권법 대성 | `WH HeavenlyDemon M1T1` | `[+50]% Strength <when attacking>` |
| 주력 무학 | `WH HeavenlyDemon M2T1` | 마교 천마장법 초성 | `WH HeavenlyDemon M1T2` | `[+45]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH HeavenlyDemon M2T2` | 마교 천마장법 대성 | `WH HeavenlyDemon M2T1` | `[+65]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH HeavenlyDemon M3T1` | 마교 천마검법 초성 | `WH HeavenlyDemon M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH HeavenlyDemon M3T2` | 마교 천마검법 대성 | `WH HeavenlyDemon M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH HeavenlyDemon I1T1` | 마교 천마심법 초성 | `WH HeavenlyDemon Initiate` | `[+10] HP when healing; Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH HeavenlyDemon I1T2` | 마교 천마심법 대성 | `WH HeavenlyDemon I1T1` | `[+15] HP when healing; No damage penalty for wounded units` |
| 내공과 호신 | `WH HeavenlyDemon I2T1` | 마교 천마기결 초성 | `WH HeavenlyDemon I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH HeavenlyDemon I2T2` | 마교 천마기결 대성 | `WH HeavenlyDemon I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH HeavenlyDemon I3T1` | 마교 천마강기 초성 | `WH HeavenlyDemon I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH HeavenlyDemon I3T2` | 마교 천마강기 대성 | `WH HeavenlyDemon I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH HeavenlyDemon S1T1` | 마교 천마유령보 초성 | `WH HeavenlyDemon Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH HeavenlyDemon S1T2` | 마교 천마유령보 대성 | `WH HeavenlyDemon S1T1` | `[+1] Movement; Ignores Zone of Control` |
| 기동과 보조 | `WH HeavenlyDemon S2T1` | 마교 천마잠영술 초성 | `WH HeavenlyDemon S1T2` | `[+45]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH HeavenlyDemon S2T2` | 마교 천마잠영술 대성 | `WH HeavenlyDemon S2T1` | `[+65]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH HeavenlyDemon S3T1` | 마교 천마군림보 초성 | `WH HeavenlyDemon S2T2` | `[+90]% to Flank Attack bonuses` |
| 기동과 보조 | `WH HeavenlyDemon S3T2` | 마교 천마군림보 대성 | `WH HeavenlyDemon S3T1` | `[+140]% to Flank Attack bonuses` |
| 최종 무학 | `WH HeavenlyDemon Ultimate` | 마교 천마신공 | `WH HeavenlyDemon M3T2, WH HeavenlyDemon I3T2, WH HeavenlyDemon S3T2` (3종 AND) | `[+160]% Strength; No damage penalty for wounded units; Can move after attacking; Heals [50] damage if it kills a unit; Only available <for units with [WH HeavenlyDemon M3T2]>; Only available <for units with [WH HeavenlyDemon I3T2]>; Only available <for units with [WH HeavenlyDemon S3T2]>` |

### 혈교 (`WH BloodCult`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH BloodCult Initiate` | 혈교 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH BloodCult M1T1` | 혈교 혈영수 초성 | `WH BloodCult Initiate` | `[+30]% Strength <vs [Wounded] units>; [1] additional attacks per turn` |
| 주력 무학 | `WH BloodCult M1T2` | 혈교 혈영수 대성 | `WH BloodCult M1T1` | `[+50]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH BloodCult M2T1` | 혈교 혈음장 초성 | `WH BloodCult M1T2` | `[+45]% Strength <when attacking>` |
| 주력 무학 | `WH BloodCult M2T2` | 혈교 혈음장 대성 | `WH BloodCult M2T1` | `[+65]% Strength <when attacking>` |
| 주력 무학 | `WH BloodCult M3T1` | 혈교 혈살조 초성 | `WH BloodCult M2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH BloodCult M3T2` | 혈교 혈살조 대성 | `WH BloodCult M3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH BloodCult I1T1` | 혈교 혈기공 초성 | `WH BloodCult Initiate` | `Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH BloodCult I1T2` | 혈교 혈기공 대성 | `WH BloodCult I1T1` | `Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH BloodCult I2T1` | 혈교 혈해심법 초성 | `WH BloodCult I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH BloodCult I2T2` | 혈교 혈해심법 대성 | `WH BloodCult I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH BloodCult I3T1` | 혈교 혈마호체공 초성 | `WH BloodCult I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH BloodCult I3T2` | 혈교 혈마호체공 대성 | `WH BloodCult I3T1` | `[+100]% Strength <when defending>` |
| 기동과 보조 | `WH BloodCult S1T1` | 혈교 혈영보 초성 | `WH BloodCult Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH BloodCult S1T2` | 혈교 혈영보 대성 | `WH BloodCult S1T1` | `[+1] Movement; Can move after attacking` |
| 기동과 보조 | `WH BloodCult S2T1` | 혈교 혈둔술 초성 | `WH BloodCult S1T2` | `[+45]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH BloodCult S2T2` | 혈교 혈둔술 대성 | `WH BloodCult S2T1` | `[+65]% Strength <vs [Melee] units> <when defending>` |
| 기동과 보조 | `WH BloodCult S3T1` | 혈교 혈혼추적술 초성 | `WH BloodCult S2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 기동과 보조 | `WH BloodCult S3T2` | 혈교 혈혼추적술 대성 | `WH BloodCult S3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 최종 무학 | `WH BloodCult Ultimate` | 혈교 혈신대법 | `WH BloodCult M3T2, WH BloodCult I3T2, WH BloodCult S3T2` (3종 AND) | `Heals [50] damage if it kills a unit; [+160]% Strength <when attacking>; No damage penalty for wounded units; Only available <for units with [WH BloodCult M3T2]>; Only available <for units with [WH BloodCult I3T2]>; Only available <for units with [WH BloodCult S3T2]>` |

### 녹림 (`WH Greenwood`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH Greenwood Initiate` | 녹림 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH Greenwood M1T1` | 녹림 감산도법 초성 | `WH Greenwood Initiate` | `[+30]% Strength <when attacking>` |
| 주력 무학 | `WH Greenwood M1T2` | 녹림 감산도법 대성 | `WH Greenwood M1T1` | `[+50]% Strength <when attacking>; Heals [30] damage if it kills a unit` |
| 주력 무학 | `WH Greenwood M2T1` | 녹림 개산부법 초성 | `WH Greenwood M1T2` | `[+45]% Strength <when fighting in [Rough terrain] tiles>` |
| 주력 무학 | `WH Greenwood M2T2` | 녹림 개산부법 대성 | `WH Greenwood M2T1` | `[+65]% Strength <when fighting in [Rough terrain] tiles>` |
| 주력 무학 | `WH Greenwood M3T1` | 녹림 녹림패도 초성 | `WH Greenwood M2T2` | `[+60]% Strength <when attacking>` |
| 주력 무학 | `WH Greenwood M3T2` | 녹림 녹림패도 대성 | `WH Greenwood M3T1` | `[+110]% Strength <when attacking>` |
| 내공과 호신 | `WH Greenwood I1T1` | 녹림 녹림토납 초성 | `WH Greenwood Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH Greenwood I1T2` | 녹림 녹림토납 대성 | `WH Greenwood I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH Greenwood I2T1` | 녹림 철포삼 초성 | `WH Greenwood I1T2` | `[+45]% Strength <when defending>` |
| 내공과 호신 | `WH Greenwood I2T2` | 녹림 철포삼 대성 | `WH Greenwood I2T1` | `[+65]% Strength <when defending>` |
| 내공과 호신 | `WH Greenwood I3T1` | 녹림 거령강체공 초성 | `WH Greenwood I2T2` | `[+60]% Strength` |
| 내공과 호신 | `WH Greenwood I3T2` | 녹림 거령강체공 대성 | `WH Greenwood I3T1` | `[+100]% Strength` |
| 기동과 보조 | `WH Greenwood S1T1` | 녹림 산림보 초성 | `WH Greenwood Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH Greenwood S1T2` | 녹림 산림보 대성 | `WH Greenwood S1T1` | `Double movement in [Forest]; Can move after attacking` |
| 기동과 보조 | `WH Greenwood S2T1` | 녹림 매복결 초성 | `WH Greenwood S1T2` | `[+45]% Strength <when fighting in [Rough terrain] tiles> <when defending>` |
| 기동과 보조 | `WH Greenwood S2T2` | 녹림 매복결 대성 | `WH Greenwood S2T1` | `[+65]% Strength <when fighting in [Rough terrain] tiles> <when defending>` |
| 기동과 보조 | `WH Greenwood S3T1` | 녹림 추적술 초성 | `WH Greenwood S2T2` | `[+1] Sight` |
| 기동과 보조 | `WH Greenwood S3T2` | 녹림 추적술 대성 | `WH Greenwood S3T1` | `[+1] Movement; [+100]% Strength <when fighting in [Rough terrain] tiles>` |
| 최종 무학 | `WH Greenwood Ultimate` | 녹림 녹림패왕공 | `WH Greenwood M3T2, WH Greenwood I3T2, WH Greenwood S3T2` (3종 AND) | `[+100]% Strength <when attacking>; [+75]% Yield from pillaging tiles; [+100]% Health from pillaging tiles; [1] additional attacks per turn; Only available <for units with [WH Greenwood M3T2]>; Only available <for units with [WH Greenwood I3T2]>; Only available <for units with [WH Greenwood S3T2]>` |

### 북해빙궁 (`WH IcePalace`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH IcePalace Initiate` | 북해빙궁 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH IcePalace M1T1` | 북해빙궁 한빙장 초성 | `WH IcePalace Initiate` | `[+30]% Strength <when defending>` |
| 주력 무학 | `WH IcePalace M1T2` | 북해빙궁 한빙장 대성 | `WH IcePalace M1T1` | `[+50]% Strength <when defending>; Before engaging in combat performs an extra ranged attack with [50]% of melee combat strength` |
| 주력 무학 | `WH IcePalace M2T1` | 북해빙궁 빙백검법 초성 | `WH IcePalace M1T2` | `[+45]% Strength <when attacking>` |
| 주력 무학 | `WH IcePalace M2T2` | 북해빙궁 빙백검법 대성 | `WH IcePalace M2T1` | `[+65]% Strength <when attacking>` |
| 주력 무학 | `WH IcePalace M3T1` | 북해빙궁 현빙지 초성 | `WH IcePalace M2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH IcePalace M3T2` | 북해빙궁 현빙지 대성 | `WH IcePalace M3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH IcePalace I1T1` | 북해빙궁 빙심결 초성 | `WH IcePalace Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH IcePalace I1T2` | 북해빙궁 빙심결 대성 | `WH IcePalace I1T1` | `[+15] HP when healing; Unit will heal every turn, even if it performs an action` |
| 내공과 호신 | `WH IcePalace I2T1` | 북해빙궁 현음진기 초성 | `WH IcePalace I1T2` | `[+45]% Strength <when fighting in [Snow] tiles>` |
| 내공과 호신 | `WH IcePalace I2T2` | 북해빙궁 현음진기 대성 | `WH IcePalace I2T1` | `[+65]% Strength <when fighting in [Snow] tiles>` |
| 내공과 호신 | `WH IcePalace I3T1` | 북해빙궁 현빙호체공 초성 | `WH IcePalace I2T2` | `[+60]% Strength <vs [Ranged] units> <when defending>` |
| 내공과 호신 | `WH IcePalace I3T2` | 북해빙궁 현빙호체공 대성 | `WH IcePalace I3T1` | `[+100]% Strength <vs [Ranged] units> <when defending>` |
| 기동과 보조 | `WH IcePalace S1T1` | 북해빙궁 답설무흔 초성 | `WH IcePalace Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH IcePalace S1T2` | 북해빙궁 답설무흔 대성 | `WH IcePalace S1T1` | `Double movement in [Snow]; Ignores terrain cost` |
| 기동과 보조 | `WH IcePalace S2T1` | 북해빙궁 빙영보 초성 | `WH IcePalace S1T2` | `Double movement in [Tundra]` |
| 기동과 보조 | `WH IcePalace S2T2` | 북해빙궁 빙영보 대성 | `WH IcePalace S2T1` | `[+1] Movement` |
| 기동과 보조 | `WH IcePalace S3T1` | 북해빙궁 설영잠행 초성 | `WH IcePalace S2T2` | `[+60]% Strength <when fighting in [Tundra] tiles>` |
| 기동과 보조 | `WH IcePalace S3T2` | 북해빙궁 설영잠행 대성 | `WH IcePalace S3T1` | `[+120]% Strength <when fighting in [Tundra] tiles>` |
| 최종 무학 | `WH IcePalace Ultimate` | 북해빙궁 빙백신장 | `WH IcePalace M3T2, WH IcePalace I3T2, WH IcePalace S3T2` (3종 AND) | `[+130]% Strength; [+180]% Strength <when fighting in [Snow] tiles>; [+180]% Strength <when fighting in [Tundra] tiles>; [1] additional attacks per turn; Only available <for units with [WH IcePalace M3T2]>; Only available <for units with [WH IcePalace I3T2]>; Only available <for units with [WH IcePalace S3T2]>` |

### 남만야수궁 (`WH BeastPalace`)

| 구분 | 내부 ID | 한국어 이름 | 선행 승급 | 효과 문자열 |
|---|---|---|---|---|
| 입문 | `WH BeastPalace Initiate` | 남만야수궁 입문 | 없음 (무료) | `This Promotion is free` |
| 주력 무학 | `WH BeastPalace M1T1` | 남만야수궁 맹호권 초성 | `WH BeastPalace Initiate` | `[+30]% Strength <when attacking>; [1] additional attacks per turn` |
| 주력 무학 | `WH BeastPalace M1T2` | 남만야수궁 맹호권 대성 | `WH BeastPalace M1T1` | `[+50]% Strength <when attacking>` |
| 주력 무학 | `WH BeastPalace M2T1` | 남만야수궁 웅왕장 초성 | `WH BeastPalace M1T2` | `[+45]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH BeastPalace M2T2` | 남만야수궁 웅왕장 대성 | `WH BeastPalace M2T1` | `[+65]% Strength <vs [Melee] units>` |
| 주력 무학 | `WH BeastPalace M3T1` | 남만야수궁 표영조 초성 | `WH BeastPalace M2T2` | `[+60]% Strength <vs [Wounded] units>` |
| 주력 무학 | `WH BeastPalace M3T2` | 남만야수궁 표영조 대성 | `WH BeastPalace M3T1` | `[+120]% Strength <vs [Wounded] units>` |
| 내공과 호신 | `WH BeastPalace I1T1` | 남만야수궁 수왕심법 초성 | `WH BeastPalace Initiate` | `[+10] HP when healing` |
| 내공과 호신 | `WH BeastPalace I1T2` | 남만야수궁 수왕심법 대성 | `WH BeastPalace I1T1` | `[+15] HP when healing; Heals [30] damage if it kills a unit` |
| 내공과 호신 | `WH BeastPalace I2T1` | 남만야수궁 야수호흡 초성 | `WH BeastPalace I1T2` | `[+45]% Strength` |
| 내공과 호신 | `WH BeastPalace I2T2` | 남만야수궁 야수호흡 대성 | `WH BeastPalace I2T1` | `[+65]% Strength` |
| 내공과 호신 | `WH BeastPalace I3T1` | 남만야수궁 만수호체공 초성 | `WH BeastPalace I2T2` | `[+60]% Strength <when defending>` |
| 내공과 호신 | `WH BeastPalace I3T2` | 남만야수궁 만수호체공 대성 | `WH BeastPalace I3T1` | `[+100]% Strength <when defending>` |
| 기동과 보조 | `WH BeastPalace S1T1` | 남만야수궁 밀림보 초성 | `WH BeastPalace Initiate` | `[+1] Sight` |
| 기동과 보조 | `WH BeastPalace S1T2` | 남만야수궁 밀림보 대성 | `WH BeastPalace S1T1` | `Double movement in [Jungle]; Ignores Zone of Control` |
| 기동과 보조 | `WH BeastPalace S2T1` | 남만야수궁 야수교감 초성 | `WH BeastPalace S1T2` | `[+50]% XP gained from combat` |
| 기동과 보조 | `WH BeastPalace S2T2` | 남만야수궁 야수교감 대성 | `WH BeastPalace S2T1` | `[+100]% XP gained from combat` |
| 기동과 보조 | `WH BeastPalace S3T1` | 남만야수궁 군수합격술 초성 | `WH BeastPalace S2T2` | `[+90]% to Flank Attack bonuses` |
| 기동과 보조 | `WH BeastPalace S3T2` | 남만야수궁 군수합격술 대성 | `WH BeastPalace S3T1` | `[+140]% to Flank Attack bonuses` |
| 최종 무학 | `WH BeastPalace Ultimate` | 남만야수궁 만수귀원공 | `WH BeastPalace M3T2, WH BeastPalace I3T2, WH BeastPalace S3T2` (3종 AND) | `[+160]% Strength <when fighting in [Rough terrain] tiles>; [+2] Movement; All tiles cost 1 movement; No damage penalty for wounded units; Only available <for units with [WH BeastPalace M3T2]>; Only available <for units with [WH BeastPalace I3T2]>; Only available <for units with [WH BeastPalace S3T2]>` |
