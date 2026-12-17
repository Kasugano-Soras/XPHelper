# 鹏友助手（XPHelper）

<div align="center">
  <img src="icon_work/brand/about_logo.png" width="100" height="100" alt=XP-ApkHelper Logo">
  <h3>面向小鹏车机的应用管理与文件传输工具</h3>

  [![Version](https://img.shields.io/badge/version-2.7-1677ff.svg?style=flat-square)](#-当前版本)
  [![License](https://img.shields.io/badge/license-GPL--3.0-green.svg?style=flat-square)](LICENSE)
</div>

## 功能  

### 方便的应用管理工具，集应用安装、文件传输、软件商店和调试工具于一体，免去手动执行命令的复杂过程。

- 文件传输：支持扫码上传和 [LocalSend](https://github.com/localsend/localsend/) 接收文件，接收完成后自动显示包名和版本一键安装。
- 安装管理：管理系统内的安装包。显示安装包的安装状态，支持搜索、筛选、版本比较及详情查看；安装后核验结果，也能识别 .apk.1 等后缀。并可选择安装至桌面或X-PAD。
- 软件管理：查看应用总占用、清理缓存与数据及管理应用权限。如授予悬浮窗权限等。
- 应用商店：支持搜索、订阅 GitHub 和 Gitee 仓库，自动检查仓库更新、查看更新日志并自动下载安装。
- 浏览器：支持使用车机内核和独立的 [鹏友浏览器](https://github.com/Kasugano-Soras/XPBrowser) 增强内核。增强内核支持多标签、个人收藏、页面缩放、全屏、UA切换及车机三分之一分屏，下载APK时自动拉起鹏友助手进行安装。
- 应用小白点：为手动安装的软件增加小白点支持，可为指定的第三方应用启用系统原生小白点，提供横竖屏切换、返回、关闭、主页等操作。
- 调试工具：集成车机调试模式、检查模式、大屏诊断模式快捷入口，显示 ADB和 OTA 状态，支持屏蔽或恢复 OTA 更新检查与提示。
- GitHub下载加速：GitHub 资源支持使用镜像源加速下载，连接失败时自动回退直连，也可手动选择下载方式。

## 下载与安装

打开车辆的ADB功能。从 [GitHub Releases](https://github.com/Kasugano-Soras/XPHelper/releases) 下载 APK，放入车机 Download 目录后，在ADB窗口输入
```shell
am start -n com.android.packageinstaller/.PackageInstallerActivity  -a android.intent.action.VIEW   -d "file:///sdcard/Download/XPHelper-2.9.apk"   -t "application/vnd.android.package-archive"   --user 0
```
> `XPHelper-2.9.apk` 替换成实际文件名。
车机会弹出确认安装选项，选择继续，安装完成后点击打开，根据提示授予ADB权限后即可使用。

## 兼容性  

软件在小鹏 P7 E28U（SA8295P）焕芯版上测试通过，车机软件版本为天玑XOS 5.10.6.8902  
车友报告在新P7 E29‌ XOS 6.3系统也可正常使用。
理论上支持所有搭载天玑XOS系统的大屏使用  

| 系统 | 支持 | 说明 |
|------|:----:|------|
| XOS 5.10及以下（SA8295P） | ✅ | 完整支持 |
| XOS 5.10及以下（SA8155） | ✅ | 完整支持 |
| XOS 6.3及以下（SA8295P） | ✅ | 完整支持 |
| XOS 5（820A） | ⚠️ | 安装功能暂不可用，其他功能支持 |

## 功能演示
<img width="2400" height="1200" alt="1" src="https://github.com/user-attachments/assets/597e4c1b-a721-41fe-b28c-625cd7b2d12f" />
<img width="2400" height="1200" alt="2" src="https://github.com/user-attachments/assets/2e87ed37-551c-4f6a-9908-77eb71f6ae02" />
<img width="2400" height="1200" alt="3" src="https://github.com/user-attachments/assets/bc3d4abb-b8e9-4252-973f-76724ce2e50b" />
<img width="2400" height="1200" alt="4" src="https://github.com/user-attachments/assets/7def4ac1-3fa8-40b4-9022-b9a9326b6bd1" />
<img width="2400" height="1200" alt="5" src="https://github.com/user-attachments/assets/1fc8aac2-5bb1-468a-a8bb-6a26613c91f7" />

## 免责声明  

所有操作均应在车辆处于停车状态时进行。  
本软件是作者为在自有车辆上开展研究而开发的第三方工具，不对其兼容性和稳定性作出保证。
本软件与小鹏官方无关，其所实现的功能不代表已获得厂商认可。  
使用调试入口或安装第三方 APK 前，请确保已充分了解相关操作的影响及可能产生的后果。调试授权、安装第三方应用及其他改变车机行为的操作均存在一定风险，由此产生的后果由使用者自行承担。
