# sigmoid linear approach

## ref

https://ieeexplore.ieee.org/document/997519

## 邏輯

```python=
intervals = [
    [-5, -4],
    [-4, -3],
    [-3, -2],
    [-2, -1],
    [-1, 0],
    [0, 1],
    [1, 2],
    [2, 3],
    [3, 4],
    [4, 5],
]

polynomials = [
    0.01129 * x + 0.06248,
    0.02943 * x + 0.13404,
    0.07177 * x + 0.25602,
    0.14973 * x + 0.41285,
    0.23105 * x + 0.49653,
    0.23105 * x + 0.50346,
    0.14973 * x + 0.58714,
    0.07177 * x + 0.74097,
    0.02943 * x + 0.86595,
    0.01129 * x + 0.93751,
]
```

|interval|polynom|
|--|--|
|$[-5,-4]$|$P_1(x)=0.01129*x+0.06248$|
|$[-4,-3]$|$P_1(x)=0.02943*x+0.13404$|
|$[-3,-2]$|$P_1(x)=0.07177*x+0.25602$|
|$[-2,-1]$|$P_1(x)=0.14973*x+0.41285$|
|$[-1,0]$|$P_1(x)=0.23105*x+0.49653$|
|$[0,1]$|$P_1(x)=0.23105*x+0.50346$|
|$[1,2]$|$P_1(x)=0.14973*x+0.58714$|
|$[2,3]$|$P_1(x)=0.07177*x+0.74097$|
|$[3,4]$|$P_1(x)=0.02943*x+0.86595$|
|$[4,5]$|$P_1(x)=0.01129*x+0.93751$|

## 邏輯驗證

![圖片](https://github.com/andythebreaker/chip/assets/43373581/72f2c46b-3c2c-4502-b135-63f670adcc70)

### 比較

![圖片](https://github.com/andythebreaker/chip/assets/43373581/22d4a164-434c-4890-a81c-c5f299a37375)

## other ref (not used)

https://www.researchgate.net/publication/224535485_Efficient_hardware_implementation_of_the_hyperbolic_tangent_sigmoid_function?enrichId=rgreq-436759fd217531b3e2a1a7acab379cbf-XXX&enrichSource=Y292ZXJQYWdlOzIyNDUzNTQ4NTtBUzo5NzQ0MDg3NTE1NTQ1NkAxNDAwMjQzMTIzNDYx&el=1_x_3&_esc=publicationCoverPdf

https://ieeexplore.ieee.org/document/7019273

https://www.researchgate.net/publication/224570545_Artificial_neural_networks_activation_function_HDL_coder?enrichId=rgreq-a63e1b4513bf444d4f8bb810ce066dd1-XXX&enrichSource=Y292ZXJQYWdlOzIyNDU3MDU0NTtBUzoxMDE1MzUxMTk4MzkyMzVAMTQwMTIxOTI2NzI3NA%3D%3D&el=1_x_3&_esc=publicationCoverPdf


![圖片](https://github.com/andythebreaker/chip/assets/43373581/52e61552-55db-452c-966b-f5862aeff630)
