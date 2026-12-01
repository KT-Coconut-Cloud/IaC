---
created: 2026-11-28
updated: 2026-11-29
type: runbook
tags: [k3s, ansible, vmware, ktcloud]
---

# K3s 남은 작업 절차서

- 확인 기준일: 2026-11-29
- 저장소: `/home/admin/IaC`, 브랜치 `main`, 조사 기준 HEAD `976d0e6`
- Controller: `k3s-hq` (`10.121.0.169`), Rocky Linux 9.8, 기존 `/home/admin/dev312` 가상환경
- 프로젝트 목표·결정·범위의 기준: [Project Decisions & Scope.md](Project%20Decisions%20%26%20Scope.md)
- 이 문서는 실제 구축 기록과 남은 실행 절차를 관리한다. 완료 여부는 확인된 실행 결과에 따라 갱신한다.

## 1. 프로젝트 작업 범위 및 현재 상태

기존 로컬 VMware K3s 클러스터의 m1/w1/w2 구축은 완료됐다. 다음 주요 구축은 로컬 클러스터와 독립된 KT Cloud K3s 클러스터다. Controller는 현재 `k3s-hq`를 유지한다. KT Cloud VM과 클러스터는 아직 생성·구축되지 않았다.

| 환경 | 노드 | 주소/접속 | 역할 및 판정 |
|---|---|---|---|
| 로컬 VMware | k3s-hq | `10.121.0.169` | Ansible Controller, 유지 |
| 로컬 VMware | k3s-m1 | `10.121.0.160` | 기존 K3s Server, 구축 완료·변경 금지 |
| 로컬 VMware | k3s-w1 | `10.121.0.161` | K3s Agent, Join 및 Ready 확인 |
| 로컬 VMware | k3s-w2 | `10.121.0.162` | K3s Agent, Join 및 Ready 확인 |
| KT Cloud | m1 | 미할당 | 신규 독립 K3s Server 및 SSH Bastion, 미구축 |
| KT Cloud | w1/w2 | 미할당 | 신규 K3s Agents, 사설 IP 전용, 미구축 |

현재 저장소에서 확인된 Controller 환경은 Python 3.12.16, `/home/admin/dev312`, ansible-core 2.21.6, `/home/admin/.local/bin/kubectl` v1.37.2다. 기존 Ansible SSH 키는 `/home/admin/.ssh/id_ed25519_ansible`; 저장소 SSH 정책은 `accept-new`다. 기존 환경과 자격 증명을 재생성하지 않는다.

로컬 K3s 노드 버전은 `v1.37.2+k3s1`. 기존 서비스는 로컬 m1에서 접근 가능하고 정상 작동 중이라고 전달받았지만, 아래 Vault readiness 이슈는 별도로 해결 여부를 확인해야 한다.

## 2. 기존 로컬 K3s 구축 완료 내역

2026-11-28 실행 및 조회 기록 기준:

- w1/w2 Ansible ping 성공. w2는 Rocky Linux 8.10, `k3s-w2`, K3s Agent active, `v1.37.2+k3s1`, firewalld inactive/disabled, SELinux Enforcing, swap 없음으로 확인됐다.
- w2 OS baseline 실행 성공: recap `ok=26, changed=0, failed=0`.
- w2 Agent 설치 및 Join 실행 성공: `ansible-playbook -i inventory/vmware/hosts.ini playbooks/k3s_agent.yml --limit w2 --ask-vault-pass`; recap `ok=19, changed=8, unreachable=0, failed=0, skipped=4`.
- 읽기 전용 Kubernetes API 조회에서 `k3s-m1`, `k3s-w1`, `k3s-w2` 모두 Ready, 세 노드 kubelet 버전 모두 `v1.37.2+k3s1`.
- w1은 정상 상태에서 불필요하게 재구성하지 않았다. m1은 Ansible Inventory 대상에 포함하지 않았고 SSH로 관리하지 않았다.

따라서 기존 로컬 클러스터의 노드 구축/Join은 완료로 분류한다. 기본 Scheduler의 Worker 배치 시험도 2026-11-29 완료했다. 현재 잔여 확인은 Vault readiness 및 CNI/verifier 조건 대조이며, 주요 신규 구축은 KT Cloud 독립 클러스터다.

## 3. 기존 클러스터 검증 및 잔여 확인 사항

### Vault readiness — 확인 필요

- **관측:** 2026-11-28 Pod 조회에서 Vault Pod는 `Running`이었지만 Ready `0/1`이었다.
- **판정:** 정상 완료로 간주하지 않는다. 현재 원인 및 복구 여부를 확인하지 못했다.
- **대상/범위:** 서비스 담당자와 함께 상태를 읽기 전용으로 확인. Vault 설정·Pod 재시작·재배포는 이 문서의 절차만으로 수행하지 않는다.
- **읽기 전용 확인 예시:**

```bash
/home/admin/.local/bin/kubectl --kubeconfig /home/admin/.kube/config get pods -A | rg -i vault
/home/admin/.local/bin/kubectl --kubeconfig /home/admin/.kube/config get pod -n <namespace> <vault-pod> -o wide
/home/admin/.local/bin/kubectl --kubeconfig /home/admin/.kube/config describe pod -n <namespace> <vault-pod>
```

- **완료 기준:** 서비스 담당자가 Ready 상태와 서비스 기능을 확인하고 시점·증거를 작업 기록에 남긴다. 민감한 이벤트/로그/환경값은 그대로 공유하거나 문서에 붙이지 않는다.

### CNI/기존 검증 Playbook — 확인 필요

- API Pod 조회에서 CoreDNS Running을 확인했으나 이름에 `flannel`이 포함된 Pod는 발견하지 못했다.
- `cluster_verify_vmware.yml`은 실행하지 않았다. 과거 실행 시 자동 검토에서 임시 namespace/Pod/NodePort 리소스 생성 가능성을 이유로 차단됐다. 이를 우회해 실행하지 않는다.
- 저장소의 `cluster_verify` 검증은 kube-system에서 이름이 flannel인 Pod를 기대한다. 현재 관측과 검증 조건이 맞지 않으므로 실제 CNI 구현 및 검증 조건을 읽기 전용으로 대조하고, 불일치 원인을 확인한다. Flannel이 없다는 사실만으로 네트워크 장애 또는 정상 상태를 단정하지 않는다.
- 네트워크 검증이 리소스를 생성해야 한다면 범위·정리 방법을 검토해 별도 승인된 시험으로 수행한다.

## 4. 기본 Scheduler의 Worker 배치 검증

- **상태:** 완료 — 2026-11-29, 시험용 `scheduler-test` Namespace만 사용.
- **실행:** `scheduler-test-w1` 및 `scheduler-test-w2` Deployment를 생성하고 각각 `kubernetes.io/hostname=k3s-w1`, `kubernetes.io/hostname=k3s-w2` nodeSelector를 지정했다. 이미지 `nginx:1.27-alpine`을 사용했다.
- **결과:** 두 Pod 모두 각 지정 Worker에 배치되고 `1/1 Running`, Ready condition true였다. `kubectl wait --for=condition=Ready` 두 명령 모두 condition met. Scheduler 이벤트에서 각 Pod의 해당 Worker 할당을 확인했다.
- **정리:** `kubectl delete namespace scheduler-test` 성공 후 `kubectl get namespace scheduler-test`가 NotFound를 반환했다. 시험 외 서비스/Deployment는 수정하지 않았다.
- **검증 범위:** 기본 Scheduler가 조건을 만족하는 Worker에 새 Pod를 배치할 수 있음을 확인했다. nodeSelector로 노드를 지정한 시험이므로, 지정 없는 Pod를 여유 자원 기준으로 자동 분산하는 동작이나 실행 중 Pod의 자동 이동은 검증하지 않았다.
- **기록된 조회 명령:** `kubectl get pods -n scheduler-test -o wide`, `kubectl get deployments -n scheduler-test`, `kubectl wait --for=condition=Ready ...`, `kubectl get events -n scheduler-test --sort-by=.lastTimestamp`, `kubectl delete namespace scheduler-test`.

## 5. KT Cloud 신규 클러스터 아키텍처

신규 클러스터는 로컬 VMware 클러스터와 독립적으로 구축한다. CSP는 KT Cloud이며 세 VM은 동일 VPC에 둔다.

| 노드 | 인터페이스/주소 | 기능 |
|---|---|---|
| KT Cloud m1 | Public IP + Private IP | 신규 K3s Server, SSH Bastion |
| KT Cloud w1 | Private IP only | 신규 K3s Agent |
| KT Cloud w2 | Private IP only | 신규 K3s Agent |
| Controller k3s-hq | 기존 로컬 주소 | Ansible 실행, m1 공인 주소로 SSH |

Controller→m1은 기존 키를 사용하고, Controller→w1/w2는 SSH `ProxyJump`로 m1을 경유한다. K3s 노드 통신 및 Agent의 Server endpoint는 VPC 사설 주소를 사용한다. 이는 새 클러스터이며 로컬 m1의 API/토큰/리소스를 공유하지 않는다.

## 6. KT Cloud VPC 및 VM 준비

- **상태:** 미완료 — 클라우드 리소스가 생성됐다는 증거가 없다.
- **실행 주체:** KT Cloud 권한 보유자. 본 절차서 개정에서는 콘솔/CLI로 리소스를 만들지 않았다.
- **선행 조건:** VPC CIDR이 로컬 `10.121.0.0/24`, K3s Pod CIDR `10.42.0.0/16`, Service CIDR `10.43.0.0/16` 및 연결될 사내망과 충돌하지 않는지 확인한다. OS 이미지, VM 사양, 사용자, 디스크, 사설 IP, 공인 IP, 키 접근을 확정한다.
- **생성 조건:** m1만 공인 IP; w1/w2 공인 IP 없음; 모두 같은 VPC. 보안 그룹은 승인된 접속원에서 m1 SSH와 필요한 클러스터 내부 통신을 허용한다. 필요한 포트/방향은 KT Cloud 설계 명세와 K3s 요구사항을 확인하고 적용한다.
- **주의:** 보안 그룹/라우팅은 Ansible 저장소가 관리하지 않는다. 클라우드 변경은 별도 승인·실행 기록으로 관리한다.
- **성공 기준:** 노드별 공인/사설 주소, OS, SSH 초기 사용자 및 접근키 보유가 확인되고 w1/w2는 외부 공인 주소가 없다.

## 7. SSH Bastion 및 ProxyJump 구성

- **상태:** 미구현. 현재 `inventory/ktcloud/hosts.ini`, `bootstrap.ini`, KT Cloud group vars는 `SET_*` 자리표시자이며 ProxyJump 설정이 없다.
- 현재 SSH config 템플릿은 `HostName`, `User`, `IdentityFile`, `IdentitiesOnly`, `StrictHostKeyChecking accept-new`를 기록하지만 `ProxyJump` 항목은 없다.
- **필요한 설계:** m1의 Ansible 접속 주소는 공인 IP, w1/w2의 접속 대상은 사설 IP. Worker 접속에 `ansible_ssh_common_args='-o ProxyJump=...'` 등을 적용하거나 전용 SSH alias를 사용한다. 기존 ssh config와 키를 덮어쓰지 않고 선택적 설정을 추가한다.
- SSH 주소(`ansible_host`)와 K3s node IP를 분리해야 한다. 현재 KT Cloud server/agent 템플릿의 `node-ip`는 `ansible_host`를 사용하고, `k3s_api_host`도 m1의 `ansible_host`에서 파생된다. Bastion 주소를 그대로 쓰면 잘못된 공인 주소가 K3s node/API endpoint로 설정될 수 있다.
- 향후 환경 변수로 `k3s_node_ip`(각 노드 사설 IP)와 `k3s_api_host`(m1 사설 IP)를 명시하고 템플릿이 이를 사용하도록 코드 변경을 설계·검토한 뒤 별도 승인받는다. 이번 문서 작업에서는 Ansible 파일을 변경하지 않았다.
- **사전 검증:** SSH config의 유효 설정을 민감정보 없이 확인하고, 먼저 m1 접속, 이후 ProxyJump로 w1/w2 접속을 각각 시험한다. 호스트 키 변경 경고를 무시하거나 known_hosts를 초기화하지 않는다.

## 8. KT Cloud 환경별 Ansible Inventory 설계

기존 구조를 유지하면서 Inventory 파일을 분리한다. 아래 파일명은 제안이며 현재 저장소에는 아직 생성되지 않았다.

| 용도 | 제안 경로 | 현재 상태 |
|---|---|---|
| 로컬 VMware | `inventory/vmware/hosts.ini` | 사용 중, w1/w2만 포함; m1을 추가하지 않음 |
| KT Cloud 초기 접속 | `inventory/ktcloud/bootstrap.ini` | 존재하나 `SET_*` 자리표시자, 초기 사용자/키 변수 미완성 |
| KT Cloud Bastion | `inventory/ktcloud/hosts-bastion.ini` | 미생성 제안 |
| KT Cloud Tailscale 실험 | `inventory/ktcloud/hosts-tailscale.ini` | 선택적·미생성 제안 |

각 환경의 group vars는 Ansible 자동 탐색을 고려해 `inventory/ktcloud/group_vars/` 아래에서 환경별 파일로 분리한다(예: `bastion.yml`, `tailscale.yml`을 사용하려면 Inventory group 이름/변수 로딩 방식을 검증). 공통 변수는 `playbooks/group_vars/`에 있고 KT Cloud 환경 변수는 `inventory/ktcloud/group_vars/all.yml`에 있다. 현재 공통 `all.yml`의 `target_environment=ktcloud`, 허용 호스트, 예상 Node 목록은 있으나 주소들은 자리표시자다.

분리할 값: SSH 접속 주소/사용자/키, ProxyJump, 노드 사설 IP(`k3s_node_ip`), API Server 사설 주소(`k3s_api_host`), 인터페이스 및 환경별 네트워크·방화벽. 비밀 token은 저장소의 평문 변수에 두지 않고 승인된 Ansible Vault 절차로 관리한다.

현재 `playbooks/ktcloud.yml`은 controller setup, bootstrap, identity, baseline, server, agents, verify 순서를 통합한다. README는 초기 로그인 단계에서 `bootstrap.ini`를, 전용 키 설치 후 `hosts.ini`를 쓰는 staged workflow를 설명한다. Bastion Inventory 설계가 반영되기 전에는 해당 예시 명령을 실제 KT Cloud에 실행하지 않는다.

## 9. K3s Server 설치 절차 — KT Cloud m1

- **상태:** 미완료 — VM과 실제 주소/변수가 준비되지 않았다.
- **대상:** 신규 KT Cloud m1만. 로컬 m1은 대상이 아니다.
- **선행 조건:** VPC/VM 완료, m1 SSH 검증, 승인된 bastion inventory 적용, Ansible syntax/inventory 검토, 새 KT Cloud cluster token을 Vault에 안전하게 준비, K3s `v1.37.2+k3s1` pin 및 API 사설 주소 확인.
- **실행 전 코드 검토:** m1 접속 주소와 `k3s_node_ip`/API 사설 주소가 분리됐는지 확인. 실제 Inventory가 준비되기 전 아래 경로의 명령은 실행 불가 예시다.

```bash
cd /home/admin/IaC
source /home/admin/dev312/bin/activate
ansible-inventory -i inventory/ktcloud/hosts-bastion.ini --playbook-dir playbooks --graph
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/k3s_server.yml --syntax-check
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/k3s_server.yml --limit m1 --ask-vault-pass
```

- **정상 기준:** Ansible 성공, 신규 m1의 Server 서비스 active 및 지정 버전, 승인된 인증으로 새 클러스터 API의 Node `k3s-m1` Ready 확인. 비밀 값은 출력하지 않는다.
- **실패 시:** 실패 Task, 새 VM의 SSH/API 사설 주소 접근, 방화벽/라우팅, Vault 로딩, 기존 설치/미관리 설정 보호 guard를 확인한다. 로컬 m1에 접속하지 않는다.

## 10. K3s Worker 설치 절차 — KT Cloud w1/w2

- **상태:** 미완료 — KT Cloud Worker가 생성/등록되지 않았다.
- **대상:** KT Cloud w1/w2만; 단계별 `--limit w1`, `--limit w2` 실행을 우선한다.
- **선행 조건:** 신규 Server 성공, Worker SSH ProxyJump 검증, 각 노드의 사설 node IP 명시, m1 사설 API endpoint의 `6443` 통신, baseline 완료, Vault의 KT Cloud token 준비.
- **실행 순서:** KT Cloud inventory가 구현·검토된 후 staged README 절차를 적용한다: 초기 OS bootstrap → dedicated key 접속 확인 → node identity → OS baseline → server → agents. Bastion과 SSH 설정을 적용하는 정확한 inventory 경로를 먼저 결정한다.

```bash
cd /home/admin/IaC
source /home/admin/dev312/bin/activate
ansible-inventory -i inventory/ktcloud/hosts-bastion.ini --playbook-dir playbooks --graph
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/os_baseline.yml --syntax-check
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/k3s_agent.yml --syntax-check
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/k3s_agent.yml --limit w1 --ask-vault-pass
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/k3s_agent.yml --limit w2 --ask-vault-pass
```

- 위는 목표 inventory를 전제로 한 향후 명령 예시다. 실제 bootstrap/login 사용자에 따라 대상별 선행 명령을 먼저 수행한다. 현재 경로를 실행 가능한 것으로 기록하지 않는다.
- **정상 기준:** 각 Agent 서비스 active, 버전 pin 일치, API에서 두 Worker Node가 각각 Ready. Worker firewalld 중지/비활성화 설정을 유지한다.
- **실패 시:** ProxyJump 및 private API 접근, node IP, hostname/identity, 보안 그룹, Agent 로그 및 guard 실패를 확인한다. 기존 로컬 w1/w2를 변경하지 않는다.

## 11. 노드 및 네트워크 통신 검증

변경 전 Ansible inventory graph와 syntax-check를 수행한다. 접근성은 단계별 ping으로 확인하되 bastion 경유가 실제 적용된 명령/설정인지 검토한다. 설치 후 신규 KT Cloud API의 Node와 Pod 상태를 확인한다.

```bash
cd /home/admin/IaC
source /home/admin/dev312/bin/activate
ansible-inventory -i inventory/ktcloud/hosts-bastion.ini --playbook-dir playbooks --graph
ansible -i inventory/ktcloud/hosts-bastion.ini k3s_cluster -m ansible.builtin.ping
ansible-playbook -i inventory/ktcloud/hosts-bastion.ini playbooks/cluster_verify_ktcloud.yml --syntax-check
```

신규 클러스터의 API kubeconfig는 승인된 비밀 관리 방식으로 Controller에 제공된 경우에만 사용한다. 기존 로컬 kubeconfig를 새 클러스터 확인에 잘못 사용하지 않는다. 실행될 검증 Playbook이 임시 리소스를 만들 수 있는지 먼저 확인하고, 생성형 smoke test는 그 범위가 승인된 경우에만 수행한다.

필요한 실제 네트워크 검증 항목: Worker→m1 사설 API `6443`, 노드 간 K3s/CNI 통신, DNS, 필요한 서비스 경로. 정상 결과는 세 노드 Ready 및 버전 일치, 필요한 시스템 Pod Ready, 선택한 승인 테스트의 통신 성공이다. 실패 시 보안 그룹/라우트/OS 방화벽/인터페이스/IP/CNI 상태를 구분하여 조사한다.

## 12. 신규 클러스터 서비스 검증

KT Cloud 구축 후 새 클러스터에서 사용할 서비스와 데이터 이전 범위를 해당 서비스 담당자와 확정한다. 로컬 클러스터의 서비스가 자동으로 신규 클러스터에 복제되거나 이전되는 것으로 간주하지 않는다. 서비스별 배포, 저장소, DNS/Ingress, 인증·비밀정보 및 기능 검증 계획을 별도로 승인받고, 우선 비운영 검증으로 진행한다. 이 문서 개정 시점에 KT Cloud 서비스 배포는 수행되지 않았다.

## 13. 기존 로컬과 신규 클러스터 운영 구분

- 로컬 `10.121.0.160` 클러스터는 기존 팀 서비스의 운영 환경으로 유지한다.
- KT Cloud m1/w1/w2는 독립 클러스터다. 별도 Inventory, token, API 인증, 주소 및 문서 기록을 사용한다.
- 명령을 실행하기 전 `-i` 경로와 `target_environment`를 재확인한다. 로컬 m1은 SSH 관리 대상이 아니며 KT Cloud 작업의 주소나 인증을 혼용하지 않는다.
- 기존 SSH Reverse Tunnel은 새로운 접속 경로(ProxyJump)가 실제 검증되고 별도 승인되기 전까지 종료하지 않는다.

## 14. Tailscale 선택적 연동 및 비교 실험

기존 Headscale/Tailscale은 동연님이 완료한 것으로 전달받았으나, 이 작업에서는 설정/연결 상태를 독립 검증하거나 변경하지 않았다. KT Cloud 기본 경로는 m1 Bastion + SSH ProxyJump이며 Tailscale은 필수 요소가 아니다.

선택 실험은 Bastion 방식이 안정된 뒤 별도 승인 하에 수행한다. 전용 `hosts-tailscale.ini` 및 환경 변수로 접속 주소를 분리하고, SSH/Ansible reachability와 K3s API/node 통신을 각각 확인한다. SSH 접근 성공을 K3s 네트워크가 Tailscale을 경유한다는 증거로 간주하지 않는다. Bastion과 Tailscale은 별도 접근 경로로 결과·운영 부담을 비교한다. 기존 로컬 Tailscale 설정 및 Tunnel은 건드리지 않는다.

## 15. 최종 완료 기준 및 실제 남은 작업

| 작업 | 현재 상태 | 완료 기준 |
|---|---|---|
| 로컬 m1/w1/w2 구축 및 Worker Join | 완료 | 세 Node Ready, 모두 `v1.37.2+k3s1` 확인 기록 |
| 로컬 Worker Scheduler 배치 시험 | 완료 (2026-11-29) | 시험 Pod가 w1/w2 각각 배치·Ready, `scheduler-test` Namespace 삭제 확인 |
| Vault 서비스 readiness 확인 | 확인 필요 | Pod Ready 및 서비스 담당자 기능 확인 기록 |
| 로컬 CNI/기존 verifier 조건 대조 | 확인 필요 | 실제 CNI와 Playbook 기대 조건의 차이 확인 및 검증 방안 확정 |
| KT Cloud VPC/VM 생성 | 미완료 | m1 public+private, workers private-only, 주소/통신 조건 기록 |
| KT Cloud ProxyJump 및 Inventory 설계/구현 | 미완료 | 실제 접속 시험, 사설 node/API IP 분리, 환경별 inventory 검증 |
| KT Cloud 신규 Server/Agents | 미완료 | m1/w1/w2 모두 Ready, 버전·네트워크 확인 |
| 신규 클러스터 서비스 검증 | 미완료 | 승인된 서비스별 기능 및 운영 확인 |
| Tailscale 비교 실험 | 선택 사항, 미실행 | 별도 승인 시 접속/API 경로와 결과 기록 |

## 실행 순서 요약

1. Vault readiness와 로컬 verifier/CNI 조건을 서비스 담당자와 읽기 전용으로 확인한다.
2. KT Cloud 주소 계획과 non-overlapping VPC CIDR, 보안 그룹/라우팅 요구를 확정하고 VM을 생성한다.
3. KT Cloud Ansible 코드의 접속 주소/사설 node IP/API IP 분리 및 ProxyJump 지원 설계를 검토·승인한다.
4. 환경별 inventory를 구현한 뒤 inventory graph, syntax-check, SSH 연결을 검증한다.
5. KT Cloud bootstrap 및 OS baseline, 새 m1 K3s Server, w1/w2 Agents를 단계별로 구축한다.
6. 새 클러스터 노드·네트워크·승인된 서비스 검증을 기록한다.
7. 필요 시 별도 승인 후 Tailscale 경로를 실험한다.

## 안전 조건

- 기존 로컬 K3s Server m1 (`10.121.0.160`)에 SSH 접속하거나 OS·서비스·설정을 변경하지 않는다. 재설치, 초기화, 재부팅, 업그레이드도 금지한다.
- Kubernetes API는 승인된 인증으로 읽기 전용 조회가 기본이다. 완료된 Scheduler 시험은 전용 namespace에서만 생성·검증 후 삭제했다.
- 기존 SSH 키와 Ansible venv를 재생성하지 않는다. `v1.37.2+k3s1`, SSH `accept-new`, Worker firewalld 중지/비활성화 기준을 유지한다.
- Join Token, kubeconfig, Vault 암호, 개인키, cloud credential을 출력하거나 Git에 저장하지 않는다.
- 사용자 변경사항을 덮어쓰지 않는다. `sources/`는 읽기 전용이다.
- KT Cloud/VM/Ansible/기존 인프라 변경은 각 작업의 별도 승인과 검토 절차를 따른다. 이 문서 개정에서는 어떠한 인프라 명령도 수행하지 않았다.
- commit/push를 하지 않는다.

## 작업 완료 기록

### 기존 구축 기록

| 일자 | 대상 | 실행/확인 | 결과 |
|---|---|---|---|
| 2026-11-28 | w1, w2 | Ansible ping | 양쪽 모두 pong |
| 2026-11-28 | Controller/API | `kubectl get nodes -o wide` 및 Node 버전 조회 | m1/w1/w2 모두 Ready, `v1.37.2+k3s1` |
| 2026-11-28 | w1, w2 | `node_identity.yml --check -e node_identity_regenerate_duplicates=false` | 검사 통과, `changed=0`; deprecation warnings |
| 2026-11-28 | Controller | VMware Inventory graph 및 VMware Playbook syntax-check | Ansible 2.21.6, 대상 w1/w2, 구문 검사 통과 |
| 2026-11-28 | w2 | `os_baseline.yml --limit w2` | `ok=26, changed=0, failed=0`; baseline 확인 |
| 2026-11-28 | w2 | `os_baseline.yml --limit w2 --check` | `getenforce` check-mode 제약으로 assert 실패, 변경 없음; 일반 실행 성공으로 상태 확인 |
| 2026-11-28 | w2 | `k3s_agent.yml --limit w2 --ask-vault-pass` | `ok=19, changed=8, unreachable=0, failed=0, skipped=4`; Agent 구성 및 시작 |
| 2026-11-28 | w2 | Ansible 읽기 전용 상태 확인 | `k3s-w2`, Agent active, pinned version, firewalld inactive/disabled |
| 2026-11-28 | Controller/API | Pod 조회 및 verifier 시도 | CoreDNS Running, Flannel 이름 Pod 없음; verifier 자동 검토 차단으로 미실행 |
| 2026-11-28 | Controller/API | Vault Pod 조회 | `vault-0` Running이나 Ready `0/1`; 미해결 확인 항목 |
| 2026-11-29 | 로컬 Kubernetes API | `scheduler-test` namespace에 w1/w2 nodeSelector Deployment 적용, Pod/Deployment/events/Ready 확인 | `nginx:1.27-alpine` Pod 각각 k3s-w1/k3s-w2에 배치, 모두 `1/1 Running`; namespace 삭제 및 NotFound 확인 |

### 향후 실행 기록 양식

| 일자/시간 | 환경/대상 | 실행 명령 또는 확인 | 결과/증거 요약 | 상태 |
|---|---|---|---|---|
|  |  |  |  | 완료 / 미완료 / 확인 필요 |
