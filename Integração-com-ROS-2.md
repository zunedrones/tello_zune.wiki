# Integração com ROS 2

A Tello Zune funciona bem como base de um driver ROS 2 em Python (`rclpy`). Esta página usa o **ROS 2 Humble** (Ubuntu 22.04). O projeto [zunedrones/tello_ros](https://github.com/zunedrones/tello_ros) tem um nó de câmera pronto e um `Dockerfile`.

## Instalação no ambiente ROS

O `cv_bridge` do Humble foi compilado com **NumPy 1.x** e com o **OpenCV do apt**. Instalar a Tello Zune com as dependências do PyPI traz NumPy 2.x e `opencv-python`, o que quebra o `cv_bridge`:

```dockerfile
RUN apt-get update && apt-get install -y python3-pip python3-opencv ros-humble-cv-bridge
RUN python3 -m pip install --user --no-cache-dir --no-deps tello-zune \
 && python3 -m pip install --user --no-cache-dir 'numpy<2' \
 && python3 -m pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless || true
```

No `package.xml`, a dependência `tello-zune` não existe no rosdep. Pule com `rosdep install ... --skip-keys=tello-zune`.

O container precisa de `network_mode: host` para receber os pacotes UDP do drone nas portas 8889, 8890 e 11111.

## Publicando a câmera

Pontos importantes para quem vai usar a imagem em visão computacional ou SLAM:

1. **Preencha o `header.stamp`.** O `cv2_to_imgmsg` deixa o stamp zerado.
2. **Preencha o `header.frame_id`** com o frame óptico da câmera (x para a direita, y para baixo, z para frente), por exemplo `tello_camera_optical_frame`.
3. Use **`SensorDataQoS`** (best effort, fila curta). Para controle, um frame velho é pior que um frame perdido.
4. **Não publique frames pretos.** O `get_frame()` devolve um frame preto no timeout.

Com o 🆕 `get_frame_stamped()` (PR #34) fica assim:

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import qos_profile_sensor_data
from rclpy.time import Time
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
from tello_zune import TelloZune


class TelloCamera(Node):
    def __init__(self) -> None:
        super().__init__('tello_camera')
        self.frame_id: str = self.declare_parameter('frame_id', 'tello_camera_optical_frame').value
        self.pub = self.create_publisher(Image, '/tello/camera', qos_profile_sensor_data)
        self.bridge = CvBridge()
        self.tello = TelloZune()
        if not self.tello.start_tello():
            raise RuntimeError('Não conectou ao Tello')
        self.timer = self.create_timer(0.005, self.publish_frame)

    def publish_frame(self) -> None:
        result = self.tello.get_frame_stamped(timeout=0.0)
        if result is None:
            return
        frame, stamp = result                                  # (720, 960, 3) uint8 BGR, float s
        msg = self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
        msg.header.stamp = Time(nanoseconds=int(stamp * 1e9)).to_msg()
        msg.header.frame_id = self.frame_id
        self.pub.publish(msg)
```

O `stamp` vem de `time.time()`, o mesmo relógio que o ROS usa quando `use_sim_time` é `false`.

## Publicando o estado

Converta para as unidades e convenções do ROS ([REP-103](https://www.ros.org/reps/rep-0103.html)):

| Tello | ROS |
| --- | --- |
| `tof`, `h` em cm | metros: `/ 100` |
| `pitch`, `roll`, `yaw` em graus | radianos: `math.radians` |
| `agx`, `agy`, `agz` em 0,001 g | m/s²: `* 9.80665 / 1000` |
| `yaw` (em geral cresce no sentido horário visto de cima, como o `cw`) | yaw positivo no sentido **anti-horário** (z para cima): normalmente inverte o sinal |

Os sinais de `yaw`, `pitch` e `roll` e a orientação de `vgx/vgy` não são documentados pelo SDK. Antes de usar, confira cada um com o drone na mão: incline, gire e veja o sinal.

## Assinando `cmd_vel`

```python
def on_cmd_vel(self, msg: Twist) -> None:          # FLU: x frente, y esquerda, z cima
    k = 100.0 / self.max_speed                     # m/s → percentual do rc
    self.tello.send_rc_control(
        -msg.linear.y * k,     # rc: positivo = direita, então inverte o y do ROS
        msg.linear.x * k,      # frente
        msg.linear.z * k,      # cima
        -msg.angular.z * self.k_yaw,  # rc: positivo = horário, ROS: positivo = anti-horário
    )
```

Ative o 🆕 `set_rc_watchdog(0.3)` (PR #34). Se o nó que publica `cmd_vel` morrer, o drone para em vez de seguir com o último comando.

A relação entre o percentual do `rc` e a velocidade em m/s não é linear nem documentada. Calibre medindo a velocidade real, por exemplo com a telemetria ou com um sistema de localização.
