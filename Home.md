# baseURL : 배포 URL -> (https 앱스토어 등록)


# API LIST

## Home


|      URI      | METHOD |                            DESCRIPTION                             |
| :-----------: | :----: | :------------------------------------: |
| /home |  GET  | [홈화면]() |

## Users

|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /users/signin |  POST  | [로그인](https://github.com/Madmeerkat-creator/Streetalk/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) |
| /users/signup |  POST  | [회원가입](https://github.com/Madmeerkat-creator/Streetalk/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8) |



## Notice

|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /notices/list | GET | [알림 리스트]() |
| /messages/list | GET | [쪽지 리스트]() |

## Category
|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /category/list |  GET  | [게시판 카테고리 리스트]() |


## Board
|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /boards/list |  GET  | [게시판 리스트]() |
| /boards/detail|  GET  | [게시글]() |
| /boards/create |  POST| [게시글 생성]() |
| /boards/like|  POST| [게시글 좋아요]() |
| /boards/scrap|  POST| [게시글 스크랩]() |

## Comment
|      URI      | METHOD |DESCRIPTION|
| :-----------: | :----: | :------------------------------------: |
| /comment/create|  POST  | [댓글 생성]() |
| /comment/like|  POST  | [댓글 추천]() |
| /comment/list|  GET | [댓글 리스트]() |



- 알림
![](https://images.velog.io/images/madmeerkat/post/48529d47-116b-48d3-9032-a363713b8c00/image.png)

* 배열로 주고 받는 부분, enum으로 받을지 int로 받을지 논의 필요

