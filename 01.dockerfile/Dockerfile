# 공식 PostgreSQL 이미지 사용 (버전 15)
FROM postgres:15

# 환경변수 설정
ENV POSTGRES_DB=myapp
ENV POSTGRES_USER=admin
ENV POSTGRES_PASSWORD=password123

# 포트 노출
EXPOSE 5432

# 컨테이너 시작 시 실행할 명령어 (이미 이미지에 포함됨)
CMD ["postgres"]