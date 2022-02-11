**Infinite Scroll**은 페이징 기법의 하나로, 일부 데이터만 fetch하며 모든 data를 갖고올 때까지 스크롤을 늘리는 방식이다. <br>
라이브러리를 사용하면 쉽고 빠르게 구현할 수 있겠지만 [IntersectionObserver API](https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API)를 사용하여 구현해보았다.
<br><br>

## IntersectionObserver API란?
관찰하고자 하는 엘리먼트와 조상 엘리먼트 또는 viewport 간의 교차(Intersection)의 변화를 비동기적으로 감지하는 방법이다.<br>
교차의 변화를 감지한다는 것은, 엘리먼트의 visibility에 관한 변화를 감지한다는 의미이다.<br>
IntersectionObserver API는 엘리먼트가 보이는지 안보이는지를 쉽게 알 수 있도록 기능을 제공한다.<br>
<br>

### 객체 생성과 구성 요소
```typescript
const io = new IntersectionObserver(callback, {
  root: document.querySelector('#scrollArea'), //scrollable 한 element
  rootMargin: '0px',                           //root 요소를 감싸는 margin 값
  threshold: 1.0   //target이 root와 몇 % 교차했을 때, callback을 실행할지
})
```
<br>

### IntersectionObserver callback
callback은 target의 visibility가 threshold 만큼 도달했을 때 호출될 함수다.<br>
Element 배열인 entries와 자기 자신인 observer가 매개 변수로 전달된다. 예를 들어 아래와 같은 형태다.
```typescript
const callback = (entries: IntersectionObserverEntry[], io: IntersectionObserver) => {
 /.../
}
```
<br><br>

## Infinite Scroll
```typescript
const MainPage: React.FunctionComponent = () => {
  const [imgList, SetImgList] = useState<string[]>([]);
  const testImg : string[] = []; //생략. 대충 테스트 이미지 url

  const observerRef = useRef<IntersectionObserver>();
  const boxRef = useRef<HTMLDivElement>(null);

  const Search = () => { //테스트 용으로 api 호출 대신
    SetImgList((curImgList) => [...curImgList, ...testImg]);
  }

  const intersectionObserver = (entries: IntersectionObserverEntry[], io: IntersectionObserver) => {
    entries.forEach((entry) => {
        if(entry.isIntersecting) { // 관찰하고 있는 entry가 화면에 보여짐
            io.unobserve(entry.target); // entry 관찰 해제
            Search(); // 데이터 가져오기
        }
    })
  }

  useEffect(() => {
    Search();
  }, [])

  useEffect(() => {
    observerRef.current = new IntersectionObserver(intersectionObserver); // IntersectionObserver
    boxRef.current && observerRef.current.observe(boxRef.current);
  }, [imgList])

  return (
    <Wrapper>
      {imgList.map((item, index) => {
        if (imgList.length - 15 === index) { // 관찰되는 요소가 있음
          return (
            <div ref={boxRef} key={index}>
              <PinChunk img={item} idx={index} />
            </div>
          )
        } else { // 관찰되는 요소가 없음
          return (
            <div key={index}>
              <PinChunk img={item} idx={index} />
            </div>
          )
        }
      })}
    </Wrapper>
  )
};

export default MainPage;
```
전체 코드는 위와 같다. return 부분에서 if-else로 나눠서 렌더링하는 것을 확인할 수 있는데,<br>
관찰되는 요소가 있으면 boxRef를 지정하고 아래에서 15번째에 해당하는 박스를 관찰하기 위함이다.<br>
<br><br>

출처: [IntersectionObserver API](https://velog.io/@doondoony/IntersectionObserver), [[React] 무한 스크롤(Infinite Scroll) 사용하기](https://jforj.tistory.com/202)