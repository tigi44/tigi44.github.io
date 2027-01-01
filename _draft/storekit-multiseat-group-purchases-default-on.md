---
title: "[iOS, StoreKit] 같은 구독 상품인데 결제 좌석과 사용자 권한이 다를 때"
excerpt: "3석을 구입한 사람과 초대받은 사람을 구분하고 구간별 결제 금액을 계산하는 방법"
description: "StoreKit의 다중 좌석 구독에서 구매 옵션, 사용자별 권한, App Store Server API의 수량과 가격 단위를 확인함"
categories: "iOS"
tags: [iOS, Swift, StoreKit, Subscription]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 같은 productID로 3석을 구매한 경우

- 기존 자동 갱신 구독에서 다중 좌석 구매를 지원하면 개인과 그룹 구매에 같은 상품 ID를 사용할 수 있음
- 구매자가 3석을 결제했다고 해서 앱 계정 3개에 바로 권한을 부여할 수는 없음
- 결제 내역에는 좌석 수가 필요하고, 유료 화면을 열 때는 현재 사용자의 권한이 필요함

## 상품 설정 확인

기존 상품도 App Store Connect에서 다중 좌석 구매가 기본으로 켜져 있을 수 있음. 별도 팀 상품을 만든 적이 없어도 먼저 해당 구독의 구매 옵션을 확인함.

- StoreKit 2 사용 여부와 가족 공유 설정에 따른 적용 조건 확인
- 판매 지역별 가격 구간과 초대 관리 주체 확인
- 앱에서 선택한 상품의 지원 여부와 구매 화면에서 표시하는 총 좌석 수 확인

아래는 Xcode 27.3 SDK 기준으로 다중 좌석 옵션을 만드는 부분임. 기존 2석에서 3석으로 변경하는 경우 요청할 총 좌석 수는 3임.

```swift
import StoreKit

@available(iOS 27.3, *)
func groupOptions(for product: Product) -> Set<Product.PurchaseOption>? {
    guard product.supportsMultiSeatPurchase else { return nil }
    return [.seats(3)]
}
```

`nil`이면 그룹 구매 버튼을 숨기고 기존 개인 구독 경로를 사용함. 실제 구매 결과의 취소, 보류, 검증 처리는 생략함.

## 결제 금액 계산

예를 들어 첫 좌석은 9.99 USD, 이후 두 좌석은 각각 7.99 USD로 설정함. 첫 구간 단가에 전체 수량을 곱하면 29.97 USD가 되어 실제 구간 합계보다 4 USD가 많아짐.

App Store Server API의 `multiSeatInfo.priceTiers`에 있는 각 `price`는 해당 구간의 좌석당 가격이며 통화 단위의 1/1,000로 표시됨. 아래는 같은 통화이고 가격과 수량이 모두 확인된 경우만 계산한 예제임.

```swift
let tiers: [(price: Int64, quantity: Int32)] = [
    (9_990, 1),
    (7_990, 2)
]

let seats = tiers.reduce(0) { $0 + Int($1.quantity) }
let total = tiers.reduce(Int64(0)) {
    $0 + $1.price * Int64($1.quantity)
}
print(seats, total)
```

```text
3 25970
```

- 25,970 milliunits → 25.97 USD
- 서버의 `quantity`와 구간별 수량 합계를 비교함. 누락된 구간을 0원으로 간주하지 않음
- 반올림된 평균 단가를 다시 곱하면 차이가 날 수 있음. 이 예제는 환불이나 일할 계산을 반영한 정산 금액을 구하는 용도가 아님

## 초대받은 계정에서 권한 확인

Apple이 초대를 관리하는 경우, 구매자의 `purchasedQuantity`를 초대받은 사용자에게 복사하지 않음. 현재 계정에서 확인할 구독 하나만 대상으로 한 예제임.

```swift
func hasAccess(to productID: String) async -> Bool {
    for await result in Transaction.currentEntitlements {
        guard case .verified(let transaction) = result,
              transaction.productID == productID,
              transaction.revocationDate == nil,
              !transaction.isUpgraded else { continue }

        return true
    }
    return false
}
```

앱을 실행할 때 현재 권한을 확인하고, 실행 중 변경은 `Transaction.updates`를 구독해 다시 반영함. 여러 상품이 같은 기능을 제공하면 해당 상품 ID 집합을 기준으로 검사함.

| 시나리오 | 확인할 값 |
| --- | --- |
| 구매자 3석 결제 | 구매자 트랜잭션 수량과 서버의 가격 구간 |
| 초대 발송 후 수락 전 | 구매 수량만으로 멤버 권한이 열리지 않는지 확인 |
| 멤버 수락 후 | 멤버의 검증된 트랜잭션과 앱 계정 매핑 |
| 초대 취소 또는 좌석 축소 | 권한 변경 시점과 서버 알림의 차이 |

초대 UI를 연결할 때는 구독 그룹 ID와 원본 트랜잭션 ID를 구분함. 베타 SDK에서 작성한 호출부는 정식 SDK의 시그니처로 다시 빌드하고, 멤버의 `appAccountToken` 유무와 좌석 축소 시점은 Sandbox에서 별도로 확인해야 함.

## 참고

- [Apple — Manage purchase options](https://developer.apple.com/help/app-store-connect/manage-subscriptions/manage-purchase-options-for-auto-renewable-subscriptions)
- [Apple — Managing the life cycle of multiseat subscriptions](https://developer.apple.com/documentation/storekit/managing-the-life-cycle-of-multiseat-subscriptions)
- [Apple — MultiSeatPriceTier](https://github.com/apple/app-store-server-library-swift/blob/main/Sources/AppStoreServerLibrary/Models/MultiSeatPriceTier.swift)
- [Apple — JWSTransactionDecodedPayload](https://github.com/apple/app-store-server-library-swift/blob/main/Sources/AppStoreServerLibrary/Models/JWSTransactionDecodedPayload.swift)
