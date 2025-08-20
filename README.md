# Docker 실전 예제: PostgreSQL DB 컨테이너 학습

## 🎯 학습 목표

Docker를 사용해서 PostgreSQL 데이터베이스 컨테이너를 단계별로 학습합니다.

1. **Dockerfile 이해**: 컨테이너 이미지 빌드 과정 학습
2. **Docker Compose 활용**: 간편한 컨테이너 관리 방법 익히기

## 📚 학습 단계

### [01. Dockerfile로 시작하기](./01.dockerfile/)
- Dockerfile 작성법과 기본 개념 학습
- `docker build`, `docker run` 명령어 익히기
- 컨테이너 이미지 빌드 과정 이해

### [02. Docker Compose로 간편하게](./02.docker-compose/)
- YAML 설정 파일 작성법 학습
- `docker-compose up` 한 번으로 모든 설정 완료
- 실제 개발에서 많이 사용하는 방법

## 🗂️ 프로젝트 구조

```
docker-db-example/
├── README.md                    # 이 파일 (학습 가이드)
├── 01.dockerfile/              # 1단계: Dockerfile 학습
│   ├── README.md               # Dockerfile 상세 설명
│   └── Dockerfile              # 컨테이너 이미지 정의
│
└── 02.docker-compose/         # 2단계: Docker Compose 학습
    ├── README.md              # Docker Compose 상세 설명
    ├── docker-compose.yml     # 서비스 정의 파일
    └── init.sql              # 초기 데이터베이스 설정
```

## 🚀 빠른 시작

### 초급자 추천 순서

1. **01.dockerfile** 폴더부터 시작
   - Docker의 기본 개념 이해
   - 이미지 빌드 과정 학습

2. **02.docker-compose** 폴더로 진행
   - 실무에서 사용하는 간편한 방법
   - 설정 관리의 편리함 경험

### 바로 사용하고 싶다면

```bash
# 가장 간편한 방법
cd 02.docker-compose
docker-compose up -d

# 접속 확인
docker-compose exec postgres psql -U admin -d myapp
```

## 📝 학습 데이터

두 단계 모두 동일한 샘플 데이터를 사용합니다:

```sql
-- users 테이블
SELECT * FROM users;

 id |  name  |      email       |         created_at
----+--------+------------------+----------------------------
  1 | 홍길동 | hong@example.com | 2024-01-01 00:00:00.000000
  2 | 김철수 | kim@example.com  | 2024-01-01 00:00:00.000000
  3 | 이영희 | lee@example.com  | 2024-01-01 00:00:00.000000
```

## 🔧 공통 명령어

### 데이터베이스 접속
```bash
# Dockerfile 방식
docker exec -it my_postgres_container psql -U admin -d myapp

# Docker Compose 방식
docker-compose exec postgres psql -U admin -d myapp
```

### 정리 (컨테이너 삭제)
```bash
# Dockerfile 방식
docker stop my_postgres_container
docker rm my_postgres_container
docker rmi my-postgres-db
docker volume rm postgres_data

# Docker Compose 방식
docker-compose down -v
```

## 💡 각 방식의 특징

| 구분 | Dockerfile | Docker Compose |
|------|------------|----------------|
| **난이도** | 중급 | 초급 |
| **명령어 수** | 많음 (2-3개) | 적음 (1개) |
| **설정 관리** | 복잡 | 간단 |
| **실무 활용도** | 이미지 제작 시 | 개발/배포 시 |
| **학습 효과** | Docker 깊이 이해 | 빠른 활용 |

## 🎓 학습 후 다음 단계

1. **멀티 컨테이너**: 웹서버 + 데이터베이스 조합
2. **네트워크**: 컨테이너 간 통신 설정
3. **볼륨**: 데이터 영속화 심화 학습
4. **환경변수**: .env 파일 활용
5. **프로덕션**: 보안 및 최적화 고려사항

---

### 참고 자료
- [Docker 공식 문서](https://docs.docker.com/)
- [PostgreSQL Docker Hub](https://hub.docker.com/_/postgres)
- [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ)