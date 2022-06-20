### 1. Overview 
* FrontEnd에서 Order API를 클릭, Open Order 생성
* ![image](https://user-images.githubusercontent.com/71746295/174521348-91b6ca96-0417-4ebf-8964-5059f68f2e45.png)
* Open Order의 해당 Ticker에 대한 socket (orderbook)data가 들어올 때 마다, Trade 함수 수행
* 해당 로직은 Critical Section으로 Atomic 처리
* Atomic 처리 시, Database의 Flag 사용
* Code
``` Typescript
async trade(ticker: Ticker, orderbookByTicker: orderbook<string>) {
    const query = {
      status: { $in: [OrderStatus.Open, OrderStatus.PartiallyFilled] },
      ticker: ticker.toUpperCase(),
      state: OrderState.Active,
    };
    const res = await this.checkCriticalSectionCond(query);
    if (!res) return;

```
``` Typescript
  async checkCriticalSectionCond(query: Record<string, unknown>): Promise<any> {
    const session: ClientSession = await this.mongoConnection.startSession();
    session.startTransaction();
    try {
      const orderDocs = await this.orderRepo.findDocsWithCondRepo(
        query,
        session,
      );

      if (
        orderDocs.length > 0 &&
        orderDocs.every((doc) => doc.isProcessing == false)
      ) {
        const promises = orderDocs.map(async (doc) => {
          await this.orderRepo.findModify(
            { _id: doc._id },
            { isProcessing: true },
            session,
          );
        });
        await Promise.all(promises);
        await session.commitTransaction();
        this.logger.debug('Critical Section 들어갔습니다.', {
          id: session.id.id,
          ticker: query.ticker,
        });
        return true;
      }
    } catch (error) {
      await session.abortTransaction();
      //writeConflictError error skip
      if (error instanceof MongoError && error.code == 112) {
        this.logger.debug('[checkCriticalSectionCond]MongoErr', {
          ErrorLabel: 'WriteConflict',
          ticker: query.ticker,
        });
      } else {
        throw new Error(error.message);
      }
    } finally {
      await session.endSession();
    }
  }
```
### 2. 이슈 상황
![캡처](https://user-images.githubusercontent.com/71746295/174518530-befc4531-4b51-4ac5-80bc-8f06d712972b.PNG)

해당 Connection Profile을 보면 Limit order 기능 활성화 시, Profiling 그래프가 증가하는 것을 볼 수 있다.   
이는 DB에 병렬적으로 Query가 이루어지는 지표를 표현한다. 해당 코드에서 Critical Section을 처리하기 위해   
DB flag를 사용하는데 이를 Socket이 들어올 때마다 처리하기 때문이다.   

또한, 속도가 느려지는 원인은 Connection에 대한 Pool Size에 기인한다. Pool size의 default value는 100으로  
위 값이 넘어가면 DB와의 Connection 비용이 증가한다.(Pool size 내면 괜찮을 듯으로 판단).  

### 3. 해결 방안
* default pool size 증가([link](https://www.mongodb.com/docs/atlas/reference/atlas-limits/))

![image](https://user-images.githubusercontent.com/71746295/174520727-62f63ecf-0aa0-4a33-ad24-6091a0600ea7.png)

* In memory에서 처리 

### 4. 기타 
* 인프라 설계 시, 참조 필요. 
