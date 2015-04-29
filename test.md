## 음성검색 STB - 음성검색 모듈 동작방식
UHD 음성검색은 UNIX - DOMAIN 소켓으로 음성 데이터를 받습니다.

소켓은 시스템의 명령 전달용 소켓(REQ), 데이터 통신 소켓(PCM) 을 사용합니다.

<img src="https://www.lucidchart.com/publicSegments/view/55404472-fb80-4058-9633-0c7e0a004a17/image.png" width="700px"/>


## 소켓 포트

소켓 포트로는 File System 을 이용합니다.
각 포트는 다음과 같습니다. 

```java
private final String REQ_SOCKET_PORT = "/data/misc/bluetooth/pcmdata_req";
private final String PCM_SOCKET_PORT = "/data/misc/bluetooth/pcmdata";
```



## REQ 소켓 연결 및 사용 

음성검색 모듈 측에서 REQ 소켓을 연결하는 코드는 다음과 같습니다. 
```java

localReqSocket = new LocalSocket(LocalSocket.SOCKET_DGRAM);
localReqSocket.connect(new LocalSocketAddress(REQ_SOCKET_PORT,
					LocalSocketAddress.Namespace.FILESYSTEM));

```

REQ 소켓으로 전달가능한 명령은 음성검색 요청, 음성전달 중지 2가지 명령입니다.
각 명령은 1 byte 에 데이터 0, 1 을 전달합니다.

|명령|전달값|
|----|----|
|음성데이터 전달 시작| 1(정수) |
|음성데이터 전달 중지| 0(정수) |

음성데이터 전달 시작하는 명령에 대한 코드는 다음과 같습니다.

```java
localReqSocket.getOutputStream().write(1);
localReqSocket.getOutputStream().flush();
```

반대로 음성검색 전달을 중지하는 코드는 다음과 같습니다.

```java
localReqSocket.getOutputStream().write(0);
localReqSocket.getOutputStream().flush();
```


## PCM 소켓 연결 
localReqSocket 을 통해 음성 데이터 전달 시작을 요청 후 PCM 소켓을 바인드하여 UDP 로 데이터를 읽습니다. 

```java
localPcmSocket = new LocalSocket(LocalSocket.SOCKET_DGRAM);
localPcmSocket.bind(new LocalSocketAddress(PCM_SOCKET_PORT, LocalSocketAddress.Namespace.FILESYSTEM));

// 3초간 데이터 없는 경우 중지
localPcmSocket.setSoTimeout(3000);

// PCM_SOCKET_PORT 에서 음성데이터 읽음
n_read = localPcmSocket.getInputStream().read(b_buff);
```

음성데이터 전달 시작 명령을 보내면 PCM_SOCKET_PORT 로 음성 데이터가 10초간 전달됩니다. 또 음성데이터가 3초간 없는 경우 음성이 없는 것으로 간주하고 음성데이터 입력을 종료합니다.
