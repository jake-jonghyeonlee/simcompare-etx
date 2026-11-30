# simcompare-etx

입자 시뮬레이터의 hotspot 결과로 두 제품을 비교하고 HTML 보고서를 만드는 **ETX 용 실행기 모음**이다.
실행기는 Python 파일 하나다. 패키지를 설치하지 않는다. 파일 맨 위의 EDIT 블록만 고쳐서 돌린다.
이 설명서는 세 단계만 다룬다: **01**(hotspot import), **02**(`compare2`), **08**(장부·지도·보고서). 그 밖의 단계(03~07)와 단계별 실행기는 이 저장소 범위 밖이다. 원본 저장소의 `docs/usage.md` 를 본다.

이 저장소는 [particle-sim-compare](https://github.com/jake-jonghyeonlee/particle-sim-compare) 의 산출물이다. 여기서 실행기를 직접 고치지 않는다. 출처와 버전은 [SOURCE.md](SOURCE.md) 에 있다.

## 무엇이 필요한가

- ETX 서버(Linux)와 Python 3.8 이상(원본 `docs/usage.md` 기준).
- Python 패키지 `numpy` 와 `Pillow`. DL1 환경에 이미 있다. 그 밖의 설치는 필요 없다.
- 입력 자료: hotspot 결과, DL1 PNG, 층간 거리표, 전극 쌍 표, 밀도 CSV. 모양은 [02 입력 준비](docs/02_입력_준비.md) 에 있다.

## 폴더 지도

| 경로 | 내용 |
|---|---|
| `bundles/etx/simcompare_job_etx.py` | **통합 실행기.** 이 파일을 가장 많이 쓴다. pair 모드와 제품 모드를 모두 돈다 |
| `configs/etx/templates/real.yaml` | 수치 설정 템플릿(pair 모드, import 입력) |
| `configs/etx/templates/compare2.yaml` | 비교 설정 템플릿(pair 모드, import 입력) |
| `configs/etx/templates/products.yaml` | 제품 등록 템플릿(제품 모드) |
| `docs/` | 사용 설명서 8 편 |
| `MAINTAINING.md` | 이 저장소를 갱신하는 사람을 위한 안내 |
| `SOURCE.md` | 원본 저장소·commit·payload sha256 |

## 처음 한 번 따라 하기

가장 짧은 길이다. 제품 모드로 **제품 두 개를 비교**한다. 예시 이름 `QA4_R00`(기준)·`QA4_T00`(대상)을 쓴다. 자기 제품 이름으로 바꾼다.

1. 이 저장소를 내려받는다(`git clone` 또는 GitHub 의 ZIP). ETX 로 옮기는 방법은 사용하는 환경을 따른다.
2. ETX 에 **작업 폴더**를 만든다. 이 폴더가 `BASE_DIR` 이다. 아래에서는 `~/sc_work` 라고 부른다(예시 이름).
3. 아래 세 파일을 작업 폴더로 복사한다.
   - `bundles/etx/simcompare_job_etx.py` → `~/sc_work/simcompare_job_etx.py`
   - `configs/etx/templates/real.yaml` → `~/sc_work/real.yaml`
   - `configs/etx/templates/compare2.yaml` → `~/sc_work/compare2.yaml`
4. 입력 자료를 `~/sc_work/data/input/` 아래에 권장 입력 트리대로 둔다. 템플릿이 이 경로를 쓴다.
   ```text
   data/input/hotspots/QA4_R00/         기준 제품 hotspot 폴더
   data/input/hotspots/QA4_T00/         대상 제품 hotspot 폴더
   data/input/thk/thk_info-QA4_R00.txt  기준 제품 층간 거리표
   data/input/thk/thk_info-QA4_T00.txt  대상 제품 층간 거리표
   data/input/pairs.csv                 전극 쌍 표(모든 제품 공통)
   data/input/density/              밀도 CSV. 예시 mobile_line.csv, mobile_pixel.csv (템플릿 model_group = mobile 기준)
   data/input/dl1/QA4_R00/          기준 제품 DL1 PNG
   data/input/dl1/QA4_T00/          대상 제품 DL1 PNG
   ```
5. `real.yaml` 에서 `[모델]` 표시가 붙은 줄만 고친다: `product_id`, `source_id`, `interlayer_distance_path`. `product_id` 는 제품마다 두 곳(절 바로 아래, `condition_assignment` 안)이며 둘 다 바꾼다. 기준 제품은 `reference` 절, 대상 제품은 `target` 절이다. 자세한 칸은 [02 입력 준비](docs/02_입력_준비.md).
6. `compare2.yaml` 에서 `[모델]` 표시가 붙은 줄만 고친다: `model_group`, `resolution`, `hotspot_root`, `dl1_model`. 제품군 이름은 밀도 파일 이름(`<제품군>_line.csv`)과 맞아야 한다.
7. `simcompare_job_etx.py` 맨 위 EDIT 블록을 아래 값으로 고친다. 다른 이름은 건드리지 않는다.
   ```python
   BASE_DIR = "/절대/경로/sc_work"      # 작업 폴더의 절대 경로. None 이면 이 파일이 있는 폴더
   MODE = "products"
   DRY_RUN = True                       # 처음에는 계획만 본다
   PRODUCTS_IMPORT = [("real.yaml", "compare2.yaml", "QA4")]   # (real, compare2, 그룹 이름). "QA4" 는 예시 그룹
   ASSET_STEPS = ["01", "02"]
   COMPARE = []                         # 자산만 먼저 만든다
   ```
8. 첫 DRY_RUN 을 돌린다. 작업 폴더에서 다음 명령을 쓴다.
   ```text
   python simcompare_job_etx.py
   ```
   원천에 ETX 전용 실행 명령은 없다. 서버의 Python(3.8 이상, numpy·Pillow 가 있는 것)으로 이 파일을 그대로 실행한다. 호출 이름(`python` 또는 `python3`)은 서버 환경을 따른다. wrapper 가 파일만 실행하는 경우는 [01 시작하기](docs/01_시작하기.md) 의 5절을 본다. 로그의 마지막 줄이 `DRY_RUN = True: nothing was run or moved` 이면 성공이다. `오류:` 줄이 나오면 [07 오류와 대처](docs/07_오류와_대처.md) 를 본다.
9. DRY_RUN 이 깨끗하면 `DRY_RUN = False` 로 바꿔 다시 돌린다. 제품 두 개의 자산(01·02)이 만들어진다. 시간이 걸린다.
10. 자산이 끝나면 `data/products/products_sheet.html` 을 열어 제품마다 자산 상태가 `정상` 인지 확인한다.
11. 비교를 돌린다. EDIT 를 이렇게 바꾸고 다시 실행한다.
    ```python
    PRODUCTS_IMPORT = []                 # import 는 이미 끝났다
    ASSET_STEPS = []
    COMPARE = [("QA4_R00", "QA4_T00")]   # (기준, 대상)
    COMPARE_STEPS = ["02", "08"]
    ```
12. 보고서는 `data/compare/QA4_R00__QA4_T00/ledger_report/` 폴더 안의 `ledger_report.html` 이다. 읽는 법은 [06 결과 읽기](docs/06_결과_읽기.md).

> 처음 한 번은 [04 제품 모드 따라하기](docs/04_제품_모드_따라하기.md) 의 "처음 한 번 확인 목록" 도 함께 본다.

## 어느 문서를 언제 읽는가

| 문서 | 언제 읽는가 |
|---|---|
| [01 시작하기](docs/01_시작하기.md) | 용어와 두 모드의 차이가 궁금할 때. 처음 읽는다 |
| [02 입력 준비](docs/02_입력_준비.md) | 입력 폴더와 설정 파일 칸을 채울 때 |
| [03 EDIT 설정](docs/03_EDIT_설정.md) | 실행기 맨 위 값의 뜻을 찾을 때 |
| [04 제품 모드 따라하기](docs/04_제품_모드_따라하기.md) | 첫 실행, 제품 추가, 재실행, 잠금 풀기를 할 때 |
| [05 pair 모드](docs/05_pair_모드.md) | 옛 방식(`MODE = "pair"`)으로 돌릴 때 |
| [06 결과 읽기](docs/06_결과_읽기.md) | 결과 폴더와 보고서를 열 때 |
| [07 오류와 대처](docs/07_오류와_대처.md) | 오류 코드가 나왔을 때 |
| [08 자주 묻는 질문](docs/08_자주_묻는_질문.md) | 짧은 답이 필요할 때 |

## 출처와 버전

실행기는 원본 저장소의 `feat/template-export` 브랜치 commit `721d1ba12780d82a62400a8372aa8964c81657d1` 에서 만들었다. 실행기 payload sha256 은 `b789442c37dbb74035531b870a79a55d431493a96ec1e578f33486487c618cff` 이다. 자세한 표는 [SOURCE.md](SOURCE.md).

이 저장소는 ETX(Linux) 전용이다. 로컬 PC(Windows·macOS) 실행기는 원본 저장소의 `bundles/local/` 에 있다.
