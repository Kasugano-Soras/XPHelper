# 鹏友助手（XPHelper）

<div align="center">
  <img src="icon_work/brand/about_logo.png" width="100" height="100" alt=XP-ApkHelper Logo">
  <h3>面向小鹏车机的管理与文件传输工具</h3>

  [![Version](https://img.shields.io/badge/version-2.3-1677ff.svg?style=flat-square)](#-当前版本)
  [![License](https://img.shields.io/badge/license-GPL--3.0-green.svg?style=flat-square)](LICENSE)
</div>

## 功能  

### 方便的传输APK到车机以及进入维护模式，免去执行命令的复杂过程。  

- 扫码传输或使用[LocalSend](https://github.com/localsend/localsend/)接收文件：手机选择文件发送到车机，车机确认后接收，并显示进度和速度。
- 浏览下载：内置浏览器或粘贴 APK 链接下载，支持查看进度、取消、重试；下载完成后校验安装包。
- 安装包管理增强：显示未安装、已安装或可更新，支持搜索、筛选和版本比较；安装后核验结果，也能识别 `.apk.1` 等后缀。
- 集成车机调试模式、检查模式、大屏诊断模式快捷入口
- 实时显示ADB、TCP和OTA状态。可屏蔽或恢复车机对 OTA 更新的检查与提示。

## 下载与安装

打开车辆的ADB功能。从 [GitHub Releases](https://github.com/Kasugano-Soras/XPHelper/releases) 下载 APK，放入车机 Download 目录后，在ADB窗口输入
```shell
am start -n com.android.packageinstaller/.PackageInstallerActivity  -a android.intent.action.VIEW   -d "file:///sdcard/Download/XPHelper-2.0.apk"   -t "application/vnd.android.package-archive"   --user 0
```
> `file:///sdcard/Download/XPHelper-2.0.apk` 部分替换成实际上文件所在的位置。
车机会弹出确认安装选项  

<img width="2400" height="1200" alt="install-v22" src="https://github.com/user-attachments/assets/3e78bce9-8a5c-4151-b992-51d400f09049" />  

选择继续，安装完成后点击打开，根据提示授予ADB权限后即可使用。  

## 兼容性  

软件在小鹏 P7（SA8295P）焕芯版上测试通过，车机软件版本为天玑XOS 5.10.6.8902  

理论上支持所有搭载天玑XOS 5系统的大屏使用  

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
