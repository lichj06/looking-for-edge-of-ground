# 大地の閾を探して · 第八秒的折痕

**基于 [Cyaegha_Xu / novahanser 的可编辑 PV 工程](https://github.com/novahanser/ai-motion-creation/releases/tag/looking-for-edge-of-ground-20261127) 的非官方全曲续制。** 从 1 分 53 秒到 8 分 22.4 秒。

![折星仪的三个时刻](orbit.png)

## 从第 8 分 22 秒继续做

**[下载可编辑工程 v1.0.0 · 577 MB](https://github.com/lichj06/looking-for-edge-of-ground/releases/download/v1.0.0/EdgeEdit-v1.0.0.zip)**　·　[发布说明与校验值](https://github.com/lichj06/looking-for-edge-of-ground/releases/tag/v1.0.0)

完整解压，使用 Blender 5.2 打开 **EdgeEdit/EDIT.blend**。172 个镜头可独立剪辑。全长 960×540、30 fps 无声代理，共 15,072 帧；延长时间线就能从第 15,073 帧续写。音乐请自备。After Effects 可运行 AE_Edit.jsx 建立剪辑合成。

要改星盘的纸星、银翼、灯光和相机，打开 **planche/Planche_312.blend**。要从图层重算其他镜头，请另下[原作者的轻量工程](https://github.com/novahanser/ai-motion-creation/releases/tag/looking-for-edge-of-ground-20261127)，按包内 README.md 使用 reprint.py、middle.py 和 hinge.py。剪辑代理已合成，不能直接拆层。此版本不是 4K 母带，亦不包含原曲、完整歌词或上游原始工程。使用与改作请保留原作者署名，遵守包内非商业许可。

## 只看代码和独立实验

**[下载完整制作源码选集 · ZIP](https://github.com/lichj06/looking-for-edge-of-ground/raw/main/looking-for-edge-of-ground.zip)**　/　[制作手记](NOTES.md)　/　[折星仪源码](index.html)

先复建中篇，再调整人物动作、摄影和机械光钟，以每秒 60 帧重新合成。前后篇沿用原作蓝白印刷语言，续写纸星、海浪与绘本的故事。制作过程中使用了 Codex 和生成式 AI。没有直接拼入原投稿视频。

## 不用原曲和角色素材也能做的三个实验

解压后进入 looking-for-edge-of-ground 文件夹。浏览器打开 demo/index.html 可以拖动折星仪的时间轴。另两个实验建议使用 Python 3.12，海浪需要 OpenGL 3.3。

~~~sh
python -m pip install -r requirements.txt
python preview_audio.py steps.wav
python -m pip install Pillow moderngl glcontext
python -B src/smoke_ocean.py --second 2.5 --png ocean-height.png
~~~

源码包收录 172 个镜头的时间表、渲染与合成脚本、着色器、拟音和制作说明。完整成片依赖另行准备的图层、字稿、底片与音乐，本仓库不能一键重渲全片。

## 署名与许可

原曲：かめりあ feat. 初音ミク《大地の閾を探して -Looking for Edge of Ground-》。角色：Hatsune Miku © Crypton Future Media, Inc. 2007。原曲、角色美术、原作者工程与成片未随包提供。

[原作者仓库](https://github.com/novahanser/ai-motion-creation) · [上游许可](https://github.com/novahanser/ai-motion-creation/blob/main/LICENSE.md) · [本版许可](LICENSE) · [代码](PolyForm-Noncommercial-1.0.0.txt) · [设计和文档](CC-BY-NC-4.0.txt)

Required Notice: Copyright 2026 novahanser (https://github.com/novahanser)

