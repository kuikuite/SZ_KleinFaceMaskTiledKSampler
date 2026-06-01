# SZ KleinTiled KSampler (Face Mask) Face Mask 版

这是基于 `Rocky-Lee-001/Comfy-SZ-KleinKSampler` 的修改版。

## 改动

新增可选输入：

- `face_mask`：ComfyUI `MASK` 输入。接入后启用人脸区域单独分块；不接时保持原始普通分块逻辑。

新增参数：

- `face_tile_width` / `face_tile_height`：人脸区域使用的 tile 尺寸。
- `face_overlap`：人脸区域 tile 的重叠像素。
- `face_padding`：在人脸 mask 外扩多少范围再分块，默认 `1.35`。
- `face_mask_threshold`：mask 大于该值才算人脸区域，默认 `0.2`。

## 原理

原节点把整张图切成普通 tile，逐块采样，再用羽化权重拼回去。

这个版本在有 `face_mask` 时会多做一层：

1. 普通 tile 只主要写入非人脸区域。
2. 根据 `face_mask` 找到人脸范围，并在人脸范围附近生成更细的人脸 tile。
3. 人脸 tile 只主要写入人脸区域。
4. 人脸和非人脸边界仍使用原节点的羽化权重和 mask 软融合。

简单说：脸单独精修，脸外照旧处理，最后柔和拼回一张 latent。

## 安装

把这个目录复制到：

```text
ComfyUI/custom_nodes/comfy-sz-klein-face-mask
```

目录里必须包含：

```text
comfy-sz-klein-face-mask/
  __init__.py
  sz_KleinTiledKSampler.py
```

然后重启 ComfyUI。重启后节点菜单里应该出现：

```text
SZ KleinTiled KSampler (Face Mask)
```

## 使用

在节点前面接一个能输出人脸/人物区域 mask 的节点，把它连到 `face_mask`。

推荐参数起点：

```text
tile_width / tile_height: 512
overlap: 128
face_tile_width / face_tile_height: 384
face_overlap: 192
face_padding: 1.35
face_mask_threshold: 0.2
```

如果脸部细节仍然不够，可以把 `face_tile_width/height` 降到 `256`，并保持较大的 `face_overlap`。
