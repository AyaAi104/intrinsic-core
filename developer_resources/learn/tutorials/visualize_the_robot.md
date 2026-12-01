# 查看 OMTS 仿真机器人

RViz 显示软件所认知的机器人和工位状态，适用于实机与仿真。Gazebo 显示物理仿真状态，可观察重力、接触及物体运动。要检查机器人和网格能否显示，先走 RViz 路线。

本教程接在 [Getting Started](getting_started.md) 后面。实测组合为 Ubuntu 24.04.4、ROS 2 Jazzy、Intrinsic Core `20261022.0` 和 OMTS `20261102.0`，仿真配置为 `lab_bb_01`。Getting Started 的官方运行时要求是 Ubuntu 26.04；下面的旧版 Ubuntu 路线假设 Intrinsic Core 和 OMTS 仿真已部署成功。

| 你的环境 | 可视化路线 |
| --- | --- |
| Ubuntu 24.04 Desktop | 在本机走 **A**，安装 Jazzy，并通过本机 HTTP 代理读取网格。 |
| Ubuntu 22.04 | 走 **B**，在 Ubuntu 24.04 Desktop 虚拟机或另一台 Ubuntu 24.04 电脑上跑 **A**，通过 SSH 连接仿真。 |
| Ubuntu 26.04 Desktop | 走 **C**，可按原教程使用 Lyrical RViz。 |

## 开始前确认仿真已启动

在运行 Intrinsic Core 的主机上检查下列 Pod 和 Zenoh 服务。两个 Pod 都应为 `1/1 Running`，`zenoh-router-host` 应暴露 TCP `17447`。

```bash
sudo k3s kubectl -n app-resources get pod rs-flowstate-ros-bridge-0 rs-gazebo-simulator-0
sudo k3s kubectl -n app-intrinsic-base get svc zenoh-router-host
```

如果仿真还未部署，在 `intrinsic-omts` 源码目录执行以下命令。该目录取决于你的克隆位置。本次记录使用 `/data/Intrinsic/src/intrinsic-omts`，原教程使用 `~/intrinsic-omts`。等待部署和就绪阶段结束，再检查上面的 Pod。

```bash
bazel run //:omts_solution --config=lab_bb_01 -- \
  --address localhost:17080 --operation_mode=sim
```

如果 Gazebo 日志出现 `noop.go`，检查当前 Solution 是否以实机模式启动。用 `inctl solution stop --address localhost:17080` 停止该 Solution 后，再执行上面的仿真命令。感知模型数据资产按 OMTS README 单独安装，基础场景可视化可先验证。

## A. Ubuntu 24.04 Desktop · ROS 2 Jazzy

### A1. 安装客户端依赖

在运行 RViz 的 Ubuntu 24.04 机器上，先按 ROS 官方文档启用 Universe 并安装 `ros2-apt-source`，然后执行下面的安装命令。两台机器分开时，这些包都装在可视化机器上。 [ROS 2 Jazzy 的 Ubuntu 安装说明](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)

```bash
sudo apt update
sudo apt install -y build-essential cmake curl python3-dev \
  ros-jazzy-desktop ros-jazzy-rmw-zenoh-cpp \
  ros-jazzy-ament-cmake ros-jazzy-rosidl-default-generators ros-jazzy-rosidl-default-runtime
```

`ros-jazzy-rmw-zenoh-cpp` 会安装 Zenoh vendor 库。下面的启动脚本会在新进程里加载 `/opt/ros/jazzy/setup.bash`，使 RViz 能找到 `librmw_zenoh_cpp.so` 及其依赖 `libzenohc.so`。

### A2. 创建本机网格代理和 RViz 配置

该版本的 OMTS 桥接使用 `service:///flowstate_get_resource:/gltf/…` 网格地址。Jazzy 需要 HTTP 地址。下面的代理通过桥接的 ROS 服务取回网格，只在本机 `127.0.0.1:8123` 提供 HTTP，并将转换后的标记发布到 `/workcell_markers_http`。构建用的 `GetResource.srv` 字段来自已运行的 OMTS 桥接。 [Intrinsic 的 Jazzy 网格兼容说明](https://github.com/intrinsic-ai/sdk-ros/blob/main/flowstate_ros_bridge/README.md#visualizing-in-rviz-on-ros-2-jazzy)

在每台新的可视化机器上复制运行整个代码块一次。它从本文生成源码、配置和启动脚本，在 `~/.local/share/intrinsic-rviz` 内编译 Jazzy 接口。

<details>
<summary>展开复制安装代码</summary>

```bash
RVIZ_DIR="${RVIZ_DIR:-$HOME/.local/share/intrinsic-rviz}"
env -u LD_LIBRARY_PATH -u PYTHONPATH -u BASH_ENV PATH=/usr/bin:/bin \
  RVIZ_DIR="$RVIZ_DIR" /bin/bash --noprofile --norc -e <<'BUILD_RVIZ'
mkdir -p "$RVIZ_DIR/interface-source/srv"

cat > "$RVIZ_DIR/interface-source/CMakeLists.txt" <<'CMAKE'
cmake_minimum_required(VERSION 3.16)
project(resource_retriever_interfaces)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME} "srv/GetResource.srv")
ament_export_dependencies(rosidl_default_runtime)
ament_package()
CMAKE

cat > "$RVIZ_DIR/interface-source/package.xml" <<'PACKAGE'
<?xml version="1.0"?>
<package format="3">
  <name>resource_retriever_interfaces</name>
  <version>0.0.0</version>
  <description>Local Jazzy overlay for the Intrinsic bridge GetResource interface.</description>
  <maintainer email="local@example.invalid">Local build</maintainer>
  <license>Apache-2.0</license>
  <buildtool_depend>ament_cmake</buildtool_depend>
  <build_depend>rosidl_default_generators</build_depend>
  <exec_depend>rosidl_default_runtime</exec_depend>
  <member_of_group>rosidl_interface_packages</member_of_group>
  <export><build_type>ament_cmake</build_type></export>
</package>
PACKAGE

cat > "$RVIZ_DIR/interface-source/srv/GetResource.srv" <<'SERVICE'
string path
string etag
---
int32 ERROR=0
int32 OK=1
int32 NOT_MODIFIED=2
int32 status_code
string error_reason
string expanded_path
string etag
uint8[] body
SERVICE

cat > "$RVIZ_DIR/rviz_mesh_proxy.py" <<'PROXY'
"""Serve Intrinsic meshes to Jazzy RViz from a loopback-only HTTP endpoint."""

from collections import OrderedDict
from http import HTTPStatus
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import re
from threading import Event, Lock, Thread

import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from rclpy.qos import DurabilityPolicy, QoSProfile
from resource_retriever_interfaces.srv import GetResource
from visualization_msgs.msg import MarkerArray


HOST = '127.0.0.1'
PORT = 8123
CACHE_LIMIT = 128 * 1024 * 1024
ORIGIN = 'service:///flowstate_get_resource:'
HTTP_ORIGIN = f'http://{HOST}:{PORT}'
MESH_PATH = re.compile(r'/gltf/[A-Za-z0-9_-]+\.glb')
SOURCE_TOPIC = '/workcell_markers'
OUTPUT_TOPIC = '/workcell_markers_http'


class MeshBridge(Node):
    def __init__(self):
        super().__init__('intrinsic_rviz_jazzy_mesh')
        self.paths = set()
        self.cache = OrderedDict()
        self.cache_bytes = 0
        self.cache_lock = Lock()
        qos = QoSProfile(depth=1, durability=DurabilityPolicy.TRANSIENT_LOCAL)
        self.publisher = self.create_publisher(MarkerArray, OUTPUT_TOPIC, qos)
        self.subscription = self.create_subscription(MarkerArray, SOURCE_TOPIC, self.forward, qos)
        self.client = self.create_client(GetResource, '/flowstate_get_resource')

    def forward(self, msg):
        rewritten = 0
        for marker in msg.markers:
            uri = marker.mesh_resource
            if not uri.startswith(ORIGIN):
                continue
            path = uri.removeprefix(ORIGIN)
            if MESH_PATH.fullmatch(path):
                self.paths.add(path)
                marker.mesh_resource = HTTP_ORIGIN + path
                rewritten += 1
        self.publisher.publish(msg)
        self.get_logger().info(
            f'Forwarded {len(msg.markers)} markers ({rewritten} HTTP meshes) to {OUTPUT_TOPIC}.',
            throttle_duration_sec=30.0,
        )

    def read_mesh(self, path):
        if path not in self.paths:
            return HTTPStatus.NOT_FOUND, b''
        with self.cache_lock:
            if path in self.cache:
                self.cache.move_to_end(path)
                return HTTPStatus.OK, self.cache[path]
        if not self.client.service_is_ready():
            return HTTPStatus.SERVICE_UNAVAILABLE, b''
        request = GetResource.Request()
        request.path = path
        ready = Event()
        future = self.client.call_async(request)
        future.add_done_callback(lambda _: ready.set())
        if not ready.wait(timeout=12):
            future.cancel()
            return HTTPStatus.GATEWAY_TIMEOUT, b''
        try:
            response = future.result()
        except Exception as error:
            self.get_logger().error(f'GetResource failed: {error}')
            return HTTPStatus.BAD_GATEWAY, b''
        if response is None or response.status_code != GetResource.Response.OK:
            return HTTPStatus.BAD_GATEWAY, b''
        data = bytes(response.body)
        if not data.startswith(b'glTF'):
            return HTTPStatus.BAD_GATEWAY, b''
        if len(data) <= CACHE_LIMIT:
            with self.cache_lock:
                if path not in self.cache:
                    while self.cache_bytes + len(data) > CACHE_LIMIT:
                        _, removed = self.cache.popitem(last=False)
                        self.cache_bytes -= len(removed)
                    self.cache[path] = data
                    self.cache_bytes += len(data)
        return HTTPStatus.OK, data


class MeshRequest(BaseHTTPRequestHandler):
    def do_GET(self):
        status, contents = self.server.bridge.read_mesh(self.path)
        if status is not HTTPStatus.OK:
            self.send_error(status)
            return
        self.send_response(status)
        self.send_header('Content-Type', 'model/gltf-binary')
        self.send_header('Content-Length', str(len(contents)))
        self.end_headers()
        self.wfile.write(contents)


def main():
    rclpy.init()
    node = MeshBridge()
    try:
        with ThreadingHTTPServer((HOST, PORT), MeshRequest) as server:
            server.bridge = node
            worker = Thread(target=server.serve_forever, daemon=True)
            worker.start()
            node.get_logger().info(f'Serving meshes on {HTTP_ORIGIN}.')
            try:
                rclpy.spin(node)
            except (KeyboardInterrupt, ExternalShutdownException):
                pass
            finally:
                server.shutdown()
                worker.join(timeout=2)
    finally:
        node.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
PROXY

cat > "$RVIZ_DIR/omts-jazzy.rviz" <<'RVIZ_CONFIG'
Panels:
  - Class: rviz_common/Displays
    Name: Displays
  - Class: rviz_common/Views
    Name: Views
Visualization Manager:
  Class: ""
  Displays:
    - Class: rviz_default_plugins/Grid
      Name: Grid
      Enabled: true
      Cell Size: 0.25
      Plane Cell Count: 20
      Reference Frame: <Fixed Frame>
      Value: true
    - Class: rviz_default_plugins/MarkerArray
      Name: OMTS Meshes
      Enabled: true
      Topic:
        Value: /workcell_markers_http
        History Policy: Keep Last
        Depth: 5
        Reliability Policy: Reliable
        Durability Policy: Transient Local
      Value: true
  Enabled: true
  Global Options:
    Background Color: 42; 48; 55
    Fixed Frame: root
    Frame Rate: 30
  Name: root
  Tools:
    - Class: rviz_default_plugins/Interact
    - Class: rviz_default_plugins/MoveCamera
  Value: true
  Views:
    Current:
      Class: rviz_default_plugins/Orbit
      Distance: 4.0
      Focal Point:
        X: 0.25
        Y: 0.0
        Z: 0.6
      Name: Current View
      Near Clip Distance: 0.01
      Pitch: 0.42
      Target Frame: <Fixed Frame>
      Yaw: 0.8
    Saved: ~
Window Geometry:
  Height: 800
  Width: 1200
RVIZ_CONFIG

cat > "$RVIZ_DIR/start-mesh-proxy.sh" <<'START_PROXY'
#!/usr/bin/env bash
set -e
root="$(cd -- "$(dirname -- "$0")" && pwd)"
source /opt/ros/jazzy/setup.bash
overlay="$root/interface-install"
export AMENT_PREFIX_PATH="$overlay${AMENT_PREFIX_PATH:+:$AMENT_PREFIX_PATH}"
export LD_LIBRARY_PATH="$overlay/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PYTHONPATH="$overlay/lib/python3.12/site-packages${PYTHONPATH:+:$PYTHONPATH}"
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/127.0.0.1:17447"]'
exec /usr/bin/python3 -u "$root/rviz_mesh_proxy.py"
START_PROXY

cat > "$RVIZ_DIR/start-rviz.sh" <<'START_RVIZ'
#!/usr/bin/env bash
set -e
root="$(cd -- "$(dirname -- "$0")" && pwd)"
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/127.0.0.1:17447"]'
export no_proxy="127.0.0.1,localhost${no_proxy:+,$no_proxy}"
export NO_PROXY="127.0.0.1,localhost${NO_PROXY:+,$NO_PROXY}"
exec choom -n 1000 -- ros2 run rviz2 rviz2 -d "$root/omts-jazzy.rviz" --ros-args -r __node:=intrinsic_omts_rviz_jazzy
START_RVIZ

source /opt/ros/jazzy/setup.bash
cmake -S "$RVIZ_DIR/interface-source" -B "$RVIZ_DIR/interface-build" \
  -DCMAKE_INSTALL_PREFIX="$RVIZ_DIR/interface-install" \
  -DPython3_EXECUTABLE=/usr/bin/python3 -DBUILD_TESTING=OFF
cmake --build "$RVIZ_DIR/interface-build" --parallel 3
cmake --install "$RVIZ_DIR/interface-build"
BUILD_RVIZ
```

</details>

### A3. 启动代理与 RViz

**终端 1** 启动网格代理。看到 `Serving meshes on http://127.0.0.1:8123` 和 `Forwarded … markers` 后，保留这个终端。

```bash
env -u LD_LIBRARY_PATH -u PYTHONPATH -u BASH_ENV PATH=/usr/bin:/bin \
  /bin/bash --noprofile --norc "${RVIZ_DIR:-$HOME/.local/share/intrinsic-rviz}/start-mesh-proxy.sh"
```

**终端 2** 在桌面会话中启动 RViz。脚本会连接 Zenoh 的 `127.0.0.1:17447`，并让本机 HTTP 请求绕过系统代理。

```bash
env -u LD_LIBRARY_PATH -u PYTHONPATH -u BASH_ENV PATH=/usr/bin:/bin \
  /bin/bash --noprofile --norc "${RVIZ_DIR:-$HOME/.local/share/intrinsic-rviz}/start-rviz.sh"
```

预设已选好 `Fixed Frame = root`、`MarkerArray → Topic = /workcell_markers_http` 和 `Durability Policy = Transient Local`。成功时可看到工位和机械臂，`Global Status` 与 `OMTS Meshes` 都显示 `OK`。下次开机等仿真就绪后，重复 A3 即可。退出时关闭 RViz，并在终端 1 按 Ctrl+C。

### A4. 从终端验证并排障

下面的命令确认能发现网格服务，接收改写后的标记，并逐个请求其网格。实测 `lab_bb_01` 的 18 个标记引用了 17 个不同网格，工件 `raw_stock_2x3x5` 与 ChArUco 板均返回 HTTP 200。

```bash
env -u LD_LIBRARY_PATH -u PYTHONPATH -u BASH_ENV PATH=/usr/bin:/bin \
  /bin/bash --noprofile --norc -e <<'CHECK_RVIZ'
set -o pipefail
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/127.0.0.1:17447"]'

ros2 service list --no-daemon --spin-time 3 -t | grep /flowstate_get_resource
markers=$(ros2 topic echo --no-daemon --once --timeout 20 --full-length \
  --qos-durability transient_local /workcell_markers_http visualization_msgs/msg/MarkerArray)
urls=$(printf '%s\n' "$markers" | awk '$1 == "mesh_resource:" && $2 ~ /^http:/ {print $2}' | sort -u)
if [ -z "$urls" ]; then
  echo '没有收到 HTTP 网格地址，请检查代理输出。' >&2
  exit 1
fi
while IFS= read -r url; do
  curl --noproxy 127.0.0.1 --max-time 20 -fsS -o /dev/null \
    -w '%{http_code} %{size_download} 字节\n' "$url"
done <<< "$urls"
CHECK_RVIZ
```

| 现象 | 检查 |
| --- | --- |
| `Frame [root] does not exist` 或终端 1 一直没有转发标记 | 先看 ROS 桥接、Gazebo 和 Zenoh 服务的状态。跨机器使用时，再检查 B 节的 SSH 隧道是否仍在运行。 |
| `Mesh resource … could not load [service:///…]` | 在 Jazzy 的 `MarkerArray` 中选 `/workcell_markers_http`，并确认网格代理在运行。 |
| HTTP `503` 或 `504` | 代理已接收 HTTP 请求。检查 `/flowstate_get_resource` 是否可发现，以及代理终端中的服务响应。 |
| `Address already in use` | 用 `ss -ltnp 'sport = :8123'` 确认占用者。如果本教程的代理已经在运行，可以直接打开 RViz。 |
| `librmw_zenoh_cpp.so` 或 `libzenohc.so` 找不到 | 核对 A1 的包已安装，使用 A3 的完整命令重新启动。 |
| `could not connect to display` | 从可视化机器的图形桌面打开终端，用该终端运行 A3。若仿真主机只有命令行，使用 B 节把 Zenoh 转到有桌面的机器。 |

## B. Ubuntu 22.04 · 用 Ubuntu 24.04 桌面连接仿真

在 Ubuntu 22.04 主机上保留已经运行的仿真，在 Ubuntu 24.04 Desktop 虚拟机或另一台 Ubuntu 24.04 电脑里运行 Jazzy。Humble 和较新的 ROS 版本使用不同的 Zenoh 类型键，可能看到话题却收不到消息。 [ROS 上游兼容性说明](https://github.com/ros2/rmw_zenoh#rmw_zenoh-is-incompatible-between-humble-and-newer-distributions)

1. 确认可视化机器能通过 SSH 登录仿真主机。如仿真主机还没安装 SSH 服务，在仿真主机执行 `sudo apt install -y openssh-server`，并用 `systemctl status ssh` 检查服务。
2. 在 Ubuntu 24.04 的桌面终端运行下面的命令，把 `linux@sim-host` 换成仿真主机的用户名和 IP 或主机名。保持隧道终端打开。左侧端口是 Ubuntu 24.04 的本机端口，右侧端口是 SSH 主机上的 Zenoh 端口。
3. 在 Ubuntu 24.04 内完成 A1、A2，然后另开两个桌面终端执行 A3。代理和 RViz 都运行在 Ubuntu 24.04 内，因此 `8123` 直接在该环境内访问。

```bash
ssh -NT -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:17447:127.0.0.1:17447 linux@sim-host
```

这条路线复用 Ubuntu 24.04 上已验证的 Jazzy 客户端。本次仅在 Ubuntu 24.04 本机完成了端到端验证，Ubuntu 22.04 主机加虚拟机的组合需按 A4 在新机器上验收。

## C. Ubuntu 26.04 Desktop · ROS 2 Lyrical

按 ROS 官方文档配置 Lyrical 软件源，再安装 `ros-lyrical-desktop` 和 `ros-lyrical-rmw-zenoh-cpp`。 [ROS 2 Lyrical 的 Ubuntu 安装说明](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html)

```bash
sudo apt install -y ros-lyrical-desktop ros-lyrical-rmw-zenoh-cpp
source /opt/ros/lyrical/setup.bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/127.0.0.1:17447"]'
choom -n 1000 ros2 run rviz2 rviz2
```

在左侧 **Displays** 中，设 `Fixed Frame` 为 `root`，用 **Add** 添加 **MarkerArray**，选择话题 `/workcell_markers`，并将 **Durability Policy** 设为 **Transient Local**。

## 可选 · 在同一台主机用 Gazebo 查看物理仿真

本教程对应的 Intrinsic Core 依赖 Gazebo Sim 10（Jetty）。在运行仿真的 Ubuntu 24.04 或 26.04 图形主机上，按 Jetty 安装说明配置软件源并安装 `gz-jetty`。目前已核对服务器 Pod 和网格目录，未实测这一 GUI 路线。 [Gazebo Jetty 的 Ubuntu 安装说明](https://gazebosim.org/docs/jetty/install_ubuntu/)

确认 `rs-gazebo-simulator-0` 处于运行状态。当前版本将网格写入主机的 `/tmp/service_volumes/intrinsic/gzserver-meshes`，GUI 通过 `/mnt/gzserver-meshes` 读取。源目录存在且目标路径空闲时建立链接。

```bash
mesh_dir=/tmp/service_volumes/intrinsic/gzserver-meshes
if [ -d "$mesh_dir" ] && [ ! -e /mnt/gzserver-meshes ] && [ ! -L /mnt/gzserver-meshes ]; then
  sudo ln -s "$mesh_dir" /mnt/gzserver-meshes
fi
ls -ld /mnt/gzserver-meshes
GZ_PARTITION=intrinsic_sim gz sim -g
```

如果 GUI 为空，先确认服务器使用 `--operation_mode=sim`，再检查 `sudo k3s kubectl -n app-resources logs rs-gazebo-simulator-0 --tail=50`。如果旧版服务器使用不同的网格目录，先检查 Pod 的卷挂载。Gazebo 依赖自己的发现网络，B 节的 TCP 隧道供 RViz 使用。 [Intrinsic 原版教程](https://github.com/intrinsic-ai/intrinsic-core/blob/main/developer_resources/learn/tutorials/visualize_the_robot.md)

## 下一步

场景正常显示后，继续跟随 [Jog the robot](https://github.com/intrinsic-ai/intrinsic-core/blob/main/developer_resources/learn/tutorials/jog_the_robot.md) 操作仿真机器人。
 