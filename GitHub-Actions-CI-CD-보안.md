## 📌 기존 CI/CD의 문제: 전체공개 22번 포트

저희 프로젝트는 GitHub Actions를 통해 CICD를 진행했습니다. 즉, GitHub Actions환경에서 API 및 NGINX 이미지를 빌드한 후, NCR(레지스트리)로 푸시합니다.

다만 이제 문제는 GitHub Actions Runner의 **퍼블릭 IP가 매번 바뀐다는 점에 있었습니다.** 따라서 보안을 위해 설정해 둔 NCP의 ACG에서 22번 포트를 0.0.0.0/0 으로 전체공개 설정해주었습니다. 

그 결과… 저희 서비스가 자동화 공격의 피해자가 될…뻔…! 했습니다.
<img width="1158" height="1246" alt="image" src="https://github.com/user-attachments/assets/73b73ab5-0aec-45cd-808c-bb8a234a4dde" />

ssh 기본포트가 22인 만큼 무분별한 공격의 1순위 타겟이 22포트가 된다고 합니다. 실제로 이 포트를 다른 임의 번호로 바꾸는 것만 해도 자동화 공격의 대부분을 막을 수 있다고 합니다..!

하지만, 그럼에도 임의 포트로 전체 접근을 허용해야 하니, 마냥 좋은 방식이라고 할 순 없습니다. 

## 🎯 해결 방법: ACG 동적 제어

ncp 관련 22 포트 막는 방법을 찾아보면서 많은 자료를 찾을 수 있었습니다. 그 중에서 NCP가 아래와 같은 방식으로 외부 ACG 설정을 허용한다는 것을 확인했습니다.

<img width="1852" height="1224" alt="image" src="https://github.com/user-attachments/assets/df92cb9d-244d-4cd4-b697-767a457e6671" />

> **GitHub Actions 워크플로우 안에서 "현재 실행 중인 Runner의 공인 IP"를 알아낸 뒤, NCP API를 호출하여 해당 IP를 ACG에 일시적으로 추가하고, 배포가 끝나면 삭제하도록 하고자 했습니다.**
> 

## 🛠️ 외부 ACG 설정 방법

1. **NCP CLI 설치** :`actions/cache`를 사용하여 한 번 다운로드한 파일을 재사용
2. **NCP CLI 인증 정보 설정:** Access Key와 Secret Key를 이용한 인증
    
<img width="1234" height="700" alt="image" src="https://github.com/user-attachments/assets/41f22389-8ad5-4f65-8293-02d1787de101" />

3. 22번 포트 일시적 허용
<img width="1414" height="918" alt="image" src="https://github.com/user-attachments/assets/3bda9da4-7d54-4999-a227-556f2838f21f" />

- 예시 코드

```
ncloud vserver addAccessControlGroupInboundRule --regionCode KR --vpcNo ***04 --accessControlGroupNo ***63 --accessControlGroupRuleList "protocolTypeCode='TCP', ipBlock='***.***.0.0/0', portRange='22'"
```

4. **SSH 접속 후,  업무 수행**
5. **22번 포트 다시 차단**

## 📄 NCP CLI 기반 GitHub Actions 배포 자동화 트러블슈팅

### 1. NCP CLI 다운로드 및 파일 구조 최적화

- **기존 문제**: 공식 홈페이지의 '다운로드' 버튼 링크는 세션/쿠키 정보가 필요해 `wget`이나 `curl`로 직접 받을 경우 404 에러나 300바이트짜리 에러 파일이 생성
- **에러 원인**: 브라우저 기반의 동적 다운로드 주소를 사용했기 때문.
- **해결 방법**: 직접 외부 인터넷에서 접근 가능한 **공식 정적 API 주소**(`https://www.ncloud.com/api/support/download/files/cli/...`)를 확보하여 다운로드

### 2. CLI 인증 설정 (Manual Configuration)

- **기존 문제**: `./ncloud configure set ...` 명령어가 실패하며 `Expected a command, got set` 에러 발생.
- **에러 원인**: NCP CLI 버전(1.1.27)에 따라 명령어 문법이 다르거나, 비대화식(Non-interactive) 환경인 GitHub Actions에서 대화형 설정 명령어가 정상 동작하지 않음.
- **해결 방법**: 명령어를 통하지 않고, CLI가 내부적으로 참조하는 **설정 파일(`~/.ncloud/configure`)을 직접 생성**.
    
    ```bash
    mkdir -p ~/.ncloud
    echo "[DEFAULT]" > ~/.ncloud/configure
    echo "ncloud_access_key_id = ${{ secrets... }}" >> ~/.ncloud/configure
    ```
    
- **이유**: CLI 버전이나 문법 변화에 영향을 받지 않는 방법

### 3. ACG 규칙 파라미터 파싱 (Quoting & Formatting)

- **기존 문제**: `wrong parameters` ,  `credentials are not set` 에러 발생.
- **에러 원인**: `-accessControlGroupRuleList` 내부에 들어가는 콤마(`,`)와 따옴표(`'`)가 쉘 스크립트 실행 과정에서 꼬이거나, 콤마 뒤의 공백을 CLI가 잘못된 인자로 인식함.
- **해결 방법**:
    1. **변수화**: 룰 리스트 문자열을 `RULE` 변수에 미리 담아 따옴표 중첩을 단순화함.
    2. **공백 제거**: `ipBlock='...',portRange='...'`와 같이 콤마 사이의 공백을 제거하여 파싱 오류 방지.
    3. **순서 고정**: `ncloud <service> <action>` 뒤에 파라미터를 배치하여 명령어 인식을 명확히 함.

### 4. ACG의 상태 불일치

`Add` 단계는 성공했는데 `Remove` 단계에서 에러 발생
<img width="1122" height="972" alt="image" src="https://github.com/user-attachments/assets/5347ac12-be48-416b-a775-c6bffc3e83a8" />

<img width="2048" height="313" alt="image" src="https://github.com/user-attachments/assets/1f3222b7-c4f4-42d5-8035-b663da2dbffe" />

inbound 규칙 자체는 잘 생성된 걸 확인할 수 있었다. 

⇒ **`sleep 10`** 추가. 수동으로 규칙을 수정하거나 앞선 스텝에서 발생했던 ACG의 '설정 잠금(Lock)' 상태가 풀릴 시간 확보

### 5. CLI 캐싱 설정
CLI를 다운받는데, 시간이 너무 오래걸렸습니다.그래서, `actions/cache`를 사용하여 한 번 다운로드한 파일을 재사용하기로 했습니다. 

```bash
      - name: Cache NCP CLI
        id: cache-ncp-cli
        uses: actions/cache@v4
        with:
          path: |
            ncloud_cli.zip
            CLI_*
          key: ${{ runner.os }}-ncp-cli-1.1.27
```

### 😊 마치며

“CLI를 이용해 ACG를 원격 설정하는 게 마냥 옳은 방법이다”라고는 못 할 것 같습니다. CLI 설치도 그렇고 ACG 상태 불일치에 의한 **`sleep 10`** 추가도 그렇고… 조금 더 현명한 다른 방법이 있지 않을까 싶긴 합니다. 하지만, 개발 마무리 기간이 얼마 남지 않았기도 하고 아래 CD 과정에서도 볼 수 있다싶이, 전체 CD 과정에서 ACG 원격 설정과 관련된 작업은 오직 21초입니다. (~~10초는… **`sleep 10`**~~ ) 

전체 소요 시간이 4m59s임을 생각하면 **전체 CD 과정에서 약 7%가 ACG 설정에 소요**되고 있습니다. 이정도는 보안을 위해 감수할 만한 오버헤드로 판단됩니다.

<img width="2048" height="1287" alt="image" src="https://github.com/user-attachments/assets/8c42a49e-4b35-40e0-8c9d-24413873945d" />
