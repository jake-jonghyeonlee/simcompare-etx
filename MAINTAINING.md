# 이 저장소를 갱신하는 방법

이 저장소는 [particle-sim-compare](https://github.com/jake-jonghyeonlee/particle-sim-compare) 의 **산출물**이다. 여기서 실행기를 직접 고치지 않는다. `bundles/etx/simcompare_job_etx.py` 의 payload 는 자동 생성 코드다.

## 갱신 순서

1. 원본 저장소에서 원하는 commit 을 받는다. 브랜치와 commit 을 적어 둔다.
2. 원본 저장소에서 번들을 다시 만든다. 원본 `docs/usage.md` 가 적은 빌더 명령은 다음과 같다.
   ```text
   uv run python scripts/build_etx_stage_runners.py --overwrite
   ```
   이 명령이 통합 실행기와 단계별 실행기를 만든다. 단일 파일 번들 빌더는 `scripts/build_single_file.py` 다(`--out`, `--overwrite` 옵션은 원본 문서 참고).
3. 만든 `bundles/etx/simcompare_job_etx.py` 를 **같은 경로**로 이 저장소에 복사한다. 이 저장소는 단계별 실행기를 넣지 않는다.
4. `configs/etx/templates/*.yaml` 이 바뀌었으면 같은 경로로 복사한다. 복사한 뒤 입력 경로 칸(`hotspot_root`, `interlayer_distance_path`)과 경로를 말하는 주석(머리 주석, `real.yaml` 폴더 구조·`product_id` 주석, `compare2.yaml` `hotspot_root` 주석)을 권장 입력 트리로 다시 바꾼다(`SOURCE.md` 의 표). 마지막에 `grep -n "data/input" configs/etx/templates/*.yaml` 로 옛 경로가 남지 않았는지 본다.
5. `SOURCE.md` 를 갱신한다.
   - 원본 브랜치와 commit
   - 실행기 payload sha256. 실행기 파일 맨 위 docstring 의 "소스 해시" 와 `PAYLOAD_SHA256` 값이다.
6. 설명서를 확인한다. EDIT 블록의 이름이 바뀌었으면 [docs/03_EDIT_설정.md](docs/03_EDIT_설정.md) 의 표를 맞춘다. 원본 `docs/product_assets.md`, `docs/usage.md` 의 오류 코드가 바뀌었으면 [docs/07_오류와_대처.md](docs/07_오류와_대처.md) 도 맞춘다.
7. 커밋한다.

## 점검

- EDIT 블록의 이름 개수가 `docs/03_EDIT_설정.md` 와 같은지 본다(현재 37 개).
- 문서 사이 상대 링크가 실제 파일을 가리키는지 본다.
- 이 설명서는 단계 01·02·08 만 다룬다. 범위를 넓히면 문서도 함께 넓힌다.

## 하지 않는 일

- 이 저장소에서 `bundles/` 의 실행기를 직접 고치지 않는다. 고칠 것이 있으면 원본 저장소에서 고치고 다시 만든다.
- 작업 폴더 산출물(`data/`, `runs/`, `*.log`, `.simcompare_*`, `gen.*.yaml`)을 커밋하지 않는다. `.gitignore` 가 막는다.
