**✨ BagEasy 서비스에서 **채팅기능** 구현에 사용된 기술을 소개합니다 ✨**
<br/>
<br/>

# ✔️  개발 환경
**SockJs**와 **StompJs** 라이브러리를 이용했습니다.

- SockJS는 웹 브라우저와 웹 서버 간에 실시간 양방향 통신을 가능하게 하는 JavaScript 라이브러리입니다. SockJs는 웹 소켓(WebSocket)이 지원되지 않는 브라우저에서도 실시간 통신을 구현할 수 있도록 합니다.
- StompJS는 웹 브라우저와 웹 서버 간에 실시간 메시징 프로토콜인 STOMP(Stomp Over WebSocket)를 사용하여 통신하는 JavaScript 라이브러리입니다. STOMP는 웹 소켓 위에서 동작하는 메시징 프로토콜로, 메시지 기반 통신을 간편하게 처리할 수 있도록 설계되었습니다.
<br/>

# ✔️ 웹소켓 통신 과정
웹소켓 통신의 전반적인 과정은 다음과 같습니다. <br/>
-> 클라이언트를 생성하고 서버에 웹소켓 연결을 요청합니다. 연결이 완료되면 클라이언트는 메세지를 수신할 주소를 구독하고, STOMP프로토콜을 통해 메세지를 교환합니다. <br/>
<br/> 위 과정을 코드와 함께 구체적으로 살펴보겠습니다. 코드마다의 주석을 잘 참고해주세요.
<br/>

## 1. 클라이언트 생성, 연결 및 구독
```javascript
export const connectClient = (roomId, onNewMessage) => {
  stompClient = Stomp.over(() => {
    //클라이언트 생성
    const sock = new SockJS("https://server.bageasy.net/chat");
    return sock;
  });
  //클라이언트 연결
  stompClient.connect(
    {
      Authorization: `${token}`,
      roomId: roomId,
    },
    () => {
      //웹소켓 연결이 완료되면 아래 명령을 실행합니다. 
      //메세지를 수신할 서버주소를 구독합니다.
      stompClient.subscribe(
        `/topic/group/${roomId}`,
        //구독한 서버에서 메세지를 받으면 아래 onMessage 함수를 실행합니다. (다음 과정에서 설명)
        data => onMessage(data, onNewMessage),
        {
          Authorization: `${token}`,
        },
      );
    },
  );
};

//클라이언트 웹소켓 연결 끊기
export const disconnectClient = () => {
  stompClient.deactivate();
};
```
<br/>

채팅방에 처음 접속 했을 때 위의 connectClient 함수를 호출하여 채팅을 위한 웹소켓 통신 환경을 구축합니다. <br/> 채팅방을 나가는 등의 이유로 언마운트가 될 때 disconnectClient 함수를 호출하여 웹소켓 통신을 종료합니다.
```javascript
useEffect(() => {
    //클라이언트 생성 및 연결
    connectClient(roomId, onNewMessage);

    //언마운트시 웹소켓 연결 끊기
    return () => disconnectClient();
  }, []);

```
<br/>

추가로, 모바일에서 실행중이던 웹을 백그라운드로 내렸다가 다시 포그라운드로 불러왔을때 웹소켓 연결이 끊어지는 이슈를 아래와 같이 해결했습니다. <br/>
```javascript
 function handleVisibilityChange() {
    if (document.visibilityState === "visible") {
      // 웹 앱이 포그라운드로 돌아왔을 때 소켓 재연결 요청
      connectClient(roomId, onNewMessage);
    }
  }

useEffect(() => {
    document.addEventListener("visibilitychange", handleVisibilityChange);

    return () => {
      document.removeEventListener("visibilitychange", handleVisibilityChange);
    };
  }, []);

```
<br/>

## 2. 메세지 수신

```javascript
 //서버에서 메세지 받으면 실행하는 함수 onMessage (서버의 broadcast로 상대가 보낸 메세지 뿐만 아니라 자신이 보낸 메세지도 다시 한번 수신합니다.)
 const onMessage = (data, onNewMessage) => {
  if (data.body) {
    const newMessage = JSON.parse(data.body);
    const myNickname = localStorage.getItem("myNicknameForChat");
    if (newMessage.contentType === "talk") {
      //받은 메세지가 talk 타입이면 post요청을 보내 DB에 메세지를 저장합니다. (송수신인 둘다 post요청을 보내기에 메세지의 중복 저장은 백엔드에서 처리했습니다.)
      newMessage.callbackNickname = myNickname;
      saveMessage(newMessage); //post 요청 (아래에 함수 코드 첨부)

      //mine 프로퍼티 추가해서 리덕스 저장 (아래에 리덕스 코드 및 설명 첨부)
      newMessage.mine = true;
      if (newMessage.nickname !== myNickname) newMessage.mine = false;

      onNewMessage(newMessage); //리덕스 저장
    } else {
      //notice 메세지 처리
      //alert("got empty message");
    }
  }
};
```
<br/>

**리덕스**를 이용한 실시간 메세지 렌더링 & DB 저장을 위한 post 요청 함수
```javascript
//DB에 저장된 채팅 내역은 채팅방에 접속 했을 때 1회 get해오며, 이외의 실시간 메세지 교환 내역은 리덕스를 이용해 화면에 렌더링 하도록하여 DB 접근을 최소화했습니다.
const onNewMessage = newMessage => dispatch(addNewMessage(newMessage));

//메세지 저장 액션함수
export const addNewMessage = newMessage => {
  return {
    type: "ADD_MESSAGE",
    newMessage,
  };
};

//리듀서
const initialState = {};
export const reducer = (state = initialState, action) => {
  switch (action.type) {
    case "ADD_MESSAGE":
      return action.newMessage;

    default:
      return state;
  }
};

//서버에서 받은 newMessage 디비 저장용 post 요청
export const saveMessage = async newMessage => {
  try {
    await client.post(`chatrooms/callback`, newMessage);
  } catch (err) {
    console.log("에러 발생", err);
  }
};
```

## 3. 메세지 전송

```javascript
//content에 텍스트 또는 이미지를 넣어 정해진 주소로 메세지를 전송합니다. 
export const publishMessage = (roomId, isImage, message) => {
  if (!stompClient.connected) {
    return;
  }
  
  stompClient.send(
    "/app/message",
    {
      Authorization: `${token}`,
    },
    JSON.stringify({
      roomId: roomId,
      contentType: "talk",
      type: isImage,
      content: message,
    }),
  );
};

```

<br/>
추가로, 기존 이미지의 용량 문제로 전송이 어려워 전송이 불가한 이슈를 다음과 같이 해결했습니다. <br/>
browser-image-compression 라이브러리를 이용하여 이미지 파일을 1MB 이하의 크기로 압축한 뒤, BASE 64로 인코딩하여 전송했습니다.

```javascript
  const sendImg = async () => {
    //이미지파일 1MB이하로 압축
    const options = {
      maxSizeMB: 1,
      useWebWorker: true,
    };
    try {
      const compressedFile = await imageCompression(imgFile, options);
      //BASE64로 인코딩한 뒤 전송
      const compressedreader = new FileReader();
      compressedreader.readAsDataURL(compressedFile);
      compressedreader.onloadend = () => {
        publishMessage(roomId, 1, compressedreader.result);
      };
      setPreviewImg();
      setImgFile();
    } catch (err) {
      alert("파일 사이즈가 너무 커서 전송할 수 없습니다.");
    }
  };
```



시연 움짤 첨부


