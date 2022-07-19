[📎](https://www.emojiall.com/ko/code/1F4CE) BASE URI: http://3.34.177.55:8000/

/review

|method|route|info|view|role|link|
|---|---|---|---|---|---|
|POST|/review/user/:userId/restaurant/:restaurantId|리뷰 작성|리뷰 작성 화면|`김소현`|[명세서](https://chipped-hamburger-edb.notion.site/2923b26a16c54274be19765ba86c475c)|
|PUT|/review/:reviewId|리뷰 수정|리뷰 수정 화면|`김소현`|[멍세서](https://chipped-hamburger-edb.notion.site/8f02f6b8f9974fb8b26b3d5d11c0e7c7)|
|DELETE|/review/:reviewId/:restaurantId|리뷰 삭제||`이현우`|[명세서](https://chipped-hamburger-edb.notion.site/7a1c364ebda84306afa7ff18987e3523)|
|GET|/review/restaurant/:restaurantId|식당별 리뷰 조회|리뷰 조회 화면|`이현우`|[명세서](https://chipped-hamburger-edb.notion.site/1474aa077162460b807e6cc9840e70b4)|
|GET|/review/user/:userId|작성자별 리뷰 조회|리뷰 조회 화면|`이현우`|[명세서](https://chipped-hamburger-edb.notion.site/2b74950a60bc419894b077569ad99b49)|
|GET|/review/restaurant/:name/blog|블로그 리뷰 조회|리뷰 조회 화면|`이현우`|[명세서](https://chipped-hamburger-edb.notion.site/e080332ca0ce4b1bbed7bee2241c781c)|
|GET|/review/check/:userId/:restaurantId|리뷰 이력 조회||`김소현`|[명세서](https://chipped-hamburger-edb.notion.site/81726d403214485b8e4fc5303b13bc8f)|