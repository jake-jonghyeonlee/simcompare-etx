# 05. pair 모드

`MODE = "pair"`(기본값)는 옛 방식이다. 설정 파일 `real.yaml`, `compare2.yaml` 로 **두 제품 한 쌍**을 비교한다.
이 문서는 단계 **01·02·08** 만 다룬다. 선택 단계 03~07 과 그 EDIT 값은 이 저장소 범위 밖이다. 원본 저장소의 `docs/usage.md` 를 본다.
제품 모드를 권한다([01 시작하기](01_시작하기.md)). pair 모드는 쌍 하나를 옛 방식과 똑같은 모양으로 재현해야 할 때 쓴다.

## 1. 단계

`STEPS` 에는 `["01", "02", "08"]` 또는 그 부분집합을 적는다. 순서는 적은 순서가 아니라 항상 01 → 02 → 08 이다.

| 단계 | 명령 | 하는 일 | 입력 | 출력 |
|---|---|---|---|---|
| 01 | `import-hotspots` | 두 제품 hotspot 을 각각 import 한다. `--expected-cases-from-roots` 로 다른 제품 root 를 함께 주어, 기대 case 를 두 제품 case 이름의 합집합으로 만든다 | `compare2.yaml` 의 `hotspot_root` | `real.yaml` 양쪽 `data_dir` (`data/imported/reference`, `target`) |
| 02 | `compare2` | line/pixel 면적, λ, CAA, VI 와 reference → target 변화를 계산한다 | 01 출력, 설정 파일, 입력 | `compare2.yaml` 의 `output_dir` (`data/compare2`) |
| 08 | `ledger` → `ledger-maps` → `ledger-report` | 쌍·전극 장부, 지도 자료, 보고서 한 장을 만든다 | 02 출력(`compare2.json`) | `data/ledger`, `data/ledger_maps`, `data/ledger_report` |

- 01: `pairs.csv` 는 복사하지 않는다. 두 제품이 같은 `data/input/pairs.csv` 를 `pair_table_path` 로 읽는다.
- 02: `real.yaml` 의 `condition_assignment` 값(`max_operation_bytes` 포함)은 02 전에 정한다. glass 면적 값이 비어 있으면 vi 는 "대기" 이고 종료 코드 3 이다.
- 08: `ledger-maps` 는 hotspot 을 다시 읽으므로 02 와 비슷한 시간이 걸린다. 무거우면 `LEDGER_MAPS = False` 로 한다. 이때 `ledger` → `ledger-report` 두 작업만 돌고 변경 위치·지도·카드가 없다. 02 가 `STEPS` 에 없으면 02 출력 폴더의 `compare2.json` 이 있어야 한다. 없으면 `etx_compare2_output_missing`.
- 08 의 07 링크(선택 단계 07 출력)는 07 의 `report.html` 이 있을 때만 그려진다. 01·02·08 만 쓰면 해당 없다.

## 2. EDIT 값 (01·02·08 에서 쓰는 것)

```python
BASE_DIR = None                   # 작업 폴더(절대 경로). None = 이 파일이 있는 폴더
STEPS = ["01", "02", "08"]
RUN_TAG = None                    # 옛 출력 보관 폴더 data/_runs/<RUN_TAG>. None = 시각
DRY_RUN = True                    # 처음에는 True
MODE = "pair"
REAL_CONFIG = "real.yaml"
COMPARE2_CONFIG = "compare2.yaml"
INCLUDE_CNO = True                # 01: CNO case 도 읽기
LEDGER_MAPS = True                # False = 지도 없이 ledger·보고서만(빠름)
```

나머지 이름의 뜻은 [03 EDIT 설정](03_EDIT_설정.md). 03~07 전용 값은 고치지 않는다.

## 3. 따라하기

1. 작업 폴더에 `simcompare_job_etx.py`, `real.yaml`, `compare2.yaml` 을 둔다. 입력은 [02 입력 준비](02_입력_준비.md) 대로 둔다.
2. EDIT 를 위 값으로 고친다. `DRY_RUN = True`.
3. 실행한다. 로그의 `flow: ... job(s):` 아래 `job [01] ...`, `job [02] ...`, `job [08] ledger ...` 줄과 `move <원래> -> <보관>` 줄을 확인한다.
4. `DRY_RUN = False` 로 바꿔 다시 실행한다.
5. 로그 끝의 `요약` 줄에서 단계별 종료 코드를 본다.
6. 보고서는 `data/ledger_report/ledger_report.html` 이다. [06 결과 읽기](06_결과_읽기.md).

## 4. 다시 실행하기

고른 단계의 출력 폴더가 이미 있으면 실행기가 실행 전에 `data/_runs/<RUN_TAG>/` 아래로 옮긴다. `RUN_TAG` 가 `None` 이면 UTC 시각 `YYYYMMDD-HHMMSS` 다. 지우거나 복사하지 않고 같은 파일 시스템 안에서 이름만 바꾼다. 옮긴 폴더는 쓸모가 없어지면 사용자가 직접 지운다.

옮기는 폴더(01·02·08 범위): 01 = `real.yaml` 양쪽 `data_dir`, 02 = `compare2.yaml` 의 `output_dir`, 08 = `data/ledger`, `data/ledger_maps`(`LEDGER_MAPS = True` 일 때), `data/ledger_report`.
보관 위치가 이미 있으면(같은 `RUN_TAG` 를 다시 썼을 때) 아무것도 옮기지 않고 종료 코드 2 로 멈춘다(`etx_archive_target_exists`). `real.yaml` 은 고치지 않는다.

| 하고 싶은 일 | `STEPS` |
|---|---|
| 처음부터 | `["01", "02", "08"]` |
| 보고서만 다시 | `["08"]` (02 출력의 `compare2.json` 이 있어야 한다. 없으면 `etx_compare2_output_missing`) |
| 02 부터 다시 | `["02", "08"]` |
| `max_operation_bytes`, `thk_info` 파일, `pairs.csv` 를 고친 뒤 | 02 부터. 입력 해시가 바뀐다 |
| `compare2.yaml` 을 고친 뒤 | 02 부터 |
| `INCLUDE_CNO` 를 바꾼 뒤 | 01 부터 |

- `ledger-report` 만 실패해도 `STEPS = ["08"]` 로 세 작업을 다시 돈다. 이전 08 폴더는 `data/_runs/<RUN_TAG>/` 로 옮겨진다.
- `ledger`·`ledger-maps` 가 종료 코드 3(부분 결과)이면 실행기는 계속한다. `ledger-report` 가 맨 위에 "부분 결과"·"지도 부분 결과" 띠를 보인다. 둘 중 하나가 종료 코드 2 면 실행기가 멈추고 `ledger-report` 는 실행하지 않는다.
- 새 번들로 처음 08 을 돌릴 때는 `STEPS = ["02", "08"]` 을 돈다. 02 가 08 의 입력(면적 기준·층 순서)을 새로 낸다.
- 쌍 제외 규칙이 바뀐 번들(미등록 쌍·같은 이름 쌍 자동 제외)로 처음 돌릴 때는 `STEPS = ["02", "08"]` 을 돈다. 옛 `compare2.json` 으로 08 만 돌리면 `compare2_stale_pair_exclusion_rule` 로 거부된다([07](07_오류와_대처.md)).
- 제외가 0 건이어도 `compare2.json` 에 규칙 키가 생겨 08 의 compare2 sha 표시가 바뀐다. 화면 내용은 같다.
- 제외된 쌍 이름은 02 로그와 08 "계산에서 제외한 전극 쌍" 표에서 확인한다([02](02_입력_준비.md) 의 "전극 쌍 제외 규칙").

## 5. 출력 폴더 (01·02·08 범위)

```text
BASE_DIR/
  simcompare_job_etx.py          실행기
  real.yaml, compare2.yaml       설정
  data/input/                    입력
  data/imported/reference|target 01 출력
  data/compare2                  02 출력
  data/ledger                    08 장부 (ledger.json, ledger_pairs.csv, ledger_electrodes.csv)
  data/ledger_maps               08 지도 자료 (ledger_maps.json 과 지도 PNG)
  data/ledger_report             08 보고서 (ledger_report.html)
  data/_runs/<RUN_TAG>/          다시 실행할 때 옮겨 둔 이전 출력
  runs/simcompare_job_etx.log    로그
```

## 6. 제품 모드와 함께 쓰기

- `MODE = "pair"` 로 돌리면 옛 흐름이 그대로 돈다.
- 두 방식의 폴더는 겹치지 않는다. 제품 모드: `data/products`, `data/compare`, `data/_runs`, `gen.*.yaml`. pair 모드: `data/imported`, `data/compare2`, `data/ledger`, `data/ledger_maps`, `data/ledger_report` 등.
- 옛 `data/imported` 는 제품 자산으로 쓰지 않는다. 제품 모드는 01 을 새로 돌린다.
- pair 모드는 실행 잠금을 쓰지 않는다.
