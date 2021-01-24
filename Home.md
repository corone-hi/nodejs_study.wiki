# window powershell에서 pm이 작동되지 않을 때

```
error message

webpack : 이 시스템에서 스크립트를 실행할 수 없으므로 C:\Users\shimk\AppData\Roaming\npm\webpack.ps1 파일을 로드할 수 없습니다. 자세한 내용은 about_Execution_Policies(https://go.microsoft.com/fwlink/?LinkID=135170)를 참조
하십시오.
위치 줄:1 문자:1
+ webpack
+ ~~~~~~~
    + CategoryInfo          : 보안 오류: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess

```
 
1. windows PowerShell 프로그램을 관리자 권한으로 실행합니다.

2. Get-ExecutionPolicy 명령어를 작성하면 본인의 권한? 상태가 보여집니다.

3. 권한이 RemoteSigned 가 아니라면 Set-ExecutionPolicy RemoteSigned 를 입력

4. Get-ExecutionPolicy 명령어로 다시 한번 확인 하면 RemoteSigned로 변경 확인.


# pm2 기본 사용법

[pm2 basic](https://www.deok.me/entry/NodeJS-pm2-%EB%A5%BC-%ED%86%B5%ED%95%98%EC%97%AC-NodeJS-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)


# npm

### npm 모듈 사용하기

```
npm init
// 내 애플리케이션을 npm으로 관리할 수 있도록하는 절차 시작
```
* 엔터를 입력 시 자신의 애플리케이션 폴더의 이름이 패키지의 이름이 된다.

```
npm install -g //global 컴퓨터 전역에서 사용가능하도록 
npm install -S //현재 패키지(프로젝트)에서만 사용하도록 
```

<span style="color:blue"> 보안상의 senitizer </span>

```
npm i sanitize-html
```
<https://www.npmjs.com/package/sanitize-html>

- <script>태그를 이용하여 xss 공격을 예방할 수 있다.

<span style="color:red">붉은 색</span>