# 2주차: 무중단 배포와 보안 변형

[← README](../README.md)

- [2주차: Rolling 배포](#2주차-rolling-배포)
  - [흐름 (`ansible/rolling.yml`)](#흐름-ansiblerollingyml)
  - [Handler](#handler)
  - [무중단 측정 (A vs C)](#무중단-측정-a-vs-c)
- [2주차 보안 변형](#2주차-보안-변형)
  - [A. 이미지 무결성 게이트 (`roles/app/tasks/main.yml`)](#a-이미지-무결성-게이트-rolesapptasksmainyml)
  - [B. 배포 감사 로그 (`ansible/tasks/audit.yml`)](#b-배포-감사-로그-ansibletasksaudityml)
- [2주차 한계 → 3주차에서](#2주차-한계--3주차에서)

## 2주차: Rolling 배포

### 흐름 (`ansible/rolling.yml`)

```
[0] 사전 확인 (lb1)
    서비스 중인 서버가 아프면 시작하지 않음 (한 대 더 빼면 1대만 남는다)
    이전 배포에서 fail-safe로 빠진(down) 서버는 허용 — 아픈 서버면 가장 먼저 교체

[1~3] serial: 1, max_fail_percentage: 0          app1 → app2 → app3
    drain    upstream에서 이 서버만 down → handler(락 → nginx -t → reload) → flush_handlers로 즉시
    대기     3초 → Nginx 경유 6회 요청에 이 서버가 안 나오는지 확인
    교체     app Role: CI 이미지 로드 → 무결성 게이트 → 컨테이너 교체 → 서버 직접 /health, /version
    undrain  down 해제 → handler → reload
    확인     Nginx 경유로 이 서버가 새 버전으로 다시 응답하는지

    실패하면 그 서버는 down인 채로 멈추고 다음 서버로 안 넘어감. 나머지는 이전 버전으로 서비스 유지

[4] 전부 성공했을 때만 /opt/minjun/last_good_tag 갱신 (이전 값 → prev_good_tag) — 3주차 롤백용
```

같은 이미지 태그로 다시 실행하면 drain·reload를 하지 않는다.

### Handler

nginx 반영(락 → 백업 → 교체 → `nginx -t` → reload, 실패 시 원복)을 `roles/nginx/handlers/main.yml`로 옮겼다.
1주차에 handler를 못 쓴 이유("락 밖에서 돈다")는 락 처리 스크립트 자체를 handler 안에 넣어서 해결했다.

실서버에서 확인한 것:

| 확인한 것 | 결과 | 그래서 |
|---|---|---|
| notify한 태스크가 `delegate_to: lb1`이면 handler도 lb1에서 도나? | **아니다.** `fatal: [app1]` … `nginx: command not found` | handler에 `delegate_to`를 직접 적음 |
| handler는 언제 도나? | play 끝에서 한 번 | `meta: flush_handlers`로 drain/undrain 직후 즉시 실행 |
| 적용 여부를 무엇으로 판단하나? | staging 파일이 아니라 **실제 conf**와 비교 | 실패 직후 재배포에서 staging은 "안 바뀜"이었지만 실제 conf와 달라서 drain이 적용됨 (안 그랬으면 트래픽 받는 중에 교체) |
| `serial` 배치에서 태스크 이름의 `{{ inventory_hostname }}` | 첫 서버 기준으로 한 번만 해석 → app2 차례에 "app1"로 찍힘 | 이름에서 변수 제거, handler가 실제 conf에서 down 서버를 읽어 `NGINX_RELOADED down=[app2]`로 출력 |

### 무중단 측정 (A vs C)

Mac에서 0.2초 간격으로 `http://LB_IP:18006/version` 호출 → `results/*.csv`

```bash
python3 tools/measure.py --label A-drain        # 빌드 전에 켜고, 끝나면 Ctrl+C
python3 tools/analyze.py results/*A-drain.csv results/*C-nodrain.csv
```

| 방식 | 배포 | 요청 | 실패 | Nginx 재시도 | 최대 응답 | reload |
|---|---|---|---|---|---|---|
| **A drain** | v1 → v2 | 589 | **0** | 0 | 58ms | 6 |
| **C no-drain** | v2 → v3 | 487 | **0** | **4** | 95ms | 0 |

A 타임라인 (1칸 = 1초, `·` = 그 서버로 간 요청 없음):
```
app1   1111111111111111111111111111111111············22222222222222222222222…
app2   111111111111111111111111111111111111111111111111111············2222222…
app3   111111111111111111111111111111111111111111111111111111111111111111············2…
fail   (없음)
```
- 서버마다 약 13초씩 빠졌다가 새 버전으로 복귀. v1·v2가 동시에 응답한 구간 18.6초 — Rolling의 정상 동작
- **C도 실패 0.** 컨테이너가 내려간 순간의 요청은 `proxy_next_upstream error`로 다른 서버에 재시도되어 성공(`X-Upstream`에 주소 2개). 그 대신 지연이 늘고, 실패한 서버는 `fail_timeout=5s` 동안 Nginx가 스스로 뺐다(app3 6.8초 공백)
- **결론**: 짧은 GET에서는 Nginx 재시도가 drain을 대신했다. 차이는 "실패를 안 만드느냐(drain), 실패한 뒤 다시 보내느냐(no-drain)"다. 처리 중이던 긴 요청이나, Nginx가 기본으로 재시도하지 않는 POST였다면 C에서는 실패로 드러났을 것이다

## 2주차 보안 변형

### A. 이미지 무결성 게이트 (`roles/app/tasks/main.yml`)

1주차 app Role은 **"서버에 같은 태그가 있으면 로드 생략"**이었다. 누군가 배포될 태그(`minjun-app:v5-7b53b5d`)로 다른 이미지를 먼저 심어 두면 그대로 실행된다. **태그는 이름표일 뿐 내용을 보증하지 않는다.**

이제는 매번 CI 아카이브를 로드하고, 로드 **전**에 태그가 가리키던 이미지 ID를 판정한다.

| 로드 전 태그의 ID | 판정 |
|---|---|
| 없음 | 통과 (처음) |
| 이 파이프라인이 전에 로드하며 기록한 ID (`/opt/minjun/image-ids/<tag>`) | 통과 |
| 이번 CI 산출물 ID | 통과 |
| 그 외 | **TAMPER** → 감사 로그 기록, 컨테이너를 띄우지 않고 중단 |

**시연** (`DEMO_TAMPER=app2`, `demo-tamper.yml`): 정상 앱과 내용은 같고 라벨(`demo.tampered=true`)만 다른 이미지를 배포 태그로 app2에 심는다.

| 빌드 | 결과 |
|---|---|
| v5 변조 시연 | app1 정상 교체 → app2 `TAMPER … pointed to sha256:c610bd9c…` → 중단, app2 down 유지, app3 v4로 서비스 |
| 측정 | 461 요청 / **실패 0**. app2는 감지 시점부터 끝까지 트래픽 0 |
| v6 변조 → 같은 커밋 재실행 | 감지(`recorded=none`) → 다음 빌드에서 app2 `loaded by this pipeline before` → 복구, 3대 v6 |

ID는 빌드 로그와 이어진다: 정상 빌드의 `exporting manifest list sha256:47f48b05…` = 서버의 "CI 산출물" ID, 변조 빌드의 `sha256:c610bd9c…` = app2에서 발견된 ID.

**오탐을 겪고 고친 것**: 처음엔 "로드 전 ID == 이번 빌드 ID"만 통과시켰다. 그런데 Agent의 BuildKit이 빌드마다 attestation(빌드 기록)을 붙여서 **같은 커밋을 다시 빌드해도 최상위 ID가 바뀐다** (빌드 #10/#12: config `f0335529…` 같음, manifest list `47f48b05…`/`ea3901d2…` 다름). 재빌드가 전부 TAMPER로 막혔다. 그래서 기준을 "이번 빌드와 같은가"에서 **"이 파이프라인이 붙인 태그인가"**로 바꿨다.

### B. 배포 감사 로그 (`ansible/tasks/audit.yml`)

LB의 `/var/log/minjun-deploy.jsonl`에 JSON 한 줄씩. 빌드마다 마지막 15줄을 Console에 출력한다.

```json
{"ts": "2026-10-09 01:08:14", "build": "13", "tag": "v6-8b99f2a", "host": "app2", "event": "TAMPER_DETECTED",
 "found": "sha256:2ef7afae…", "recorded": "none", "ci_artifact": "sha256:7794700b…"}
{"ts": "2026-10-09 01:08:39", "build": "14", "tag": "v6-8b99f2a", "host": "lb1", "event": "DEPLOY_START", "already_down": ["app2"]}
{"ts": "2026-10-09 01:09:09", "build": "14", "tag": "v6-8b99f2a", "host": "app2", "event": "SERVER_UPDATED"}
```

이벤트: `DEPLOY_START`, `SERVER_DRAINED`, `SERVER_UPDATED`, `TAMPER_DETECTED`, `DEPLOY_DONE`.
측정 CSV의 시각과 맞춰 "언제 어느 서버가 빠졌고 그동안 실패가 있었나"를 대조할 수 있다.

## 2주차 한계 → 3주차에서

| 2주차 한계 | 3주차 |
|---|---|
| 같은 태그 재빌드 시 교체 대상이 아닌 서버도 drain 없이 컨테이너 재생성 (빌드 #14 app1) | 교체 대상이 아니면 로드하지 않음 (로컬에서만 확인) |
| ID 기록 파일이 서버에 있어 root 권한이면 기록까지 바꿀 수 있음 | 롤백은 서버 기록이 아니라 **서명된 기록의 ID**를 기준으로 판정 |
| 헬스체크가 `/health`·`/version`만 봄 | **그대로.** v8 시나리오가 바로 이 한계를 이용했다 ([3주차 한계](week3-rollback.md#남은-한계-3주차)) |
| 롤백 미구현 (`last_good_tag`만 기록) | 서명된 기록 기반 롤백으로 대체. `last_good_tag`는 참고용으로 남아 있음 |
