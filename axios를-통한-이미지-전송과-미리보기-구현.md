# axios를 통한 이미지 전송과 미리보기 구현

- BagEasy 양도글 작성페이지에서 구현한 기능은 크게 아래 2가지이다
    - json 형식의 텍스트데이터와 이미지 데이터를 함께 post 방식으로 보내기
    - 사용자가 선택한 이미지를 미리보기 형식으로 나타내기
<br>
<p align="center">
<img src="https://github.com/EFUB-SURFERS/BagEasy-front/assets/113344660/bf30aa8b-6e38-4cca-9901-311a212201c5" width="30%" height="30%" />
</p>
<br>

### 1. json 형식의 텍스트 데이터와 이미지 데이터를 함께 post 방식으로 보내기

API 명세서
<p align="center">
<img src="https://github.com/EFUB-SURFERS/BagEasy-front/assets/113344660/204b4062-f057-4e58-8313-a502f762598e" width="60%" height="60%" />
</p>

```jsx
const [formData, setFormData] = useState({
    //전송할 텍스트 데이터
    uni: "",
    title: "",
    price: "",
    content: "",
  });

```


- key가 dto로 지정된 postTitle, postContent, price, schoole은 formData로 함께 선언했다.<br>

```jsx
<Images>
    {imgFile.length > 0 ? (
    <Check className="check" src={greenspot} />
    ) : (
    <Check className="check" src={redspot} />
    )}
    <AddBtn for="file">
       <p>+</p>
    </AddBtn>
    **<input
       type="file"
       name="file"
       accept="image/*"
       ref={imgRef}
       id="file"
       onChange={saveImgFile}
       multiple
     />**
     {imgFile.length > 0 ? (
        imgFile.map((file, index) => (
            <img key={index} src={URL.createObjectURL(file)} />
        ))
      ) : (
        <img src={emptyimage} />
      )}
</Images>
```



- 이미지 파일을 입력받을 수 있게 input태그를 사용했고,  `accept` 속성을 줘서 이미지 파일만 업로드 가능하게 제한했다.
- `multiple`을 통해 다중 파일 선택이 가능하도록 했다.
<br>

```jsx
// 이미지 업로드시 미리보기 데이터와 이미지 전송 데이터를 저장하는 코드

const imgRef = useRef();**

const saveImgFile = e => {
    const fileArr = imgRef.current.files; 
    const limitedFileArr = Array.from(fileArr).slice(0, 10);**  // 미리보기 개수 최대 10개로 제한
    **setImgFile(prevImgFile => [...prevImgFile, ...limitedFileArr]); //미리보기 데이터
    setFormData(prevData => ({ ...prevData, imgData: imgFile })); //이미지 전송 데이터
};
```



- input 핸들링을 위한 `useRef()` 참조 객체를 선언한다.
- <input>에 ref prop으로 imgRef를 전달한다.
    - imgRef의 current 속성을 통해서 <input>엘레먼트에 접근할 수 있다.
- `onChange` prop으로 saveImgFile 함수를 불러온다.
- 함수 안에서 imgRef 참조 객체에 접근한다. current.files로 필요한 데이터를 fileArr에 저장한다.
    - 이 때 url을 따로 변환해주는 게 아닌 받은 이미지 파일을 그대로 넘겨줘야 한다.
- setFormData를 이용해 formData에 imgFile을 추가시킨다.

<br>

```jsx
const handleRegisterButtonClick = async () => {
    const { uni, title, price, content, imgData } = formData;
    if (isNaN(price)) {
      alert("가격에는 숫자만 입력해 주세요.");
      return;
    }

    if ( imgFile.length > 0 && uni && title && price && content) {
      try {
        let data = {
          postTitle: title,
          postContent: content,
          price: price,
          school: uni,
        };

        const formData = new FormData();

        for (let i = 0; i < imgFile.length; i++) {
          //순환문을 이용해서 이미지 배열 담기
          formData.append("image", imgFile[i]);
        }

        formData.append(
          "dto",
          new Blob([JSON.stringify(data)], { type: "application/json" }),
        );

        const res = await createPost(formData);
        const postId = res.postId;

        alert("게시글이 등록되었습니다.");
        navigate(`/detail/` + postId); //등록 완료 후 해당글 상세페이지로 이동

      } catch (err) {
        console.log("error", err);
      }
    } else {
      alert("내용을 모두 채운 후 다시 등록해 주세요.");
    }
};
```



- 모든 데이터(imgFile, uni, title, price, content)가 있을 경우 등록 시도 → 그렇지 않으면 alert을 통해 모든 내용 입력을 유도했다.
- `axios.post`는 그냥 사용하면 form 데이터 형식을 사용할 수 없기 때문에 `new FormData()`를 이용해야 한다.
- 이미지의 경우 다중 업로드가 가능했기 때문에 순환문을 사용해서 이미지 배열을 담아야 한다.
- 이미지를 제외한 나머지 텍스트 정보는 Blob을 활용하여 type을 `application/json`으로 바꿔주고 formData에 넣어줬다.
- 최종 formData을 서버로 보내고, 응답값으로 postId를 받아온다. 이 postId를 이용해서 게시글이 성공적으로 등록되면 해당 게시글로 이동하게 한다.

<br><br>


***

<br><br>
### 2. 사용자가 선택한 이미지를 미리보기 형식으로 나타내기

```jsx
const [imgFile, setImgFile] = useState([]); //미리보기 이미지 데이터

const imgRef = useRef();

const saveImgFile = e => {
    const fileArr = imgRef.current.files; 
    const limitedFileArr = Array.from(fileArr).slice(0, 10);  // 미리보기 개수 최대 10개로 제한
    setImgFile(prevImgFile => [...prevImgFile, ...limitedFileArr]); //미리보기 데이터
    setFormData(prevData => ({ ...prevData, imgData: imgFile })); //이미지 전송 데이터
};
```



- `1번 json 형식의 텍스트 데이터와 이미지 데이터를 함께 post 방식으로 보내기` 와 차별화되는 점은 내가 미리 보기할 이미지의 src와 file은 각각 다른 형태여야 한다는 점이다. 전송할 file의 경우 서버에 보낼 수 있는 이미지 데이터여야하고, 미리보기할 src의 경우는 사용자에게 이미지를 보여주기만 하면 된다. 따라서 이 두 state를 구분해서 1번에서 살펴본 이미지 전송 state는 setFormData로 구현했고, 이미지 미리보기에 쓰일 state는 setImgFile로 구현했다.
- imgFile의 경우 배열로 받아 처리할 수 있게 중괄호를 추가했다.
- 최대개수까지 제한한 limitedFileArr을 setImgFile을 통해 imgFile state에 담았다.

<br>

```jsx
<Images>
    {imgFile.length > 0 ? (
    <Check className="check" src={greenspot} />
    ) : (
    <Check className="check" src={redspot} />
    )}
    <AddBtn for="file">
       <p>+</p>
    </AddBtn>
    <input
       type="file"
       name="file"
       accept="image/*"
       ref={imgRef}
       id="file"
       onChange={saveImgFile}
       multiple
     />
     **{imgFile.length > 0 ? (
        imgFile.map((file, index) => (
            <img key={index} src={URL.createObjectURL(file)} />
        ))
      ) : (
        <img src={emptyimage} />
      )}**
		</Images>
```

<br>

- 삼항연산자를 사용해 imgFile에 데이터가 들어가 있는 경우 사용자가 입력한 이미지가 보이게 했고, 그렇지 않은 경우에는 emptyimgae가 보이게 했다.
- createObjectURL을 통해 blob객체를 가리키는 URL을 src에 넣었다.
    - image file을 업로드 했을 때 브라우저에서 바로 보여주는 방식에는 크게 2가지(fileReader, URL.createObjectUrl())가 있는데, 후자를 선택해서 이미지를 blob 형태로 변경했다.
    - `blob` 형태란? javascript에서 이미지, 사운드, 비디오 같은 멀티 데이터를 다룰 때 사용한다.
    - `createObjectUrl`은? 주어진 객체를 가리키는 URL을 DOMString으로 변환하는 기능을 한다. 해당 url은 window 창이 사라지면 함께 사라지고, 다른 windowd에서 재 사용이 불가능 하고 이 URL은 수명이 한정된다. ⇒ 미리보기에 적합함
<br>