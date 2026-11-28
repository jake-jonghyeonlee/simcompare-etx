# 03. EDIT 설정

`bundles/etx/simcompare_job_etx.py` 맨 위의 `EDIT BELOW` 에서 `EDIT ABOVE` 까지가 EDIT 블록이다. 이름은 모두 **37 개**다. 이 문서는 37 개를 전부 싣는다.
이 설명서는 단계 01·02·08 만 다룬다. 03~07 전용 값은 표에 "01·02·08 만 쓰면 고치지 않는다" 로 표시했다. 03~07 단계는 이 저장소 범위 밖이다(원본 저장소 `docs/usage.md` 참고).

## 1. 읽는 모드 표시

- **공통** = pair 모드와 제품 모드 모두 읽는다.
- **pair** = `MODE = "pair"` 에서만 읽는다.
- **제품** = `MODE = "products"` 에서만 읽는다.

제품 모드가 읽는 값은 EDIT 블록 원문에 이렇게 적혀 있다: "제품 모드는 아래 제품 값과 `LEDGER_MAPS_CARDS`·`RUN_TAG`·`DRY_RUN`·`LOG_FILE`·`WORK_DIR` 만 읽는다." `BASE_DIR` 은 모든 상대 경로의 기준 폴더라서 두 모드가 모두 쓴다.

## 2. 공통 값 (EDIT 블록 앞쪽)

| 이름 | 기본값 | 뜻 | 모드 | 잘못 넣으면 |
|---|---|---|---|---|
| `BASE_DIR` | `None` | 작업 폴더(절대 경로). `None` 이면 실행기가 있는 폴더. 설정 파일 이름·`LOG_FILE`·`WORK_DIR`·모든 상대 경로의 기준이다 | 공통 | 원천에 전용 코드 없음. 로그의 `BASE_DIR requested=... resolved=...` 줄로 확인한다 |
| `STEPS` | `["01", "03", "02", "diag", "04", "06", "07", "08"]` | 돌릴 단계. **이 설명서는 `["01", "02", "08"]` 과 그 부분집합만 쓴다.** 순서는 적은 순서가 아니라 고정 순서(01, 03, 02, diag, 04, 05, 06, 07, 08)다 | pair | `etx_steps_invalid`(빈 목록 등), `etx_unknown_step`(모르는 이름) |
| `RUN_TAG` | `None` | 옛 출력을 옮길 폴더 이름 `data/_runs/<RUN_TAG>`. `None` 이면 UTC 시각 `YYYYMMDD-HHMMSS`. 문자열이면 `/`·`\` 가 없는 폴더 이름 | 공통 | `etx_run_tag_invalid` |
| `DRY_RUN` | `False` | `True` 면 할 일만 로그에 찍고 아무것도 실행·이동하지 않는다. 처음에는 `True` | 공통 | — |
| `MODE` | `"pair"` | `"pair"` 또는 `"products"` | 공통 | `etx_mode_invalid` |
| `REAL_CONFIG` | `"real.yaml"` | `BASE_DIR` 안의 수치 설정 파일 이름 | pair | `etx_config_unreadable`, `etx_config_invalid` |
| `COMPARE2_CONFIG` | `"compare2.yaml"` | `BASE_DIR` 안의 비교 설정 파일 이름. `numeric_config` 가 같은 `real.yaml` 을 가리켜야 한다 | pair | `etx_config_unreadable`, `etx_numeric_config_mismatch` |
| `INCLUDE_CNO` | `True` | 01 에서 CNO case 도 읽는다. 켠/끈 실행은 01 부터 다시 한다. 제품 모드는 `products.yaml` 의 `include_cno` 가 대신한다 | pair | — |
| `LEDGER_DIR` | `"data/ledger"` | 08 장부 출력 폴더. 기본 그대로 쓴다 | pair | `etx_output_*` (출력 폴더 점검) |
| `LEDGER_MAPS_DIR` | `"data/ledger_maps"` | 08 지도 출력 폴더 | pair | 위와 같음 |
| `LEDGER_REPORT_DIR` | `"data/ledger_report"` | 08 보고서 출력 폴더 | pair | 위와 같음 |
| `LEDGER_MAPS` | `True` | `False` 면 지도 없이 `ledger` → `ledger-report` 두 작업만 돈다(빠름). 변경 위치·지도·카드가 없다 | pair | — |
| `LEDGER_MAPS_ARGS` | `[]` | `ledger-maps` 추가 인수. 예 `["--range-um", "10"]`. 메모리 초과(`cards_budget_reduced`)면 `["--tile-um", "2"]` | pair | — |
| `LEDGER_MAPS_CARDS` | `None` | `None` = 모드 기본(pair 모드 켬, 제품 모드 끔). `False` = `--no-cards`. `True` = `--cards` | 공통 | — |
| `LOG_FILE` | `"runs/simcompare_job_etx.log"` | 로그 파일. `None` 이면 화면에만 | 공통 | — |
| `WORK_DIR` | `None` | 패키지(payload)를 풀 폴더. `None` 이면 실행기 옆, 쓸 수 없으면 임시 폴더 | 공통 | — |

## 3. 선택 단계 값 (03~07 전용)

01·02·08 만 쓰면 아래 값은 **고치지 않는다.** 선택 단계 03·04·05·06·07 을 `STEPS` 에 넣을 때만 쓰는 값이다. 뜻은 원본 저장소 `docs/usage.md` 를 본다.

| 이름 | 기본값 | 모드 | 이 설명서에서의 취급 |
|---|---|---|---|
| `MAX_ASSET_MEMORY_MB` | `16384` | pair | 03 전용. 01·02·08 만 쓰면 고치지 않는다 |
| `ALIGN_ARGS` | 예시 목록 | pair | 04 전용. 같음 |
| `DL2_MATCH_ARGS` | 예시 목록 | pair | 05 전용. 같음 |
| `DL2_DECISION_ARGS` | 예시 목록 | pair | 05 전용. 같음 |
| `EXTRA_WINDOWS_UM` | `[]` | pair | 06 전용. 같음 |
| `JITTER_UM` | `0.5` | pair | 06 전용. 같음 |
| `CHANGES_DIR` | `"data/changes"` | pair | 04 출력 폴더. 같음 |
| `CONFIRMED_DIR` | `"data/confirmed"` | pair | 05 출력 폴더. 같음 |
| `LOCAL_DIR` | `"data/local"` | pair | 06 출력 폴더. 같음 |
| `REPORT_DIR` | `"data/compare2_report"` | pair | 07 출력 폴더. 07 출력이 있으면 08 보고서가 링크한다. 01·02·08 만 쓰면 고치지 않는다 |

## 4. 제품 모드 값

`MODE = "products"` 일 때만 읽는다. pair 모드는 읽지 않는다.

| 이름 | 기본값 | 뜻 | 잘못 넣으면 |
|---|---|---|---|
| `PRODUCTS_CONFIG` | `"products.yaml"` | 제품 등록 파일 이름. 이 파일이 있는 실제 폴더에 실행 잠금이 생긴다 | 설정 오류 코드는 [07](07_오류와_대처.md) |
| `PRODUCTS` | `None` | 자산을 만들 제품 목록. `None` = 등록 전체 | `etx_product_unknown`(등록에 없는 이름) |
| `ASSET_STEPS` | `["01", "02"]` | 자산 단계. `[]` = 자산을 만들지 않는다. 순서는 고정(제품마다 01 → 제품마다 02) | `etx_asset_steps_invalid` |
| `COMPARE` | `[]` | `[("A", "B"), ...]` (기준, 대상). A 가 reference, B 가 target. 같은 그룹만 | `etx_compare_same_product`, `etx_compare_cross_group`, `etx_product_unknown`, `etx_setting_invalid`(같은 쌍 중복 등) |
| `COMPARE_STEPS` | `["02", "08"]` | `"02"` = 쌍마다 조합(compose), `"08"` = 쌍마다 ledger → maps → report | `etx_compare_steps_invalid` |
| `FORCE_ASSETS` | `[]` | 신선해도 다시 만들 제품. 그 제품의 `ASSET_STEPS` 에 든 단계만(`["02"]` 이면 02 만) | `etx_force_not_selected`(`PRODUCTS` 에 없거나 `ASSET_STEPS` 가 빔) |
| `PRODUCTS_IMPORT` | `[]` | `[("real.yaml", "compare2.yaml", "QA4"), ...]`. 실행 전에 그 설정의 두 제품 중 **등록 안 된 새 제품만** `products.yaml` 에 넣는다. 제품 모드에서만 읽는다 | 항목 모양이 틀리면 `etx_setting_invalid`. import 실패는 `products_import_*` |
| `PRODUCTS_IMPORT_UPDATE` | `False` | `False` = 등록된 제품은 건너뜀(경고). `True` = 값이 다르면 덮어씀(`note` 유지, 공통 값 포함). 제품 이름 목록(예 `["P2"]`) = 그 등록 제품만 덮어씀(`common` 은 안 바뀜) | `etx_setting_invalid`(빈 목록, 이름 중복, 어느 항목의 `real.yaml` 에도 없는 이름, `PRODUCTS_IMPORT = []` 인데 목록) |
| `LOCK_BREAK` | `None` | 남은 잠금 해제용 token. **모든 실행이 멈춘 것을 확인한 뒤에만** 넣고 끝나면 `None` 으로 되돌린다 | `etx_setting_invalid`(비어 있지 않은 문자열이나 `None` 이 아님), `etx_lock_break_mismatch` |
| `RECORD_MAPS` | `True` | 02 에서 side 를 만들 때 08 지도용 원자료도 녹화한다. `False` 면 `--no-record-maps` 가 붙고 마무리 시트도 그렇게 돈다 | — |
| `MAPS_SRC_MAX_BYTES` | `32 * 1024**3` | 녹화 크기 상한(비압축 합, 기본 32 GiB). `RECORD_MAPS` 가 켜져 있고 값이 기본값이 아닐 때만 인수로 붙는다. 양의 정수 | `etx_setting_invalid` |

그 밖의 공통 오류: 알 수 없는 이름을 EDIT 블록에 더하면 `etx_unknown_setting`. 할 일이 하나도 없으면 `etx_no_jobs`.

## 5. 이름 개수 점검

- 공통 값 16 개(`BASE_DIR` … `WORK_DIR`)
- 선택 단계 값 10 개(`MAX_ASSET_MEMORY_MB` … `REPORT_DIR`)
- 제품 모드 값 11 개(`PRODUCTS_CONFIG` … `MAPS_SRC_MAX_BYTES`)
- 합계 37 개

## 6. 제품 모드가 읽지 않는 값

제품 모드는 다음을 쓰지 않는다: `STEPS`, `REAL_CONFIG`, `COMPARE2_CONFIG`, `INCLUDE_CNO`, `LEDGER_DIR`, `LEDGER_MAPS_DIR`, `LEDGER_REPORT_DIR`, `LEDGER_MAPS`, `LEDGER_MAPS_ARGS`, 그리고 선택 단계 값 10 개. 제품 모드는 실행기가 출력 폴더를 옮기지 않는다. `products-step` 과 `pair-step` 이 자기 세대를 판단하고 보관한다.

## 7. 예시 세 가지 (제품 모드)

**(가) 자산만 미리 만들기** (비교는 하지 않음)

```python
MODE = "products"
ASSET_STEPS = ["01", "02"]
COMPARE = []
```

**(나) 비교만** (자산은 이미 `정상` 이어야 한다)

```python
MODE = "products"
ASSET_STEPS = []
COMPARE = [("QA4_R00", "QA4_T00")]
COMPARE_STEPS = ["02", "08"]
```

자산이 `없음` 이면 `asset_missing`, `낡음` 이면 `asset_stale` 로 멈춘다. 제품과 이유 코드가 함께 나온다.

**(다) 08 만 다시**

```python
MODE = "products"
ASSET_STEPS = []
COMPARE = [("QA4_R00", "QA4_T00")]
COMPARE_STEPS = ["08"]
```

조합(02)이 낡았으면 `pair_compose_stale` 로 거부된다. 낡았는지 확신이 없으면 `["02", "08"]` 을 쓴다. 조합이 신선하면 `skip fresh compose` 로 건너뛴다. 08 은 ledger, maps, report 세 단계를 모두 다시 만든다. 중간부터 이어 하는 방법은 없다.

## 8. 값 하나씩 더 설명

### `PRODUCTS_IMPORT` 와 `PRODUCTS_IMPORT_UPDATE`

- 실행기는 계획을 세우기 전에 항목을 차례로 `products-import` 로 처리한다. 항목마다 `added`/`updated`/`unchanged`/`kept existing` 한 줄과 경고를 로그에 찍는다.
- **이미 등록된 제품은 값이 달라도 건너뛴다.** 다른 칸마다 경고 `products_import_kept_existing` 한 줄이 나온다. 다르게 둔 값은 `data/products/_import/kept_existing.json` 에 기록된다.
- 하나라도 실패하면 import 의 오류 코드 그대로 종료 2로 멈추고 job 은 하나도 돌지 않는다. 첫 항목이 실패하면 `products.yaml` 은 그대로다. 둘째 이후가 실패하면 앞 항목은 이미 반영됐고(다음 실행에서 건너뜀) 실패한 항목만 반영되지 않는다.
- 공통 값(`common`)이 입력과 다르면 기존 값을 유지하고 경고만 한다. 덮어쓰려면 `PRODUCTS_IMPORT_UPDATE = True` 다. 공통 값은 `True` 로만 바뀐다. 모든 제품이 영향받는다.
- `DRY_RUN = True` 면 import 는 아무것도 쓰지 않는다. 메모리에서 차례로 쌓아 미리 보여 준다. `products.yaml` 이 아직 없어도 된다.
- 새 제품을 넣은 뒤 그룹 호환 검사에 실패하면 `group_incompatible` 로 멈추고 `products.yaml` 은 그대로다.

### `LOCK_BREAK`

[04 제품 모드 따라하기](04_제품_모드_따라하기.md) 의 "남은 잠금 풀기" 를 따른다.

### `RECORD_MAPS` 와 `MAPS_SRC_MAX_BYTES`

- 02 가 side 와 함께 08 지도용 원자료를 녹화한다. 녹화가 있으면 08 이 hotspot 을 다시 읽지 않는다(재생).
- 녹화 크기가 상한을 넘으면 녹화만 중단하고 상태가 `failed`(이유 `cap_exceeded`)가 된다. side 는 정상이고 08 은 직접 계산한다. 다른 이유: `disk_full`, `write_error`, `finalize_failed`.
- `RECORD_MAPS` 를 `False` 에서 `True` 로 처음 켜면 다음 02 가 `maps_src_missing` 으로 모든 제품의 side 를 다시 만들며 녹화한다. 켜기 전에 `DRY_RUN = True` 로 `낡음 [maps_src_missing]` 제품을 본다.

### `FORCE_ASSETS`

신선한 자산을 일부러 다시 만들 때만 쓴다. 마스크 변조가 의심될 때도 쓴다(마스크는 크기와 수정 시각으로만 확인한다).
