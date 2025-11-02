# sim
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)  # 再現性用

weeks = 104
avg_trades_per_week = 2.76
avg_profit_per_trade = 0.0161  # 1.61%
loss_prob = 0.07
max_loss = -0.15  # 最大負け幅を15%に設定

weekly_profits = []

for _ in range(weeks):
    trades_this_week = np.random.poisson(avg_trades_per_week)
    profit = 0
    for _ in range(trades_this_week):
        if np.random.rand() < loss_prob:
            trade_result = np.random.uniform(max_loss/2, max_loss)  # 負け幅ランダム
        else:
            trade_result = np.random.normal(avg_profit_per_trade, 0.005)  # 利益に多少ばらつき
        profit += trade_result
    weekly_profits.append(profit)

# 累積利益
cumulative_profit = np.cumsum(weekly_profits)

# プロット
plt.figure(figsize=(12,6))
plt.plot(cumulative_profit*100, label="累積利益 (%)")
plt.axhline(y=462, color='r', linestyle='--', label="理論総利益")
plt.title("週ごとの累積利益シミュレーション（2年間）")
plt.xlabel("週")
plt.ylabel("累積利益 (%)")
plt.legend()
plt.grid(True)
plt.show()

