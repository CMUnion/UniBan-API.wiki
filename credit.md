# Player Credits 玩家信誉
玩家信誉是一个用来衡量玩家的可接受程度的值，服务器可根据玩家的信誉值决定是否接受这个玩家加入服务器。

## 计算方法
首先计算目标玩家的封禁程度：

![](https://latex.codecogs.com/gif.latex?Pb=\\frac{1}{n}\\sum_{i=1}^{n}&space;Sc_i)  
其中：  
![](https://latex.codecogs.com/gif.latex?Pb)=封禁程度  
![](https://latex.codecogs.com/gif.latex?Sc_i)=提交封禁的服务器可信度

然后根据计算玩家的封禁程度![](https://latex.codecogs.com/gif.latex?Pb)和整体[概率分布](https://wikipedia.org/wiki/Probability_distribution)，计算出玩家的信誉：

![](https://latex.codecogs.com/gif.latex?Pc=P(Pb\\leq&nbsp;Pb_i\\leq&nbsp;Pb_{max})\\times&nbsp;100=\\frac{\\sum_{Pb_i\\in&nbsp;(Pb,Pb_{max})}p(Pb_i)}{\\sum_{i=1}^{n}p(Pb_i)})  
其中：  
![](https://latex.codecogs.com/gif.latex?Pc)=玩家信誉  
![](https://latex.codecogs.com/gif.latex?Pb)=目标玩家的封禁率  
![](https://latex.codecogs.com/gif.latex?Pb_i)=单个玩家的封禁率  
![](https://latex.codecogs.com/gif.latex?P(Pb_i))=分布律  
![](https://latex.codecogs.com/gif.latex?p(Pb_i))=封禁率  

### 概率分布
概率分布根据所有玩家的封禁率而生成。

## 取值范围
![](https://latex.codecogs.com/gif.latex?Pb\in&nbsp;[0,100])  
![](https://latex.codecogs.com/gif.latex?Sc_i\in&nbsp;[0,100])  
![](https://latex.codecogs.com/gif.latex?Pc\in&nbsp;[0,100])