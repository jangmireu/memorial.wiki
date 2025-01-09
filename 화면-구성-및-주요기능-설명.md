## 화면 구성 목차

1. 로그인
2. 메인화면 기능
3. 로그아웃


## 1. 로그인

![로그인](https://github.com/user-attachments/assets/55d92adb-bb37-43e2-bdf1-f2d570afc735)

### 로그인 로직
  
#### 1. Authorization Code를 서버로 전달
+ 클라이언트에서 전달된 인증 코드를 추출합니다. 이후 이 코드를 사용해 액세스 토큰을 요청합니다.
```
const { code } = await req.json();
```
#### 2. 액세스 토큰 요청 및 발급
+ Authorization Code를 사용해 카카오 API에서 액세스 토큰을 요청합니다.
+ 반환된 응답(tokenData)에서 액세스 토큰을 추출합니다.
+ 요청 실패 시 오류를 반환합니다.
```
const tokenResponse = await fetch("https://kauth.kakao.com/oauth/token", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded;charset=utf-8" },
  body: new URLSearchParams({
    grant_type: "authorization_code",
    client_id: REST_API_KEY,
    redirect_uri: REDIRECT_URI,
    code: code,
  }),
});
const tokenData = await tokenResponse.json();
if (tokenData.error) {
  return NextResponse.json({ success: false, error: tokenData.error_description }); // 오류 처리
}

```
#### 3. 사용자 정보 요청
+ 발급받은 액세스 토큰을 사용하여 카카오 API에서 사용자 정보를 요청합니다.
+ 응답에는 사용자 ID, 닉네임, 이메일 등의 정보가 포함됩니다.
```
const userInfoResponse = await fetch("https://kapi.kakao.com/v2/user/me", {
  method: "GET",
  headers: {
    Authorization: `Bearer ${tokenData.access_token}`, // 발급받은 액세스 토큰
    "Content-Type": "application/x-www-form-urlencoded;charset=utf-8",
  },
});
const userInfo = await userInfoResponse.json();
```
#### 4. 사용자 정보 또는 오류를 응답
+ 요청 성공 시 사용자 정보를 클라이언트로 반환합니다.
+ 요청 중 오류가 발생할 경우, 실패 응답과 오류 메시지를 반환합니다.
```
return NextResponse.json({
  success: true,
  user: userInfo, // 사용자 정보를 반환
});
```


## 2. 메인화면 기능

### 로그인 완료 후 메인화면
![메인화면](https://github.com/user-attachments/assets/e78df184-5f9f-4743-9516-2ebc4b35fd0d)

### 추모하기
![추모하기 버튼](https://github.com/user-attachments/assets/45b5d50a-7837-4d40-9d57-4ee70ee2854d)

### 다크모드
![다크모드](https://github.com/user-attachments/assets/0f9800cc-8435-4d80-9ae2-bd179aa397b7)

### 공유하기
![공유하기](https://github.com/user-attachments/assets/cf117fdd-b423-4727-bc1f-7b212d9c24a1)

### 합동분향소 
![합동분향소 버튼 눌렀을때](https://github.com/user-attachments/assets/4a3ab832-98ab-4bbc-8923-7a759d05b411)


## 3. 로그아웃

![로그아웃](https://github.com/user-attachments/assets/e11c377b-b15f-43c1-a2a4-bbc904b82de2)

### 로그아웃 로직

1.  사용자가 로그아웃을 클릭 시 handleLogout 함수실행
2.  handleLogout 함수는 로그아웃 URL로 브라우저를 리다이렉트
3.  카카오 서버에서 로그아웃 처리가 완료되면, 사용자는 설정된 LOGOUT_REDIRECT_URI로 이동

```
const handleLogout = () => {
  const REST_API_KEY = "e1bc3c4db3a86b3b347d08cef1f2a65c";
  const LOGOUT_REDIRECT_URI = "https://jpmemorial-project.vercel.app/login";
  const logoutURL = `https://kauth.kakao.com/oauth/logout?client_id=${REST_API_KEY}&logout_redirect_uri=${LOGOUT_REDIRECT_URI}`;
  
  window.location.href = logoutURL; // 로그아웃 요청 전송
};
```
