# 3주차: 서명된 기록으로 롤백하기

[← README](../README.md)

- [3주차: Rolling 롤백](#3주차-rolling-롤백)
  - [왜 "서명된" 기록인가](#왜-서명된-기록인가)
  - [배포 기록 (`tools/ledger.py`)](#배포-기록-toolsledgerpy)
  - [시나리오와 결과 (실서버, 2026-10-18)](#시나리오와-결과-실서버-2026-10-18)
  - [12시간 뒤에 남는 것과 사라지는 것](#12시간-뒤에-남는-것과-사라지는-것)
  - [추가로 고친 것 (2주차 한계)](#추가로-고친-것-2주차-한계)
- [남은 한계 (3주차)](#남은-한계-3주차)

## 3주차: Rolling 롤백

> 과제 가정: 서비스를 완전히 배포하고 약 12시간 뒤 치명적인 에러가 발생해 **이전 버전으로 완전히 롤백**해야 한다.
> 배포 정보는 Jenkins Archive Artifacts, 파일 등에 저장할 수 있다.

### 왜 "서명된" 기록인가

롤백은 결국 **"직전 정상 버전이 무엇이었나"라는 기록을 믿고 실행**된다.
그 기록이 서버(LB)에만 평문으로 있으면, 서버 root 권한을 가진 사람이 기록을 바꿔 두는 것만으로
장애가 나서 급하게 롤백하는 순간 **원하는 이미지를 3대 전체에 배포하게 만들 수 있다.** 롤백이 공격 경로가 된다.

그래서 이번 주는 롤백을 이렇게 설계했다.

| 원칙 | 구현 |
|---|---|
| 롤백 대상은 사람이 입력하지 않는다 | 서명이 검증된 기록에서 "격리되지 않은 직전 배포"를 자동 선택 (`tools/ledger.py rollback-target`) |
| 기록이 한 줄이라도 틀리면 롤백하지 않는다 | 각 줄 HMAC-SHA256 서명 + 앞 줄 서명을 포함한 해시 체인 |
| 서버를 장악해도 서명은 위조할 수 없다 | 키는 Jenkins Credential(`minjun-ledger-hmac`, Secret text)에만. `ledger.py`가 환경변수로만 읽고 ansible 프로세스에는 넘기지 않음 |
| 롤백은 다시 빌드하지 않는다 | 다시 빌드하면 BuildKit attestation 때문에 다른 이미지가 된다(2주차 확인). 서버에 남아 있는 이전 이미지를 로드 없이 쓰고, ID가 **서명된 기록의 ID와 같아야** 실행 |
| 롤백도 무중단 | 2주차 `rolling.yml` 그대로 — 한 대씩 drain → 교체 → undrain |
| 누가 왜 롤백했는지 남긴다 | `input` 승인 게이트 (`submitter: minjun`, 사유는 choice) → 기록·감사 로그에 approver, reason |
| 교체 전에 증거를 남긴다 | 불량 컨테이너를 지우기 전에 `docker inspect`, 이미지 정보, 최근 로그 300줄 + `SHA256SUMS` → Archive Artifacts |
| 같은 실수를 반복하지 않는다 | 롤백된 태그를 기록에 `QUARANTINE`으로 올림 → 같은 태그 배포는 빌드 시작 전에 거부 |

### 배포 기록 (`tools/ledger.py`)

LB `/var/lib/minjun/ledger.jsonl` (원본) + 매 빌드 Jenkins Archive Artifacts (`ledger.jsonl`, `ledger-head.txt`) 두 곳.

```
#1 DEPLOY     v7-516c930  build=15
#2 DEPLOY     v8-fd47ebb  build=16
#3 ROLLBACK   v7-516c930  build=17 from=v8-fd47ebb approver=minjun reason=functional-failure
#4 QUARANTINE v8-fd47ebb  build=17 approver=minjun reason=functional-failure
#5 DEPLOY     v9-6b885ec  build=20
```

각 줄에는 태그, 서버별 이미지 ID, 빌드 번호, 커밋, 시각, `prev_mac`, `mac`이 들어 있다.

| 변조 | 검출 |
|---|---|
| 한 줄의 내용 변경 | 그 줄의 `mac` 불일치 |
| 중간 줄 삭제·순서 변경 | 다음 줄의 `prev_mac` 불일치 |
| 키 없이 새 줄 추가 | `mac` 불일치 |
| 뒤쪽 줄을 통째로 잘라냄 | **체인만으로는 못 잡는다** → Jenkins에 남은 빌드별 `ledger-head.txt`(seq, mac)와 대조 |

### 시나리오와 결과 (실서버, 2026-10-18)

| # | 빌드 | 한 일 | 결과 |
|---|---|---|---|
| 1 | #15 | v7 정상 배포 | `LEDGER_APPEND #1`, 3대 같은 ID `sha256:91bde9ff…` |
| 2 | #16 | **v8 배포** — `/`만 500, `/health`·`/version`은 정상 | 헬스체크·Verify 통과, **`Finished: SUCCESS`**. 실제 서비스는 `{"error": "order service crashed"}` 500 |
| 3 | #17 | **`ACTION=rollback`** + 측정 | 아래 표 |
| 4 | #18 | 격리된 v8 재배포 시도 | `QUARANTINED: v8-fd47ebb was quarantined at ledger #4` → Build 전에 FAILURE, 서버 v7 유지 |
| 5 | #19 | LB 기록 변조(#2를 `v6-8b99f2a`로) → rollback | `LEDGER_REJECTED: line 2 (seq 2, DEPLOY v6-8b99f2a): signature mismatch` → 롤백 대상 계산 전에 FAILURE |
| 6 | #20 | 기록 복구 + v9(수정본) 배포 | `LEDGER_OK entries=4` → `#5 DEPLOY v9-6b885ec`, `/` 200 |

2번이 "12시간 뒤에 발견되는 장애"의 재현이다. 파이프라인 기준으로는 완벽한 배포였다.

**롤백(#17) 상세**

| 단계 | 로그 |
|---|---|
| 대상 결정 | `ROLLBACK_TARGET v7-516c930 (ledger #1) ← current v8-fd47ebb` |
| 재빌드 | Build · Test · Package **skipped** |
| 승인 | `Approved by cynkai`, `reason=functional-failure` |
| 증거 | 3대 모두 교체 전 수집 (`EVIDENCE_COLLECTED`, 서버별 4개 파일 Artifacts에 보관) |
| 무결성 | `integrity ok (no load, matches signed ledger)` × 3 — 빌드 #15 때 기록한 ID 그대로 |
| 기록 | `#3 ROLLBACK`, `#4 QUARANTINE v8-fd47ebb` |
| 소요 | 롤링 약 67초, reload 6번 |

Mac에서 0.2초 간격 측정 두 개를 동시에 돌렸다 (`results/1018-203648-rb-version.csv`, `results/1018-203652-rb-service.csv`).

| 측정 | 요청 | 실패 | 의미 |
|---|---|---|---|
| `/version` (가용성) | 2212 | **0** | 롤백 중 서비스가 끊긴 적 없음 |
| `/` (실제 기능) | 2185 | 628 (전부 HTTP 500) | 롤백 전 100% 실패 → 한 대씩 복구되며 0 |

- `/` 실패는 마지막 v8 서버(app3)가 **v7로 돌아온 시점(159s)이 아니라 drain된 시점(~145s)에 끝났다.** 롤링 롤백에서는 drain이 곧 장애 차단이고, 교체는 그 뒤의 일이다
- `/version` 기준 v8과 v7이 섞여 응답한 구간 **28.4초**. 그동안 고장 난 버전도 일부 요청을 받는다 → 롤링 롤백의 대가 (아래 한계)
- `/` 타임라인 앞부분의 `·`는 트래픽이 없던 게 아니라, 500 응답은 본문을 읽지 않아 서버 이름이 비어서다. `fail` 줄의 `X`가 실제 요청

### 12시간 뒤에 남는 것과 사라지는 것

| 저장 위치 | 무엇 | 12시간 뒤 | 롤백에서 쓰임 |
|---|---|---|---|
| Agent workspace | 이미지 아카이브(`build/minjun-app.tar.gz`) | **없음** (매 빌드 `post`에서 삭제) | 안 씀. 그래서 서버의 이미지를 쓴다 |
| Agent docker | 빌드한 이미지 | **없음** (빌드 후 삭제) | 다시 빌드해도 ID가 달라 무의미 |
| App 서버 docker | 이전 버전 이미지 | 남음 (지우지 않음) | **롤백에 실제로 쓰는 이미지** |
| App 서버 `/opt/minjun/image-ids/<tag>` | 이 파이프라인이 로드한 ID | 남음 | 2주차 게이트 기준. 서버 쪽이라 신뢰 기준으로는 부족 |
| LB `/var/lib/minjun/ledger.jsonl` | 서명된 배포 기록 원본 | 남음 | **롤백 대상과 기대 ID의 출처** |
| Jenkins Archive Artifacts | 기록 사본, head, 롤백 대상, `rolling.log`, 증거 | 남음 (최근 20개 빌드) | 원본 대조·복구, 사후 분석 |
| 불량 컨테이너의 로그·설정 | | 교체하는 순간 **사라짐** | 그래서 교체 직전에 증거로 보관 |

### 추가로 고친 것 (2주차 한계)

- **같은 태그 재빌드 시 컨테이너 재생성**: 교체 대상이 아닌 서버(`update=False`)는 이제 아카이브를 로드하지 않고 무결성만 확인한다 (`app_skip_load`). 롤백 경로와 같은 "로드 없음" 모드를 공유한다. *로컬 시뮬레이션에서만 확인 — 이번 주 실서버 빌드에는 같은 태그 재배포가 없었다*

## 남은 한계 (3주차)

- **장애 감지는 사람 몫이다.** 헬스체크가 실제 기능을 보지 않아서 v8은 배포에 성공했다. 롤백은 누군가 장애를 발견하고 `ACTION=rollback`을 눌러야 시작된다. 실제 경로(`/`)를 확인하는 smoke test나 에러율 모니터링이 있어야 "12시간"이 줄어든다
- **롤링 롤백은 느리게 끊는다.** 측정상 v8·v7이 28.4초 동안 섞여 응답했다. 장애가 치명적이면 모든 서버를 한 번에 빼거나(Blue-Green 전환) 문제 서버부터 먼저 drain하는 편이 낫다
- **격리 거부가 감사 로그에 안 남는다.** 빌드 #18의 `QUARANTINED` 거부는 Jenkins 빌드 기록(FAILURE)에만 있고 LB의 `minjun-deploy.jsonl`에는 없다
- **기록 끝부분 잘라내기(truncation)는 체인만으로 못 잡는다.** Jenkins Artifacts의 `ledger-head.txt`와 대조해야 하는데, 이 대조는 자동화하지 않았다
- **변조 복구는 시연용이다.** `restore-ledger`는 LB의 `.pre-tamper` 백업을 쓴다. 실제라면 LB의 백업도 믿을 수 없으니 Jenkins Artifacts에 남은 마지막 정상 사본으로 복구하고, 그 사본의 head가 빌드 기록과 일치하는지 확인해야 한다
- **Artifacts 보존은 최근 20개 빌드**(`buildDiscarder`). 빌드가 많은 환경에서는 기록 사본을 별도 저장소로 옮겨야 한다
- **서명 키 하나에 모든 신뢰가 걸려 있다.** `Job/Configure` 권한이 있으면 Jenkinsfile을 바꿔 키를 쓸 수 있다(2주차 스터디에서 확인한 "Job 권한 = Credential 접근"). 키 교체 절차도 없다
- **이전 이미지가 서버에서 지워지면 롤백 불가.** 지금은 지우지 않지만, 디스크 정리 정책이 생기면 "직전 정상 버전"만큼은 남기는 규칙이 필요하다
