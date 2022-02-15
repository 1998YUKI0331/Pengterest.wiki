|역할|Method|url|Request|Response|
|---|---|---|---|---|
|user 추가|POST|/user/|userEmail||
|pin 저장|POST|/user/saved|userEmail, pinId||
|저장 pin 조회|GET|/user/saved|userEmail|userSavedPins|
|생성 pin 조회|GET|/user/created|userEmail|userCreatedPins|
|모든 pin 조회|POST|/pin/||pinList|
|검색 pin 조회|POST|/pin/seach|pinKeyword|pinList|
|pin 생성|POST|/pin/created|userEmail, pinUrl||