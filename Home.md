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

##### 重述RNN基本運算元

###### 圖

###### 文

##### 基於RNN之缺點改動為LSTM

###### RNN缺點

###### LSTM圖

###### LSTM文

#### is the tanh 精準?

- 對於sigmoid與tanh進行分段線性近似
- 看側欄各模組的說明
- 引用文獻

- [ ] 補足tanh文獻

#### 對RNN之瞭解不足...

我們以軟體應用實例來展示此硬體加速器並非全然虛構，有實際應用之處，並可有實際產出，如下述:

# main function

LSTM生成文章

## user input

- 1 提示字
- 此字作為生成文章的起始字詞
- [ ] 生成文章長度:100字
> 可調?TBD...

## software output

一段文章(100字 (?) )

## 產出結果的範例

![圖片](https://github.com/andythebreaker/chip/assets/43373581/f70eda29-6e25-41b2-924e-d1b9175fdc8b)

- [ ] todo:use text instead of pic.

## 評估結果好壞的方法

TODO...