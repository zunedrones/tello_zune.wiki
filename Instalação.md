# Instalação

## Requisitos

- Python **3.10 ou mais novo**. A biblioteca não importa no 3.9, apesar de o `setup.py` da 0.7.7 declarar `>=3.9`; a correção está no [PR #36](https://github.com/zunedrones/tello_zune/pull/36).
- `opencv-python` e `numpy`, instalados automaticamente pelo `pip`.
- Um computador com Wi-Fi e um DJI Tello. Os comandos usados são os do SDK do Tello, que também funcionam no Tello EDU.

## Pelo PyPI

```bash
pip install tello-zune
```

O pacote se chama `tello-zune` no PyPI e o módulo se chama `tello_zune`:

```python
from tello_zune import TelloZune
# ou
from tello_zune.tello_zune import TelloZune
```

## A partir do código-fonte

```bash
git clone https://github.com/zunedrones/tello_zune.git
cd tello_zune
pip install -e .
```

## Conectando ao drone

1. Ligue o Tello e espere o LED piscar em amarelo.
2. Conecte o computador à rede Wi-Fi `TELLO-XXXXXX`. Enquanto estiver nela, o computador fica sem internet.
3. Rode o seu script. O `start_tello()` tenta conectar por até 10 s.

### Portas usadas

| Porta | Protocolo | Direção | Uso |
| --- | --- | --- | --- |
| 8889 | UDP | PC ↔ `192.168.10.1` | Comandos e respostas (`ok`, `error`, valores) |
| 8890 | UDP | Tello → PC | Telemetria (pacotes de estado) |
| 11111 | UDP | Tello → PC | Vídeo H.264 |

O firewall precisa liberar a **entrada** nas portas 8889, 8890 e 11111. Se o `start_tello()` conecta mas o vídeo fica preto ou a telemetria não muda, a causa mais comum é o firewall bloqueando 8890 ou 11111.

Só um programa por vez pode abrir essas portas. Se você vir `OSError: [Errno 98] Address already in use`, existe outro script, ou outro objeto `TelloZune`, ainda rodando.

## Usando junto com ROS 2 (Humble)

O `pip install tello-zune` puxa o `opencv-python` e o `numpy` mais recentes (NumPy 2.x). O `cv_bridge` do ROS 2 Humble foi compilado com NumPy 1.x e com o OpenCV do apt, e quebra com essa combinação. Num ambiente ROS, instale assim:

```bash
python3 -m pip install --user --no-deps tello-zune
python3 -m pip install --user 'numpy<2'
sudo apt install python3-opencv ros-humble-cv-bridge
```

Mais detalhes em [[Integração com ROS 2]].
