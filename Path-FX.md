# 效果预览
[![Path FX]()](https://onedrive.live.com/embed?cid=41A7953B88DE463A&resid=41a7953b88de463a%2111742&authkey=AKZDguL_qLvQv-Q)

# 难点
路径宽度有纹理坐标的变化而不是纯色，因此必须要生成三角网格，而保证三角网格在任意路径点的作用下不交叉和拐角的平滑网格与纹理过渡是个难以解决的问题。

一个拐角纹理过渡失败和网格交叉的案例：  
![图片](https://github.com/Magic0Conch/ShaderCraft/assets/53852904/18a404e9-3d4f-4f5a-93a0-59178f7da09f)


# 实现过程
1. 定义平面。
2. 求交点。
3. 根据交点生成顶点。(沿着法线生成顶点，对于拐角处生成顶点要按照圆环特殊处理。)  
![图片](https://github.com/Magic0Conch/ShaderCraft/assets/53852904/aa139185-b3c2-4343-b5ce-be52eab1e7ba)

4. 曲面细分。（定义分割段数）
5. 三角化。（指定三角形的顶点下标）  
6. uv映射。  
7. 纹理和动画:  
A、贴图（对复杂图案）  
B、程序化纹理(sdf函数，对简单图案)  



