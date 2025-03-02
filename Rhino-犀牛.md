# 移动物体对齐轴
https://www.youtube.com/watch?v=OF6AgTJuWuU


# 空心模型
犀牛7
第一步：偏移曲面并形成较小的实体  
第二步：全选两个不接触的实体  
第三步：键入 `NonmanifoldMerge` 命令  
CreateRegions

https://docs.mcneel.com/rhino/mac/help/en-us/commands/nonmanifoldmerge.htm  
https://docs.mcneel.com/rhino/mac/help/en-us/commands/createregions.htm

https://discourse.mcneel.com/t/what-is-nonmanifoldmerge/5778  
https://hydraulicdesign.blogspot.com/2010/10/non-manifold-edges.html  
https://www.itascainternational.com/software/nonmanifoldmerge  

# 破面分析

https://tips.cn.rhino3d.com/2020/07/15/rhino-repair-broken-surface-model/


# 切割面

直接提取曲面边缘曲线： `DupEdge`（提取边缘）或 `DupBorder`（提取边界）  
提取曲面的结构线（Isocurve）： `ExtractIsocurve`  
提取目标子曲面：`ExtractSrf`  
分割：`Split` 

生成交线：`Intersect`  
延伸曲面：`ExtendSrf`  


# 曲型排扣
1. 制作截面曲线、基准直线、曲面线
2. 截面 `挤出` 与基准线一样长度的体积
3. 使用沿曲线流动 `Flow` ，选挤出体，选基准直线，选曲面线，勾选延展s `Stretch`

需要注意，挤出长度需要与基准直线一致，如果有需要再延展Z方向调整，可以选取 `Roadlike`


