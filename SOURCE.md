# 출처

이 저장소의 실행기와 템플릿은 [particle-sim-compare](https://github.com/jake-jonghyeonlee/particle-sim-compare) 에서 만든 산출물이다. 실행기는 여기서 직접 고치지 않는다.

| 항목 | 값 |
|---|---|
| 원본 저장소 | `jake-jonghyeonlee/particle-sim-compare` |
| 원본 브랜치 | `feat/template-export` |
| 원본 commit | `721d1ba12780d82a62400a8372aa8964c81657d1` |
| 실행기 payload sha256 | `b789442c37dbb74035531b870a79a55d431493a96ec1e578f33486487c618cff` |

| 이 저장소 경로 | 원본 경로 |
|---|---|
| `bundles/etx/simcompare_job_etx.py` | 같은 경로 (`scripts/build_single_file.py`, `scripts/build_etx_stage_runners.py` 로 생성) |
| `configs/etx/templates/*.yaml` | 같은 경로. **입력 경로만 다르다**(아래) |

템플릿 세 개는 입력 경로를 권장 입력 트리로 바꿨다(2026-11-29). 그 밖의 칸은 원본과 같다.

| 칸 | 원본 템플릿 | 이 저장소 템플릿 |
|---|---|---|
| `hotspot_root` (`compare2.yaml`, `products.yaml`) | `data/input/<P>` | `data/input/hotspots/<P>` |
| `interlayer_distance_path` (`real.yaml`, `products.yaml`) | `data/input/thk_info-<P>.txt` | `data/input/thk/thk_info-<P>.txt` |
| 머리 주석 한 줄 | "이 템플릿의 경로는 예시다" | "이 템플릿은 권장 입력 트리를 쓴다" |
| 경로를 말하는 주석 | 옛 경로 | 새 경로: `real.yaml` 폴더 구조 주석, `real.yaml` `product_id` 줄 끝 주석, `compare2.yaml` `hotspot_root` 줄 끝 주석 |

원본에서 템플릿을 다시 복사할 때는 위 칸과 주석을 모두 다시 바꾼다(`MAINTAINING.md`). 바꾼 뒤 `grep -n "data/input" configs/etx/templates/*.yaml` 로 옛 경로(`data/input/<P>`, `data/input/thk_info-`)가 남지 않았는지 본다.

단계별 실행기(`bundles/etx/simcompare_job_models_0*.py`, `bundles/etx/dv/`)는 넣지 않았다. 원본 저장소에 있다.
