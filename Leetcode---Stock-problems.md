Welcome to the Interviews wiki!

股票系列一共五个变种，这里先分析其中的三个。

至多交易一次，返回最大利润。实质上是让求一个连续的子串，其最后一个元素和第一个元素只差最大。因为题目要求至多一次交易而不是必须一次，因此如果数组降序，可以选择不交易，所以理论上最小值是0，对应不交易的情况。所以这是一个连续子序列的问题，可以使用dp解决。

先定义子问题，dp[i] 表示第i日卖出所获得的最大利润，然后最初dp数组的最大值即可。那么如何计算dp[i]？借助dp[i - 1]，因为是连续的所以：

dp[i] = dp[i - 1] - prices[i - 1] + prices[i]。这个值很可能是负数，发生在prices[i]值很小的情况下，导致当天卖出亏损很大，那么如果是这种情况，最佳选择是不交易，即dp[i] = 0。

所以dp[i] = max(dp[i - 1] + prices[i] - prices[i - 1],  0)。

可以通过在[Yahoo Finance ](https://finance.yahoo.com/)或者[Finstead](https://www.finstead.com/)爬虫抓取数据然后进行分析对比！