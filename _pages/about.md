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
  limit: 6 # leave blank to include all the news in the `_news` folder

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
/* 教育背景：层级 | 学校·学院·系·专业 | 年份，统一字号不作强调 */
.info-grid dd.edu{display:grid;gap:.6rem}
.edu-row{display:grid;grid-template-columns:max-content 1fr max-content;column-gap:.9rem;align-items:baseline}
.edu-level{font-weight:600}
.edu-main{min-width:0}
.edu-time{white-space:nowrap;color:var(--global-text-color-light)}
/* 校徽：与校名同行，白色圆底以适配深色模式 */
.edu-school{white-space:nowrap}
/* 学院/系与分隔点绑定，避免移动端行首出现「·」 */
.edu-unit{white-space:nowrap}
.edu-logo{height:1.6rem;width:auto;margin-right:.4rem;border-radius:50%;background:#fff;vertical-align:-.35rem}
/* 联系方式：邮箱逐行，GitHub 与简历合并一行 */
.contact{display:grid;gap:.25rem}
@media (max-width:576px){
  .edu-row{grid-template-columns:max-content 1fr;column-gap:.6rem}
  .edu-time{grid-column:2}
}
/* 动态区：日期列收窄且不折行 */
.post h2{margin-top:2.2rem;margin-bottom:.8rem}
.news table th[scope="row"]{width:7.5rem!important;white-space:nowrap;padding-right:1.2rem;vertical-align:top}
.news table td{vertical-align:top}
@media (max-width:576px){
  .news table th[scope="row"]{width:auto!important;font-size:.85rem;padding-right:.8rem}
}
</style>

<dl class="info-grid">
<dt>研究方向</dt><dd>计算机视觉 · 图像分割 · 目标检测 · 神经图像压缩 · 嵌入式视觉</dd>
<dt>教育背景</dt><dd class="edu">
<div class="edu-row"><span class="edu-level">本科</span><span class="edu-main"><span class="edu-school"><img class="edu-logo" src="/assets/img/hfut_emblem.jpg" alt="">合肥工业大学 ·</span> <span class="edu-unit"><strong>计算机与信息学院</strong> ·</span> <span class="edu-unit">电子信息工程</span></span><span class="edu-time">2022–2026 · 学士学位</span></div>
<div class="edu-row"><span class="edu-level">研究生</span><span class="edu-main"><span class="edu-school"><img class="edu-logo" src="/assets/img/ustc_emblem.png" alt="">中国科学技术大学 ·</span> <span class="edu-unit"><strong>信息科学技术学院</strong> ·</span> <span class="edu-unit"><strong>电子工程与信息科学系</strong> ·</span> <span class="edu-unit">电子信息</span></span><span class="edu-time">2026-今</span></div>
</dd>
<dt>所在地</dt><dd>安徽 · 合肥</dd>
<dt>联系方式</dt><dd class="contact">
<div><a href="mailto:xu_hang@mail.ustc.edu.cn">xu_hang@mail.ustc.edu.cn</a></div>
<div><a href="mailto:xuhang6644@163.com">xuhang6644@163.com</a></div>
<div><a href="https://github.com/Hangxu-ustc">GitHub</a> ｜ <a href="/cv/">简历</a></div>
</dd>
</dl>
