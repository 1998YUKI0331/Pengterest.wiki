**Masonry Layout**이란, Pinterst의 Pin들처럼 벽돌처럼 쌓여있는 Layout을 말한다! <br/>
물론 라이브러리를 사용하면 더 편리하게 쓸 수 있겠지만 CSS 공부할 겸 직접 만들어보기로 한다.
<br/><br/>

## [column-count](https://developer.mozilla.org/ko/docs/Web/CSS/CSS_Columns/Using_multi-column_layouts) 사용
```typescript
const Wrapper = styled.div`
  column-count: 6;
  column-gap: 0px;
  @media all and (min-width: 1201px) and (max-width: 1500px) {
    column-count: 5;
    column-gap: 0.5em;
  }
  @media all and (min-width: 1024px) and (max-width: 1200px) {
    column-count: 4;
    column-gap: 0.5em;
  }
  @media all and (min-width: 768px) and (max-width: 1023px) {
    column-count: 3;
    column-gap: 0.5em;
  }
  @media all and (max-width: 767px) {
    column-count: 2;
    column-gap: 0.2em;
  }
`;
```
![image](https://user-images.githubusercontent.com/67870795/153122096-1fcfd103-f692-4ada-a6ce-3af548ed3557.png)
[이 커밋 참조](https://github.com/1998YUKI0331/Pengterest/commit/8e7abc7b2bc7df3f35b6bb9f19bba035cb2f82bc)  <br/>
이 방식으로 하면 Pinterest의 레이아웃과 얼추 비슷해서 된 줄 알았으나 무한 스크롤과 함께 사용하기는 부적합하다. <br/>
왜냐하면 위 스크린샷 사진을 보면 이해가 쉬운데... <br/>
무한 스크롤은 스크롤이 일정 위치에 다다르면 일정 개수의 data를 추가로 fetch 하게 될 텐데, <br/>
위 방식처럼 세로로 사진이 쌓이면 무한 스크롤 시, 사진이 아래에 쌓이는게 아니라 아예 레이아웃이 변경된다. <br/><br/><br/>


## resize 시, column 수 조정
```typescript
const MasonryDiv = styled.div`
  display: flex;
  flex-direction: row;
`;

interface MasonryProps {
  brakePoints: number[];
  children: any;  //any 타입 나중에 수정
}

const Masonry: React.FunctionComponent<MasonryProps> = (props) => {
  const [columns, setColumns] = useState(1);
  const MasonryRef = useRef<HTMLDivElement>(null);

  const onResize = () => {
    if (MasonryRef.current?.offsetWidth) { // number | undefined
      const curColumns: number = getColumns(MasonryRef.current?.offsetWidth);
      curColumns !== columns ? setColumns(curColumns) : null;
    }
  }

  const getColumns = (w: number) => {
    return props.brakePoints.reduceRight((p: number, c: number, i: number) => {
      return c < w ? p : i;
    }, props.brakePoints.length) + 1;
  }

  useEffect(() => {
    onResize();
    window.addEventListener('resize', onResize);
  }, []);
   
  const mapChildren = () => {
    let col = [] as any;
    for (let i = 0; i < columns; i++) {
      col.push([""]);
    }
    return props.children.reduce((p: number, c: number, i: number) => {
      p[i % columns].push(c);
      return p;
    }, col);
   }
   
  return (
    <MasonryDiv ref={MasonryRef}>
      {mapChildren().map((col, ci) => {
        return (
          <div key={ci} >
            {col.map((child, i) => {
              return <div key={i}>{child}</div>
            })}
          </div>
        )
      })}
    </MasonryDiv>
  )
}
```
![image](https://user-images.githubusercontent.com/67870795/153462730-8999b62b-0e35-422a-a8b7-4eff2d434faf.png)
[이 커밋 참조](https://github.com/1998YUKI0331/Pengterest/commit/5a84b0ff62e88e74fcafe8c2174fb6ecf4355f5b) <br>
pure CSS만 사용하지 않고, 자바스크립트로 window 크기가 resize 될 때마다 column 수를 새로 카운트함. <br>
mapChildren() 에서 각 column에 해당하는 child(내 코드에선 PinChunk)를 넣어주고 맵핑한다. <br>
그리고 여기서 [reduce()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)를 알게됐는데 callback에 대응하게 배열의 원소들을 하나로 합치는 것이라 생각하면 쉽다. <br><br>

![image](https://user-images.githubusercontent.com/67870795/153993972-74c265db-2eea-4a5e-93b2-6a69dd0d6738.png)
그치만...😢 또 문제가 있는데 이 방식은 현재 열에서 어느 열이 가장 길이가 짧은지 고려하는 것이 아니라, <br>
열에 차례대로 들어가는 방식이기 때문제 무한스크롤 하다보면 아래처럼 특정 열에 큰 여백이 생긴다. <br>
우연히 특정 열에 사진 높이가 작은 사진이 몰리면서 생긴 일인데, 이건 차차 수정해나가기로... 하좌.

<br><br>

출처: [React Masonry Grid](https://codepen.io/golle404/pen/wWoXwz?editors=0110)