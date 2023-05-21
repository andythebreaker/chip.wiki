## 關於各模組資料請參見側欄(展開)

# RNN加速器-硬體加速器of「使用LSTM生成文章」w/ software interface

## 前言

[參考提案報告](https://github.com/andythebreaker/chip/wiki/%E6%8F%90%E6%A1%88%E5%A0%B1%E5%91%8A)

### 有以下問題

#### why use 16 bit data?

改為用32bit資料，基於大多python DL實踐皆用32float (IEEE 754) 諸如 `import numpy as np` ... 等套件，但因verilog 使用float要開浮點數運算器，缺點如下:

- todo...

所以採用將32bit float 乘以 $10^8$ 變成 32 bit int 不失準確性

因為小數點都是下到8位

#### what is the h/w struct? it is unclear.

#### is the tanh 精準?

#### 對RNN之瞭解不足...