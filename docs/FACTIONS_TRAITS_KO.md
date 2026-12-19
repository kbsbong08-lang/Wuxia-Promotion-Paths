# 20개 무협 세력 국가 특성, 건물, 시설, 장비 연결 표

## 1. 20개 세력 국가 특성 및 구현 방식

| 분류 | 문파 | 내부 ID | 특성명 | 구현 구분 | 적용 규칙 및 설명 |
|---|---|---|---|---|---|
| 구파일방 | 소림사 | `WH Shaolin` | 천하의 귀의처 | **원안 구현** | 남는 양의 행복 50%를 문화로 추가 획득하며, 모든 도시의 행복이 1 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`[50]% of excess happiness converted to [Culture]; [+1 Happiness] [in all cities]`) |
| 구파일방 | 무당파 | `WH Wudang` | 폐관연구 | **원안 구현** | 게임 초반부터 도시의 생산력을 과학으로 전환하는 연구 작업을 사용할 수 있으며, 연구 전환 작업의 과학 효율이 50% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Enables conversion of city production to [Science]; Production to [Science] conversion in cities changed by [+50]%`) |
| 구파일방 | 화산파 | `WH Huashan` | 매화의 부흥 | **원안 구현** | 새로운 사회정책을 채택할 때마다 황금기 2턴을 얻거나 기존 황금기를 2턴 연장합니다(분기 완성 보너스 제외). 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Comment [새로운 사회정책을 채택할 때마다 2턴 황금기 획득 또는 2턴 연장 (분기 완성 보너스 제외)]; Empire enters a [2]-turn Golden Age <upon adopting [Tradition]> <hidden from users>; Empire enters a [2]-turn Golden Age <upon adopting [Aristocracy]> <hidden from users> 외 58건`) |
| 구파일방 | 종남파 | `WH Zhongnan` | 본산의 전승 | **원안 구현** | 수도에 이미 건설된 일반 건물을 다른 도시에서 건설할 때 생산력이 100% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`[+100]% Production towards any buildings that already exist in the Capital`) |
| 구파일방 | 공동파 | `WH Kongtong` | 석굴의 유산 | **원안 구현** | 세계 불가사의를 직접 완공하면 해당 도시가 확보 가능한 미소유 타일 3개와 금 100을 즉시 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Gain control over [3] tiles [in this city] <upon constructing [World Wonder]>; Gain [100] [Gold] <upon constructing [World Wonder]>`) |
| 구파일방 | 곤륜파 | `WH Kunlun` | 선경 탐구 | **원안 구현** | 새로운 자연경관을 발견하면 과학 100을 얻으며(세계 최초 발견 시 총 200), 발견한 자연경관마다 턴당 과학 +2를 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`[+100 Science] for discovering a Natural Wonder (bonus enhanced to [+200 Science] if first to discover it); [+2 Science] for every known Natural Wonder`) |
| 구파일방 | 아미파 | `WH Emei` | 구휼과 정착 | **원안 구현** | 직접 건설한 도시가 인구 5에 도달하면 구휼원(식량 +2, 행복 +1), 인구 10에 도달하면 의약원(식량 +2, 행복 +2)을 무료로 받습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Gain a free [WH Emei Relief House] [{non-[Annexed]} {non-[Puppeted]}] <in cities with at least [5] [Population]>; Gain a free [WH Emei Clinic] [{non-[Annexed]} {non-[Puppeted]}] <in cities with at least [10] [Population]>`) |
| 구파일방 | 청성파 | `WH Qingcheng` | 청산도맥 | **원안 구현** | 철학 연구 후 자원이 없는 숲에 숲을 보존한 채 청성도관(문화 +2, 과학 +1, 서로 인접 건설 불가)을 건설할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Comment [철학 이후 자원이 없는 숲에 숲을 유지한 채 고유 시설 청성도관(문화 +2, 과학 +1, 인접 건설 불가) 건설 가능]`) |
| 구파일방 | 점창파 | `WH Diancang` | 창산의 맹약 | **원안 구현** | 도시국가와 10턴 연속 동맹을 유지하면 금을 지불해 직할 합병하거나 꼭두각시 도시로 편입할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Can spend Gold to annex or puppet a City-State that has been your Ally for [10] turns`) |
| 구파일방 | 개방 | `WH Beggars` | 천하분타 | **원안 구현** | 직접 건설한 도시는 인구 2로 시작하며 무료 개방분타(금 +1, 문화 +1)를 얻습니다. 도시 수 증가로 인한 사회정책 문화 비용 부담이 50% 줄어듭니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`[+1] population [in this city] <upon founding a city>; Gain a free [WH Beggars Branch] [in this city] <upon founding a city>; Each city founded increases culture cost of policies [50]% less than normal`) |
| 오대세가 | 남궁세가 | `WH Nangong` | 명가의 상권 | **원안 구현** | 마지막 사치 자원을 다른 세력에 수출해도 해당 자원의 행복을 100% 유지하며, 일반 건물의 금 구매 비용이 20% 감소합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Retain [100]% of the happiness from a luxury after the last copy has been traded away; [Gold] cost of purchasing [Building] buildings [-20]%`) |
| 오대세가 | 사천당가 | `WH Tang` | 독과 기관의 비전 | **원안 구현** | 철기 연구 후 철 1을 점유하는 고유 건물 기관연구방(과학 +4, 생산력 +2)을 건설할 수 있습니다. 전용 문파원은 기본 사거리 2의 원거리 암기 부대이며 전투 경험치 획득 +25%를 가집니다. (`Comment [철기 이후 철 1을 점유하는 고유 건물 기관연구방(생산비 100, 유지비 2, 과학 +4, 생산력 +2) 건설 가능]`) |
| 오대세가 | 하북팽가 | `WH Peng` | 하북개척 | **대안 구현** | 보유 도시 수가 2~5개가 되는 직접 건설 도시에 무료 일꾼 1명이 등장하며, 농장 건설 속도가 25% 빨라집니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Free [Worker] appears <upon founding a city> <when number of [Cities] is between [2] and [5]>; Can build [Farm] improvements at a [+25]% rate`) |
| 오대세가 | 제갈세가 | `WH Zhuge` | 천기연산 | **미구현** | 천기연산 세력 특성은 Unciv 5.0.7 기본 엔진 제약으로 미구현 상태입니다. 전용 문파원은 전투 경험치 획득 +25%와 진법 지원 무공을 가집니다. (`Comment [천기연산 특성은 Unciv 5.0.7 기본 엔진 제약으로 미구현 (호환성 문서 참고)]`) |
| 오대세가 | 모용세가 | `WH Murong` | 백가수집 | **부분 대안 구현** | 첩보가 활성화된 게임에서 수도 건설 시 첩보원 1명을 초반부터 확보하며, 외국 도시 첩보 효율 +33%로 기술 탈취 시간을 약 25% 줄입니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Gain an extra spy <upon founding a city> <when number of [Cities] is equal to [1]>; [+33]% spy effectiveness [in foreign cities]`) |
| 기타 | 마교 | `WH HeavenlyDemon` | 군림천하 | **부분 대안 구현** | 점령 도시를 직할 합병하면 무료 천마법원을 얻으며, 꼭두각시 도시에서도 금 구매가 가능합니다. 도시 점령 및 야만인 주둔지 금 수입이 50% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Gain a free [WH Demon Court] [in annexed cities]; May buy items in puppet cities; Receive [+50]% Gold from Barbarian encampments and pillaging Cities`) |
| 기타 | 혈교 | `WH BloodCult` | 혈해귀원 | **원안 구현** | 적 전투 부대(야만인 포함)를 처치할 때마다 해당 부대의 기본 근접 및 원거리 전투력 중 큰 값의 100%를 문화로 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Earn [100]% of killed [Military] unit's [Strength] as [Culture]`) |
| 기타 | 녹림 | `WH Greenwood` | 녹림십팔채 | **원안 구현** | 모든 소속 부대는 약탈 시 이동력을 소모하지 않고 타일 약탈 수입이 100% 증가하며, 개척자 금 구매 비용이 25% 감소합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`No movement cost to pillage; [+100]% Yield from pillaging tiles; [Gold] cost of purchasing [Settler] units [-25]%`) |
| 기타 | 북해빙궁 | `WH IcePalace` | 동토개간 | **원안 구현** | 농업 연구 후 언덕, 산악, 자원이 없는 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장을 건설할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`Comment [농업 이후 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장 건설 가능]`) |
| 기타 | 남만야수궁 | `WH BeastPalace` | 밀림의 길 | **원안 구현** | 자국 영토의 숲과 정글을 도로처럼 이용하고 바퀴 연구 후 도시 연결에도 활용하며, 시민이 일하는 정글 타일의 식량이 1 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. (`All units move through Forest and Jungle Tiles in friendly territory as if they have roads. These tiles can be used to establish City Connections upon researching the Wheel.; [+1 Food] from [Jungle] tiles [in all cities]`) |

## 2. 건물 7종

| 내부 ID | 한국어 이름 | 전용 세력 | 선행 기술 | 비용 / 유지비 | 주요 효과 |
|---|---|---|---|---|---|
| `WH Training Yard` | 연무장 | `공용` | Bronze Working | 70 / 1 | 이 도시에서 새로 생산한 군사 부대의 시작 경험치가 10 증가합니다. 기존 부대에 턴마다 경험치를 지급하지 않으며, 기본 병영 계열의 시작 경험치와 함께 적용됩니다. |
| `WH Inner Hall` | 내공수련당 | `공용` | Education | 160 / 2 | 이 도시에서 새로 생산한 군사 부대의 시작 경험치가 10 증가합니다. 기존 부대에 턴마다 경험치를 지급하지 않으며, 연무장 및 기본 병영 계열과 함께 적용됩니다. |
| `WH Beggars Branch` | 개방분타 | `WH Beggars` | 없음 | 건설 불가 / 0 | 개방이 직접 건설한 모든 도시에 무료로 세워지는 분타입니다. 금 +1, 문화 +1, 유지비 0이며 수동 건설이나 판매가 불가능합니다. 점령이나 거래로 얻은 도시에는 지급되지 않습니다. |
| `WH Demon Court` | 천마법원 | `WH HeavenlyDemon` | Mathematics | 건설 불가 / 4 | 마교의 법원 대체 건물입니다. 점령 도시를 직할 합병하면 무료로 제공되어 점령 통치 불이익을 줄입니다. 판매가 불가능하여 재점령을 이용한 반복 수익을 막습니다. |
| `WH Emei Relief House` | 구휼원 | `WH Emei` | 없음 | 건설 불가 / 0 | 아미파가 직접 건설한 도시가 인구 5에 도달하면 무료로 제공됩니다. 식량 +2, 행복 +1, 유지비 0이며 수동 건설과 판매가 불가능합니다. 인구가 줄었다가 다시 늘어도 중복 지급되지 않습니다. |
| `WH Emei Clinic` | 의약원 | `WH Emei` | 없음 | 건설 불가 / 0 | 아미파가 직접 건설한 도시가 인구 10에 도달하면 무료로 제공됩니다. 식량 +2, 행복 +2, 유지비 0이며 구휼원과 함께 유지됩니다. 수동 건설과 판매가 불가능합니다. |
| `WH Tang Mechanism Lab` | 기관연구방 | `WH Tang` | Iron Working | 100 / 2 | 사천당가의 고유 건물입니다. 철 1을 점유하며 과학 +4, 생산력 +2를 제공합니다. 기본 건물 자원 규칙에 따라 시설이 판매되거나 파괴되면 점유한 철이 반환됩니다. |

## 3. 고유 시설 2종

| 내부 ID | 한국어 이름 | 전용 세력 | 해금 기술 | 건설 가능 지형 | 주요 효과 |
|---|---|---|---|---|---|
| `WH Qingcheng Shrine` | 청성도관 | `WH Qingcheng` | Philosophy | Forest | 청성파의 고유 시설입니다. 자원이 없는 숲에 숲을 베지 않고 지으며, 문화 +2와 과학 +1을 숲 기본 산출에 더합니다. 다른 청성도관과 인접한 타일에는 지을 수 없습니다. |
| `WH IcePalace Tundra Farm` | 빙원농장 | `WH IcePalace` | Agriculture | Snow, Tundra | 북해빙궁의 고유 시설입니다. 언덕, 산악, 자원이 없는 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 건설합니다. 일반 농장으로 취급되지 않아 일반 농장 강화 효과가 중복 적용되지 않습니다. |

## 4. 문파별 7단계 장비 및 3단계 지도 이미지 연결

- 초급 이미지: 1단계 문파원(`Basic Unit`), 2단계 철제무장대(`Iron Unit`)
- 중급 이미지: 3단계 강철무장대(`Steel Unit`), 4단계 정련무장대(`Refined Unit`)
- 상급 이미지: 5단계 명장무장대(`Masterwork Unit`), 6단계 극제무장대(`Grandwork Unit`), 7단계 신병무장대(`Supreme Unit`)
- 사천당가(`WH Tang`) 전 장비 단계는 기본 사거리 2의 원거리 암기 부대이며 자체적으로 도시를 점령할 수 없습니다.
- 나머지 19개 문파는 근접 문파원 부대이며, 모든 문파원 부대는 기본 전투 경험치 획득 +25%를 가집니다.

| 문파 | 병종 ID | 초급 스프라이트 해시 | 중급 스프라이트 해시 | 상급 스프라이트 해시 |
|---|---|---|---|---|
| 소림사 | `WH Shaolin Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 무당파 | `WH Wudang Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 화산파 | `WH Huashan Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 종남파 | `WH Zhongnan Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 공동파 | `WH Kongtong Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 곤륜파 | `WH Kunlun Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 아미파 | `WH Emei Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 청성파 | `WH Qingcheng Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 점창파 | `WH Diancang Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 개방 | `WH Beggars Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 남궁세가 | `WH Nangong Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 사천당가 | `WH Tang Disciple` | `e32cc2c936dd` | `7a54be5ee08f` | `a1f911003c00` |
| 하북팽가 | `WH Peng Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 제갈세가 | `WH Zhuge Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 모용세가 | `WH Murong Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 마교 | `WH HeavenlyDemon Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 혈교 | `WH BloodCult Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 녹림 | `WH Greenwood Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 북해빙궁 | `WH IcePalace Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
| 남만야수궁 | `WH BeastPalace Disciple` | `88f5ac915fcd` | `10ab08c7a02c` | `26aedc0fedd0` |
