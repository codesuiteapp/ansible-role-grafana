# Grafana 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `grafana_port` | 3000 | 호스트에 게시하는 포트입니다. |
| `grafana_home` | /app/grafana-docker | Compose 프로젝트 경로입니다. |
| `grafana_image` / `grafana_ver` | grafana/grafana-oss / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `grafana_passwd` | 별도 지정 | GF_SECURITY_ADMIN_PASSWORD에 전달합니다. 기존 계정의 암호 변경 여부는 로그인으로 확인합니다. |
| `grafana_data` / `grafana_logs` | /data/grafana / /log/grafana | 데이터와 로그 마운트의 원본입니다. |
| `use_flame` / `use_traefik` | false / false | 두 기능이 꺼져 있으면 labels를 생략합니다. |
| `use_traefik_tls` | false | Traefik 사용 시 TLS 라벨을 추가합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
