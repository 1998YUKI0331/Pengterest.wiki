
![image](https://user-images.githubusercontent.com/67870795/154808162-eb268579-5fcb-45bb-b965-c2bf73a741f0.png)

Pinterest에는 위와 같은 Dropdown 리스트가 많이 등장한다. 웬만한 메뉴를 클릭하면 다 저게 나온다. <br>
그렇다면 저 Dropdown을 컴포넌트화 해서 재사용에 용이하도록 하면 편리할텐데, 이 과정이 꽤 어려웠어서 기록한다. <br>
<br><br>

## Dropdown 요구 사항
만들고자 하는 Dropdown의 요구 사항을 정리하고 그 항목 대로 살펴보도록 살펴보도록 하좌. <br>
Pinterest에서 사용하는 Dropdown을 재사용성과 확장성을 고려해서 만드려면 아래와 같은 사항들이 요구된다. <br>
1. 각각의 메뉴의 Dropdown의 항목의 개수는 모두 다르다. 유동적인 Dropdown을 만들어야 한다.
2. user가 마지막으로 mouseOver한 항목은 배경이 회색으로 바뀌어 있어야 한다.
3. 각 메뉴마다 Dropdown 크기와 위치하는 방향이 다르다. 아래 사진을 참고하면 이해가 쉽다.

|버튼 아래에 위치, width 작음|버튼 왼쪽에 위치, width 큼|
|:--:|:--:|
|![image](https://user-images.githubusercontent.com/67870795/154810115-e6497a4b-99e0-4fe8-9186-0b4115bc59d8.png)|![image](https://user-images.githubusercontent.com/67870795/154810164-15dfe7c7-a1d8-4d57-b987-86af9f328301.png)|

<br><br>

## 유동적인 Dropdown
맨 상단에서 첨부한 스크린샷 기준으로 필요한 state들을 설명하면 아래와 같다.
```typescript
itemList: string[]; //["이미지 다운로드", "핀 숨기기", "핀 신고", "핀 임베드 코드 가져오기"]
funcList: any;      //[이미지 다운 함수, 핀 숨기는 함수, 핀 신고 함수, 임베드 코드 함수]
```
특정 페이지 컴포넌트에서 props로 itemList와 funcList를 Dropdown 컴포넌트로 넘겨주기로 한다. <br>
(사실 function[] 이런게 될 줄 몰랐다. JS 짱;;; 아마 함수 자체도 하나의 객체라 가능한 거 같다 생각된다.) <br>
그리고 Dropdown 컴포넌트를 아래와 같이 작성해주면 내가 원하는 식으로 동작된다. 굳. 👍👍👍👍👍<br>
```typescript
const Dropdown: React.FunctionComponent<dropdownProps> = (props) => {
  return (
      <DropdownDiv ref={dropdownOut}>
        {props.itemList.map((item, idx) =>
          <Item 
            key={idx}
            onClick={e => props.funcList[idx]()}
          >{item}</Item>
        )}
      </InformDiv>
  );
};
```

<br><br>

## 마지막 mouseOver는 회색으로
처음에는 아래처럼 짰다. hoverItem은 user가 마지막으로 mouseOver한 Item이 몇번인지를 나타낸다.<br>
이렇게 하면 앞서 언급한 1번 요구사항 "유동적인 Dropdown을 만들어야 한다."에 어긋나며 매우 비효율적이다.
```typescript
const Item = styled.div<hoverProps>`
  :nth-of-type(1) {
    background: ${props => (props.hoverItem === 1 ? "#F0F0F0" : "white")};
  }
  :nth-of-type(2) {
    background: ${props => (props.hoverItem === 2 ? "#F0F0F0" : "white")};
  }
  :nth-of-type(3) {
    background: ${props => (props.hoverItem === 3 ? "#F0F0F0" : "white")};
  }
  :nth-of-type(4) {
    background: ${props => (props.hoverItem === 4 ? "#F0F0F0" : "white")};
  }
`;
```
물론 아예 큰 수까지 nth-of-type을 작성해주면 되지만 그건 그것대로 일이다. <br>
구글에 검색해보니 nth-of-type에 loop를 적용하고 싶은 경우 jQuery를 사용하던데, 난 그러고 싶지 않았다.<br>
<br>

### 의외로 인라인 방식으로 해결
```typescript
const Dropdown: React.FunctionComponent<dropdownProps> = (props) => {
  const [hoverItem, SetHoverItem] = useState<number>(0);

  return (
      <DropdownDiv ref={dropdownOut}>
        {props.itemList.map((item, idx) =>
          <Item 
            key={idx}
            onMouseOver={e => SetHoverItem(idx + 1)}
            onClick={e => props.funcList[idx]()}
            style={{background: `${hoverItem === (idx + 1) ? "#F0F0F0" : "white"}`}}
          >{item}</Item>
        )}
      </InformDiv>
  );
};
```
의외로 간단하게 해결됐다. styled-component에서 javascript 문법을 쓸 수 있다지만 매우 한정적이라,<br>
맵핑되고 있는 jsx 자체에서 hoverItem에 해당하는 Item의 배경 색상을 바꿔주었더니 해결됐다.

<br><br>

## dropdown의 크기과 방향 조절
각 버튼마다 dropdown의 크기와 위치를 조정해주고 싶다면 width, top, left props도 추가해주면 된다.<br>
아래 처럼 해주면 되는데 여기서 주의할 점은, DropdownmDiv는 position: absolute;이기 때문에 부모 컴포넌트에서 <br>
position: relative; 인 컴포넌트안에 Dropdown을 감싸야 Dropdown이 부모에 종속되어 position이 결정된다.
```typescript
const DropdownmDiv = styled.div<divProps>`
  text-align: start;
  background: white;
  position: absolute;
  top: ${props => (props.top)}px;
  left: ${props => (props.left)}px;
  width: ${props => (props.width)}px;
  z-index: 3;
  border-radius: 15px;
  box-shadow: 0 0 10px rgba(33, 33, 33, .1);
  padding: 10px;
`;

const Dropdown: React.FunctionComponent<dropdownProps> = (props) => {
  const [hoverItem, SetHoverItem] = useState<number>(0);
  const dropdownOut = useRef() as React.MutableRefObject<HTMLDivElement>;
  useOutsideClick(dropdownOut, props.setClick)

  return (
      <DropdownmDiv 
        ref={dropdownOut}             
        top={props.top} left={props.left} width={props.width}>
        {props.itemList.map((item, idx) =>
          <Item 
            key={idx}
            onMouseOver={e => SetHoverItem(idx + 1)}
            onClick={e => props.funcList[idx]()}
            style={{background: `${hoverItem === (idx + 1) ? "#F0F0F0" : "white"}`}}
          >{item}</Item>
        )}
      </DropdownmDiv>
  );
};
```

<br><br>

설명에 필요한 부분만 코드를 잘라서 이해가 안될 수 있는데 [이 커밋](https://github.com/1998YUKI0331/Pengterest/commit/26c0a59c1bcb765f3d0f512e916507c098063389)을 참조하면 이 페이지에서 한 내용들이 있다.

출처: 유키 머리