# 日子计数器 PWA

支持 iPhone、Android 和电脑浏览器的本地日期计数器。

## 功能
- 添加、编辑、删除多个日期事件
- 自动计算未来倒计时、过去正计时和当天状态
- 按全部、倒数中、今天、已过去筛选
- JSON 备份与恢复
- PWA 安装及离线缓存
- 日期记录只保存在当前设备浏览器 localStorage，不上传到服务器

## GitHub Pages
首次部署前，请在仓库 Settings → Pages → Build and deployment 中将 Source 设为 **GitHub Actions** 并保存；此步骤需要仓库所有者手动完成。此后推送到 main 分支会自动部署。网站地址：
https://erdaerda.github.io/date-counter-pwa/

## 手机安装
- iPhone：用 Safari 打开网站，点击分享，选择“添加到主屏幕”。
- Android：用 Chrome 打开网站，选择“安装应用”或“添加到主屏幕”。

## 数据说明
每台设备的数据独立保存。换设备时，在原设备导出 JSON，再在新设备导入。清理浏览器网站数据或卸载应用可能删除本地记录，请定期备份。