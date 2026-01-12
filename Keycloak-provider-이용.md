## 테마 적용

1. themes 폴더에 제작 후 Dockerfile에 추가 (커스텀 테마 복사)
- COPY ./themes /opt/keycloak/themes
- RUN chown -R keycloak:keycloak /opt/keycloak/themes

2. keycloak 콘솔 설정
- realm -> Realm settings -> Themes -> Login theme 에 업로드한 테마 설정
- 로그인 테스트

3. 번역
- 일단은 26년 1월 기준 기본적으로 keycloak 내에 공식적으로 한국어 언어 팩을 지원하지는 않음
- 아래 링크 참고
- https://github.com/keycloak/keycloak/blob/main/docs/translation.md
- https://github.com/keycloak/keycloak/tree/26.3.1/themes/src/main/resources-community/theme/base  (keycloak 26.3.1 버전 메세지 위치)

4. language: 커스텀 테마를 통하여 적용하여야 함
- Realm setting -> Themes -> Account theme, Admin theme, Email theme에 대하여 설정 변경
- keycloak 버전에 따라 message properties 파일이 다르며 keycloak 오픈소스 버전을 확인 후 번역하여야 함
- 테마 설명
    - login: 사용자가 로그인할 때 보는 화면 (로그인용 테마는 keycloak에서 한국어 기본 지원됨)
    - account: 로그인 후 사용자가 자신의 계정을 관리하는 페이지
    - admin: keycloak 관리자 콘솔
    - email: keycloak이 사용자에게 보내는 이메일 템플릿





