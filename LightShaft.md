
## 效果
[![LightShaft.mp4](https://www.bing.com/images/search?view=detailV2&ccid=k3mUNzs6&id=58F71BA670BF4B66B668A735C04BDF77473B118F&thid=OIP.k3mUNzs67roTUVGkiuOYjgAAAA&mediaurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR.937994373b3aeeba135151a48ae3988e%3frik%3djxE7R3ffS8A1pw%26riu%3dhttp%253a%252f%252fpic.616pic.com%252fys_img%252f00%252f10%252f14%252fSPr1HONpuW.jpg%26ehk%3d2Nch6uc5JACVzcaOkSrODpqW6y2RNxjJAmhBXupICzU%253d%26risl%3d%26pid%3dImgRaw%26r%3d0&exph=260&expw=260&q=%e8%a7%86%e9%a2%91%e6%92%ad%e6%94%be%e5%9b%be%e9%93%be%e6%8e%a5&simid=608028624977595089&FORM=IRPRST&ck=086D52BA64126C1897B0C872F9BD612A&selectedIndex=5)](https://onedrive.live.com/embed?cid=41A7953B88DE463A&resid=41A7953B88DE463A%2110604&authkey=AMtWKLLRTeVRxgU)
## 一些算法
### 重建世界坐标
1. 计算相机到近平面4个点的方向向量。
2. float scale = topLeft.magnitude / near; 计算一个scale, 传递的方向向量要根据这个scale放缩。
3. 顶点着色器传递这4个向量，让它自动插值。
4. 片段着色器里，先将01范围的深度映射到相机空间，然后将插值好的方向向量乘上这个深度加上相机位置就能得到点的世界坐标。

```cpp
float linearDepth = LinearEyeDepth(depth);
return _WorldSpaceCameraPos + linearDepth * rayDir;
```

### 计算太阳的UV坐标
在CPU中计算。
1. 算相机正向和太阳光的夹角。
2. 根据近平面和上一步的夹角算light方向和近屏幕的交点距离。
3. 有相机位置就能算出交点世界坐标。
4. 最后把交点从世界转到UV坐标。

## UE部分源码参考
Engine\Source\Runtime\Renderer\Private\LightShaftRendering.cpp

Engine\Shaders\Private\LightShaftShader.usf

UE实现主要分为4个部分
1. AddLightShaftSetupPass:

1.1 AddDownsamplePass（降采样，实际上是把屏幕边缘和深度高的地方加遮罩，后续只对不遮挡的部分进行计算。）

1.2 AddTemporalAAPass
时间相邻的抗锯齿

1.3 AddRadialBlurPass
径向模糊，对角线的算子，在斜着的方向上采样，这里径向模糊的中心就是太阳。径向模糊可以进行多次。

2. AddOcclusionTermPass
合并LightShaft，然后调色。