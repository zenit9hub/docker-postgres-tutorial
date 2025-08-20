# 02. Docker Compose로 간편 배포하기

## 🎯 학습 목표
- Docker Compose 사용법 이해
- YAML 설정 파일 작성법 학습
- 멀티 컨테이너 관리의 기초 익히기

## 📁 파일 구성
```
02.docker-compose/
├── README.md           # 이 파일
├── docker-compose.yml  # 서비스 정의 파일
└── init.sql           # 초기 데이터베이스 설정
```

## 🆚 Dockerfile vs Docker Compose

| 구분 | Dockerfile | Docker Compose |
|------|------------|----------------|
| 목적 | 이미지 빌드 | 서비스 실행 |
| 복잡도 | 중간 | 간단 |
| 명령어 수 | 많음 | 적음 |
| 설정 관리 | 어려움 | 쉬움 |

## 📋 docker-compose.yml 분석

```yaml
version: '3.8'                    # Docker Compose 파일 버전

services:                         # 서비스 정의 시작
  postgres:                       # 서비스 이름
    image: postgres:15            # 사용할 이미지
    container_name: my_postgres   # 컨테이너 이름
    environment:                  # 환경변수
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password123
    ports:                        # 포트 매핑
      - "5432:5432"
    volumes:                      # 볼륨 마운트
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped       # 재시작 정책

volumes:                          # 볼륨 정의
  postgres_data:
```

### 주요 개념 설명

**version**: Docker Compose 파일 형식 버전
**services**: 실행할 컨테이너들 정의
**image**: 사용할 Docker 이미지
**environment**: 환경변수 설정
**ports**: 포트 매핑 (호스트:컨테이너)
**volumes**: 데이터 영속화 및 파일 마운트
**restart**: 컨테이너 재시작 정책

## 🚀 실행 방법

### 1. 서비스 시작 (한 번에!)
```bash
# 현재 디렉토리에서 실행
cd 02.docker-compose

# 백그라운드에서 서비스 시작
docker-compose up -d
```

### 2. 상태 확인
```bash
# 실행 중인 서비스 확인
docker-compose ps

# 로그 확인
docker-compose logs postgres

# 실시간 로그 확인
docker-compose logs -f postgres
```

### 3. 데이터베이스 접속
```bash
# 컨테이너 내부 접속
docker-compose exec postgres psql -U admin -d myapp

# SQL 쿼리 테스트
SELECT * FROM users;
```

### 4. 서비스 종료
```bash
# 서비스 중지
docker-compose down

# 볼륨까지 함께 삭제 (데이터 완전 삭제)
docker-compose down -v
```

## 🔧 Docker Compose 주요 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `up` | 서비스 시작 | `docker-compose up -d` |
| `down` | 서비스 중지 | `docker-compose down` |
| `ps` | 서비스 상태 확인 | `docker-compose ps` |
| `logs` | 로그 확인 | `docker-compose logs postgres` |
| `exec` | 컨테이너 명령 실행 | `docker-compose exec postgres bash` |
| `restart` | 서비스 재시작 | `docker-compose restart postgres` |

## 💡 Docker Compose의 장점

1. **간단한 명령어**: `docker-compose up` 한 번으로 모든 설정 완료
2. **설정 관리**: YAML 파일로 모든 설정을 한 곳에서 관리
3. **재현성**: 같은 환경을 어디서든 쉽게 재현
4. **멀티 컨테이너**: 여러 서비스를 함께 관리 가능

## 🛠️ 실전 활용 팁

**포트 변경**
```yaml
ports:
  - "5433:5432"  # 로컬 5433 포트 사용
```

**다른 버전 사용**
```yaml
image: postgres:14  # PostgreSQL 14 사용
```

**메모리 제한**
```yaml
deploy:
  resources:
    limits:
      memory: 512M
```

## 📝 연습 과제

1. PostgreSQL 버전을 13으로 변경해보기
2. 포트를 5433으로 변경해보기
3. 새로운 환경변수 추가해보기
4. `docker-compose logs` 명령어로 로그 분석해보기

## 🆚 01.dockerfile과 비교해보기

**복잡도 비교**:
- Dockerfile: 이미지 빌드 → 컨테이너 실행 (2단계)
- Docker Compose: 한 번에 실행 (1단계)

**명령어 비교**:
```bash
# Dockerfile 방식
docker build -t my-postgres-db .
docker run -d --name my_postgres_container -p 5432:5432 -v postgres_data:/var/lib/postgresql/data my-postgres-db

# Docker Compose 방식
docker-compose up -d
```

훨씬 간단하죠? 🎉