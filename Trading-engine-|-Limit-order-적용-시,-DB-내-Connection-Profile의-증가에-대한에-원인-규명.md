1. Overview 
* FrontEnd에서 Order API를 클릭, Open Order 생성
* Open Order의 해당 Ticker에 대한 (orderbook)data가 들어올 때 마다, Trade 함수 수행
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
2. 이슈 상황
![캡처](https://user-images.githubusercontent.com/71746295/174518530-befc4531-4b51-4ac5-80bc-8f06d712972b.PNG)

