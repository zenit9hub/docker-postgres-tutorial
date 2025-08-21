# 01. Dockerfile로 PostgreSQL 컨테이너 만들기

## 🎯 학습 목표
- Dockerfile 작성법 이해
- 컨테이너 이미지 빌드 과정 학습
- 기본적인 docker 명령어 익히기

## 📁 파일 구성
```
01.dockerfile/
├── README.md      # 이 파일
└── Dockerfile     # 컨테이너 이미지 정의
```

## 📋 Dockerfile 분석

```dockerfile
# 공식 PostgreSQL 이미지 사용 (버전 15)
FROM postgres:15

# 환경변수 설정
ENV POSTGRES_DB=myapp
ENV POSTGRES_USER=admin
ENV POSTGRES_PASSWORD=password123

# 필요시 초기화 파일 복사 (이 예제에서는 생략)
# COPY init.sql /docker-entrypoint-initdb.d/

# 포트 노출
EXPOSE 5432

# 컨테이너 시작 시 실행할 명령어
CMD ["postgres"]
```

### 주요 개념 설명

**FROM**: 베이스 이미지 지정
- `postgres:15`: PostgreSQL 15버전 공식 이미지

**ENV**: 환경변수 설정
- 데이터베이스 이름, 사용자, 패스워드 설정

**COPY**: 파일 복사 (이 예제에서는 사용하지 않음)
- 필요시 초기화 스크립트나 설정 파일을 복사할 때 사용

**EXPOSE**: 포트 노출
- 5432: PostgreSQL 기본 포트

**CMD**: 컨테이너 실행 명령어
- `postgres`: PostgreSQL 서버 시작

## 🚀 실행 방법

### 1. 이미지 빌드
```bash
# 현재 디렉토리에서 실행
cd 01.dockerfile

# 이미지 빌드 (-t: 태그 지정, .: 현재 디렉토리)
docker build -t my-postgres-db .
```

### 2. 컨테이너 실행
```bash
# 컨테이너 실행
docker run -d \
  --name my_postgres_container \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  my-postgres-db
```

### 3. 접속 확인
```bash
# 컨테이너 내부 접속
docker exec -it my_postgres_container psql -U admin -d myapp


# PostgreSQL 내부에서 실행할 명령어들
\l                    # 데이터베이스 목록
\c myapp             # myapp 데이터베이스에 연결
SELECT current_database();  # 현재 데이터베이스 확인
SELECT current_user;         # 현재 사용자 확인

# 테스트 테이블 생성해보기
CREATE TABLE test_table (id SERIAL PRIMARY KEY, name VARCHAR(50));
\dt                  # 방금 생성한 test_table이 보임
\q                   # 종료

```

## 🔧 주요 명령어 설명

**docker build**
- `-t my-postgres-db`: 이미지에 태그(이름) 부여
- `.`: Dockerfile이 있는 현재 디렉토리

**docker run**
- `-d`: 백그라운드 실행
- `--name`: 컨테이너 이름 지정
- `-p 5432:5432`: 포트 매핑 (호스트:컨테이너)
- `-v`: 볼륨 마운트 (데이터 영속화)

## 🛠️ 트러블슈팅

**빌드 오류**
```bash
# 빌드 로그 확인
docker build -t my-postgres-db . --no-cache
```

**컨테이너 상태 확인**
```bash
# 실행 중인 컨테이너 목록
docker ps

# 모든 컨테이너 목록
docker ps -a

# 컨테이너 로그 확인
docker logs my_postgres_container
```

**정리**
```bash
# 컨테이너 중지 및 삭제
docker stop my_postgres_container
docker rm my_postgres_container

# 이미지 삭제
docker rmi my-postgres-db

# 볼륨 삭제
docker volume rm postgres_data
```

## 📝 연습 과제

1. Dockerfile에서 PostgreSQL 버전을 14로 변경해보기
2. 다른 환경변수 추가해보기 (예: POSTGRES_HOST_AUTH_METHOD)
3. 빌드 과정에서 출력되는 로그 분석해보기

## ➡️ 다음 단계
`02.docker-compose` 폴더에서 더 간편한 방법을 학습해보세요!