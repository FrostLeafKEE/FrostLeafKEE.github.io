---
title: 我给 Minecraft 的原版地图加了个「回家」功能
date: 2026-12-31 00:49:00
tags:
  - Minecraft
  - Forge
  - Mod 开发
categories: 游戏
description: Vanilla Map Expanded 是我为 Minecraft Java 版 1.20.1 做的原版地图增强模组。拿起纸地图，放大河湾、标记目的地，再跟着家门口的旗帜回家。附实机演示和 Forge 下载。
---
在湖中央盖了间小屋，出门砍了趟树，回来的时候却发现，每个河湾看着都像自己家门口。你会按 F3 记下坐标，还是在屋顶垒一根特别高的泥土柱？

我选了第三种办法，在屋顶插一面红旗，让手里的纸地图告诉我离家还有多远。这就是我做的 **Vanilla Map Expanded（原版地图增强）**。

<!-- more -->

{% raw %}
<link rel="stylesheet" href="/css/vanilla-map-expanded.css">
<div class="vme-journal">
  <div class="vme-cover">
    <a class="vme-scene" href="/img/vanilla-map-expanded/lake.webp" data-fancybox="vme" target="_blank" rel="noopener"><img src="/img/vanilla-map-expanded/lake.webp" width="1600" height="900" alt="晚霞映在湖面上，木屋屋顶的红旗就在烟囱旁边"></a>
    <div class="vme-edition">FIELD NOTES　/　01</div>
    <div class="vme-identity"><span class="vme-icon" aria-hidden="true"></span><div><div class="vme-name">Vanilla Map <span>Expanded</span></div><div class="vme-meta">MC 1.20.1 · Forge · 0.5.3 Beta</div></div></div>
  </div>
  <div class="vme-actions">
    <a class="vme-primary" href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/download/v0.5.3/vanillamapplus-0.5.3.jar" download><b aria-hidden="true">↓</b> 下载 0.5.3 Beta</a>
    <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/tag/v0.5.3" target="_blank" rel="noopener">发布说明 ↗</a>
    <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded" target="_blank" rel="noopener">源码 ↗</a>
  </div>
  <p>我很喜欢原版地图举起来会挡住视线的那个动作。赶路时看风景，到了岔路口停下来，低头翻一下地图，认准方向再走。所以我把缩放、标点和导航都做在了原来的地图上。收起地图，屏幕角落也就清清爽爽了。</p>
  <figure>
    <video width="1920" height="1080" controls playsinline preload="none" poster="/img/vanilla-map-expanded/cover.jpg" aria-label="Vanilla Map Expanded 英文实机演示，24 秒，无对白" onplay="const b=document.getElementById('bgm-player');if(b&amp;&amp;!b.muted){b.muted=true;const done=()=>{b.muted=false;this.removeEventListener('pause',done);document.removeEventListener('pjax:send',done)};this.addEventListener('pause',done);document.addEventListener('pjax:send',done)}"><source src="/img/vanilla-map-expanded/trailer.mp4" type="video/mp4"></video>
    <figcaption><b>24 秒实机演示</b>从湖边出发，在地图上标个点，再跟着红旗回家。<a href="/img/vanilla-map-expanded/trailer.mp4" target="_blank" rel="noopener" style="display:inline">单独打开视频</a></figcaption>
  </figure>
  <h2 id="home"><i>01</i>出门前，先给家起个名字</h2>
  <p>准备一张普通的原版地图，再拿一面旗帜，在铁砧上把它改名叫 <strong>Home</strong>。把旗帜插在家门口，拿着地图对它点一下右键。看到地图上多了个同色的标记，就可以放心出门了。</p>
  <p>片子里我把红旗插在了湖心小屋的屋顶。另一面蓝旗留给了远处的据点。给旗帜起个好记的名字，后面选目的地的时候就不用猜哪一串坐标才是家了。</p>
  <h2 id="zoom"><i>02</i>沿河走，拉近看看岔路</h2>
  <p>拿着地图按住 <kbd>Alt</kbd> 滚动鼠标滚轮，就能在小路和整段海岸线之间切换。想看看自己走了多远，按住 <kbd>V</kbd> 看全图，松手就回到刚才的比例。习惯用键盘的话，<kbd>[</kbd> 和 <kbd>]</kbd> 也能缩放。</p>
  <div class="vme-note"><strong>想把更远的地方也画进去？</strong> 滚轮只管看多近。要扩大地图能记录的范围，把已经扩到原版上限的地图和纸放进制图台，再扩一次。默认最大范围是 4096 × 4096 格，没去过的地方依然要自己走一趟。</div>
  <h2 id="pin"><i>03</i>看到好地方，顺手标个点</h2>
  <p>比如上次沿河走的时候，看中了一片适合盖码头的空地。这次带齐木头，按 <kbd>M</kbd> 展开地图，按住左键拖动，滚轮放大，再对着<strong>已经探索过的那块地</strong>点右键。</p>
  <figure><a href="/img/vanilla-map-expanded/pin.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/pin.webp" width="1600" height="900" loading="lazy" alt="展开的地图上，光标移到了东北方向的一处河湾，旁边显示坐标"></a><figcaption><b>选位置</b>右上角是这趟要去的地方，下面的红色标记是家。点图片可以放大看。</figcaption></figure>
  <p>关掉大地图，低头看手里的纸地图。转身让白箭头对准虚线，向前走，看着距离一点点变小。快到地方时，临时导航会自动结束。</p>
  <div class="vme-note">虚线指的是<strong>直线方向</strong>。要是它指向湖对面，记得带船，地图可不会帮你修桥。</div>
  <h2 id="return"><i>04</i>天快黑了，按 G 回家</h2>
  <p>拿着地图按 <kbd>G</kbd>，从旗帜列表里选中 <strong>Home</strong>。这次要认的是红旗和距离。要是家已经跑到纸面外面去了，沿着地图边缘的箭头走就好。</p>
  <figure><a href="/img/vanilla-map-expanded/banner.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/banner.webp" width="1600" height="900" loading="lazy" alt="旗帜列表里有红色的 Home 和另一面蓝旗"></a><figcaption><b>选旗帜</b>离家还有 57 格。选第一行的 Home，掉头返航。</figcaption></figure>
  <div class="vme-pair">
    <figure><a href="/img/vanilla-map-expanded/outbound.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/outbound.webp" width="1600" height="900" loading="lazy" alt="去程白箭头沿着虚线指向右上方的临时目的地"></a><figcaption><b>去程</b>临时标点，跟着虚线走。</figcaption></figure>
    <figure><a href="/img/vanilla-map-expanded/return.webp" target="_blank" rel="noopener" data-fancybox="vme"><img src="/img/vanilla-map-expanded/return.webp" width="1600" height="900" loading="lazy" alt="返航时箭头朝向地图下方的 Home 红旗，距离还剩 46 格"></a><figcaption><b>返程</b>认准红旗，还剩 46 格。</figcaption></figure>
  </div>
  <p>回家以后，还可以复制一张地图，挂在墙上看全景。潜行时右键展示框就能单独调它的比例。出门带的那份尽管放大，家里的地图墙照样能看到整个湖。</p>
  <h2 id="install"><i>05</i>装进你的世界</h2>
  <p><strong>单人游戏</strong>　准备好 Minecraft Java 版 1.20.1、Forge 47.3.0 或更高的同版本构建，以及 Java 17。下载 <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/releases/download/v0.5.3/vanillamapplus-0.5.3.jar" download>vanillamapplus-0.5.3.jar</a>，放进这个游戏实例的 <code>mods</code> 文件夹。文件名沿用了开发时的名字。</p>
  <p><strong>和朋友联机</strong>　服务端和每位玩家都装同一版本。想让朋友看到同一张地图的内容，记得提前复制。两个人在同一个地方各开一张新地图，地图编号很可能不一样。</p>
  <p>临时标点默认只有自己能看见。想在队里分享，可以给服务端和客户端都装上对应版本的 FTB Teams、FTB Library 和 Architectury API，并在服务端启用队伍联动。加入同一支正式队伍后，在 <kbd>M</kbd> 面板设好目的地，点「分享队伍」。队友要在对应维度，身上也要带着同一编号的地图副本。</p>
  <p>目前是 <strong>0.5.3 Beta</strong>。老存档升级前记得备份，双人「对局域网开放」还没完成验证。如果你在自己的世界里碰到了问题，欢迎带上模组版本、复现步骤和日志来 <a href="https://github.com/FrostLeafKEE/VanillaMapExpanded/issues" target="_blank" rel="noopener">GitHub 留言</a>。</p>
  <p>最后有点好奇，你会给地图上的第一面旗起什么名字？</p>
  <div class="vme-end">模组作者 FrostLeafKEE · LGPL-3.0-only<br>实机拍摄使用 Sildur’s Vibrant Shaders v1.31 Medium，游玩无需安装光影。<br>宣传片的方块转场和纸纹改编自 <a href="https://github.com/qianqiucn/Chiakis-video-skill/releases/tag/library" target="_blank" rel="noopener">Chiaki 素材库</a>（mg/028、texture/114），经调色、取帧和变速处理，采用 <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> 许可。</div>
</div>
{% endraw %}
