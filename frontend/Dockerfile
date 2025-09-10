FROM nginx:alpine

# 기존 NGINX 기본 파일들 제거
RUN rm -rf /usr/share/nginx/html/*

# 커스텀 파일들 복사
COPY . /usr/share/nginx/html

# index.html이 이미 존재하므로 복사 단계 제거

# 포트 노출
EXPOSE 80

# NGINX 시작
CMD ["nginx", "-g", "daemon off;"]
