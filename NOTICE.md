# 出處

本專案的抽卡演算法與檔期資料來自 battle-cats-rolls：

- 專案：<https://gitlab.com/godfat/battle-cats-rolls>
- 著作權：Copyright (c) 2018-2026, Lin Jen-Shin (godfat)
- 授權：Apache License 2.0，全文見 [LICENSE-battle-cats-rolls](LICENSE-battle-cats-rolls)

修改之處：`gacha.py` 是把上游 `gacha.rb` 的抽卡、重抽、必中邏輯改寫成 Python；
`data.py` 依上游 `crystal_ball.rb`、`gacha_pool.rb` 的規則處理檔期，並把 `build/bc-tw.yaml`、`build/bc-jp.yaml` 精簡後存成本機快取。
