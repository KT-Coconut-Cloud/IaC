---
tags:
  - networking
  - ktcloud
  - k3s
aliases:
  - eth0 eth1 경로 차이
  - Worker bootstrap 네트워크
---

# K3s 초기 네트워크와 Bastion 경로 개념

## 두 NIC의 역할

현재 KT Cloud Rocky VM은 Ethernet 인터페이스 두 개를 쓴다.

| 인터페이스 | pj2 예시 | 역할 | 기본 경로 / DNS |
|---|---|---|---|
| eth0 | `172.27.1.130/16` 등 | Cloud 기본망, 외부 통신 | 기본 경로 `172.27.0.1`, DNS는 Cloud 제공값 |
| eth1 | `10.28.1.130/27` 등 | K3s 노드 간 사설 통신과 K3s `node-ip` | 별도 gateway/DNS 없음, default route가 되면 안 됨 |

목적지 `10.28.1.128/27` 트래픽은 eth1으로 가고, 그 외 목적지 기본 경로는 eth0을 쓴다. 따라서 VMware의 `ens160`, `10.121.0.2` gateway 설정은 KT Cloud에 복사하지 않는다. 기본 gateway와 K3s node IP는 서로 다른 설정이다.

## Worker 접속이 처음 막힌 이유

콘솔에서 추가 사설 IP를 VM에 연결해도 게스트 OS의 eth1이 자동 활성화된다는 뜻은 아니다. 이번에는 eth1에 주소가 없었고, NetworkManager 프로필의 autoconnect도 `no`였다. 주소와 연결 경로가 없으니 Controller에서 Bastion을 거쳐 `10.28.1.x`로 접속할 수 없었다.

또한 `pj2-w1`이 `172.27.1.131`로 해석되면 기본망 eth0으로 접속한 것이다. 호스트명이 해석됐다고 K3s 사설망 경로가 확인된 것은 아니다. 운영 경로는 Controller의 `kt-w1` → `kt-m1` ProxyJump → Worker `10.28.1.131:22`다.

문제는 두 가지였다. 첫째, Worker private NIC가 부팅 후 자동 연결되지 않았다. 둘째, Controller 공개키가 원격 계정에 처음 등록돼 있지 않아 최초 SSH 인증이 필요했다.

## 재발 방지 설계

1. VM 생성 시 Controller 공개키에 맞는 Key Pair를 선택한다.
2. bootstrap inventory는 초기 접근 가능한 m1/Worker public IP 포트 매핑과 인증 키를 사용한다. Worker 사설망이 아직 준비되지 않아도 Controller가 접속할 수 있다.
3. `os_bootstrap.yml`이 Python을 준비하고 KT Cloud network bootstrap role을 실행한다.
4. Role은 eth1의 노드별 static IP와 autoconnect를 맞추고, eth1에 gateway/DNS를 설정하지 않는다. eth0 default route가 유지되는지 확인한다.
5. 같은 bootstrap에서 Controller 공개키를 등록하고 키 재접속을 확인한다.
6. 그 뒤 운영 inventory의 Worker private IP와 m1 ProxyJump로 전환한다.

이 절차를 따르면 새 Worker에 사람이 직접 로그인해 `dhclient`나 `nmcli`를 실행할 필요가 없다. bootstrap inventory나 초기 Key Pair가 빠졌을 때만 최초 인증을 수작업으로 해결해야 한다.

## 현재 pj2에서 확인된 값

- eth0 기본 경로: `172.27.0.1`
- DNS: `172.27.0.1`, `168.126.63.1`, `168.126.63.2`
- eth1: IPv4 `manual`, 각 VM 지정 `/27`, autoconnect `yes`, gateway 없음
- DNS 조회 및 `https://get.k3s.io` 접속 성공
- `controller_setup.yml`, Controller key SSH 인증, `os_bootstrap.yml`은 세 노드에서 성공
- eth1 autoconnect는 이번에는 수동으로 변경했다. 이후 신규 노드부터 Ansible network bootstrap이 이를 자동화한다.

## 접속 경로 구별

- Controller `ssh kt-w1`: KT Cloud alias와 Bastion 경로
- m1에서 `ssh root@10.28.1.131`: Worker private IP로 직접 점검
- m1에서 `ssh pj2-w1`: DNS가 `172.27.1.131`로 응답하면 기본망으로 접속
- m1에서 `ssh w1`: 별칭을 m1에 따로 만들지 않았다면 이름을 찾을 수 없음. Ansible alias는 Controller에 둔다.

[[KT Cloud 빈 VM 부트스트랩 절차]]
