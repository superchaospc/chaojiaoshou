# 超叫兽 · chaojiaoshou

中国内容出海的布道者 · 助力中国创作者的内容出海

[访问 chaojiaoshou.com](https://chaojiaoshou.com/)

首页是一张单屏名片。桌面横向排列个人简介和 221B 门前的双手插袋全身照，手机上将照片放在简介上方。照片下方的缩略图可切换至场记板照。简介下方展示四个内容平台的单色图标，访客可以扫描微信二维码添加好友。

## 版本记录

[v1.0.1](https://github.com/superchaospc/chaojiaoshou/releases/tag/v1.0.1) 更新了主页简介和网页描述，浏览器标签页也换上了超叫兽的个人头像。

## 本地预览

在仓库根目录运行以下命令，然后打开 [本地预览](http://localhost:8000/)。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## 更新主页

| 要修改的内容 | 对应文件 |
| --- | --- |
| 姓名、简介、社媒图标和分享信息 | [index.html](index.html) |
| 字体、配色、二维码尺寸和手机布局 | [style.css](style.css) |
| 桌面和手机人像（221B 门前） | [标准图](assets/holmes-221b-full.jpg)、[小图](assets/holmes-221b-full-small.jpg) |
| 微信联系方式 | [二维码](assets/wechat-qr.svg) |
| 浏览器标签页图标 | [favicon.ico](favicon.ico) |

替换二维码后，可从桌面和手机预览各截一张图，用微信识别，确认打开的是正确的联系人。

## 部署

GitHub Pages 从 `main` 分支的根目录发布静态文件。将修改推送至 `main` 后，可以在 [Actions](https://github.com/superchaospc/chaojiaoshou/actions) 查看部署进度。[CNAME](CNAME) 指定自定义域名，网站已启用 HTTPS。
