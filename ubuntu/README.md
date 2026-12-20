# 홈랩 k3s + Cilium 클러스터 구성

내 PC 에서 SSH 로 스크립트를 노드에 보내 실행하는 방식으로, Ubuntu 노드들에 k3s 클러스터와 Cilium CNI 를 구성한다.
노드에는 따로 에이전트를 설치하지 않는다. SSH 키 접속과 비밀번호 없는 sudo 만 있으면 된다.

| 파일 | 역할 |
| --- | --- |
| `setup-k3s-cluster.sh` | 클러스터 구성 전체를 순서대로 실행한다 |
| `send-command.sh` | 스크립트 하나를 노드로 보내 root 로 실행한다 |
| `commands/` | 노드에서 실행되는 구성·조회 스크립트 |
| `cluster.env.example` | 노드·SSH·버전 설정 예시 |
| `setup-ohmyzsh.sh` | Ubuntu/WSL 용 Oh My Zsh 셋업. 클러스터 구성과는 별개이며 셋업할 장비에서 직접 실행한다 |

## 사전 준비

처음 한 번만 하면 된다. 명령은 모두 내 PC 에서 실행한다. 2번과 3번이 빠지면 `[1/7]` 단계에서 바로 실패한다.

### 1. cluster.env 만들기

```bash
cp cluster.env.example cluster.env
```

노드 이름은 ssh 가 이해하는 대상이면 무엇이든 된다. (호스트명, IP, `user@host`, `~/.ssh/config` 의 Host 별칭)
`~/.ssh/config` 에 별칭을 만들어 두면 접속 계정과 주소를 한곳에서 관리할 수 있다.

```sshconfig
Host berry-0
    HostName <노드 IP>
    User <접속 계정>
```

별칭이 예시의 기본값(`berry-0` 마스터, `berry-1`~`berry-3` 워커)과 같다면 `cluster.env` 는 고치지 않아도 된다.
`cluster.env` 는 git 에 올라가지 않는다.

### 2. SSH 공개키를 노드에 등록하기

`send-command.sh` 는 `BatchMode=yes` 로 접속하므로 **비밀번호를 묻지 않는다.**
평소 비밀번호로 접속하던 노드라도 공개키가 등록되어 있지 않으면 접속에 실패한다.

키가 없다면 먼저 만든다.

```bash
ssh-keygen -t ed25519
```

공개키를 모든 노드에 등록한다. 노드마다 접속 계정의 비밀번호를 한 번씩 묻는다.

```bash
for n in berry-0 berry-1 berry-2 berry-3; do
  ssh-copy-id -i ~/.ssh/id_ed25519.pub "$n"
done
```

비밀번호 없이 `ok` 가 나오면 된다.

```bash
for n in berry-0 berry-1 berry-2 berry-3; do
  ssh -o BatchMode=yes "$n" true && echo "$n ok"
done
```

- 기본 이름(`~/.ssh/id_ed25519` 등)이 아닌 키를 쓴다면 `cluster.env` 의 `SSH_IDENTITY_FILE` 이나 `~/.ssh/config` 의 `IdentityFile` 로 지정한다.
- 키에 암호(passphrase)가 걸려 있다면 `ssh-add` 로 ssh-agent 에 올려 둔다. `BatchMode` 에서는 키 암호도 묻지 않는다.

### 3. 비밀번호 없는 sudo 설정하기

`setup-k3s-cluster.sh` 는 내 PC 에서 일반 사용자로 실행한다. root 로 실행하거나 `sudo` 를 붙일 필요가 없다.

root 권한이 필요한 곳은 노드 쪽이다. `send-command.sh` 가 접속 계정으로 노드에 들어간 뒤 `sudo -n` 으로 권한을 올려 스크립트를 실행한다.
이때 비밀번호를 입력해 줄 사람이 없으므로 **접속 계정이 비밀번호 없이 sudo 를 쓸 수 있어야 한다.** (root 로 접속한다면 이 단계는 필요 없다)

내 PC 에서 다음을 실행한다. 노드마다 sudo 비밀번호를 한 번씩 묻는다.

```bash
for n in berry-0 berry-1 berry-2 berry-3; do
  ssh -t "$n" 'echo "$(id -un) ALL=(ALL) NOPASSWD:ALL" > /tmp/90-nopasswd \
    && sudo visudo -cf /tmp/90-nopasswd \
    && sudo install -m 0440 -o root -g root /tmp/90-nopasswd /etc/sudoers.d/90-nopasswd; rm -f /tmp/90-nopasswd'
done
```

각 노드의 `/etc/sudoers.d/90-nopasswd` 에 `<접속 계정> ALL=(ALL) NOPASSWD:ALL` 한 줄을 넣는 명령이다. 문법 검사(`visudo -c`)를 통과했을 때만 설치한다.
노드에 직접 접속해서 하려면 `sudo visudo -f /etc/sudoers.d/90-nopasswd` 로 같은 줄을 추가해도 된다.

`ok` 가 나오면 된다.

```bash
for n in berry-0 berry-1 berry-2 berry-3; do
  ssh -o BatchMode=yes "$n" sudo -n true && echo "$n ok"
done
```

### 노드 요구 사항

`[2/7] 사전 점검` 이 확인하는 항목이다.

- Linux 이고 `curl` 이 설치되어 있어야 한다.
- 노드마다 호스트명이 달라야 한다. k3s 는 호스트명을 노드 이름으로 쓴다.
- 메모리 cgroup 이 켜져 있어야 한다. 라즈베리파이는 기본값이 꺼짐인데, `[1/7]` 단계가 커널 인자를 추가하고 그 노드만 재부팅한다.
  `AUTO_REBOOT=false` 로 두면 커널 인자만 추가하고 멈추므로 직접 재부팅한 뒤 다시 실행한다.
- `ufw` 가 켜져 있으면 경고만 한다. 노드 간 통신이 막히면 조인이나 CNI 구성이 실패한다.

## 실행

```bash
./setup-k3s-cluster.sh
```

| 단계 | 대상 | 스크립트 |
| --- | --- | --- |
| `[1/7]` 노드 준비 (메모리 cgroup) | 모든 노드 | `commands/config-cgroup.sh` |
| `[2/7]` 사전 점검 | 모든 노드 | `commands/check-node.sh` |
| `[3/7]` 마스터 구성 | 마스터 | `commands/config-master.sh` |
| `[4/7]` 워커 구성 | 워커 (병렬) | `commands/config-worker.sh` |
| `[5/7]` 노드 등록 대기 | 마스터 폴링 | `commands/get-nodes.sh` |
| `[6/7]` Cilium 설치 | 마스터 | `commands/config-cilium.sh` |
| `[7/7]` Ready 대기·검증 | 마스터 폴링 | `commands/get-nodes.sh`, `commands/verify-cilium.sh` |

- 중간에 실패하면 원인을 고친 뒤 처음부터 다시 실행하면 된다. 구성 스크립트는 다시 실행해도 안전하다.
- 같은 이름의 환경변수가 있으면 `cluster.env` 보다 우선한다. 예) `WORKER_NODES="berry-1" ./setup-k3s-cluster.sh`
- k3s 는 내장 CNI(flannel)·kube-proxy·네트워크 정책·Traefik·servicelb 를 끄고 설치하며, 그 역할은 Cilium 이 맡는다. 마스터에는 컨트롤 플레인 전용 테인트가 붙는다.
- k3s 와 Cilium 버전은 `cluster.env` 에서 고정한다. 빈 값으로 두면 실행 시점의 최신으로 설치된다.

구성이 끝난 뒤 연결성 테스트를 하려면 다음을 실행한다. 10분쯤 걸린다.

```bash
./send-command.sh -t 1800 berry-0 commands/verify-cilium.sh --connectivity-test
```

## send-command.sh 단독 사용

```bash
./send-command.sh [-t 초] <노드> <스크립트> [스크립트 인자...]
./send-command.sh berry-0 commands/get-nodes.sh
```

스크립트 전체가 노드에 도착해 sha256 이 일치할 때만 실행한다. 제한 시간(`-t`)의 기본값은 900초다.
종료 코드는 원격 스크립트의 종료 코드이며, 다음 값은 `send-command.sh` 가 쓴다.

| 종료 코드 | 의미 |
| --- | --- |
| `2` | 사용법 오류이거나 스크립트·`cluster.env` 를 찾지 못함 |
| `97` | 전송된 스크립트가 온전하지 않아 실행하지 않음 (sha256 불일치) |
| `98` | 비밀번호 없는 sudo 를 쓸 수 없음 |
| `124` | 제한 시간 초과 |
| `255` | SSH 접속 실패 |

## 문제 해결

### `Permission denied (publickey,password)`

```
=== [1/7] 노드 준비: 메모리 cgroup (berry-0 berry-1 berry-2 berry-3) ===
[berry-0] berry-0@<노드 IP>: Permission denied (publickey,password).
[berry-0] SSH 접속에 실패했습니다. 키 인증과 cluster.env 의 노드·SSH 설정을 확인하세요.
노드 준비에 실패한 노드: berry-0 berry-1 berry-2 berry-3
```

내 PC 의 공개키가 노드에 등록되어 있지 않아서 생긴다. 비밀번호를 빠뜨린 것이 아니다. 스크립트는 비밀번호를 쓰지 않는다.
[2. SSH 공개키를 노드에 등록하기](#2-ssh-공개키를-노드에-등록하기)를 따라 키를 등록한다.

등록했는데도 실패한다면 ssh 가 어떤 키를 제시하는지 확인한다.

```bash
ssh -v -o BatchMode=yes berry-0 true 2>&1 | grep -E 'Offering public key|Permission denied'
```

- `Offering public key` 줄의 키가 노드에 등록한 키와 같은지 본다.
- 그 줄이 아예 없으면 제시할 키가 없는 것이다. `SSH_IDENTITY_FILE` 이나 `~/.ssh/config` 의 `IdentityFile` 을 확인한다.
- 오류 메시지 앞의 `계정@주소` 가 의도한 값인지도 본다. 다르면 `cluster.env` 의 `SSH_USER` 나 `~/.ssh/config` 를 고친다.

### `비밀번호 없는 sudo 가 필요합니다` (종료 코드 98)

SSH 접속은 됐지만 접속 계정이 비밀번호 없이 sudo 를 쓸 수 없다.
[3. 비밀번호 없는 sudo 설정하기](#3-비밀번호-없는-sudo-설정하기)를 따라 설정한다.
