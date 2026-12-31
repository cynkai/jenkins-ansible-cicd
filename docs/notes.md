# 실습 환경과 기록

[← README](../README.md)

- [할당 자원](#할당-자원)
- [겪은 것 (실패 기록)](#겪은-것-실패-기록)
- [공용 환경에서 지킨 것](#공용-환경에서-지킨-것)
- [파일](#파일)

## 할당 자원

| 항목 | 값 |
|---|---|
| Nginx 포트 | 18006 |
| App 포트 | 20006 (Rolling은 이것만 사용) / 21006 (예비) |
| 컨테이너 | `minjun-app-blue` (서버당 1개, 제자리 교체) |
| Nginx 설정 | `/etc/nginx/conf.d/minjun.conf`, `upstream minjun_backend` |
| Jenkins | Folder `minjun`, Job `deploy-pipeline`, Agent 라벨 `ansible-control` |

## 겪은 것 (실패 기록)

| 상황 | 원인 | 조치 |
|---|---|---|
| Rolling 첫 실행 FAILURE | handler가 delegate를 상속하지 않아 app1에서 실행 | handler에 `delegate_to` |
| 빌드를 교체 도중 중단 | (조작 실수) | app1만 새 버전, 나머지 구버전으로 서비스 유지 — 한 대씩 교체라 중단 지점까지만 반영 |
| 측정 중 Verify 거짓 실패 (로컬 재현) | 측정 요청과 라운드로빈 순번을 나눠 가져 한 서버가 0회 | Verify 12 → 30회 |
| 같은 커밋 재빌드가 TAMPER | BuildKit attestation으로 ID가 빌드마다 다름 | 파이프라인 기록 ID 기준으로 판정 |
| 3주차 첫 빌드 대기 (10/17) | 공용 ansible-agent 기동 실패 — 컨트롤러→Agent SSH가 인증 전에 `Connection reset` | 스터디장님께 로그와 함께 공유, 복구 후 진행 |

## 공용 환경에서 지킨 것

- 모든 이름에 `minjun` 접두사. 남의 컨테이너·conf는 읽지도 수정하지도 않음
- nginx 변경은 공용 `flock` 락 안에서 `백업 → 교체 → nginx -t → reload`. 실패 시 내 변경만 원복
- 실제 적용된 설정과 같으면 reload 하지 않음
- 이미지 아카이브·테스트·시연 이미지는 빌드 후 정리 (서버의 이전 이미지는 롤백용으로 남김)

## 파일

```
Jenkinsfile                       ACTION / STRATEGY / DEMO_TAMPER, Ledger 검증·기록, 롤백 승인, Archive Artifacts
tools/ledger.py                   3주차 서명된 배포 기록 (verify / check-deployable / rollback-target / append / head)
ansible/ledger.yml                3주차 기록을 LB ↔ workspace로 옮김, 서버별 이미지 ID 수집 (서명은 하지 않음)
ansible/demo-tamper-ledger.yml    3주차 기록 변조·복구 시연 (파라미터로만 실행)
ansible/rolling.yml               Rolling (serial 1, drain/undrain, fail-safe) + 3주차 롤백 모드·증거 수집
ansible/demo-tamper.yml           2주차 이미지 변조 시연 (파라미터로만 실행)
ansible/tasks/audit.yml           감사 로그 한 줄 기록
ansible/roles/app/tasks/main.yml  CI 이미지 로드 + 무결성 게이트 + 컨테이너 교체 / 로드 없음 모드(롤백, 교체 대상 아님)
ansible/roles/nginx/tasks/render.yml    staging 렌더링 + 실제 conf 비교 → notify
ansible/roles/nginx/handlers/main.yml   락 안에서 적용·검사·reload (delegate_to LB)
tools/measure.py, tools/analyze.py      무중단 측정 / 타임라인 분석 (표준 라이브러리만)
results/*.csv                     2주차 A-drain, C-nodrain, tamper / 3주차 rb-version, rb-service 측정 원본
```
