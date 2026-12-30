---
title: 给原版地图加了缩放，顺便做了个导航
date: 2026-12-31 00:49:00
updated: 2026-12-31 00:56:19
tags:
  - Minecraft
  - Forge
  - Mod 开发
categories: 游戏
description: 我做了个 Forge 1.20.1 的 Mod，叫 Vanilla Map Expanded。手里的原版地图可以缩放、标点，还能选一面旗帜当目的地。
---

宣传片里那间小木屋，连底下的木平台算上也就 15 格宽。原版地图扩到最大，横着 16 格才画一个像素。

也就是说，**我家还没地图上那面旗子大。**

最近做了个 Forge 1.20.1 的 Mod，叫 **Vanilla Map Expanded**。现在想找我家，拿着原来的地图，按住 Alt 滚两下滚轮就能看清了。

<!-- more -->

{% raw %}
<link rel="stylesheet" href="/css/vanilla-map-expanded.css">
<div class="vme-journal">
  <div class="vme-cover">
    <a class="vme-scene" href="/img/vanilla-map-expanded/lake.webp" data-fancybox="vme" target="_blank" rel="noopener"><img src="/img/vanilla-map-expanded/lake.webp" width="1600" height="900" alt="晚霞映在湖面上，木屋屋顶的红旗就在烟囱旁边"></a>
    <div class="vme-identity"><span class="vme-icon" aria-hidden="true"></span><div><div class="vme-name">Vanilla Map <span>Expanded</span></div><div class="vme-meta">MC 1.20.1 · Forge · 0.5.3 Beta</div></div></div>
  </div>
  <div class="vme-actions">
    <a class="vme-primary" href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/download/v0.5.3/vanillamapplus-0.5.3.jar" download><b aria-hidden="true">↓</b> 下载 0.5.3 Beta</a>
    <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/tag/v0.5.3" target="_blank" rel="noopener">发布说明 ↗</a>
    <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded" target="_blank" rel="noopener">源码 ↗</a>
  </div>
  <p>给它剪了个宣传片，一共 24 秒。光是最后绕着房子飞的那两秒就重录了好几遍，第一版卡得跟放 PPT 一样。</p>
  <figure>
    <video width="1920" height="1080" controls playsinline preload="none" poster="/img/vanilla-map-expanded/cover.jpg" aria-label="Vanilla Map Expanded 英文实机演示，24 秒，无对白" onplay="const b=document.getElementById('bgm-player');if(b&amp;&amp;!b.muted){b.muted=true;const done=()=>{b.muted=false;this.removeEventListener('pause',done);document.removeEventListener('pjax:send',done)};this.addEventListener('pause',done);document.addEventListener('pjax:send',done)}"><source src="/img/vanilla-map-expanded/trailer.mp4" type="video/mp4"></video>
    <figcaption>片子里用的光影是 Sildur’s Vibrant v1.31 Medium。<a href="/img/vanilla-map-expanded/trailer.mp4" target="_blank" rel="noopener" style="display:inline">单独打开视频</a></figcaption>
  </figure>
  <h2 id="zoom">拿在手里和挂在墙上</h2>
  <p>照常做一张地图，拿在手上就能用。<kbd>Alt</kbd> 加滚轮调比例，<kbd>[</kbd> 和 <kbd>]</kbd> 也行。想瞄一眼全图就按住 <kbd>V</kbd>，松开还是刚才的大小。</p>
  <p>挂墙上那张也能调。潜行时右键展示框就能切换比例，平时右键还是旋转。这样家里可以挂着整个湖的全景，出门带的副本就只看家附近这一小块，两边互不影响。</p>
  <p>要是走到地图外面了，那还是得去找制图台。原版扩满以后还能再加一次纸，默认最大能画到 4096 × 4096 格。没探索过的地方照样是空的。</p>
  <h2 id="pin">地图上那条虚线</h2>
  <p>仔细看片子的话，去的时候有条虚线，回来的时候就没了。两次用的其实是不同的标记。</p>
  <p>去的时候我按 <kbd>M</kbd> 打开地图，在右上角点了一下右键。这里可以按住左键拖动，滚轮缩放。只要是已经探过的地方，都可以临时标个点。</p>
  <figure><a href="/img/vanilla-map-expanded/pin.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/pin.webp" width="1600" height="900" loading="lazy" alt="展开的地图上，光标移到了东北方向的一处河湾，旁边显示坐标"></a><figcaption>鼠标指的地方就是这趟要去的位置。下面那个红点是家。</figcaption></figure>
  <p>关掉界面，手里的地图上就会多一条从自己连到目标的虚线。转个身，让白箭头对准虚线，顺着走就行了。快到的时候标记会自己消失。至于中间隔着一座山还是一片海，它就不管了。</p>
  <p id="home"><span id="return"></span>回去的时候我用的是屋顶那面红旗。原版 Java 版就可以拿地图右键旗帜，把它记在地图上。我给这个功能加了个列表，拿着地图按 <kbd>G</kbd> 就能选要去哪一面旗。太远看不见的话，地图边上会有箭头指路。</p>
  <figure><a href="/img/vanilla-map-expanded/banner.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/banner.webp" width="1600" height="900" loading="lazy" alt="旗帜列表里有红色的 Home 和另一面蓝旗"></a><figcaption>红旗在铁砧上改过名，所以这里显示 Home。蓝旗没改名，后面跟着一串坐标。</figcaption></figure>
  <div class="vme-pair">
    <figure><a href="/img/vanilla-map-expanded/outbound.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/outbound.webp" width="1600" height="900" loading="lazy" alt="去程白箭头沿着虚线指向右上方的临时目的地"></a><figcaption>临时标的点，在右上角。</figcaption></figure>
    <figure><a href="/img/vanilla-map-expanded/return.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/return.webp" width="1600" height="900" loading="lazy" alt="返航时箭头朝向地图下方的 Home 红旗，距离还剩 46 格"></a><figcaption>选中 Home，离家还有 46 格。</figcaption></figure>
  </div>
  <p>第一遍录的时候，光顾着调镜头怎么走，忘了调人物朝向。结果人往右上角走，白箭头朝下，愣是倒着走了一路。</p>
  <h2 id="install">安装和联机</h2>
  <p><strong>Minecraft Java 版 1.20.1 · Forge 47.3.0+ · Java 17</strong></p>
  <p>把 <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/download/v0.5.3/vanillamapplus-0.5.3.jar" download>vanillamapplus-0.5.3.jar</a> 丢进 <code>mods</code> 文件夹就行。文件名还叫 VanillaMapPlus，没下错。</p>
  <p>联机的话，服务端和每个人的客户端都要装同一版。普通联机不用装 FTB Teams。</p>
  <div class="vme-note"><strong>想和朋友共用一张图，记得先复制。</strong> 两个人就算站在一起，各自开一张空地图，拿到的地图编号也可能不一样。看着是同一个地方，分享标点的时候就对不上了。</div>
  <p>临时标的点默认只有自己能看见。要分享给队友，得在两边都装上 FTB Teams、FTB Library 和 Architectury API，服务端开启队伍联动。组好队以后按 <kbd>M</kbd> 标个点，点「分享队伍」。队友要在同一个维度，身上带着那张地图的副本。</p>
  <p>现在还是 0.5.3 Beta，老存档记得先备份。「对局域网开放」我还没测完。碰到 bug 的话可以去 <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/issues" target="_blank" rel="noopener">GitHub 提个 issue</a>，说一下怎么触发的，能附上日志就更好了。</p>
  <div class="vme-end">模组作者 FrostLeafKEE · LGPL-3.0-only<br>宣传片的方块转场和纸纹改编自 <a href="https://github.com/qianqiucn/Chiakis-video-skill/releases/tag/library" target="_blank" rel="noopener">Chiaki 素材库</a>（mg/028、texture/114），经调色、取帧和变速处理，采用 <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> 许可。</div>
</div>
{% endraw %}
