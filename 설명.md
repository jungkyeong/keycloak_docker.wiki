## 테마 적용

1. themes 폴더에 제작 후 Dockerfile에 추가 (커스텀 테마 복사)
- COPY ./themes /opt/keycloak/themes
- RUN chown -R keycloak:keycloak /opt/keycloak/themes

2. keycloak 콘솔 설정
- realm -> Realm settings -> Themes -> Login theme 에 업로드한 테마 설정
- 로그인 테스트

