# bbongdoo

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-9.5.0-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-9.5.0-005571?style=for-the-badge&logo=kibana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Docker Compose로 띄우는 로컬 개발용 Elasticsearch 9.5.0 3노드 클러스터 + Kibana.

## 구성

| 서비스 | 이미지 | 포트 | 설명 |
|--------|--------|------|------|
| es01 | elasticsearch:9.5.0 | 9200 (호스트 노출) | 마스터 후보 + 데이터 노드 |
| es02 | elasticsearch:9.5.0 | - (내부 전용) | 마스터 후보 + 데이터 노드 |
| es03 | elasticsearch:9.5.0 | - (내부 전용) | 마스터 후보 + 데이터 노드 |
| kibana | kibana:9.5.0 | 5601 | 세 노드 모두에 연결 |

- 클러스터 이름: `es-cluster`
- 데이터는 named volume(`esdata01~03`)에 저장되어 컨테이너를 내려도 유지됩니다.
- Elasticsearch와 Kibana 버전은 반드시 같아야 합니다.

## 요구 사항

- Docker Desktop (메모리 **6~8GB 이상** 할당 권장)
  - 노드당 힙 1GB + Kibana. 부족하면 컨테이너가 OOM으로 종료됩니다.

## 사용법

```bash
# 시작
docker compose up -d

# 상태 확인
curl "localhost:9200/_cat/nodes?v"
curl "localhost:9200/_cluster/health?pretty"   # status: green, 노드 3개

# 로그
docker compose logs -f es01

# 중지 (데이터 유지)
docker compose down

# 중지 + 데이터 삭제
docker compose down -v
```

Kibana: http://localhost:5601 (기동에 1~2분 소요, Dev Tools에서 쿼리 실행 가능)

## 주의 사항

- **보안 비활성화** (`xpack.security.enabled=false`): 로그인/HTTPS 없이 접속됩니다. 로컬 개발 전용이며, 서버 배포 시에는 보안과 노드 간 TLS를 반드시 켜야 합니다.
- **고가용성 아님**: 3대가 한 PC에서 돌기 때문에 장애 대응 연습/테스트용입니다. 노드 1대가 죽어도 클러스터는 유지되지만 PC가 꺼지면 모두 중단됩니다.
- **버전 변경**: `docker-compose.yml`의 이미지 태그(`9.5.0`)를 수정하세요. pull이 실패하면 [릴리스 노트](https://www.elastic.co/docs/release-notes/elasticsearch)에서 정확한 버전을 확인하세요.

## 문제 해결

- `docker compose down` 시 `network has active endpoints` 오류: compose 파일에서 빠진 이전 컨테이너가 남아 있는 경우입니다. `docker compose down --remove-orphans`로 정리하세요.
- 노드가 계속 재시작됨: Docker Desktop 메모리 할당을 늘리세요.
