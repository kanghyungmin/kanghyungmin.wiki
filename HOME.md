# 📂 HyungMin Wiki

### 01 소개

<br>

> 모르는 것을 배우고 익히며 기록한 내용

<br>

스타트업에서 종사한 지 어연 10개월이 지난간다. 스프린트가 1주일 단위로 돌아가는 업무 환경이라 업무 쳐내느라  
익혔던 것을 기록할 시간이 없었다는 핑계로 어떠한 기록도 하지 않았다.  
내가 생각했던 것을 남들한테 이야기하고 그리고, 나의 생각들을 정리하고자 늦었지만 이제서라도 기록을 해야 겠다. 

<br>

[Mongoose](#mongoose) | [개발 로드맵](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e493c21e-65c5-4dd6-8e9c-6ffafe1e26b4/%EA%B0%9C%EB%B0%9C_%EA%B3%84%ED%9A%8D.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211110%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211110T121957Z&X-Amz-Expires=86400&X-Amz-Signature=74392b999228215201a0187234e0f60bc8293d3d0dd25dd59dc8ab9dd23fbc15&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25EA%25B0%259C%25EB%25B0%259C%2520%25EA%25B3%2584%25ED%259A%258D.pdf%22) | [시스템 구성도](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/277c109d-7a2f-4c01-b488-30aff2a5400f/%EC%8B%9C%EC%8A%A4%ED%85%9C%EA%B5%AC%EC%84%B1%EB%8F%84.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211110%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211110T122017Z&X-Amz-Expires=86400&X-Amz-Signature=7ee0a2c84c72f84f12ccdf9c59274d42e9874f7dfbcebf95c61e7dafa80e3175&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25EC%258B%259C%25EC%258A%25A4%25ED%2585%259C%25EA%25B5%25AC%25EC%2584%25B1%25EB%258F%2584.png%22)

<br>

---

<br>

### 02 Mongoose

<br>

- 모아영의 사용자는 영상 통화를 하면서 시각적 편의 기능인 얼굴 벗어남 감지, 고 대비, 단축키 음성 안내와 청각적 편의 기능인 발화자 입 확대, 자동 자막, 참여자 음성 알림 등을 사용할 수 있습니다.
- 장애인 사용자는 별도의 도움 없이 혼자서도 서비스를 편리하게 이용할 수 있고, 비장애인 사용자는 현존하는 서비스의 부족한 점을 보완하여 더욱 편리한 서비스를 이용할 수 있습니다. 모아영은 비대면 활동으로 인한 장애인과 비장애인의 격차를 해소합니다.

<br>

> [👥 <span style="color:gray">_얼굴 벗어남 감지_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EC%96%BC%EA%B5%B4-%EB%B2%97%EC%96%B4%EB%82%A8-%EA%B0%90%EC%A7%80)
>
> [📢 <span style="color:gray">_단축키_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EB%8B%A8%EC%B6%95%ED%82%A4)
>
> [🔉 <span style="color:gray">_참여자 음성 안내_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EC%B0%B8%EC%97%AC%EC%9E%90-%EC%9D%8C%EC%84%B1-%EC%95%88%EB%82%B4)
>
> [👄 <span style="color:gray">_발화자 입 확대_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EB%B0%9C%ED%99%94%EC%9E%90-%EC%9E%85-%ED%99%95%EB%8C%80)
>
> [📃 <span style="color:gray">_자동 자막 생성_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EC%9E%90%EB%8F%99-%EC%9E%90%EB%A7%89-%EC%83%9D%EC%84%B1)
>
> [📥 <span style="color:gray">_자막 파일 다운로드_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EC%9E%90%EB%A7%89-%ED%8C%8C%EC%9D%BC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
>
> [💬 <span style="color:gray">_채팅_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%EC%B1%84%ED%8C%85)
>
> [💻 <span style="color:gray">_화면 공유_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B8%B0%EB%8A%A5-%7C-%ED%99%94%EB%A9%B4-%EA%B3%B5%EC%9C%A0)

<br>

---

<br>

### 03 사용자 매뉴얼

<br>

- 모아영 서비스 사용법이 궁금하다면 아래의 문서를 참고할 수 있습니다.

<br>

> [<span style="color:gray">1️⃣ 개설자로 통화방 생성하기</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-1%EF%B8%8F%E2%83%A3)
>
> [<span style="color:gray">2️⃣ 참여자로 통화방 입장하기</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-2%EF%B8%8F%E2%83%A3)
>
> [<span style="color:gray">3️⃣ 대기방 활용하기</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-3%EF%B8%8F%E2%83%A3)
>
> [<span style="color:gray">4️⃣-1️⃣ 영상통화 이용하기</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-4%EF%B8%8F%E2%83%A3-1%EF%B8%8F%E2%83%A3)
>
> [<span style="color:gray">4️⃣-2️⃣ 영상통화 활용하기</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-4%EF%B8%8F%E2%83%A3-2%EF%B8%8F%E2%83%A3)

<br>

---

<br>

### 04 개발자 매뉴얼

<br>

- 모아영 프로젝트의 주요 기능에 도움을 주고 싶은 개발자는 아래의 문서를 참고할 수 있습니다.

<br>

> [📃 <span style="color:gray">_얼굴 벗어남 감지_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EC%96%BC%EA%B5%B4-%EB%B2%97%EC%96%B4%EB%82%A8-%EA%B0%90%EC%A7%80)
>
> [📃 <span style="color:gray">_단축키_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EB%8B%A8%EC%B6%95%ED%82%A4)
>
> [📃 <span style="color:gray">_참여자 음성 안내_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EC%B0%B8%EC%97%AC%EC%9E%90-%EC%9D%8C%EC%84%B1-%EC%95%88%EB%82%B4)
>
> [📃 <span style="color:gray">_발화자 입 확대_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EB%B0%9C%ED%99%94%EC%9E%90-%EC%9E%85-%ED%99%95%EB%8C%80)
>
> [📃 <span style="color:gray">_자동 자막 생성_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EC%9E%90%EB%8F%99-%EC%9E%90%EB%A7%89-%EC%83%9D%EC%84%B1)
>
> [📃 <span style="color:gray">_자막 파일 다운로드_</span>](https://github.com/daaaayeah/oss-moayoung/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A7%A4%EB%89%B4%EC%96%BC-%7C-%EC%9E%90%EB%A7%89-%ED%8C%8C%EC%9D%BC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)

<br>

---

<br>

### 05 모아영 프로젝트에 참여하기

<br>

[Contributing !](https://github.com/daaaayeah/oss-moayoung/blob/main/CONTRIBUTING.md)

<br>

---

<br>

### 06 Contributor

<br>

|            |                                                        Github                                                         |        Contact        |
| :--------: | :-------------------------------------------------------------------------------------------------------------------: | :-------------------: |
| @daaaayeah | [<img src="https://s18955.pcdn.co/wp-content/uploads/2018/02/github.png" width="19" />](https://github.com/daaaayeah) |   508yeah@gmail.com   |
|  @byhhh2   |  [<img src="https://s18955.pcdn.co/wp-content/uploads/2018/02/github.png" width="19" />](https://github.com/byhhh2)   | rlaalsdl111@gmail.com |
| @sally2596 | [<img src="https://s18955.pcdn.co/wp-content/uploads/2018/02/github.png" width="19" />](https://github.com/sally2596) |  sally2596@gmail.com  |
|  @kxxxda   |  [<img src="https://s18955.pcdn.co/wp-content/uploads/2018/02/github.png" width="19" />](https://github.com/kxxxda)   |   rpekgus@gmail.com   |

<br>

---

<br>

### 07 라이선스

<br>

- 모아영에 사용된 오픈소스, 라이브러리 등의 라이선스를 확인할 수 있습니다.

<br>

| Moayoung | <a href="https://github.com/daaaayeah/oss-moayoung/blob/main/LICENSE">Apache-2.0</a> |
| :------: | :----------------------------------------------------------------------------------: |

<br>

<a href="https://github.com/daaaayeah/oss-moayoung/wiki/%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4-%7C-%EC%9E%90%EC%84%B8%ED%9E%88-%EB%B3%B4%EA%B8%B0">자세히 보기</a>
