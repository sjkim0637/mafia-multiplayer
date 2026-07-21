# 마피아 멀티플레이 웹 배포 패키지

이 폴더에는 빌드가 끝난 Spring Boot 실행형 JAR와 웹 배포 설정이 포함되어 있습니다.
소스코드 없이도 Docker를 지원하는 호스팅 서비스에 배포할 수 있습니다.

## 확인된 실행 정보

- Java 빌드 버전: 17
- Spring Boot: 3.5.16
- 기본 포트: 8080
- 호스팅 포트: `PORT` 환경변수 자동 사용
- 게임 화면: `/`
- 상태 확인: `/api/health`
- 서버 바인딩: `0.0.0.0`

## 파일 설명

- `app.jar`: 실행할 Spring Boot 애플리케이션
- `Dockerfile`: Java 17 컨테이너 실행 설정
- `render.yaml`: Render Blueprint 설정
- `railway.json`: Railway 배포 설정
- `run-local.bat`: Windows 로컬 실행
- `run-local.sh`: Linux/macOS 로컬 실행

## 로컬 실행

Windows:

```bat
run-local.bat
```

또는:

```bat
java -jar app.jar
```

브라우저 접속:

```text
http://localhost:8080
```

헬스체크:

```text
http://localhost:8080/api/health
```

## Render 배포

1. 이 폴더의 파일 전체를 GitHub 저장소 루트에 올립니다.
2. Render에서 `New` → `Blueprint`를 선택합니다.
3. 해당 GitHub 저장소를 연결합니다.
4. 저장소 루트의 `render.yaml`을 적용합니다.
5. 배포 완료 후 Render가 제공한 HTTPS 주소로 접속합니다.

## Railway 배포

1. 이 폴더의 파일 전체를 GitHub 저장소 루트에 올립니다.
2. Railway에서 `New Project` → `Deploy from GitHub Repo`를 선택합니다.
3. 저장소를 선택하면 루트의 `Dockerfile`과 `railway.json`을 사용합니다.
4. 배포 후 `Networking`에서 Public Domain을 생성합니다.
5. 생성된 HTTPS 주소로 접속합니다.

## 주의사항

현재 게임 방과 참가자 정보는 서버 메모리에 저장됩니다. 서버 재시작, 재배포 또는 인스턴스 교체 시 진행 중인 방이 초기화됩니다. 또한 여러 서버 인스턴스를 동시에 실행하면 방 상태가 인스턴스별로 나뉘므로 단일 인스턴스로 운영해야 합니다.
