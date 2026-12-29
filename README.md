# Dragon Girl 3D Model / 龙女 3D 模型

## 简体中文

这是根据四视图参考图在 Blender 中制作的龙女 3D 模型，当前版本为最终精修版 v2。模型包含镂空扇形蕾丝、立体刺绣、缎面与织物材质、细分发丝、皮肤毛孔，以及按四视图还原的鞋履、饰品和翅膀。最后一轮精修修复了侧面龙角与耳后的暗缝、后领接缝、腰部布料穿插和裙背高光硬线。

全部 5 个最终文件可从 **[v2-final Release](https://github.com/J1bD/dragon-girl-3d/releases/tag/v2-final)** 下载。GLB、FBX 和 BLEND 文件均超过 GitHub 普通 Git 文件 100 MB 的限制，因此仅作为 Release 附件提供。此私有仓库的分支中只保存说明文档和两张预览图。

导入 Tripo 时建议使用 `dragon-girl-tripo.glb`。该文件为 148.73 MB，低于 150 MB，但余量很小。模型约有 **226 万个三角面**，如果导入或处理时性能不足，建议先减面再使用。实时皮肤透光和织物光泽仅保留在 `.blend` 文件中；GLB 和 FBX 使用烘焙材质。

## English

Final polished v2 of the Dragon Girl 3D character, built in Blender from four-view reference images. Details include openwork scalloped lace, raised embroidery, distinct satin and fabric surfaces, subdivided hair, skin pores, and footwear, accessories, and wings based on the references. The final pass refined the side seams around the horns and ears, the back collar seam, fabric intersections at the waist, and harsh highlight lines on the back of the skirt.

Download all five final files from the **[v2-final Release](https://github.com/J1bD/dragon-girl-3d/releases/tag/v2-final)**. The GLB, FBX, and BLEND files each exceed GitHub's 100 MB limit for regular Git files, so they are distributed only as Release assets.

For Tripo, use `dragon-girl-tripo.glb`. At 148.73 MB, it is just under the 150 MB limit. The model contains **2,261,546 triangles**, so it may need decimation if importing or processing it is too demanding. Real-time skin translucency and fabric sheen are preserved only in the `.blend` file; the GLB and FBX exports use baked materials.

## Final v2 files / 最终 v2 文件

| File | Bytes | Size (1 MB = 1,000,000 bytes) | Description |
| --- | --- | --- | --- |
| [dragon-girl-tripo.glb](https://github.com/J1bD/dragon-girl-3d/releases/download/v2-final/dragon-girl-tripo.glb) | 148,727,168 | 148.73 MB | glTF 2.0 binary, recommended for Tripo / 推荐用于 Tripo |
| [dragon-girl-tripo.fbx](https://github.com/J1bD/dragon-girl-3d/releases/download/v2-final/dragon-girl-tripo.fbx) | 147,902,540 | 147.90 MB | Kaydara binary FBX 7400 |
| [dragon-girl-master.blend](https://github.com/J1bD/dragon-girl-3d/releases/download/v2-final/dragon-girl-master.blend) | 132,880,426 | 132.88 MB | Blender 5.3.1 master file / Blender 主文件 |
| [verify-4view-compare.png](https://github.com/J1bD/dragon-girl-3d/releases/download/v2-final/verify-4view-compare.png) | 16,899,465 | 16.90 MB | Four-view comparison, 4577×4076 / 四视图对比 |
| [verify-beauty-views.png](https://github.com/J1bD/dragon-girl-3d/releases/download/v2-final/verify-beauty-views.png) | 11,884,485 | 11.88 MB | Beauty and detail renders, 3720×3249 / 特写渲染 |

Total / 总计: 458,294,084 bytes (458.29 MB).

## Technical specifications / 技术规格

| Item | Specification |
| --- | --- |
| GLB | glTF 2.0; 40 meshes, 9 materials, 31 textures, 31 embedded images |
| Geometry | 2,261,546 triangles; normals present on every GLB mesh primitive |
| Scale and placement | Height 1.65 m; feet at the ground level (glTF Y = 0) |
| Rigging | No skins or animations in the GLB |
| FBX | Kaydara binary FBX 7400 |
| Blender master | Blender 5.3.1; 50 objects, 41 meshes, 21 materials, 31 images |

## Previews / 预览

### Four-view comparison / 四视图对比

![4-View Compare](verify-4view-compare.png)

### Beauty views / 特写渲染

![Beauty Views](verify-beauty-views.png)

## SHA-256 checksums / 校验值

```text
07511b4a9bc861e375325ff619d6291a1dd59e57b6b6bda8a70fee86186d9f7f  dragon-girl-tripo.glb
db52c973ccef1b79e4464c5f37f3d26bbf24b935b25b8e733c0bb1812a323bd7  dragon-girl-tripo.fbx
eaf65d4c90b060bcdcaf27283e9a3bcc3815b88f6a3bb3ae1561d12f5c3147be  dragon-girl-master.blend
306a11d3ba3c506e3793d792a7a17f61e3e89bb98d85b14996234fe526d0048b  verify-4view-compare.png
80aaf22d6b3841fa89c0ce0a0c7a1352af0e3e4f1f8ba1fb3694934f631b9a9a  verify-beauty-views.png
```
