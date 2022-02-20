Pinterest에는 거의 모든 페이지에 [Masonry 레이아웃](https://github.com/1998YUKI0331/Pengterest/wiki/Masonry-Layout)이 적용되어 있다. 따라서 Masonry 컴포넌트를 똑똑하게 다루면 좋다. <br>
페이지마다 필요한, 요구하는 사항이 모두 상이해서 Masonry 컴포넌트를 만들며 고민한게 많은데, 기록해복겠음다. <br>
<br><br>

## Masonry 요구 사항
만들고자 하는 Masonry의 요구 사항을 정리하고 그 항목 대로 살펴보도록 살펴보도록 하좌. <br>
Pinterest에서 사용하는 Masonry을 재사용성과 확장성을 고려해서 만드려면 아래와 같은 사항들이 요구된다. <br>
1. 모든 Masonry는 무한스크롤이 되어야 한다. 즉, 데이터를 fetch 하는 함수가 필요하다.
2. 페이지마다 fetch 하는 API의 url, method 등등은 모두 다르다. 확장성을 위해 이 점을 고려해줘야 한다.
3. 특정 페이지는 데이터가 없으면 "핀 없음" 이라는 문구를 보여준다. (응답 데이터 크기를 알아야 된다.)
<br>

### Masonry 디렉토리 구조
```bash
├─components
│  ├─PinChunk
│  │  ├─PinChunk.tsx   # 각각의 Pin 하나하나
│  │  ├─Masonry.tsx    # Pin들의 Masonry 레이아웃
│  │  ├─Wrapper.tsx    # Masonry 레이아웃을 감싸는
```
**확장성**과 관련되는 컴포넌트는 Wrapper이다. (나머지 둘은 레이아웃) 따라서 후술할 컴포넌트는 Wrapper이다.

<br><br>

## 다양한 데이터 fetch
각각의 페이지마다 필요한 데이터를 fetch 하기 위해선 props로 url, request 값, method를 받아주면 된다.<br>
아래는 필요한 부분만 남긴 코드라 이해가 안된다면 [이 커밋](https://github.com/1998YUKI0331/Pengterest/commit/2da308ee7a9c301bbc91f217eddf430ec131c317)을 봐달라. 이 페이지에서 하는 내용 다 있을 거다.
```typescript
interface wrapperProps {
  fetchUrl: string;
  request?: object;
  method: "POST" | "GET";
}

const Wrapper: React.FunctionComponent<wrapperProps> = (props) => {
  const location = useLocation();

  const [imgList, setImgList] = useState<string[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(true);

  const fetchPins = async () => {
    let pins = []
    if (props.method === "POST") {
      pins = await axiosPost(props.fetchUrl, props.request);
    }
    else if (props.method === "GET") {
      pins = await axiosGet(props.fetchUrl, props.request);
    }
    setImgList((curImgList) => [...curImgList, ...pins]);
    setIsLoading(false);
  }

  useEffect(() => {
    setImgList([]);
    setIsLoading(true);
    fetchPins();
  }, [location])  //location 마다 update 하는 이유는, 주소 바뀔 때마다 (= 페이지 바뀔 때마다) pin 바뀌라고
};
```

<br><br>

## 응답 데이터 크기 넘겨주기
사실 이거 해결한 방법은... 마음에 들진 않는다ㅠ; 근데 방법을 모르겠어서 나중에 좋은 방법 생각나면 수정하려 한다. <br>
어떤 페이지는 데이터가 없으면 "저장된 핀 없음" 이고 어떤 페이지는 "생성된 핀 없음" 이어서 Wrapper 컴포넌트에서 말고, <br>
Wrapper을 품는 부모(페이지)에서 해당 문구가 나오도록 했다. 그럼 fetch된 데이터의 크기를 부모에게 주면 된다.<br>
```typescript
interface wrapperProps {
  fetchUrl: string;
  request?: object;
  method: "POST" | "GET";
  setPinCnt?: (value: number) => void;
}

const Wrapper: React.FunctionComponent<wrapperProps> = (props) => {
  const location = useLocation();

  const [imgList, setImgList] = useState<string[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(true);

  const fetchPins = async () => {
    let pins = []
    if (props.method === "POST") {
      pins = await axiosPost(props.fetchUrl, props.request);
    }
    else if (props.method === "GET") {
      pins = await axiosGet(props.fetchUrl, props.request);
      if (props.setPinCnt) props.setPinCnt(pins.length);  // 응답으로 얻은 pins 배열의 크기
    }
    setImgList((curImgList) => [...curImgList, ...pins]);
    setIsLoading(false);
  }

  useEffect(() => {
    setImgList([]);
    setIsLoading(true);
    fetchPins();
  }, [location])  //location 마다 update 하는 이유는, 주소 바뀔 때마다 (= 페이지 바뀔 때마다) pin 바뀌라고
};
```
그럼 부모 컴포넌트에서 pinCnt === 0 이면 Wrapper 대신 코멘트(가령 "저장된 핀 없음")가 나오도록 해주면 된다. <br>
state가 변경되면 컴포넌트가 줄줄이 리렌더링 될 것이기 때문에 웬만하면 state를 하나 더 추가하는 것을 지양하려고 했는데 <br>
pinCnt는 마이페이지에서 저장/생성된 핀을 보여줄 때만 쓰여서 pinCnt가 변경될 일은 적을 거 같아 그나마 다행이라 생각한다. ^_ㅠ



<br><br>
출처: 유키 머리