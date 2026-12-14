# BlockInSure

保鏈安全，以 Solidity 智慧合約與 Web3 網頁示範保單建立、保費支付及理賠流程。

## 專案導覽與使用方式

- `BlockInsure.sol` 為保單與付款合約，宣告 Solidity `^0.8.7`。
- `BlockInsure/index.html` 與 `script.js` 為前端展示。
- 子目錄 README 保留保單欄位與函式說明。

先在測試環境編譯並部署合約，再檢查前端使用的 ABI、合約地址與 provider，使其對應部署結果。網頁可由本機靜態伺服器載入。

依合約原始碼，付款函式名稱為 `processPremiumPayment`。既有說明的 `processPremiumAmount` 應對應此名稱。流程依序為 `purchaseInsurance`、`processPremiumPayment` 與 `fileClaim`，實際參數與限制以合約為準。此專案的合約與前端整合尚待實際部署驗證。

## 既有專案說明

# BlockInsure (保鏈安全)

## 智能合約各項函式介紹
* policyCounter: 目前有幾個保險單
* policies: 輸入想看的ID，查看保險單的各項屬性
    * policyId(保險單ID)
    * carOwner(購買保險的使用者 address)
    * premiumAmount
    * coverageAmount
    * purchaseTimestamp(建立保單的時間蹉記)
    * expirationTimestamp(保單時效)
    * isClaimed(出險狀態)
    * isPremiumPaid(保險費付費狀態)
* owner: 購買保險的使用者 address
* purchaseInsurance(建立保單) 
    * premiumAmount(保險費，投保要付的金額)
    * coverageAmount(保險金額，也就是理賠金額)
    * durationInMonths(保險時間)
* processPremiumAmount(付款投保)
    * 這邊為使用者購買保險的步驟(所以要付費給合約，注意這邊要 match 剛剛設定的保險費)
    * policyId(保險單ID)
* fileClaim(出險)
    * policyId(想要出險的保險單ID)
    * claimAmount(想要拿的金額，但這邊不得高於合約內的現有金額)

這邊我有加入以下程式碼讓合約可以收外來的 ether，因為這樣要測試出險的時候，合約內才有夠錢可以用(先自己手動匯一些給合約用)
```solidity=
receive() external payable {
    // Handle the incoming Ether
}

```

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/BlockInSure)
