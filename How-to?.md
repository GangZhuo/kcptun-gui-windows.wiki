# 如何使用？

## 基本使用

以安装到 D 盘 kcptun 目录为例。

* 在 D 盘建立目录 kcptun
* 到 https://github.com/GangZhuo/kcptun-gui-windows/releases 下载最新版，并解压 kcptun-gui.exe 文件到 D:\\kcptun 目录。也可以到 https://ci.appveyor.com/project/GangZhuo/kcptun-gui-windows/branch/master 下载基于最新代码自动编译的版本。
* 到 https://github.com/xtaci/kcptun/releases 下载最新版 kcptun-windows-{386,amd64}-{version}.tar.gz，64 位系统下载 amd64 版，32 位系统下载 386 版本。解压下载的压缩包中的 client_windows_{amd64,386}.exe 文件到 D:\\kcptun 目录。
* 双击 D:\\kcptun\kcptun-gui.exe 来启动 GUI。第一次启动后会弹出配置服务器窗口。在此窗口中添加你的 kcptun 服务器。保存后，可在右下角任务栏托盘图标中看到 kcptun-gui 的启动状态。
* 右击托盘图标，选择 “启用/禁用”来启动 kcptun 客户端。

## 上下文菜单

#### 启用/禁用

勾选之后，在 GUI 启动的时候，自动使用选择的服务器配置来启动 client_windows_{386,amd64}.exe

#### 服务器

切换服务器

#### 配置服务器

配置服务器设置

#### 启动/重启/停止

仅启动/重启/停止 client_windows_{386,amd64}.exe

#### 流量统计

打开流量统计窗口，仅在打开的窗口中选择"文件/启用"后才会显示流量统计折线图

#### 查看日志

查看错误日志

####  自定义 kcptun 客户端路径

默认情况下软件会在同目录寻找 client_windows_{386,amd64}.exe 文件，通过此选项指定一个其他目录的文件

#### 启用禁用 kcptun 日志

默认情况下，软件不记录 client_windows_{386,amd64}.exe 产生的日志，通过此选项在记录和不记录之间切换

#### 开机启动

在系统启动的时候，自动启动此软件。如果已经勾选“启用/禁用”，则软件启动的时候也会自动启动 client_windows_{386,amd64}.exe

