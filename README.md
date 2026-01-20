# RaspberryRobot - 树莓派智能车项目

基于树莓派和OpenCV的智能车，可以实现在局域网下通过网页查看智能车拍摄的实时视频，并远程控制智能车的行为。

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [硬件要求](#硬件要求)
- [软件依赖](#软件依赖)
- [快速开始](#快速开始)
  - [环境准备](#环境准备)
  - [安装依赖](#安装依赖)
  - [编译项目](#编译项目)
  - [配置网络](#配置网络)
  - [运行程序](#运行程序)
- [使用指南](#使用指南)
  - [登录系统](#登录系统)
  - [控制智能车](#控制智能车)
  - [查看视频流](#查看视频流)
- [配置说明](#配置说明)
  - [修改登录账号密码](#修改登录账号密码)
  - [修改局域网IP地址](#修改局域网ip地址)
- [故障排除](#故障排除)
- [项目结构](#项目结构)
- [贡献指南](#贡献指南)
- [联系方式](#联系方式)
- [许可证](#许可证)

## 项目简介

RaspberryRobot 是一个基于树莓派的智能车控制系统，集成了视频采集、图像处理和远程控制功能。通过网页界面，用户可以在局域网内实时查看智能车摄像头采集的视频，并通过网页控制智能车的运动。

## 功能特性

- **实时视频流传输**：通过树莓派摄像头采集视频并实时传输到网页端
- **网页远程控制**：通过浏览器控制智能车的前进、后退、转向等动作
- **图像处理**：基于OpenCV进行实时图像处理
- **用户认证**：支持登录验证，保护系统安全
- **跨平台网页界面**：基于jQuery的响应式网页界面，支持多种设备访问

## 硬件要求

### 必需硬件

1. **树莓派**
   - 推荐型号：Raspberry Pi 3B / 3B+ / 4B
   - 最低要求：Raspberry Pi 2B

2. **树莓派摄像头模块**
   - Raspberry Pi Camera Module V2（推荐）
   - 或其他兼容的CSI摄像头

3. **智能车底盘**
   - 支持GPIO控制的电机驱动板
   - 直流电机 x 2-4个（根据底盘配置）
   - 车轮和底盘结构

4. **电源**
   - 树莓派：5V/2.5A以上电源适配器（推荐5V/3A）
   - 电机：独立电源或电池组（根据电机规格选择）

5. **其他配件**
   - MicroSD卡：16GB以上（推荐32GB Class 10）
   - 网线或WiFi适配器（树莓派3及以上自带WiFi）

### 可选硬件

- 超声波传感器（用于避障）
- 红外传感器（用于循线）
- 蜂鸣器（用于提示音）

## 软件依赖

### 操作系统
- Raspberry Pi OS（原Raspbian）
- 推荐版本：Raspberry Pi OS Buster或更新版本

### 核心依赖库

1. **OpenCV**（计算机视觉库）
2. **wiringPi**（GPIO控制库）
3. **jsoncpp**（JSON解析库）
4. **raspicam**（树莓派摄像头库）
5. **CMake**（构建工具，版本 >= 2.8）
6. **gcc/g++**（支持C++11标准）

## 快速开始

### 环境准备

1. **安装Raspberry Pi OS**
   
   下载并烧录Raspberry Pi OS到SD卡：
   ```bash
   # 使用Raspberry Pi Imager或dd命令烧录系统镜像
   ```

2. **启用摄像头和SSH**
   
   启动树莓派后，运行配置工具：
   ```bash
   sudo raspi-config
   ```
   - 选择 `Interfacing Options` -> `Camera` -> `Enable`
   - 选择 `Interfacing Options` -> `SSH` -> `Enable`
   - 重启树莓派

3. **更新系统**
   ```bash
   sudo apt-get update
   sudo apt-get upgrade -y
   ```

### 安装依赖

#### 1. 安装OpenCV

使用命令行安装（快速方式）：
```bash
sudo apt-get install -y libopencv-dev
```

或者从源码编译（性能更好）：
```bash
# 安装依赖
sudo apt-get install -y build-essential cmake git pkg-config
sudo apt-get install -y libjpeg-dev libtiff-dev libpng-dev
sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install -y libxvidcore-dev libx264-dev
sudo apt-get install -y libgtk-3-dev
sudo apt-get install -y libatlas-base-dev gfortran

# 下载OpenCV源码
cd ~
git clone https://github.com/opencv/opencv.git
cd opencv
mkdir build && cd build

# 编译安装（耗时较长，约1-2小时）
cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D OPENCV_ENABLE_NONFREE=ON ..
make -j4
sudo make install
sudo ldconfig
```

#### 2. 安装wiringPi

```bash
cd ~
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi
./build
```

验证安装：
```bash
gpio -v
gpio readall
```

#### 3. 安装jsoncpp

方式一：使用项目提供的静态库
```bash
# 将项目根目录下的libjsoncpp.a拷贝到系统库目录
sudo cp libjsoncpp.a /usr/local/lib/
```

方式二：使用系统包管理器安装
```bash
sudo apt-get install -y libjsoncpp-dev
```

#### 4. 安装raspicam库

```bash
cd ~
wget https://sourceforge.net/projects/raspicam/files/raspicam-0.1.9.zip
unzip raspicam-0.1.9.zip
cd raspicam-0.1.9
mkdir build && cd build
cmake ..
make
sudo make install
sudo ldconfig
```

#### 5. 安装其他工具

```bash
sudo apt-get install -y cmake git
```

### 编译项目

1. **克隆项目代码**
   ```bash
   cd ~
   git clone https://github.com/huyucheng12138/RaspberryRobot.git
   cd RaspberryRobot
   ```

2. **修改CMakeLists.txt**
   
   编辑 [`raspivision/CMakeLists.txt`](raspivision/CMakeLists.txt:3)，修改raspicam路径：
   ```cmake
   # 将第3行修改为你的raspicam安装路径
   set(raspicam_DIR /home/pi/raspicam-0.1.9/build)
   ```

3. **编译raspivision**
   ```bash
   cd raspivision
   mkdir build && cd build
   cmake ..
   make
   ```

4. **验证编译**
   ```bash
   ls -lh raspivision
   # 应该看到编译生成的可执行文件
   ```

### 配置网络

#### 1. 查看树莓派IP地址
```bash
hostname -I
# 或
ip addr show
```
记录下树莓派的IP地址，例如：`192.168.1.100`

#### 2. 修改网页配置中的IP地址

需要修改3个文件中的IP地址为你的树莓派IP：

**文件1：** [`webControl/ImageView.html`](webControl/ImageView.html)
```html
<!-- 找到类似下面的行，修改IP地址 -->
<img src="http://192.168.1.100:8080" />
```

**文件2：** [`webControl/js/config.js`](webControl/js/config.js)
```javascript
// 修改服务器IP地址
var serverIP = "192.168.1.100";
```

**文件3：** [`webControl/js/ImageView.js`](webControl/js/ImageView.js)
```javascript
// 修改视频流IP地址
var streamURL = "http://192.168.1.100:8080";
```

详细配置请参考图片说明：
- ![配置界面](./images/config.png)
- ![ImageView HTML](./images/ImageViewHtml.png)
- ![ImageView JS](./images/ImageViewJs.png)

### 运行程序

1. **启动raspivision程序**
   ```bash
   cd ~/RaspberryRobot/raspivision/build
   sudo ./raspivision
   ```
   
   > 注意：需要使用sudo权限运行，因为需要访问GPIO和摄像头

2. **启动Web服务器**
   
   在另一个终端窗口中：
   ```bash
   cd ~/RaspberryRobot/webControl
   python3 -m http.server 8000
   # 或使用Python 2
   python -m SimpleHTTPServer 8000
   ```

3. **访问控制界面**
   
   在同一局域网的电脑或手机浏览器中访问：
   ```
   http://树莓派IP地址:8000/login.html
   ```
   例如：`http://192.168.1.100:8000/login.html`

## 使用指南

### 登录系统

1. 打开浏览器，访问 `http://树莓派IP:8000/login.html`
2. 输入默认账号和密码：
   - **账号**：`root`
   - **密码**：`fuck`
3. 点击登录按钮

![登录界面](./images/login.png)

### 控制智能车

登录成功后会进入主控制界面，你可以：

- 使用方向按钮控制智能车前进、后退、左转、右转
- 查看实时视频流
- 调整摄像头参数（如果支持）

### 查看视频流

点击"视频"或"ImageView"按钮，即可查看智能车摄像头的实时视频流。

## 配置说明

### 修改登录账号密码

如需更改账号和密码，请编辑 [`webControl/js/login.js`](webControl/js/login.js) 文件：

```javascript
// 找到以下代码段
if(username == "root" && password == "fuck") {
    // 修改 "root" 和 "fuck" 为你想要的账号和密码
    // 例如：
    // if(username == "admin" && password == "mypassword123") {
}
```

![登录代码修改](./images/login.png)

### 修改局域网IP地址

当树莓派的IP地址发生变化时，需要修改3个文件中的IP地址配置：

1. **[`webControl/ImageView.html`](webControl/ImageView.html)** - 修改视频流地址
2. **[`webControl/js/config.js`](webControl/js/config.js)** - 修改服务器配置
3. **[`webControl/js/ImageView.js`](webControl/js/ImageView.js)** - 修改视频源地址

详见上文[配置网络](#配置网络)部分。

## 故障排除

### 问题1：编译时找不到OpenCV

**错误信息**：`OPENCV NOT FOUND IN YOUR SYSTEM`

**解决方案**：
```bash
# 确认OpenCV是否正确安装
pkg-config --modversion opencv

# 如果没有输出，重新安装OpenCV
sudo apt-get install -y libopencv-dev
```

### 问题2：摄像头无法启动

**错误信息**：`Camera detection failed` 或 `Camera is not enabled`

**解决方案**：
```bash
# 检查摄像头是否启用
vcgencmd get_camera
# 应显示：supported=1 detected=1

# 如果未启用，运行配置工具
sudo raspi-config
# 选择 Interfacing Options -> Camera -> Enable

# 重启树莓派
sudo reboot
```

### 问题3：无法访问GPIO（权限错误）

**错误信息**：`Permission denied` 访问GPIO

**解决方案**：
```bash
# 使用sudo权限运行程序
sudo ./raspivision

# 或将用户添加到gpio组
sudo usermod -a -G gpio $USER
# 重新登录后生效
```

### 问题4：网页无法连接到视频流

**可能原因**：
- IP地址配置错误
- 防火墙阻止端口
- raspivision程序未运行

**解决方案**：
```bash
# 1. 确认树莓派IP地址
hostname -I

# 2. 检查raspivision是否运行
ps aux | grep raspivision

# 3. 检查端口是否监听
sudo netstat -tulpn | grep :8080

# 4. 重启raspivision程序
sudo pkill raspivision
cd ~/RaspberryRobot/raspivision/build
sudo ./raspivision
```

### 问题5：电机不转动

**可能原因**：
- GPIO接线错误
- 电源不足
- 驱动板配置问题

**解决方案**：
```bash
# 测试GPIO是否正常
gpio -g mode 17 out
gpio -g write 17 1
gpio -g write 17 0

# 检查电源电压
# 使用万用表测量电机驱动板电源是否正常

# 查看硬件接线是否正确
# 参考CarHardware.cpp中的GPIO定义
```

### 问题6：编译时找不到raspicam

**错误信息**：`raspicam not found`

**解决方案**：
```bash
# 确保raspicam已正确安装
ls /usr/local/include/raspicam

# 修改CMakeLists.txt中的路径
# 将 set(raspicam_DIR ...) 改为你的实际安装路径
```

### 问题7：视频卡顿或延迟严重

**解决方案**：
- 降低视频分辨率和帧率
- 使用有线网络代替WiFi
- 减少图像处理算法复杂度
- 关闭其他占用CPU的程序

## 项目结构

```
RaspberryRobot/
├── README.md                   # 项目说明文档
├── libjsoncpp.a               # jsoncpp静态库
├── images/                     # 文档图片
│   ├── config.png
│   ├── ImageViewHtml.png
│   ├── ImageViewJs.png
│   └── login.png
├── raspivision/               # 树莓派端C++程序
│   ├── main.cpp               # 主程序入口
│   ├── CMakeLists.txt         # CMake构建配置
│   ├── RaspiVision.h/cpp      # 主控制类
│   ├── CarHardware.h/cpp      # 硬件控制（电机、GPIO）
│   ├── Controler.h/cpp        # 控制逻辑
│   ├── ImageProcess.h/cpp     # 图像处理
│   ├── StreamOutputer.h/cpp   # 视频流输出
│   └── jsonFormat.txt         # JSON格式说明
└── webControl/                # Web控制界面
    ├── login.html             # 登录页面
    ├── main.html              # 主控制页面
    ├── ImageView.html         # 视频查看页面
    ├── config.html            # 配置页面
    ├── css/                   # 样式文件
    │   └── MainStyle.css
    ├── js/                    # JavaScript脚本
    │   ├── login.js           # 登录逻辑
    │   ├── mainpage.js        # 主页逻辑
    │   ├── ImageView.js       # 视频显示
    │   ├── config.js          # 配置管理
    │   ├── panel.js           # 控制面板
    │   └── jquery-*.js        # jQuery库
    └── images/                # 界面图片资源
```

## 贡献指南

欢迎对本项目进行改进和优化！

### 如何贡献

1. Fork本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交Pull Request

### 开发建议

- 遵循现有代码风格
- 添加必要的注释
- 更新相关文档
- 测试新功能的稳定性

## 联系方式

如果对该项目有兴趣或者想进一步探讨该项目，欢迎联系：

- 邮箱：[hanwang.0501@gmail.com](mailto:hanwang.0501@gmail.com)
- GitHub Issues：[提交问题](https://github.com/huyucheng12138/RaspberryRobot/issues)

## 许可证

本项目采用开源许可证，具体信息请查看LICENSE文件。

---

**致谢**

感谢所有为本项目做出贡献的开发者和使用者！

**更新日志**

- 2024: 完善README文档，添加详细的快速开始指南
- 初始版本：基础功能实现

**相关资源**

- [OpenCV官方文档](https://docs.opencv.org/)
- [树莓派官方文档](https://www.raspberrypi.org/documentation/)
- [wiringPi官网](http://wiringpi.com/)
- [Raspberry Pi Camera官方指南](https://www.raspberrypi.org/documentation/usage/camera/)
