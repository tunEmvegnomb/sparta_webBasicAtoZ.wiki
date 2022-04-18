# 김하진 웹 프로그래밍 A-Z 기초 개발일지

- 0418, 2022 팀 올드보이 개발일지 위키 작성 페이지
- TIP: 체크 박스 안에 x를 넣으면 체크 완료 표시!

- 작성자: 김하진

## 수강기록

### 1주차
- [x] 1주차 1강 - ~~오늘 배울 것~~
- [x] 1주차 2강 - ~~필수 프로그램 설치~~
- [x] 1주차 3강 - ~~HTML, CSS 기본 내용~~
- [x] 1주차 4강 - ~~Quiz_간단한 로그인 페이지 만들어보기~~
- [x] 1주차 5강 - ~~CSS 기초~~
- [x] 1주차 6강 - ~~자주 쓰이는 CSS 연습하기~~
- [x] 1주차 7강 - ~~폰트, 주석, 파일분리~~
- [x] 1주차 8강 - ~~부트스트랩, 예쁜 CSS 모음집~~
- [x] 1주차 9강 - ~~CSS 꿀팁 한번 더 배우기~~
- [x] 1주차 10강 - ~~본격 부트스트랩 써보기~~
- [x] 1주차 11강 - ~~Quiz_포스팅박스를 완성하기~~
- [x] 1주차 12강 - ~~Javascript 맛보기~~
- [x] 1주차 13강 - ~~Javascript 기초 문법 배우기(1)~~
- [x] 1주차 14강 - ~~Javascript 기초 문법 배우기(2)~~
- [x] 1주차 15강 - ~~Javascript 연습하기~~
- [x] 1주차 16강 - ~~1주차 끝 & 숙제 설명~~
- [x] ~~1주차 숙제제출~~ 

### 2주차
- [ ] 2주차 1강 - 오늘 배울 것
- [ ] 2주차 2강 - JQuery 시작하기
- [ ] 2주차 3강 - JQuery 다뤄보기
- [ ] 2주차 4강 - JQuery 적용하기(포스팅 박스)
- [ ] 2주차 5강 - Quiz_JQuery 연습하기
- [ ] 2주차 6강 - 서버-클라이언트 통신 이해하기
- [ ] 2주차 7강 - Ajax 시작하기
- [ ] 2주차 8강 - Ajax 함께 연습하기
- [ ] 2주차 9강 - Quiz_Ajax 연습하기(1)
- [ ] 2주차 10강 - Quiz_Ajax 연습하기(2) 
- [ ] 2주차 11강 - 2주차 끝 & 숙제 설명
- [ ] 2주차 숙제제출

## 1주차 개발일지

- [x] 1주차 
+ 복습 내용
   + (3강) HTML은 뼈대, CSS 꾸미기(살)
   + (5강) HTML- 부모-자식구조
      + 배경관련 background-color background-image background-size (3형제)
        사이즈 width height 폰트 font-size font-weight font-family color 간격 margin padding
   + (7강) https://fonts.google.com/?subset=korean (구글 웹폰트)
      + link 태그를 복사해서 <head> ~ </head>사이에, CSS를 복사해서 <style> ~ </style> 사이에 넣는다
   + (12강) 자바스크립트는  프래그래밍 언어중 하나이며 , 표준으로 사용 된다.
   + (13강) 변수, 자료형, 함수, 조건문, 반복문
      + 변수 let a = 2 면 a = 2 다. 
      + (사칙연산, 문자열 더하기가 기본적으로 가능)
   + 리스트: 순서를 지켜서 가지고 있는 형태 
      + let b_list = [1,2,'hey',3] + push (요소넣기), length(길이)
   + 딕셔너리: 키(key)-밸류(value) 값의 묶음
      + 특정 문자열 나누기 = .split('')ex) myemail.split('@')
   + 함수: function 함수이름(변수) { } // 사용하기 함수이름(변수);
   + 조건문: if, else if, else if, else if else
   + 반복문 : for, while 
      `ex) for (let i = 0; i < 100; i++) {
       console.log(i);`
          

- [x]  1주차 복습시 새로운 내용 
+ (11강)그림자 효과: `box-shadow: 0px 0px 3px 0px gray;`
+ 모바일 처리 max-width : 500px;, width: 95% (모바일 375기준)

##1주차 숙제
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM"
        crossorigin="anonymous"></script>

    <title>초미니홈피 - 팬명록</title>

    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@200;300;400;500;600;700;900&display=swap" rel="stylesheet">
    <style>
        * {
            font-family: 'Noto Serif KR', serif;
        }
        .mypic {
            width: 100%;
            height: 300px;

            background-image: linear-gradient(0deg, rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTV6pxihIZCIa9I-Tc2RrrzyIPVorULDpEgXw&usqp=CAU');
            background-position: center 40%;
            background-size: cover;

            color: white;

            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        .mypost {
            width: 95%;
            max-width: 500px;
            margin: 20px auto 20px auto;

            box-shadow: 0px 0px 3px 0px black;
            padding: 20px;
        }

        .mypost > button {
            margin-top: 15px;
        }

        .mycards {
            width: 95%;
            max-width: 500px;
            margin: auto;
        }

        .mycards > .card {
            margin-top: 10px;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <div class="mypic">
        <h1>아이유 팬명록</h1>
    </div>
    <div class="mypost">
        <div class="form-floating mb-3">
            <input type="text" class="form-control" id="name" placeholder="url">
            <label for="floatingInput">닉네임</label>
        </div>
        <div class="form-floating">
            <textarea class="form-control" placeholder="Leave a comment here" id="comment"
                style="height: 100px"></textarea>
            <label for="floatingTextarea2">응원댓글</label>
        </div>
        <button onclick="save_comment()" type="button" class="btn btn-dark">응원 남기기</button>
    </div>
    <div class="mycards" id="comment-list">
        <div class="card">
            <div class="card-body">
                <blockquote class="blockquote mb-0">
                    <p>새로운 앨범 너무 멋져요!</p>
                    <footer class="blockquote-footer">호빵맨</footer>
                </blockquote>
            </div>
        </div>
        <div class="card">
            <div class="card-body">
                <blockquote class="blockquote mb-0">
                    <p>새로운 앨범 너무 멋져요!</p>
                    <footer class="blockquote-footer">호빵맨</footer>
                </blockquote>
            </div>
        </div>
        <div class="card">
            <div class="card-body">
                <blockquote class="blockquote mb-0">
                    <p>새로운 앨범 너무 멋져요!</p>
                    <footer class="blockquote-footer">호빵맨</footer>
                </blockquote>
            </div>
        </div>
    </div>
</body>
</html>
```

### 2주차 개발일지

+ 홀,짝 구하기
```
let count = 0
        function hey() {
            count += 1
            if (count % 2 == 0) {
                alert('짝수')
            } else {
                alert('홀수')
            }
        }
```
+ 2-1강
   + JQuery 는? 
   jQuery는 Javascript와 다른 특별한 소프트웨어가 아니라 미리 작성된 Javascript 코드입니다.
   *임포트 해야함* https://www.w3schools.com/jquery/jquery_get_started.asp
+ 2-3강
   + jQuey 는 'id' 값을 가져와야함
   + input값 가져오기
``` 
<div class="form-floating mb-3">
   <input id="url" type="email" class="form-control" placeholder="name@example.com">
   <label>영화URL</label>
</div>
```
개발자도구 콘솔 에서 id 값이 url, val()로 값을 가져온다
   + $('#url').val(); (input값)
   + $('#post-box').hide(); (박스 가리기)
   + $('#post-box').show(); (다시 나타내기) 
   + 태그 내에 html 입력
       + let temp_html = `<button>나는 추가될 버튼이다!</button>`;
       + $('#cards-box').append(temp_html)
+ 2-4강
   + 박스 보이기, 나타내기, 처음부터 안보이게하기
```
function open_box() {
            $('#post-box').show()
        }
        function close_box() {
            $('#post-box').hide()
        }
```
 
+ 2-5 연습하기
```
function q2() {
// 1. input-q2 값을 가져온다.
            let email =$('#input-q2').val();
// 2. 만약 가져온 값에 @가 있으면 (includes 이용하기 - 구글링!)
            if (email.includes('@')) {
// 3. info@gmail.com -> gmail 만 추출해서 ( .split('@') 을 이용하자!)
                let domainWithDot = email.split('@')[1];
                let onlyDomain = domainWithDot.split('.')[0];
                
// 4. alert(도메인 값);으로 띄우기
               alert(onlyDomain)
// 5. 만약 이메일이 아니면 '이메일이 아닙니다.' 라는 얼럿 띄우기
            } else {
                alert('이메일이 아닙니다.');
            }
        }

```
includes -> 문자열 확인 + 이메일 판별 함수 만들기
```
let txt = $('#input-q2').val();

            if (txt.includes('@') == true) {
                alert(txt.split('@')[1].split('.')[0])
            } else {
                alert('이메일이 아닙니다.');
            }
        }
```


+ 안보이게하는법 display: none; <style> 안에

+ 2-6 강 API
   + Get -> 데이터를 조회할때
   + post -> 데이터를 생성,변경,삭제 요청 할 때
   + 서버 -> 창구 -> 값 을 가져온다. &로 이어준다.
+ 2-7 Ajax 
기본 골격 
``` 
$.ajax({
type: "GET",
url: "여기에URL을입력",
data: {},
success: function(response){
console.log(response)
}
})
```     
+ 2-8 
$('#names-q1').empty() 초기 업데이트 값 없애주기
```
function(response) {
                    let rows = response['RealtimeCityAir']['row']
                    for (let i = 0 ; i < rows.length; i ++) {
                        let gu_name = rows[i]['MSRSTE_NM']
                        let gu_mise = rows[i]['IDEX_MVL']
```
rows 라는 변수 안에 RealtimeCityAir 안 에있는 리스트 row 값을 넣는다.
반복문 을 통해 rows[i]['MSTSTE_NM']과 ['IDEX_MVL'] 의 값을 각 변수에 선언.
```
let temp_html =``

 if (gu_mise > 50) {
    temp_html = `<li class="bad">${gu_name} : ${gu_mise}</li>`
   } else {
    temp_html = `<li>${gu_name} : ${gu_mise}</li>`
  }
```
temp_html 을 통해 업데이트 된 값 보여주기
"bad" class 를 이용하여 50이상 인곳 빨간색으로 출력.
+ 2-10 강

- 이미지 바꾸기 : `$("#아이디값").attr("src", 이미지URL);`
- 텍스트 바꾸기 : `$("#아이디값").text("바꾸고 싶은 텍스트");`
```
$.ajax({
                type: "GET",
                url: "http://spartacodingclub.shop/sparta_api/rtan",
                data: {},
                success: function(response) {
                    let url = response['url']
                    let msg = response['msg']

                    $('#img-rtan').attr('src', url)
                    $('#text-rtan').text(msg)


```

