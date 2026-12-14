---
layout: about
title: 关于
permalink: /
subtitle: 中国科学技术大学 · 信息科学技术学院 · 硕士在读

profile:
  align: left
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # 联系方式已写在信息区，不再重复渲染图标

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<style>
/* 名片式首屏：头像与姓名并排 */
.post{position:relative}
.post-header{padding-left:6.4rem;min-height:8rem;display:flex;flex-direction:column;justify-content:center}
.post-header .post-title{margin-bottom:.3rem}
.profile{position:absolute!important;float:none!important;top:.1rem;left:0;height:7.2rem!important;width:auto!important;max-width:none!important;margin:0!important}
.profile figure,.profile picture{height:100%;width:auto;margin:0}
.profile img{height:100%!important;width:auto!important;display:block;border-radius:12px}
@media (max-width:576px){
  .post-header{padding-left:5.4rem;min-height:6.6rem}
  .profile{height:6rem!important}
}
/* 信息区：标签 | 内容 两列对齐 */
.info-grid{display:grid;grid-template-columns:max-content 1fr;gap:.6rem 1.5rem;margin:0 0 1.8rem}
.info-grid dt{color:#004098;font-weight:600;letter-spacing:.04em;white-space:nowrap}
.info-grid dd{margin:0;min-width:0;overflow-wrap:anywhere}
@media (max-width:576px){
  .info-grid{grid-template-columns:1fr;gap:.1rem}
  .info-grid dt{margin-top:.6rem}
}
/* 动态区：日期列收窄且不折行 */
.post h2{margin-top:2.2rem;margin-bottom:.8rem}
.news table th[scope="row"]{width:7.5rem!important;white-space:nowrap;padding-right:1.2rem;vertical-align:top}
.news table td{vertical-align:top}
@media (max-width:576px){
  .news table th[scope="row"]{width:auto!important;font-size:.85rem;padding-right:.8rem}
}
/* 首页项目卡片 */
.home-projects{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:.6rem}
.home-project{display:block;padding:1rem 1.1rem;border:1px solid var(--global-divider-color);border-radius:10px;background:var(--global-card-bg-color);transition:transform .18s ease,box-shadow .18s ease,border-color .18s ease}
.home-project:hover{transform:translateY(-3px);box-shadow:0 10px 26px rgba(0,64,152,.14);border-color:#004098}
.home-project .hp-title{font-family:"Noto Serif SC","Songti SC","STSong",Georgia,serif;font-weight:600;font-size:1.02rem;margin-bottom:.35rem;color:var(--global-text-color)}
.home-project .hp-desc{font-size:.85rem;line-height:1.55;color:var(--global-text-color-light)}
.home-project .hp-tag{display:inline-block;margin-top:.55rem;font-size:.75rem;letter-spacing:.08em;color:#004098}
@media (max-width:768px){.home-projects{grid-template-columns:1fr}}
</style>

<dl class="info-grid">
<dt>研究方向</dt><dd>计算机视觉 · 图像分割 · 目标检测 · 神经图像压缩 · 嵌入式视觉</dd>
<dt>教育背景</dt><dd>合肥工业大学 · 电子信息工程（本科，2022–2026）<br>中国科学技术大学 · 信息科学技术学院（硕士，2026– ）</dd>
<dt>所在地</dt><dd>安徽 · 合肥</dd>
<dt>联系方式</dt><dd><a href="mailto:xu_hang@mail.ustc.edu.cn">xu_hang@mail.ustc.edu.cn</a> ｜ <a href="https://github.com/Hangxu-ustc">GitHub</a> ｜ <a href="/cv/">简历</a></dd>
</dl>

<h2>项目</h2>
<div class="home-projects">
<a class="home-project" href="/projects/1_project/">
<div class="hp-title">SAM 跨域迁移综述</div>
<div class="hp-desc">17 页 IEEE 双栏综述 · 130 篇文献</div>
<div class="hp-tag">科研</div>
</a>
<a class="home-project" href="/projects/2_project/">
<div class="hp-title">基于 IoT 的智能停车场系统</div>
<div class="hp-desc">树莓派 5 + ESP32 · YOLOv8 + CRNN</div>
<div class="hp-tag">科研</div>
</a>
<a class="home-project" href="/projects/3_project/">
<div class="hp-title">基于 STM32 的智能镜系统</div>
<div class="hp-desc">ican 省级二等奖 · STM32F103ZET6</div>
<div class="hp-tag">工程</div>
</a>
</div>
