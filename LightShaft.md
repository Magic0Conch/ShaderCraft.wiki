
# LightShaft
## 效果
[![LightShaft.mp4]()](https://onedrive.live.com/embed?cid=41A7953B88DE463A&resid=41a7953b88de463a%2111746&authkey=ALqqAaXBsQZfI7o)
## Light Shaft的实现
### 1.计算太阳的UV坐标:
1. 算相机正向和太阳光的夹角。
2. 根据近平面和上一步的夹角算light方向和近屏幕的交点距离。
3. 有相机位置就能算出交点世界坐标。
4. 最后把交点从世界转到UV坐标。

<img src="https://github.com/Magic0Conch/ShaderCraft/assets/53852904/78db446e-114b-466d-ba5d-035273b39f9a" width="250">

```cpp
float linearDepth = LinearEyeDepth(depth);
return _WorldSpaceCameraPos + linearDepth * rayDir;
```
### 2.Downsample pass:
与其说是降采样，不如说是加遮罩层。
1. 遮蔽屏幕边缘。
2. 遮蔽小于_OcclusionDepthRange的近处着色点。
3. 遮蔽luminance小于_BloomThreshold的区域。
4. 根据距离sunuv的远近按比例遮蔽（越近遮的越少）。

#### 参数
_BloomThreshold：亮度的阈值，超过这个阈值的颜色会被调整。

_BloomMaxBrightness、_BloomScale：影响亮部放缩的程度。

_OcclusionDepthRange：距离至少多远，才不会被屏蔽


<img src="https://github.com/Magic0Conch/ShaderCraft/assets/53852904/97d31d18-7db6-4663-af00-ded5489d5785" width="250">

[![DownSample.gif]()](https://1drv.ms/i/s!AjpG3og7ladB22BGXTSmcNvtsIbF?e=n3iYb3)

### 3.Pass2:TAAPass
### 4.Pass3:RadialBlurPass

1. 计算当前UV坐标指向径向模糊中心的方向向量（不归一化）。
2. 分段采样相加。
<img src="https://github.com/Magic0Conch/ShaderCraft/assets/53852904/12810a00-68a7-4077-a9df-b887c06e2f1c" width="250">

#### 参数
_NumSamples：采样次数

### 5.Pass4:TAAPass
UE中包好调色、色调映射等工作，这里直接相加并进行saturate。

## UE部分源码参考
Engine\Source\Runtime\Renderer\Private\LightShaftRendering.cpp

Engine\Shaders\Private\LightShaftShader.usf

UE实现主要分为4个部分

1.AddLightShaftSetupPass:

1.1 AddDownsamplePass（降采样，实际上是把屏幕边缘和深度大的地方加遮罩，后续只对不遮挡的部分进行计算。）

1.2 AddTemporalAAPass 时间采样抗锯齿

1.3 AddRadialBlurPass 径向模糊，对角线算子，在斜着的方向上采样，这里径向模糊的中心就是太阳。径向模糊可以进行多次。

2.AddOcclusionTermPass 合并LightShaft，然后调色。

