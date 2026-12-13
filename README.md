# 大地の閾を探して · 第八秒的折痕

**基于 [Cyaegha_Xu / novahanser 的可编辑 PV 工程](https://github.com/novahanser/ai-motion-creation/releases/tag/looking-for-edge-of-ground-20261127) 的非官方全曲续制。** 从 1 分 53 秒到 8 分 22.4 秒。

![折星仪的三个时刻](orbit.png)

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
