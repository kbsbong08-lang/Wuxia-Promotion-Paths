# Unciv 5.0.7 호환성 표 (원안, 실제 구현, 대안, 미구현)

이 문서는 Unciv `5.0.7` 공개 릴리스 소스와 `Civ V - Gods & Kings` 기본 규칙을 기준으로 각 명세 항목의 구현 상태를 **원안 구현**, **부분 대안 구현**, **대안 구현**, **미구현**으로 명확히 구분합니다.

## 1. 20개 세력 국가 특성 호환성 표

| 문파 | 특성 | 구분 | 원안 요구사항 | 실제 구현 | 변경 이유 및 Unciv 5.0.7 확인 근거 |
|---|---|---|---|---|---|
| 소림사 | 천하의 귀의처 | **원안 구현** | 남는 양의 행복 50%만큼 추가 문화(소수점 버림, 행복 미소비, 행복 0 이하일 때 0), 도시마다 행복 +1. | `[50]% of excess happiness converted to [Culture]`와 `[+1 Happiness] [in all cities]`를 국가 특성으로 적용한다. | `UniqueType.kt`에 정식 정의된 효과이며 행복이 양수일 때만 문화로 전환된다. 소수점 처리와 합산 표시는 실제 게임 실행 시 재확인 대상이다. |
| 무당파 | 폐관연구 | **원안 구현** | 초반부터 도시 생산력을 과학으로 전환하는 연구 작업 사용 가능, 해당 전환 작업 과학 +50%. | `Enables conversion of city production to [Science]`와 `Production to [Science] conversion in cities changed by [+50]%`를 적용한다. | 연구 전환 작업 수행 도시에만 전환 효율 보너스가 적용되며 상시 과학 +50%를 주지 않는다. |
| 화산파 | 매화의 부흥 | **원안 구현** | 새 정책 채택 시 황금기 2턴(황금기 중이면 2턴 연장), 정책당 최초 1회, 시작 정책과 분기 완성 보너스 제외. | `Civ V - Gods & Kings` 기본 선택 정책 60종(분기 개방 10종과 분기 내 정책 50종, 분기 완성 보너스 10종 제외)에 `Empire enters a [2]-turn Golden Age <upon adopting [...]>`을 연결한다. | `Policies.json` 60종과 완전 일치 확인. `GoldenAgeManager.kt`는 기존 황금기 남은 턴에 2턴을 가산한다. 다른 모드가 추가한 비기본 정책에는 발동하지 않는다. |
| 종남파 | 본산의 전승 | **원안 구현** | 수도에 이미 있는 일반 건물을 다른 도시에서 건설할 때 생산력 +100%. 불가사의 제외, 금 구매 가격 유지. | `[+100]% Production towards any buildings that already exist in the Capital`을 적용한다. | 바닐라 로마 기본 특성과 동일한 엔진 고유 효과로, 수도에 실제 존재하는 일반 건물 건설 생산력에만 적용된다. |
| 공동파 | 석굴의 유산 | **원안 구현** | 세계 불가사의 직접 완공 시 해당 도시가 확보 가능한 미소유 타일 3개 획득 및 금 100 획득. 점령과 국가 불가사의 제외. | `Gain control over [3] tiles [in this city] <upon constructing [World Wonder]>`와 `Gain [100] [Gold] <upon constructing [World Wonder]>`를 적용한다. | `World Wonder` 필터는 세계 불가사의만 일치하며 직접 완공 시에만 발동한다. 금 보상은 표준 속도 기준 100이다. |
| 곤륜파 | 선경 탐구 | **원안 구현** | 새 자연경관 발견 시 과학 100(세계 최초 발견 시 총 200으로 대체), 발견한 자연경관마다 국가 턴당 과학 +2. | `[+100 Science] for discovering a Natural Wonder (bonus enhanced to [+200 Science] if first to discover it)`와 `[+2 Science] for every known Natural Wonder`를 적용한다. | 바닐라 스페인 기본 자연경관 발견 효과와 동일한 엔진 로직이다. 최초 발견 시 합산이 아니라 200으로 대체된다. |
| 아미파 | 구휼과 정착 | **원안 구현** | 직접 건설한 도시가 인구 5 도달 시 구휼원(식량 +2, 행복 +1), 인구 10 도달 시 의약원(식량 +2, 행복 +2) 무료 제공. 수동 건설과 판매 불가, 재성장 중복 불가, 점령 및 거래 도시 제외. | `MultiFilter` 공식 문법인 `[{non-[Annexed]} {non-[Puppeted]}]` 도시 필터와 `<in cities with at least [5] [Population]>` 조건으로 무료 건물을 지급한다. 두 건물은 `Unbuildable`, `Cannot be purchased`, `Unsellable`을 가진다. | `City.kt`에서 `Annexed`는 `foundingCivObject != civ && !isPuppet`, `Puppeted`는 `isPuppet`이며 `MultiFilter.kt`가 `{a} {b}` AND와 `non-[x]` NOT을 지원함을 확인했다. |
| 청성파 | 청산도맥 | **원안 구현** | 철학 이후 자원이 없는 숲에 숲을 제거하지 않고 고유 시설 청성도관(문화 +2, 과학 +1) 건설 가능. 다른 청성도관과 인접 건설 불가. | `TileImprovements.json`에 `WH Qingcheng Shrine`을 추가한다. `Forest` 전용, `Philosophy` 해금, 숲 보존, 자원 타일 및 인접 청성도관 타일 건설 금지 조건 적용. | `Conditionals.kt`의 `ConditionalAdjacentTo("in tiles adjacent to [tileFilter] tiles")`와 `CannotBuildOnTile`을 사용해 구현했다. |
| 점창파 | 창산의 맹약 | **원안 구현** | 도시국가와 10턴 연속 동맹이면 금으로 편입 가능. 동맹 단절 시 연속 기간 초기화. 기본 도시국가 편입 산식 사용. | `Can spend Gold to annex or puppet a City-State that has been your Ally for [10] turns`를 적용한다. | 바닐라 오스트리아 기본 특성(5턴)과 동일한 엔진 기능으로 직할 합병과 꼭두각시 선택을 지원한다. |
| 개방 | 천하분타 | **원안 구현** | 직접 건설한 도시는 인구 2로 시작하고 개방분타(금 +1, 문화 +1, 유지비 0, 수동 건설과 판매 불가) 무료 제공. 도시 증가에 따른 정책 문화 비용 추가 부담 50% 감소. | `upon founding a city` 트리거로 인구 +1(총 2)과 `WH Beggars Branch`를 지급하고, `Each city founded increases culture cost of policies [50]% less than normal`을 적용한다. | 직접 도시를 세울 때만 발동하므로 점령이나 거래 도시에는 적용되지 않는다. |
| 남궁세가 | 명가의 상권 | **원안 구현** | 마지막 사치 자원을 수출해도 행복 100% 유지(중복 지급 없음). 일반 건물 금 구매 비용 -20%(유닛, 타일, 도시국가 편입 제외). | `Retain [100]% of the happiness from a luxury after the last copy has been traded away`와 `[Gold] cost of purchasing [Building] buildings [-20]%`를 적용한다. | `Building` 필터는 불가사의와 유닛, 타일, 도시국가 편입을 제외한 일반 건물만 할인한다. |
| 사천당가 | 독과 기관의 비전 | **원안 구현** | 고유 건물 기관연구방(생산비 100, 유지비 2, 과학 +4, 생산력 +2, 철 1 점유, 철기 해금). 시설 소멸 시 철 반환. | `Buildings.json`에 `WH Tang Mechanism Lab`을 추가하고 `requiredTech: Iron Working`, `requiredResource: Iron`으로 지정한다. | 기본 규칙의 전략 자원 요구 건물 규칙과 동일하게 철 1을 점유하고 판매 또는 파괴 시 반환한다. |
| 하북팽가 | 하북개척 | **대안 구현** | 수도를 제외하고 처음 직접 건설한 후속 도시 4개에 일꾼 1명씩 무료 제공(도시 상실 시 횟수 초기화 불가), 농장 건설 속도 +25%. | `Free [Worker] appears <upon founding a city> <when number of [Cities] is between [2] and [5]>`와 `Can build [Farm] improvements at a [+25]% rate`를 적용한다. | Unciv `5.0.7` 기본 JSON에는 영구 누적 도시 건설 횟수 변수가 없어 보유 도시 수 2~5개 구간으로 대안 구현했다. 도시를 잃어 5개 미만으로 내려간 뒤 재건설하면 재발동할 수 있는 제약이 있다. |
| 제갈세가 | 천기연산 | **미구현** | 수도에서 과학 제공 일반 건물을 생산력으로 완공 시 기본 생산비의 20%만큼 과학 즉시 획득(종류당 1회, 금 구매 및 철거 후 재건설 제외). | 임의 수치 보너스로 대체하지 않고 미구현으로 명시했다. | Unciv `5.0.7` 기본 엔진은 생산 완공과 금 구매 구분, 건물별 기본 생산비의 20% 동적 과학 계산, 철거 후 재건설 영구 차단을 지원하지 않는다. |
| 모용세가 | 백가수집 | **부분 대안 구현** | 게임 초반 기술 탈취용 첩보원 1명 확보, 기술 탈취 시간 25% 감소, 기본 탈취 조건 유지. | `Gain an extra spy <upon founding a city> <when number of [Cities] is equal to [1]>`로 수도 건설 시 첩보원 1명을 지급하고, `[+33]% spy effectiveness [in foreign cities]`로 기술 탈취 소요 시간을 약 24.8% 줄인다. | 새 게임 설정에서 첩보(Espionage)를 활성화해야 작동한다. `SpyEffectiveness`는 기술 탈취뿐 아니라 외국 도시 첩보 효율 전반에 함께 적용된다. |
| 마교 | 군림천하 | **부분 대안 구현** | 점령 도시 직할 합병 시 무료 법원 제공, 꼭두각시 도시에서 금 구매 가능, 도시 점령 금 +50%. | `Gain a free [WH Demon Court] [in annexed cities]`, `May buy items in puppet cities`, `Receive [+50]% Gold from Barbarian encampments and pillaging Cities`를 적용한다. | `WH Demon Court`는 `Unsellable` 법원 대체 건물로 재점령 판매 편법을 차단한다. 엔진 구조상 도시 점령 금 +50%와 야만인 주둔지 제거 금 +50%가 하나의 효과로 묶여 있다. |
| 혈교 | 혈해귀원 | **원안 구현** | 적 전투 부대 처치 시 기본 근접 전투력과 기본 원거리 전투력 중 큰 값의 100%를 문화로 획득. 공격, 방어, 도시 공격 처치 및 야만인 포함, 민간인 포획 제외. | `Earn [100]% of killed [Military] unit's [Strength] as [Culture]`를 적용한다. | `Battle.kt` 확인 결과 기본 `max(strength, rangedStrength)`를 사용하며 승급, 지형, 부상 보정을 포함하지 않고 야만인 경험치 상한 60의 영향을 받지 않는다. |
| 녹림 | 녹림십팔채 | **원안 구현** | 모든 소속 부대 약탈 시 이동력 소모 없음, 타일 약탈 수입 +100%, 개척자 금 구매 비용 -25%. 최종 무학과 합산 시 목표 3.5배. | `No movement cost to pillage`, `[+100]% Yield from pillaging tiles`, `[Gold] cost of purchasing [Settler] units [-25]%`를 적용한다. | 약탈 수입 보너스는 곱연산으로 적용되므로 국가 `[+100]%`(2.0배)와 녹림패왕공 `[+75]%`(1.75배)가 곱해져 정확히 3.5배(+250%)가 된다. |
| 북해빙궁 | 동토개간 | **원안 구현** | 농업 이후 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장 건설 가능. 언덕, 산악, 자원 타일 불가. 일반 농장 강화 미중복. | `TileImprovements.json`에 `WH IcePalace Tundra Farm`을 추가하고 `ImprovementStatsOnTile` 문법인 `[+3 Food, +1 Production] from [Snow] tiles`와 `[+2 Food, +1 Production] from [Tundra] tiles` 및 지형 제한을 적용한다. | `TileStatFunctions.kt`에서 `ImprovementStatsOnTile`이 해당 타일에만 적용됨을 확인했다. 시설 이름이 `Farm`과 다르므로 일반 농장 강화가 중복 적용되지 않는다. |
| 남만야수궁 | 밀림의 길 | **원안 구현** | 자국 영토의 숲과 정글을 도로처럼 이용, 바퀴 기술 이후 도시 연결 활용, 시민이 일하는 정글 타일 식량 +1. | `All units move through Forest and Jungle Tiles in friendly territory as if they have roads. These tiles can be used to establish City Connections upon researching the Wheel.`와 `[+1 Food] from [Jungle] tiles [in all cities]`를 적용한다. | 바닐라 이로쿼이 기본 특성과 동일한 엔진 기능으로 도로 유지비가 없으며 중립 및 적 영토에는 적용되지 않는다. |

## 2. 승급, 전투, 시스템 규칙 및 참고코드 v2 차이점

| 대상 항목 | 구분 | 원안 또는 참고코드 v2 | 실제 구현 | 변경 이유 및 Unciv 5.0.7 확인 근거 |
|---|---|---|---|---|
| 최종 무학 3분기 AND 조건 | **원안 구현 (참고코드 v2 문법 수정)** | 참고코드 v2는 `Only available <with the [...] promotion>`을 사용함 | `prerequisites` 3종 + `Only available <for units with [...]>` 3종 병기 | Unciv `5.0.7` `UniqueType.kt` 확인 결과 `with the [...] promotion`은 주석에만 남아 있으며, 실제 정의된 조건절은 `ConditionalUnitWithPromotion("for units with [promotion]")`이다. |
| 문파 전용 병종의 Melee 및 Ranged 분류 | **원안 구현** | 문파 전용 병종 사용 시 필터 정상 적용 필요 | 20개 문파 전용 `UnitType` 유지, 사천당가만 `rangedStrength > 0` | Unciv `5.0.7` `BaseUnit.kt`에서 `isRanged() = rangedStrength > 0`, `isMelee() = !isRanged() && strength > 0`으로 판정하므로 전용 병종도 근접과 원거리 필터가 정상 작동한다. |
| 무료 입문 표식 비용 제외 | **원안 구현** | 무료 표식이 유료 승급 횟수에 포함되지 않음 | `This Promotion is free` 부여, `unitTypes: []` | `UnitPromotions.kt`에서 `FreePromotion`은 XP 차감과 `numberOfPromotions` 증가를 건너뛴다. |
| 제갈세가 `기문둔갑` | **대안 구현** | 도시에 주둔해 방어할 때 +10% / +40% | `[+10]%` 및 `[+40]% Strength <when defending> <within [1] tiles of a [City center]>` | `Conditionals.kt`의 `ConditionalWhenGarrisoned`는 도시 대상 조건이므로 부대 방어 전투력 조건으로 동작하지 않는다. 도시 중심(거리 0)과 인접 1타일 방어 보너스로 대안 구현했다. |
| 제갈세가 `팔진도 극의` 오라 | **원안 구현** | 자신 +20%, 1타일 이내 다른 아군 +25%(자기 제외, 비중첩) | `[+20]% Strength` + `[+25]% Strength bonus for [{Military} {other}] units within [1] tiles` | `GreatGeneralImplementation.kt`에서 `other` 필터로 자신을 제외하고 `maxByOrNull`로 최댓값 1개만 적용한다. |
| 아미파 `불광보조` 및 당가 `금침술` 회복 오라 | **원안 구현** | 인접 다른 아군 휴식 회복 +15 / +2(자기 제외, 비중첩) | `All adjacent units heal [+15] HP when healing` / `[+2]` | `MapUnit.kt`에서 `tile.neighbors`와 `maxOfOrNull`로 자기 제외 및 최댓값 단일 적용을 확인했다. |
| 녹림 `녹림패왕공` 약탈 수입 | **원안 구현 (산식 보정)** | 국가 +100%와 합쳐 목표 3.5배 | 국가 `[+100]%` + 최종 무학 `[+75]%` (`2.0 * 1.75 = 3.50배`) | 엔진 곱연산 산식에 맞춰 목표 배율 3.5배(+250%)를 정확히 구현했다. |
| 북해빙궁 `빙백신장` | **원안 구현** | 설원 또는 툰드라에서 추가 +60%(OR, 중복 금지) | `Snow` 조건과 `Tundra` 조건 병기 | 기본 규칙에서 `Snow`와 `Tundra`는 상호 배타적 기본 지형이므로 중복 합산되지 않는다. |
| v0.2 기존 이미지 자산 | **미확보 / v0.3 심볼 자산 사용** | v0.2 ZIP 기존 이미지 계승 | v0.3에 포함된 20문파 3단계 60종 심볼형 지도 유닛 이미지 및 `game.atlas`, `units.atlas` 연결 | `Wuxia-Promotion-Paths-v0.2-3images.zip`이 입력으로 제공되지 않았으며, 함께 제공된 v0.3 ZIP의 심볼형 자산 60종을 검증해 연결했다. |

## 3. 기본 JSON 모드 한계로 엔진 확장이 필요한 별도 과제 (선택 사항, 필수 의존성 아님)

아래 4개 항목은 Unciv `5.0.7` 기본 JSON만으로 정확히 구현할 수 없으며, 원안 그대로 동작시키려면 Unciv Kotlin 엔진 수정(포크)이 필요합니다. 본 모드는 엔진 포크를 필수 의존성으로 요구하지 않습니다.

1. 제갈세가 `천기연산`: 건물 완공 이벤트의 `isPurchased` 구분, 건물 기본 생산비의 20% 동적 과학 지급, 철거 후 재건설 영구 차단.
2. 하북팽가 `하북개척` 영구 횟수 고정: 문명별 누적 직접 건설 도시 수 영구 카운터 노출.
3. 마교 점령 금 전용 분리: 도시 점령 금과 야만인 주둔지 제거 금 보너스 분리.
4. 모용세가 기술 탈취 전용 속도 보정: 외국 도시 일반 첩보 효율과 기술 탈취 속도 분리.
