# baseURL : 배포 URL -> (https 앱스토어 등록)


# API LIST

## Home


|      URI      | METHOD |                            DESCRIPTION                             |
| :-----------: | :----: | :------------------------------------: |
| /home |  GET  | [홈화면](https://github.com/Dozy-sleepeasy/Backend/wiki/%ED%99%88) |

## Users

|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /users/signin |  POST  | [로그인](https://github.com/Dozy-sleepeasy/Backend/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) |
| /users/signup |  POST  | [회원가입](https://github.com/Dozy-sleepeasy/Backend/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) |
| /users/sendEmail |  GET  | [비밀번호 - 이메일 보내기](https://github.com/Dozy-sleepeasy/Backend/wiki/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%B0%BE%EA%B8%B0-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EB%B3%B4%EB%82%B4%EA%B8%B0)|
| /users/update-password |  PUT| [비밀번호 - 비밀번호 변경](https://github.com/Dozy-sleepeasy/Backend/wiki/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%B0%BE%EA%B8%B0) |


## Survey

|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /survey/onetime |  POST  | [원타임 설문](https://github.com/Dozy-sleepeasy/Backend/wiki/%EC%9B%90%ED%83%80%EC%9E%84-%EC%84%A4%EB%AC%B8) |
| /survey/start-onetime | GET | [원타임 설문 - 이름 나이 받아오기](https://github.com/Dozy-sleepeasy/Backend/wiki/%EC%9B%90%ED%83%80%EC%9E%84-%EC%84%A4%EB%AC%B8---%EC%9D%B4%EB%A6%84-%EB%82%98%EC%9D%B4-%EB%B0%9B%EC%95%84%EC%98%A4%EA%B8%B0) |
| /survey/morning |  POST  | [아침 설문](https://github.com/Dozy-sleepeasy/Backend/wiki/%EC%95%84%EC%B9%A8-%EC%84%A4%EB%AC%B8) |
| /survey/night |  POST  | [저녁 설문](https://github.com/Dozy-sleepeasy/Backend/wiki/%EC%A0%80%EB%85%81-%EC%84%A4%EB%AC%B8) |

## Report
|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /report |  GET  | [리포트](https://github.com/Dozy-sleepeasy/Backend/wiki/%EB%A6%AC%ED%8F%AC%ED%8A%B8) |
| /report/list |  GET  | [리포트 리스트]() |


- 알림
![](https://images.velog.io/images/madmeerkat/post/48529d47-116b-48d3-9032-a363713b8c00/image.png)

* 배열로 주고 받는 부분, enum으로 받을지 int로 받을지 논의 필요

