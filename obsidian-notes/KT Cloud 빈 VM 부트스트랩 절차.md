---
tags:
  - ktcloud
  - ansible
  - bootstrap
aliases:
  - KT Cloud 신규 K3s 노드 준비
---

# KT Cloud 빈 VM 부트스트랩 절차

## 목적

Rocky Linux 8.10 기반 KT Cloud Server D1 VM을 Controller에서 Ansible로 준비한다. VM·서브넷·보안·공인 포트 연결은 KT Cloud 콘솔에서 만들고, 최초 SSH 뒤의 네트워크 프로필·Python·Controller SSH 키·OS 기본 설정은 Ansible이 맡는다.

이 절차는 `pj2-w3` 같은 새 Worker 또는 별도 클러스터 `pj3-m1`의 시작 절차다. 기존 남은 작업 절차서와 설계 명세서는 다루지 않는다.

완전한 무오류를 보장할 수는 없지만, 입력값을 인벤토리 한 곳에 두고 플레이북이 전제조건을 자동 검사해 불일치 시 변경 전에 중단하도록 한다.

## 이미 검증된 pj2 값과 흐름

- Controller: `k3s-hq`, 기존 `/home/admin/dev312`
- Controller 키: `/home/admin/.ssh/id_ed25519_ansible` 및 `.pub`; 재생성 금지
- 기본망 eth0: `172.27.1.x/16`, 기본 경로 `172.27.0.1`, DNS는 Cloud 제공값
- K3s 사설망 eth1: `10.28.1.128/27`; m1 `.130`, w1 `.131`, w2 `.132`
- eth1 프로필: IPv4 `manual`, 노드별 `/27`, gateway 없음, autoconnect `yes`
- Controller 별칭: `kt-m1`, `kt-w1`, `kt-w2`; Worker는 `kt-m1` ProxyJump
- Controller setup, 키 인증 확인, `os_bootstrap.yml`이 세 노드에서 성공

## 1. VM 생성 전 값 정하기

각 VM에 대해 아래 값을 결정해 콘솔과 KT Cloud 인벤토리에 동일하게 기록한다.

| 항목 | pj2 현재 예시 | 적용 규칙 |
|---|---|---|
| Inventory host | `m1`, `w1`, `w2` | 같은 클러스터 새 노드는 예: `w3` |
| OS hostname | `k3s-m1`, `k3s-w1`, `k3s-w2` | 클러스터 내 고유 |
| Primary IP | 콘솔 할당값 | eth0, 기존 기본 경로 유지 |
| K3s node IP | `10.28.1.130` 등 | 콘솔 추가 사설 IP와 일치 |
| Bootstrap SSH port | `22130`, `22131`, `22132` | 공인 IP에서 대상 VM의 TCP 22로 연결 |
| SSH user | `root` | 현재 이미지에서 확인된 사용자 |
| SSH Key Pair | 기존 Controller 키와 짝이 맞는 공개키 | VM 생성 시 선택, 개인키는 Controller에만 보관 |

새 Worker는 bootstrap/운영 인벤토리, host allowlist, 노드 IP·hostname map, expected node list, SSH alias 목록에 함께 추가한다. 별도 클러스터는 별도 `inventory/<환경>/`과 별도 `target_environment`/Vault token key를 쓴다. Role 코드에 `w1`, `w2`를 추가하는 방식은 쓰지 않는다.

## 2. 콘솔에서 하는 일

1. 프로젝트·상품(Server D1)·Zone과 Rocky 8.10 이미지를 정한다.
2. m1/Worker가 함께 쓸 Private Subnet을 만들고 각 VM에 연결한다.
3. VM 생성 때 Controller 공개키에 대응하는 SSH Key Pair를 지정한다. 키 이름만 같고 공개키가 다르면 인증되지 않는다.
4. VM별 추가 사설 IP를 정해 연결한다. 이 주소를 Inventory의 `k3s_node_ip`와 일치시킨다.
5. 최초 Ansible 접속용 SSH 포트 연결을 준비한다. 현재 예시는 공인 `211.253.9.188:22130/22131/22132`에서 각각 VM의 사설 TCP 22로 포워딩한다. 새 리소스에서는 충돌 없는 포트를 배정한다.
6. Worker 사설 IP를 통한 ProxyJump 접속을 Ansible로 확인한 뒤에는 Worker 공인 SSH 포워딩이 더 필요한지 판단한다. 기본 운영 경로는 Controller → m1 → Worker 사설 IP다.

현재 pj2의 주소·포트를 새 VM에 그대로 복사하지 말고 새 콘솔 값으로 인벤토리를 갱신한다.

## 3. Ansible의 초기·운영 인벤토리

`inventory/ktcloud/bootstrap.ini`는 초기 접속용이다. m1/Worker의 공인 IP와 포트포워딩 포트, 로그인 사용자, 초기 인증 키를 지정한다. 이 경로는 Worker eth1이 아직 준비되지 않아도 Controller에서 접속할 수 있게 한다.

`inventory/ktcloud/hosts.ini`는 운영용이다. m1은 Bastion 공인 접속 주소·포트, Worker는 사설 IP와 `ProxyJump kt-m1`을 사용한다. `ansible_host`(SSH 경로)와 `k3s_node_ip`(K3s가 광고할 주소)는 분리한다.

VM 생성 시 Controller의 기존 공개키를 주입하면 `ssh-copy-id`가 필요 없다. provider가 별도 Key Pair를 제공한다면 그에 대응하는 private key를 Controller의 보호된 경로에 두고 `bootstrap.ini`만 그 경로를 참조한다. 비밀번호나 private key 내용은 인벤토리/Git에 넣지 않는다.

## 4. Controller에서 실행하는 순서

```bash
cd /home/admin/IaC
source /home/admin/dev312/bin/activate
ansible-playbook -i inventory/ktcloud/bootstrap.ini playbooks/controller_setup.yml
ansible-playbook -i inventory/ktcloud/bootstrap.ini playbooks/os_bootstrap.yml
```

`os_bootstrap.yml`은 Rocky/Python 사전준비, KT Cloud eth1 고정 주소 및 autoconnect 설정, eth0 기본 경로 보존, Controller 공개키 등록과 키 재접속 확인을 수행한다. 성공하면 운영 인벤토리 경로로 전환한다.

```bash
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/node_identity.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/os_baseline.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/k3s_server.yml --ask-vault-pass
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/k3s_agent.yml --ask-vault-pass
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/cluster_verify_ktcloud.yml
```

새 독립 클러스터는 같은 playbook에 새 inventory를 지정한다. Vault에는 `target_environment`와 같은 키로 해당 클러스터의 별도 token을 둔다.

## 자동으로 중단되는 경우

- Inventory 주소/포트/사용자/키 경로 불일치
- Rocky 버전 또는 Python 전제조건 불일치
- eth1 부재, node IP 불일치, 기본 경로가 eth0에 없음
- Controller SSH key 인증 실패 또는 host identity 중복
- SELinux 정책 불일치 또는 Vault token 누락

이 조건들은 손으로 사전 조사하는 대신 Ansible이 검사한다. 실패 시 명시된 입력값/이미지/접속 경로를 고친 뒤 같은 표준 절차를 다시 실행한다. `eth0`의 주소·gateway·DNS를 추측해 수정하지 않는다.

## 최초 인증 예외

이번 pj2에서는 Controller 키가 처음에 노드에 없어서 `ssh-copy-id`로 공개키를 한 번 등록했다. 새 VM은 생성 단계에서 올바른 Key Pair를 선택해 이 수작업을 없앤다. Key Pair 주입이 불가능할 때만 최초 비밀번호 인증을 예외적으로 사용하고, 비밀번호를 파일이나 Git에 기록하지 않는다.

## 실행 이력

| 일자 | 대상 | 실행 내용 | 결과 |
|---|---|---|---|
| 2026-11-29 | pj2 m1/w1/w2 | `controller_setup.yml` | 성공, Controller SSH config 반영 |
| 2026-11-29 | pj2 m1/w1/w2 | 기존 Controller 공개키 등록 및 alias SSH 확인 | 성공 |
| 2026-11-29 | pj2 m1/w1/w2 | `os_bootstrap.yml` | 성공, Python 및 키 접속 준비 |
| 2026-11-29 | pj2 m1/w1/w2 | eth1 autoconnect 수동 설정 | 성공; 이후 Ansible network role로 대체 |

[[K3s 초기 네트워크와 Bastion 경로 개념]]
