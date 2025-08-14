
## 도식도 
- 간편 도식도 
<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/983b24b6-116d-4b4f-86e9-7621d90e30d3" />

- 세부 도식도 
<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/e00655bb-30d9-49e3-b15c-57e5acfbdace" />

## 방어 로직 정리 
### 1. Delay 방어 
로그인 실패 시, 응답에 Delay를 줌으로써 봇의 공격 효율을 감소 
(봇은 기본적으로 1초에 수백~수천번의 공격을 가함)

-> 문제점 : 언젠가는 자동화 봇이 뚫음

### 2. Cool Down 방어 
로그인 5회 이상 실패 시, 10분간 계정 정지 
(Delay 방어의 보안점 보안)

-> 단일 계정 공격은 막아주지만, 다 계정 공격에 대한 방어 취약

### 3. 공격자 IP 자체 차단 방어 
1분에 20번 이상 로그인 시 10분 간 계정 정지

-> 다 계정 공격 방어




### 결과 사진 
1회 실패 - 1초 Delay 방어
![](https://velog.velcdn.com/images/rsy991225/post/16e8b419-a295-4ade-9a84-9d4684cde51e/image.png)
2회 실패 - 2초 Delay 방어
![](https://velog.velcdn.com/images/rsy991225/post/e851e8c7-d397-410b-85ea-c7b8f33e677b/image.png)
3회 실패 - 4초 Delay 방어 
![](https://velog.velcdn.com/images/rsy991225/post/0041a193-38af-4691-aa4d-d4ed57a6091e/image.png)
4회 실패 - 8초 Delay 방어 
![](https://velog.velcdn.com/images/rsy991225/post/3d99fa8e-55ae-4833-909a-357d63b82fe6/image.png)
5회 실패 - 10분 Cool Down 
![](https://velog.velcdn.com/images/rsy991225/post/60533257-1318-4911-8123-bef92f2ee60f/image.png)

5회 실패 시 - 정상 로그인 시도 : 실패  
![](https://velog.velcdn.com/images/rsy991225/post/2ce663c4-5e69-4e1c-ad62-e36631841f07/image.png)

10분 뒤 정상 로그인 - Login Success
![](https://velog.velcdn.com/images/rsy991225/post/6a4f7f89-3a7b-452d-9e05-bc163d740a01/image.png)

공격자 IP 자체 차단 - 해당 IP에서는 정상 로그인도 안됨
![](https://velog.velcdn.com/images/rsy991225/post/07ed2ec1-aac1-4849-a104-9f02e32c3821/image.png)

