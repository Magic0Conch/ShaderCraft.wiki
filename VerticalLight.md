# 效果
![verticalLight](https://github.com/Magic0Conch/ShaderCraft/assets/53852904/2a13f46c-e028-4545-a127-dc951d9c6266)
[![Vertical Light]()](https://onedrive.live.com/embed?cid=41A7953B88DE463A&resid=41A7953B88DE463A%2111743&authkey=AOiF5ljETnnQTQM)

# 实现


1. 为building赋予单独的层。
2. 指定单独的相机渲染building层的建筑物。
3. 对上面的相机进行Directional Blur处理(Directional Blur要使用2个buffer进行多次模糊)。
4. 定义一个compShader，组合模糊结果和底图。
