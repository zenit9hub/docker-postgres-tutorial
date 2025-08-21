# 공식 PostgreSQL 이미지 사용 (버전 15)
FROM postgres:15

# 환경변수 설정
ENV POSTGRES_DB=myapp
ENV POSTGRES_USER=admin
ENV POSTGRES_PASSWORD=password123
ENV POSTGRES_HOST_AUTH_METHOD=md5

# 초기화 스크립트 디렉토리 생성 (필요시)
# COPY init.sql /docker-entrypoint-initdb.d/

# 포트 노출
EXPOSE 5432

# CMD는 베이스 이미지의 기본값 사용 (생략 가능)