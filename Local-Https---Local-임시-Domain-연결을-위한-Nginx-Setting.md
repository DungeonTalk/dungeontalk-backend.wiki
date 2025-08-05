<html>
<body>

## Local Https + Local 임시 Domain 연결을 위한 Nginx Setting 

* Poc 테스팅 당시 구현한 기록 정리 : https://spectacular-whimsey-ef1.notion.site/242aac0fec0d80b1b660c01d3d6e220a?source=copy_link
* 이 프로젝트에서 구현 기록 정리: https://honored-paradox-fcc.notion.site/Local-Https-Domain-Nginx-245ac63f126080cc8770db86f63aafc7?source=copy_link
<hr>

# Local Https Local 임시 Domain 연결을 위한 사전 준비

## 1. 먼저 `mkcert` 를 설치한다 .
이때, 주의할 점은 관리자 권한으로 설치한다는 것이다.   
(저의 경우 Powershell의 관리자 권한으로 실행을 했습니다)
```jsx
brew install mkcert      # Mac
sudo apt install mkcert  # Ubuntu
choco install mkcert     # Windows
```

## 2. 그 다음 루트 CA를 설치합니다. 
```
mkcert -install
```
그러면 로그가 다음과 같이 뜰 것이고, warning이 있지만 무시해도 되는 경고입니다. 
```
rsy@DESKTOP-GCO7LHS MINGW64 ~/IdeaProjects/f6-poc/poc (master)                                                                                                                      
$ mkcert -install
Created a new local CA 💥
The local CA is now installed in the system trust store! ⚡️
ERROR: failed to execute "keytool -importcert": exit status 1

Warning: use -cacerts option to access cacerts keystore
Certificate was added to keystore
keytool error: java.io.FileNotFoundException: C:\Program Files\Java\jdk-17\lib\security\cacerts (�׼����� �źεǾ����ϴ�)

```


# 본격적인 DungeonTalk-backend에서 Local Https + Domain 세팅 과정
<h3>1. 임시 도메인 “<a href="http://api.dt.com/">api.dt.com</a>”에 대한 인증서와 키 발급</h3>
<p>루트 디렉토리에서 다음 명령어를 입력한다.</p>
<pre><code class="language-jsx">mkcert api.dt.com
</code></pre>
<p>이는 <a href="http://api.dt.com/">api.dt.com</a> 도메인에 대한 인증서와 키를 발급 받겠다는 명령어다.</p>
<p>이후 이런 로그가 나옵니다.</p>
<pre><code class="language-jsx">rsy@DESKTOP-GCO7LHS MINGW64 ~/IdeaProjects/dungeontalk/dungeontalk-backend (main)                                                                                                   
$ mkcert api.dt.com
Note: the local CA is not installed in the Java trust store.
Run &quot;mkcert -install&quot; for certificates to be trusted automatically ⚠️

Created a new certificate valid for the following names 📜
 - &quot;api.dt.com&quot;

The certificate is at &quot;./api.dt.com.pem&quot; and the key at &quot;./api.dt.com-key.pem&quot; ✅

It will expire on 4 November 2027 🗓

</code></pre>
<p><code>mkcert</code>를 이용해 <code>api.dt.com</code> 도메인을 위한 <strong>로컬 SSL 인증서</strong>를 성공적으로 생성하였다는 의미 입니다.</p>
<p>이렇게 되면 루트 디렉토리 아래에 다음 두개의 pem 키가 생성 됩니다.</p>

<img width="491" height="796" alt="image" src="https://github.com/user-attachments/assets/a2aecabb-6862-473a-b8cc-e27c7c0b6124" />

<p>관리를 용이하게 하기 위해서 제가 만든 Nginx&gt;certs 디렉토리 안쪽으로 이동을 시켜줍니다.</p>

<img width="483" height="263" alt="image" src="https://github.com/user-attachments/assets/79c8e952-c5c3-4187-851d-9eee9c17b75b" />


<p>이렇게 이동을 시켜주시면 되겠습니다!</p>
<h3>2. 로컬 임시 도메인을 본인 컴퓨터의 host 파일에 추가를 해줍니다.</h3>
<p>우리만의 도메인을 추가하려면, host라는 파일을 수정을 해야 한다.</p>
<p>host파일의 경로는 이곳에 있습니다.</p>

운영체제 | hosts 파일 경로
-- | --
Windows | C:\\Windows\\System32\\drivers\\etc\\hosts
macOS/Linux | /etc/hosts


<pre><code class="language-jsx">127.0.0.1 api.dt.com
</code></pre>
<p>위 코드 한 줄만 host 파일 안에  “관리자 권한”으로 들어가서 수정을 해야 합니다.</p>

<p>&lt;꼭 저장까지 해 주세요!!! &gt;</p>
<h3>제대로 로컬 도메인이 적용되었는지 테스트</h3>
<p>powershell에 들어가서 다음 명령어를 실행합니다</p>
<pre><code class="language-jsx">ping api.dt.com
</code></pre>
<p>우리 도메인에 ping을 찍어 보는 것입니다.</p>
<p>그럼 다음과 같이 반환이 되는데,</p>
<pre><code class="language-jsx">PS C:\\Users\\rsy&gt; ping api.dt.com

Ping api.dt.com [127.0.0.1] 32바이트 데이터 사용:
127.0.0.1의 응답: 바이트=32 시간&lt;1ms TTL=128
127.0.0.1의 응답: 바이트=32 시간&lt;1ms TTL=128
127.0.0.1의 응답: 바이트=32 시간&lt;1ms TTL=128
127.0.0.1의 응답: 바이트=32 시간&lt;1ms TTL=128

127.0.0.1에 대한 Ping 통계:
    패킷: 보냄 = 4, 받음 = 4, 손실 = 0 (0% 손실),
왕복 시간(밀리초):
    최소 = 0ms, 최대 = 0ms, 평균 = 0ms
</code></pre>
<p>여기서 확인 할 것은 가장 첫번째 줄의 로그입니다.</p>
<pre><code class="language-jsx">Ping api.dt.com [127.0.0.1] 32바이트 데이터 사용:
</code></pre>
<p>이것은 우리의 <a href="http://api.dt.com">api.dt.com</a> 도메인에 ping을 찍었고, 이는 127.0.0.1 즉, 우리 로컬 컴퓨터에 ping을 실행했다는 의미 입니다.</p>
<p>127.0.0.1이라는 주소가 나오면 성공입니다.</p>

# Local에 Domain과 https가 잘 적용되었는지 test
이는 제가 임시로 우리 resources 아래 static아래에 NginxTest.html 파일을 구현해놨습니다.    
프로젝트를 실행시키고 브라우저에 다음 주소를 입력하여 NginxTest.html 화면이 잘 뜨면 성공입니다.    
https://api.dt.com/NginxTest.html 
다음과 같이 화면이 조회되면 성공입니다. 

<img width="436" height="185" alt="image" src="https://github.com/user-attachments/assets/d849c5f0-5b8e-4d59-911c-23b5b840af3d" />




