# defect-aware-reranking

학위논문 「고평점 리뷰에 가려진 결함의 재현 예측 기반 대체상품 추천 재순위화」(문정인, 서강대학교 AI·SW대학원, 2026)의 실험 코드입니다.
Experiment notebooks for the master's thesis "Defect-Recurrence-Aware Re-ranking of Substitute Product Recommendations" (Sogang University, 2026). Tag `thesis-v1` marks the version cited in the thesis.

## 이 저장소에 있는 것
- `notebooks/` — Google Colab 노트북 21개: 논문 제4장 제6절 <표 19>(실험 재현 순서)의 노트북 20개 + 테스트셋 채점 노트북(12b)이 실행 중에 불러 쓰는 노트북 1개
- `docs/` — 동결 파일 3개(수식·계수·판정 규칙·지시문 해시·채점 노트북 코드 해시 기록)
  - `freeze_v3_symptom_final_20261025.json` — 검증셋 단계 동결(`6a7d2b0fa680cb85`)
  - `freeze_v4_formulaA_final_step1_20261108.json` — 테스트셋 동결 1단계: 제안 수식·계수·판정 규칙(`61a41b3ebeb10516`)
  - `freeze_v4_formulaA_final_step2_v2_20261114.json` — 테스트셋 동결 2단계: 1단계 파일 SHA + 채점 노트북 2개의 코드 해시 + 정답 라벨 파일의 이름·SHA 앞 16자·행 수(라벨 내용은 없음)(`6d7528b467bcb844`)

## 이 저장소에 없는 것
- 리뷰 데이터: Amazon Reviews 2023(Clothing_Shoes_and_Jewelry, 리뷰 66,033,346건)은 원 출처에서 받습니다. 노트북 `new_pilot_01_data_triple_v1_20261014`가 Hugging Face의 `McAuley-Lab/Amazon-Reviews-2023` 원본 파일을 직접 읽습니다.
- 정답 라벨과 LLM 판정 결과: 요청 시 제공합니다(논문 제4장 제6절 (5)).
- 중간 산출물(parquet 등)과 결과 엑셀.

## 공개본에 대하여 (출력 제거)
- 공개한 노트북은 실험 때 실행한 노트북에서 **출력(실행 결과·오류 메시지·실행 번호)과 Colab 메타정보만 지운 것**입니다. 코드 셀은 한 글자도 바꾸지 않았습니다.
- 그래서 파일 전체 SHA-256은 실행본과 다르지만, **코드 셀만으로 계산한 해시(코드 해시)는 실행본과 같습니다.** 코드 해시 계산식은 노트북 `new_main_12a_t3_prep07b_v6_20261114`의 `code_hash_of` 함수와 같습니다(코드 셀 원문을 `\n\n#<<CELL>>\n\n`으로 이어 UTF-8 SHA-256).
- 출력에는 리뷰 원문과 사례별 판정이 들어 있어 지웠습니다.

## 재현 순서 (<표 19>)
각 단계는 앞 단계의 출력 파일을 읽으며, 테스트셋 정답 라벨은 마지막 채점 단계에서만 결합합니다. 해시는 SHA-256 앞 16자입니다.

| 단계 | 데이터셋 | 노트북 | 실행본 파일 SHA-256 | 공개본 파일 SHA-256 | 코드 해시(두 판 같음) |
|---|---|---|---|---|---|
| ① 사례 구성 | 공통 | `notebooks/new_pilot_01_data_triple_v1_20261014.ipynb` | `dbe5792da963c8d4` | `5d0111982abba61c` | `2663b370f3e7b32b` |
| ② 표본 추출·정답 라벨 | 검증셋 | `notebooks/new_main_01_batch07_v5_20261024.ipynb` | `9302021956ecf385` | `9dbac4bbba1399eb` | `d2afb432513ba6de` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08a_v1_20261111.ipynb` | `9b1422ed2eca1108` | `e98a11d659212a0e` | `c6f6cb94cc1d1bb4` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08b_v1_20261111.ipynb` | `2dbd6d4b4c3ea413` | `27bf919b84bce053` | `37a403ebeba994bd` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08c_v1_20261111.ipynb` | `af921bebe400b044` | `d617d0dbbd12421c` | `ebd4b3a46b1babb4` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08d_v1_20261111.ipynb` | `9bd048d5e490c783` | `dfcae7aa601c5cac` | `b7472c4656b4a3f4` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08e_v1_20261111.ipynb` | `e4e7f1140edda600` | `e83627eb2d3d9579` | `5b455b4a7f84e8e8` |
| ② 표본 추출·정답 라벨 | 테스트셋 | `notebooks/new_main_01_batch08f_v1_20261114.ipynb` | `7ebd0ade6b12c44b` | `143858ad4ea4ddf6` | `9d7289ce5d51a637` |
| ③ 후보군·리뷰 창 | 검증셋 | `notebooks/new_main_02n_newcase_pool_v3_20261024.ipynb` | `a7e791af644f12bb` | `5f23ec2d0f2a05ae` | `b293a4ac3f3018bf` |
| ③ 후보군·리뷰 창 | 테스트셋 | `notebooks/new_main_11a_t3_pool_cost_v2_20261112.ipynb` | `d6486d8dc551c870` | `3d808fd6e7a481f6` | `547451795aa35f37` |
| ④ 기존 추천 모델 점수 | 검증셋 | `notebooks/new_main_09_revbrowse_faithful_v9_20261024.ipynb` | `d92f398743396830` | `ba455affd9f6ffd6` | `f816fda72bf40fe1` |
| ④ 기존 추천 모델 점수 | 검증셋 | `notebooks/new_main_05t_base_components_b07test_v1_20261025.ipynb` | `bab09eb684cecf45` | `c73717c0e53767d7` | `f84eb4d5a7e02b0c` |
| ④ 기존 추천 모델 점수 | 테스트셋 | `notebooks/new_main_11b_t3_rbf_v2_20261112.ipynb` | `3a46528cc4460257` | `eeb3b6696bf82f44` | `8ca28e5261751617` |
| ④ 기존 추천 모델 점수 | 테스트셋 | `notebooks/new_main_11c_t3_base_v2_20261112.ipynb` | `cd3062b90813f412` | `354a5f7caec6f60f` | `36391f7b1c457613` |
| ⑤ 결함·장점 추출과 다른 고객 리뷰 분류 | 검증셋 | `notebooks/new_main_07a_symptom_judge_b07test_v1_20261025.ipynb` | `14d10878ec257503` | `c932cfaf1865d1e3` | `300c08b1dcca67bf` |
| ⑤ 결함·장점 추출과 다른 고객 리뷰 분류 | 검증셋 | `notebooks/new_main_07c_strict_recheck_b07test_v1_20261025.ipynb` | `69151d06dc069d29` | `d2ba7286f98ac0b4` | `22eab7b90b53a78a` |
| ⑤ 결함·장점 추출과 다른 고객 리뷰 분류 | 테스트셋 | `notebooks/new_main_11d_t3_judge_v6_20261112.ipynb` | `f259c45dd5733065` | `d49953a511a3efb1` | `7046efce599ebb38` |
| ⑥ 동결 | 테스트셋 | `notebooks/new_main_12a_t3_prep07b_v6_20261114.ipynb` | `c1e251cf10e6836c` | `6ef2d7e3187f3c63` | `0bca4975158137f8` |
| ⑦ 채점·검정 | 검증셋 | `notebooks/new_main_07b_symptom_score_b07test_v2_20261025.ipynb` | `3ac1c319bd57474b` | `70e493fd919ab03b` | `84aece574b2b372f` |
| ⑦ 채점·검정 | 테스트셋 | `notebooks/new_main_12b_t3_score_v6_20261114.ipynb` | `bd32af0809304f15` | `23d763aca0166bba` | `af90e501e1094ac9` |
| ⑦ 채점·검정(12b가 실행) | 테스트셋 | `notebooks/new_main_07b_symptom_score_t3_v1_20261114.ipynb` | `5aa7cfb99db24d09` | `e28c45b4eda1a240` | `eccad5b7861932c8` |

- 검증셋 ⑥ 동결은 별도 노트북 없이 동결 파일 `docs/freeze_v3_symptom_final_20261025.json`(SHA-256 앞 16자 `6a7d2b0fa680cb85`)로 기록하였습니다.
- 테스트셋 ⑦ 채점 노트북 `new_main_12b_t3_score_v6_20261114`는 동결 파일 2개의 SHA와 자기 코드 해시를 확인한 뒤에만 정답 라벨을 읽고, 실행 중에 `new_main_07b_symptom_score_t3_v1_20261114`의 코드를 불러 씁니다. 이 노트북은 <표 19>에 따로 적지 않았으나 채점 재현에 필요하여 함께 공개합니다.
- 두 채점 노트북의 코드 해시(`af90e501e1094ac9`, `eccad5b7861932c8`)는 동결 2단계 파일 `code_hash`에 기록된 값과 같습니다.

## LLM 지시문
결함·장점 추출과 다른 고객 리뷰 분류에 쓴 지시문 8개의 전문은 노트북 코드에 있습니다(변수 `SYS_K`, `SYS_KV`, `SYS_KS`, `SYS_J`, `SYS_VS`, `SYS_VP`, `SYS_SS`, `SYS_SP`). 지시문 글자 전체의 SHA-256 앞 16자는 논문 제4장 제6절 (3)의 값과 같습니다.

| 지시문 | 변수 | 해시 |
|---|---|---|
| ① 결함·장점 추출 | `SYS_K` | `372eb18700ffddce` |
| ② 추출 결과 확인 | `SYS_KV` | `bc1721e272434ec1` |
| ③ 결함 재확인 | `SYS_KS` | `19764d5af17725ff` |
| ④ 다른 고객 리뷰 분류 | `SYS_J` | `b307eeac763930a1` |
| ⑤ 같은 결함 여부 다시 판정 | `SYS_VS` | `0b4556b77078680b` |
| ⑥ 같은 장점 여부 다시 판정 | `SYS_VP` | `cf874d39a04ec9ec` |
| ⑦ 검증 질문 단계 — 결함 | `SYS_SS` | `51bd6f1c26248187` |
| ⑧ 검증 질문 단계 — 장점 | `SYS_SP` | `1495f41c3bbcef99` |
| ⑤·⑥ 결합(`SYS_VS + "||" + SYS_VP`) | — | `0a4a9f9925a90ebf` |
| ⑦·⑧ 결합(`SYS_SS + "||" + SYS_SP`) | — | `bb42bc6ce6a832fc` |

## 실행 환경
- Google Colab(CPU, 고용량 RAM). 노트북은 Google Drive의 `MyDrive/Colab Notebooks/Personalized_Reranking/` 폴더 구조를 기준으로 경로를 씁니다.
- LLM: `claude-haiku-5-5`. API 키는 코드에 없으며, Colab 보안 비밀 `ANTHROPIC_API_KEY`에서 읽습니다.
- 무작위 시드 42. 실행 당시 라이브러리 판은 기록하지 않았습니다.

## 라이선스
MIT License (`LICENSE`). 데이터의 이용 조건은 원 출처를 따릅니다.
