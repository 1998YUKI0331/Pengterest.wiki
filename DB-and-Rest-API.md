백에서는 Node.js 기반의 express, mongoose를 이용하여, 프론트에서는 axios를 이용하여 API 통신을 했다. <br>
해당 페이지에서는 Pengterest 프로젝트를 위해 사용한 DB 모델과 REST API를 정리하도록 한다. <br>
<br>

## Database Model
Pengterest 프로젝트에서 사용한 스키마는 총 3개로 User, Pin, Famous이다. <br>
User는 각각의 사용자를 나타내며 Pin은 각각의 pin을 나타낸다. 그리고 Famous는 Pengterest에서 인기있는 핀이다.<br><br>

### User Schema
로그인 처리는 firebaseAuth의 구글 로그인으로 하기 때문에 userEmail은 로그인된 사용자의 구글 이메일이다. <br>
사용자가 로그인할 때마다 UserSchema에 없는 userEmail이면 collection에 새로운 document가 추가된다.
```javascript
const UserSchema = new mongoose.Schema({
    userEmail: String,
    userSavedPins: [Object],
    userCreatedPins: [Object]
});
```
<br>

### Pin Schema
pin의 생성자인 pinCreator가 userEmail이라면 userEmail에 해당하는 user 스키마의 userCreatedPins에 해당 핀이 저장된다.<br>
pin의 키워드인 pinKeyword는 pin 검색과 Pengterest에서 인기있는 핀에 사용된다. user가 추가 시 직접 입력해줘야 한다.
```javascript
const PinSchema = new mongoose.Schema({
    pinId: { type: Number, unique: true },
    pinUrl: String,      //이미지 url
    pinCreator: String,  //userEmail || admin
    pinKeyword: String
});
```
<br>

### Famous Schema
검색 Bar를 눌렀을 때 나오는 검색창에 제안되는 Pengterest에서 인기있는 핀을 위한 이미지 url과 키워드다.<br>
Famous Schema는 데이터 개수를 최대 8개로 제한했기 때문에 8개가 넘어가면 최상단에 위치한 document가 삭제된다.
```javascript
const FamousSchema = new mongoose.Schema({
    pinUrl: String,      //이미지 url
    pinKeyword: String
});
```
<br><br>

## 역할 및 API 용례 정리
|역할|Method|url|Request|Response|
|---|---|---|---|---|
|user 추가|POST|/user/|userEmail||
|pin 저장|POST|/user/saved|userEmail, pinId||
|저장 pin 조회|GET|/user/saved|userEmail|userSavedPins|
|생성 pin 조회|GET|/user/created|userEmail|userCreatedPins|
|모든 pin 조회|POST|/pin/||pinList|
|pinKeyword 검색|POST|/pin/seach|pinKeyword|pinList|
|pinId 검색|POST|/pin/detail|pinId|pin|
|pin 생성|POST|/pin/created|userEmail, pinUrl||
|famous 조회|GET|/famous||famousList|
|famous 생성|POST|/famous|pinUrl, pinKeyword||
