---
title: "仅145页论文！黎曼猜想被OpenAI用全新方法证明"
source: 量子位
url: https://www.qbitai.com/2026/12/516751.html
date: 2026-12-14
published_at: 2026-12-13T03:54:26+00:00
tag: 论文研究
item_id: 204f43b4e35cd2cc
---
# 仅145页论文！黎曼猜想被OpenAI用全新方法证明

数学家已验证

> 闻乐 发自 凹非寺
>
> 量子位 | 公众号 QbitAI

太魔幻了，谁懂啊！！！

人类苦苦研究了167年的**黎曼猜想**，被AI一题多解了……

OpenAI也带着自己的证明杀过来了，走的还是一条不同的证明路线。

祭出了一套AI自己发展出来的新数学理论，从研究矩阵乘法的计算复杂度，一路干到了黎曼猜想。

145页论文、近20万行Lean形式化证明代码，统统公开。

![](https://i.qbitai.com/wp-content/uploads/2026/12/26ca5095b3457292e2c468ba8a7848f7.png)

MIT数学家火速下场验货，直接动用了一台192核CPU的云服务器。

一通验证下来，**全绿！**

![](https://i.qbitai.com/wp-content/uploads/2026/12/946c96d763ee463b9cfc90544f36d4da.jpeg)

而且，OpenAI这次给出的还是适用范围更广的**扩展黎曼猜想（Extended Riemann Hypothesis，ERH）**的证明，经典黎曼猜想只是其中的一个特例。

甚至，黎曼猜想只是OpenAI这波数学研究成果中的一项。

一同公开的足足有12篇论文，abc猜想、Schanuel猜想、Mumford–Tate猜想……

随便拎一个出来，都是数学界出了名的硬骨头。

# AI给黎曼猜想搞出了一题多解

OpenAI此次公开的论文中，核心定理是这样的：

对于任意数域K，其Dedekind ζ函数在临界带内的所有零点，实部都等于1/2。

经典黎曼猜想研究的是黎曼ζ函数，而Dedekind ζ函数可以看作它在更一般的数域上的推广。

当K取有理数域时，Dedekind ζ函数就退化为经典的黎曼ζ函数，上述结论也就回到了经典黎曼猜想。

除此之外，论文还给出了关于Dirichlet L函数、Hecke L函数以及Artin L函数的相关结果。

相比于此前Anthropic数学家Levent Alpöge与Claude给出的证明，两者采用的数学工具大不相同。

Alpöge与Claude通过一系列**θ提升（Theta Lifts）**完成了黎曼猜想及广义黎曼猜想的证明。

OpenAI则是将Stepanov方法，以及数学家Bombieri关于有限域上曲线的证明思想，推广到了数域。

tepanov方法的基本思想，是构造一个特殊的非零辅助函数，使其在目标点上高阶消失，再利用函数零点与极点之间的数量约束，反过来限制目标点的数量。

但从有限域上的曲线到经典数论问题，数学对象和研究环境都发生了变化，原有的数学工具没法直接照搬。

为此，OpenAI引入了三项关键工具：

- 位置化张量（Placed Tensors）
- 几何张量泛函（Geometric Tensor Functionals）
- Dwork分裂函数（Dwork’s Splitting Function）

![](https://i.qbitai.com/wp-content/uploads/2026/12/a6268b7f99966eed2e7ab18eaeaf6d0d.png)

通过这些工具建立起新的张量构造，替代Bombieri原有论证中的单个范德蒙德行列式。

论文中还专门放了一张表格，将两套方法中的数学对象和构造逐项进行了对照。

![](https://i.qbitai.com/wp-content/uploads/2026/12/0dc028001d951d3a985c3f1129bc7c3b.png)

整个证明采用了反证法的思路。

假设存在一个偏离临界线的非平凡零点，那么某些区间内素数的加权分布就会出现特定的异常。

OpenAI利用这种异常建立张量构造，再沿着不同的数学路径，分别推导其中几何量的上界和下界。

最终，两组约束产生矛盾，最初关于非平凡零点偏离临界线的假设也就无法成立。

![](https://i.qbitai.com/wp-content/uploads/2026/12/af63f72ae20e325379fbdafe272dd49f.png)

而支撑这套证明的关键数学理论——

**算术张量几何（Arithmetic Tensor Geometry），居然也是OpenAI自己发展出来的。**

11月24日，OpenAI公布了一批关于计算复杂度的数学研究成果。

当时，为了研究矩阵乘法、整数乘法、有限傅里叶变换等计算问题，OpenAI发展出了一套名为张量欧氏几何（Euclidean Geometry of Tensors）的理论。

没想到，距离这批成果公开还不到三个星期，OpenAI就拿出了进一步发展而来的算术张量几何理论，并将其应用于数论研究。

OpenAI自己在研究日志中，都忍不住用了「令人意外」（surprisingly）来形容这一理论上的联系。

![](https://i.qbitai.com/wp-content/uploads/2026/12/054acfe8575e6bfd45e98505b622870a.png)

# 数学家验证0报错

对于这套新的证明，MIT数学家Andrew Sutherland已经进行了一轮相当全面的检查。

整个形式化证明及其在仓库中的依赖，涉及1081个模块、199784行Lean代码。

他租用了一台配备192核AMD EPYC处理器的云服务器，并将证明代码的执行过程放在了无法访问网络的沙箱中。

从重新编译代码、检查定理依赖的公理，到使用Lean内核和独立证明检查器重新验证，全部顺利通过，相关定理也仅依赖Lean的三项标准公理，没有额外引入未经证明的假设。

![](https://i.qbitai.com/wp-content/uploads/2026/12/0ba23db61f66c1eb06d2077f5fe3da6d.png)

另一边，滑铁卢大学数学家Michael Rubinstein借助Claude Code组织验证工作，动用了多种独立证明检查器，最终也顺利通过了扩展黎曼猜想的形式化证明检查。

![](https://i.qbitai.com/wp-content/uploads/2026/12/de2208ef36e2275e50b5c385a844b9a5.png)

OpenAI这波一口气上传了12篇数学论文，涉及一系列数论、代数几何领域的重大猜想，比如Schanuel猜想、奇数ζ值的代数独立性、abc猜想……

不过，就在OpenAI这次交卷的5天前，Anthropic数学家Levent Alpöge也刚刚宣布，在Claude的大量辅助下，获得了包括abc猜想、Vojta猜想、扩展黎曼猜想新证明在内的一系列数学研究成果。

OpenAI在此次更新日志中还专门提到了Alpöge的研究。

![](https://i.qbitai.com/wp-content/uploads/2026/12/01fd0360bbb20d0e7634179e51105384.png)

对此，OpenAI表示自己并不主张成果的优先权，希望与数学界分享的是自己的研究方法，以及数论与张量欧氏几何之间出人意料的联系……

参考链接：

\[1\]https://github.com/openai/math/blob/main/history.md/

\[2\]https://x.com/App0zai/status/2131825284496462076/

\[3\]https://math.mit.edu/\~drew/erh/

\[4\]https://www.math.uwaterloo.ca/\~mrubinst/openai\_erh/

*版权所有，未经授权不得以任何形式转载及使用，违者必究。*

![](http://www.qbitai.com/wp-content/themes/liangziwei/imagesnew/head.jpg)


- [2万+大学生涌入CANN开源社区搞开发](https://www.qbitai.com/2026/12/517230.html)*2026-12-14*
- [昆仑万维方汉：中国短剧正在成为全球第四大视听形态 | MEET2027](https://www.qbitai.com/2026/12/516815.html)*2026-12-13*
- [Qwen-SVG离大谱，连声音都能Coding了](https://www.qbitai.com/2026/12/516721.html)*2026-12-12*
- [离谱！奥特曼的个人Agent开始主动刷新数学世界纪录了…](https://www.qbitai.com/2026/12/515687.html)*2026-12-07*
