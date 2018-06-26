# Player and Server Credit 玩家和服务器信誉

## Player Credit 玩家信誉
玩家信誉是一个用来衡量玩家的可接受程度的值，服务器可根据玩家的信誉值决定是否接受这个玩家加入服务器。

下列计算方法和公式都是暂定，在开发期间会不定期修改以适应实际需求。

### 计算方法（暂定）
首先计算目标玩家的封禁程度：  
![](https://latex.codecogs.com/gif.latex?Pb=\\frac{1}{n}\\sum_{i=1}^{n}&space;Sc_i)  
其中：  
![](https://latex.codecogs.com/gif.latex?\inline&space;Pb)=封禁程度  
![](https://latex.codecogs.com/gif.latex?\inline&space;Sc_i)=提交封禁的服务器可信度  
实际计算的时候![](https://latex.codecogs.com/gif.latex?\inline&space;Sc_i)只考虑服务时间长度大于100小时的服务器。同时封禁前玩家的游玩时间长度必须大于10分钟。

然后根据计算玩家的封禁程度![](https://latex.codecogs.com/gif.latex?Pb)和整体[概率分布](https://wikipedia.org/wiki/Probability_distribution)，计算出玩家的信誉：  
![](https://latex.codecogs.com/gif.latex?Pc=P(Pb\\leq&nbsp;Pb_i\\leq&nbsp;Pb_{max})\\times&nbsp;100=\\frac{\\sum_{Pb_i\\in(Pb,Pb_{max})}p(Pb_i)}{\\sum_{i=1}^{n}p(Pb_i)})  
其中：  
![](https://latex.codecogs.com/gif.latex?P\inline&space;c)=玩家信誉  
![](https://latex.codecogs.com/gif.latex?\inline&space;Pb)=目标玩家的封禁率  
![](https://latex.codecogs.com/gif.latex?\inline&space;Pb_i)=单个玩家的封禁率  
![](https://latex.codecogs.com/gif.latex?\inline&space;P(Pb_i))=分布律  
![](https://latex.codecogs.com/gif.latex?\inline&space;p(Pb_i))=封禁率  

### 概率分布
概率分布根据所有玩家的封禁率而生成。

### 取值范围
![](https://latex.codecogs.com/gif.latex?\inline&space;Pb\in&nbsp;[0,100])  
![](https://latex.codecogs.com/gif.latex?\inline&space;Sc_i\in&nbsp;[0,100])  
![](https://latex.codecogs.com/gif.latex?\inline&space;Pc\in&nbsp;[0,100])

## Server Credit 服务器信誉
服务器信誉是一个用来衡量服务器提交的封禁数据可信度的一个值，它可以判断这个服务器提交的封禁请求是否有效（非恶意提交）。基于安全因素，这个数据并不对外公开。

### 计算方法（暂定）
首先计算这个服务器的有效封禁次数：  
![](https://latex.codecogs.com/gif.latex?Se=\\frac{1}{n}\\sum_i^n{(1-Su_i)})  
其中：  
![](https://latex.codecogs.com/gif.latex?\inline&space;Se)=Effective bans by this server 有效封次数  
![](https://latex.codecogs.com/gif.latex?\inline&space;Su_i)=其它服务器对某个玩家的解封次数

然后根据概率分布计算这个服务器的信誉：  
![](https://latex.codecogs.com/gif.latex?Sc=P(Sb\\leq&space;Sb_i\\leq&space;Sb_{max})\\times&space;100=\\frac{\\sum_{Sb_i\\in(Sb,Sb_{max})}p(Sb_i)}{\\sum_{i=1}^np(Sb_i)})

## 封禁比例
![](https://latex.codecogs.com/gif.latex?Sr=\\frac{Stb}{Sto})  
这个数值用来确认服务器是否在大量恶意提交封禁。封禁比例=总封禁玩家量/总有效玩家（在线超过10分钟）量。

但每个服务器的封禁比例都不一样，所以不能单纯地比较某一服务器和所有服务器的平均值（利用概率分布也不准确）。具体怎么确定恶意提交暂定。。。

思路：
* 可以考虑过去一周内的封禁/总在线比，然后比较总封禁量/总在线比，超出一定比例（比如200%）则判断为异常提交
* 考虑过去一周的比，然后比较其它服的概率分布，超过一定比例（如80%）则判断为异常
* 不考虑任何比，接受所有封禁提交
* （有什么新的想法？）

## 无效封禁（暂定）
下列情况不会被API纳入信誉计算：
1. 服务器服务时间长度不足100小时（达到100小时之后，在之前提交的依然会被纳入计算）
1. 服务器提交封禁前，该玩家在线时长不足10分钟
1. 服务器最近一周提交的所有封禁，当天提交量和在线量之比反常（超出标准差60%）的时候

## 无效服务器判定（暂定）
下列情况会导致服务器新提交的封禁信息被直接无视
1. 服务器提交的封禁列表和其它某个服务器的在线列表高度吻合的时候
1. 服务器最近一段时间内（比如一个月）被申述成功次数/总封禁量之比达到一定值的时侯