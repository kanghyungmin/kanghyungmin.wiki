<br>
<br>
<br>

<p align="center">
  <img src="https://user-images.githubusercontent.com/71746295/174705856-ff2cce04-4cd1-424f-939a-0e4368ee9a66.png" />
</p>

### Stress Test Tool 선정 조건
* node 기반 load Test 툴. 이에, Test 수행 전/후, 다양한 hook 조건 추가 가능
* Script 기반으로 유연하며 Devops에 통합이 쉬움
* 동접, 여러 APIs에 대한 부하 분산, 시나리오 테스트 등 기본적인 기능 내재
* Http(s), websocket, socket IO 다양한 프로토콜 징원
* 클라우드 인프라에 대한 지원

### 사용 방법
1. Yaml file 생성(stress.yaml)
2. 테스트 시나리오 구성
   - 동시 접속자 수 : 2명
   - Test Period : 50s
   - 두 개의 API에 스테리스 테스트 진행(부하 비율: 70%/30%)
``` Typescript
config:
  target: 'http://localhost:8800'
  phases:
    - duration: 50
      arrivalRate: 2
      name: 'warn up'

scenarios:
  - name: 'order'
    weight: 7
    flow:
      - get:
          url: '/v1/order/'
          headers:
            Authorization: 'Bearer {{token}}'
  - name: 'another APIs'
    weight: 3
    flow:
      - get:
          url: '/v1/order/'
          headers:
            Authorization: 'Bearer {{token}}'
```
3. Script 실행
  - artillery run --output report.json stress.yaml 
  - artillery report report.json

4. 결과 파일을 HTML로 표시
  - 응답성, API 별 테스트 카운트, 응답 결과 등을 확인 가능
![image](https://user-images.githubusercontent.com/71746295/174705116-ae54f014-2010-4f62-95f3-534b39a93697.png)
