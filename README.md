# JHCap Camera ROS驱动

## 概述
本驱动包提供对京航相机的ROS支持，支持原始图像和压缩图像发布，包含以下功能：
- 自动/手动曝光控制
- 自动/手动增益调节
- 多种分辨率配置
- 相机参数持久化存储

## 安装要求
- ROS Noetic
- OpenCV 4.2+
- 京航相机SDK（需提前安装）

## 安装步骤
```bash
# 创建工作空间
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/

# 克隆代码库
git clone https://github.com/HM-ZC/jhcap_camera.git src/jhcap_camera

# 安装依赖
rosdep install --from-paths src --ignore-src -y

# 编译项目
catkin_make

# 配置环境
source devel/setup.bash
```

## 使用方法
```bash
# 启动默认相机节点
roslaunch jhcap_camera camera.launch

# 启动调试模式（带图像预览）
roslaunch jhcap_camera camera.launch debug:=true
```

## 参数配置
| 参数名称          | 默认值 | 说明                     |
|-------------------|--------|--------------------------|
| camera_id         | 0      | 相机设备ID               |
| image_width       | 1920   | 图像采集宽度             |
| image_height      | 1080   | 图像采集高度             |
| frame_rate        | 30     | 帧率（Hz）               |
| auto_exposure     | false  | 自动曝光开关             |
| exposure          | 100    | 手动曝光值（0-255）      |
