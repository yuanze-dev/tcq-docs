---
description: 免费下载适合直播滚动字幕的竖屏动态背景视频，并在直播伴侣里叠加提词窗口
---

<script setup>
import { withBase } from "vitepress";

const videos = [
  { file: "flow-blue", name: "深蓝流光", use: "知识讲解、科技数码", size: "5.6 MB" },
  { file: "bokeh-gold", name: "暖金光斑", use: "晚间聊天、情感、读书", size: "4.9 MB" },
  { file: "satin-green", name: "墨绿绸缎", use: "茶、珠宝、养生", size: "4.2 MB" },
  { file: "glass-pink", name: "粉紫柔光", use: "美妆、穿搭、唱歌", size: "3.4 MB" },
  { file: "stars-night", name: "静夜星空", use: "助眠、故事、电台", size: "6.0 MB" },
  { file: "paper-red", name: "中国红剪纸", use: "过年过节、年货、国风", size: "6.2 MB" },
];
const asset = (file, ext) => withBase(`/assets/live-bg/${file}.${ext}`);
</script>

# 🌌 直播滚动字幕背景视频

6 段竖屏背景视频，可以循环播放，配白色滚动字幕看得清。规格：1080×1920，30 帧，MP4，没有声音。

<div class="live-bg">
  <div v-for="v in videos" :key="v.file">
    <video controls muted loop playsinline preload="none" :poster="asset(v.file, 'jpg')" :src="asset(v.file, 'mp4')" :aria-label="`${v.name} 预览`"></video>
    <strong>{{ v.name }}</strong>
    <span>{{ v.use }}</span>
    <a :href="asset(v.file, 'mp4')" :download="`${v.name}.mp4`">下载（{{ v.size }}）</a>
  </div>
</div>

可免费用于自己的直播和视频，不要单独转卖。

## 在直播伴侣里怎么叠 {#overlay}

1. 把下载的背景视频添加到直播伴侣，放在**最底层**。
2. 在芦笋提词器的「设置 → 提词窗口设置」里关掉[「提词器窗口隐形」](/basic/setting#EnableHiddenPrompts)，否则直播伴侣采集不到提词窗口。
3. 在直播伴侣里采集提词窗口，叠在背景视频上面。采集不到可看[常见问题 Q5](/basic/faq#q5)。
4. 调整提词窗口的[背景透明度](/basic/setting#part)，或在直播伴侣里抠图，让背景视频透出来。

<style>
.live-bg{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:28px 16px;max-width:560px;margin:20px 0}
.live-bg>div{display:flex;flex-direction:column}
.live-bg video{display:block;width:100%;aspect-ratio:9/16;object-fit:cover;border-radius:10px;background:#14161c}
.live-bg strong{margin-top:10px;font-size:16px;line-height:24px}
.live-bg span{margin-bottom:10px;font-size:13px;line-height:20px;color:var(--vp-c-text-2)}
.live-bg>div>a{margin-top:auto;display:flex;align-items:center;justify-content:center;min-height:44px;border:1px solid var(--vp-c-divider);border-radius:8px;font-size:14px;text-decoration:none}
.live-bg>div>a:hover{border-color:var(--vp-c-brand-1)}
@media(max-width:640px){.live-bg{gap:24px 12px;max-width:none}}
</style>
