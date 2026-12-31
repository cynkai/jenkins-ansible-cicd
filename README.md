# jenkins-ansible-cicd (minjun)

> **📦 보관됨 (2026-10)** — 클클 10기 Jenkins & Ansible 스터디(시즌 1)가 끝나 더 이상 관리하지 않는 읽기 전용 레포입니다.
> 스터디 공용 서버 주소는 `APP1_IP`~`APP3_IP`, `LB_IP` 플레이스홀더로 바꿨습니다(측정 CSV 포함). 실행하려면 인벤토리와 `tools/measure.py`의 주소를 실제 값으로 바꿔야 합니다.
> IP를 지우려고 커밋 히스토리를 다시 썼기 때문에, 문서에 나오는 배포 기록의 이미지 태그(`v7-516c930` 등)에 붙은 SHA는 이전 커밋 기준입니다. 현재 커밋: `516c930`→`fc750c1` (v7), `fd47ebb`→`7a8ecb3` (v8), `6b885ec`→`fce7be4` (v9).

클클 10기 Jenkins & Ansible 스터디에서 만든 배포 파이프라인입니다. 서버 세 대를 한 대씩 무중단으로 교체하고, 장애가 나면 **서명된 배포 기록**을 근거로 이전 버전으로 되돌립니다.

| 주차 | 내용 | 기록 |
|---|---|---|
| 1주차 | Build → Test → Package → Deploy → Verify 기본 파이프라인 | |
| 2주차 | Rolling 배포 (drain/undrain + handler) · 무중단 측정 · 이미지 무결성 게이트 · 감사 로그 | [자세히](docs/week2-rolling.md) |
| **3주차** | **Rolling 롤백** · 서명된 배포 기록(ledger) · 승인 게이트 · 증거 보존 · 격리 | [자세히](docs/week3-rollback.md) |

3주차 개념 실습(Shared Library · Multibranch)은 [`labs/`](labs/)에 있습니다.

## 왜 서명된 기록인가

롤백은 "직전 정상 버전이 무엇이었나"라는 기록을 믿고 실행됩니다. 그 기록이 서버에 평문으로만 있으면, 서버를 장악한 사람이 기록을 바꿔 두고 급한 롤백 순간에 원하는 이미지를 세 대 모두에 배포하게 만들 수 있습니다.

그래서 배포 기록은 줄마다 HMAC-SHA256으로 서명하고 앞줄의 서명과 이었습니다. 서명 키는 Jenkins Credential에만 둡니다. 한 줄이라도 맞지 않으면 롤백하지 않습니다.

## 실서버에서 확인한 것

| 한 일 | 결과 |
|---|---|
| 한 대씩 빼고 교체 (drain) | 589번 요청해 실패 0번 |
| `/`만 500을 내는 v8 배포 | 헬스체크를 통과해 파이프라인은 `SUCCESS` |
| v7로 롤백 | 약 67초. `/version`은 2,212번 중 실패 0번, `/`는 100% 실패에서 0으로 |
| 격리된 v8을 다시 배포 | 빌드 전에 거부 |
| 배포 기록 한 줄을 변조하고 롤백 | 서명이 맞지 않아 롤백 대상을 정하기 전에 거부 |
| 배포할 태그로 다른 이미지를 심음 | 그 서버에서 중단. 461번 요청해 실패 0번 |

## 파이프라인

```
ACTION=deploy    Checkout → Ledger: Verify(격리 태그 거부) → Build → Test → Package → Rolling Deploy → Verify → Ledger: Record
ACTION=rollback  Checkout → Ledger: Verify(롤백 대상 결정) → Approve Rollback → Rolling Deploy(로드 없음, 증거 수집) → Verify → Ledger: Record
```

| 파라미터 (choice만) | 값 | 의미 |
|---|---|---|
| `ACTION` | `deploy` (기본) / `rollback` | 현재 커밋 배포 / 서명된 기록의 직전 정상 버전으로 되돌림 (빌드 없음, 승인 필요) |
| `STRATEGY` | `drain` (기본) / `no-drain` | A: 한 대씩 Nginx에서 빼고 교체 / C: 빼지 않고 교체 (2주차 비교 실험) |
| `DEMO_TAMPER` | `none` (기본) / `app2` / `ledger` / `restore-ledger` | 시연용. 변조 이미지 심기 / LB 배포 기록 한 줄 변조 / 변조 되돌리기 |

자유 입력(string) 파라미터는 쓰지 않습니다. 다른 사람이 실행해도 명령 주입 경로가 되지 않게 하려는 것입니다.
`site.yml`은 1주차 최초 배포용으로 그대로 두었습니다.

## 남은 한계

- **장애 감지는 사람 몫입니다.** 헬스체크가 실제 기능을 보지 않아 v8이 배포에 성공했습니다.
- **롤링 롤백은 천천히 끊습니다.** v8과 v7이 28.4초 동안 섞여 응답했습니다.
- **기록의 끝부분을 잘라내면 체인만으로는 못 잡습니다.** Jenkins에 남은 사본과 대조해야 하는데 자동화하지 않았습니다.
- **서명 키 하나에 모든 신뢰가 걸려 있습니다.** Job 설정 권한이 있으면 키를 쓸 수 있습니다.

[한계 전체](docs/week3-rollback.md#남은-한계-3주차)

## 문서

- [2주차: 무중단 배포와 보안 변형](docs/week2-rolling.md)
- [3주차: 서명된 기록으로 롤백하기](docs/week3-rollback.md)
- [실습 환경과 기록](docs/notes.md): 할당 자원, 실패 기록, 파일 구성
