# Telemetria

Depois do comando `command`, o Tello envia continuamente **pacotes de estado** em texto para a porta UDP 8890 do computador:

```text
pitch:0;roll:1;yaw:-12;vgx:0;vgy:0;vgz:0;templ:62;temph:65;tof:10;h:0;bat:87;baro:52.31;time:0;agx:-5.00;agy:-3.00;agz:-1001.00;
```

A `stateThread` recebe cada pacote e guarda em `state_value` como lista: `['pitch', '0', 'roll', '1', ...]`.

## Campos

| Campo | Significado | Unidade |
| --- | --- | --- |
| `pitch`, `roll`, `yaw` | Atitude | graus |
| `vgx`, `vgy`, `vgz` | Velocidade nos eixos x, y, z | não documentada pelo SDK; o README diz cm/s, na prática costuma ser **dm/s**. Confira antes de usar. |
| `templ`, `temph` | Temperatura mínima e máxima | °C |
| `tof` | Distância ao chão pelo sensor ToF (de baixo) | cm |
| `h` | Altura relativa ao ponto de decolagem | cm |
| `bat` | Bateria | % |
| `baro` | Altitude pelo barômetro | cm (é uma altitude, não uma pressão) |
| `time` | Tempo com motores ligados | s |
| `agx`, `agy`, `agz` | Aceleração | 0,001 g (parado: `agz ≈ -1000`) |
| `mid`, `x`, `y`, `z`, `mpry` | Mission pads | só Tello EDU (SDK 2.0) |

Os ângulos vêm em graus e as distâncias em cm. Se for usar com ROS ou com matemática de transformações, converta para **radianos** e **metros**.

O `tof` só lê bem até cerca de 3 m de altura e depende da textura do chão. Em superfícies muito escuras ou espelhadas ele falha.

## Como ler

### `get_state_field(key) -> str`

Retorna o valor bruto (string) do último pacote, ou `""` se o campo não existe:

```python
altura_cm = float(tello.get_state_field('tof') or 0)
```

### `get_battery() -> int`

```python
if tello.get_battery() < 20:
    tello.land()
```

Antes do primeiro pacote de estado, o campo não existe e `int("")` lança `ValueError`.

### `get_speed() -> tuple[float, float, float]`

`(vgx, vgy, vgz)` como `float`. Retorna `(0.0, 0.0, 0.0)` se os campos faltarem ou forem inválidos.

### `get_info() -> tuple`

Retorna `(bat, tof, temph, baro, time)` como **strings**. Os valores vêm de `state_list`, que é atualizada **a cada N pacotes**, e não a cada pacote:

| Campo | Atualizado a cada |
| --- | --- |
| `bat` | 200 pacotes |
| `tof` | 25 pacotes |
| `temph` | 200 pacotes |
| `baro` | 600 pacotes |
| `time` | 50 pacotes |

Os valores iniciais (`'80'`, `'10'`, …) são **marcadores**, não leituras. Use `get_info()` para HUD e `get_state_field()` quando precisar do valor atual.

### 🆕 `get_state() -> dict[str, float]` (PR #34)

Todos os campos numéricos do último pacote, já convertidos para `float`. Campos não numéricos (como `mpry`) são ignorados:

```python
estado = tello.get_state()
# {'pitch': 0.0, 'roll': 1.0, 'yaw': -12.0, 'tof': 10.0, 'bat': 87.0, ...}
yaw_rad = math.radians(estado.get('yaw', 0.0))
altura_m = estado.get('tof', 0.0) / 100.0
```

### 🆕 `state_stamp` (PR #34)

`time.time()` do último pacote recebido. Serve para detectar telemetria parada:

```python
if tello.state_stamp is None or time.time() - tello.state_stamp > 1.0:
    print("Telemetria parada!")
```

## Movimento vertical

`is_vertical_moving(height_threshold=5.0, sample_interval=0.1) -> bool` compara o `tof` em dois instantes e retorna `True` se a diferença passar de `height_threshold` cm. O método **bloqueia** por `sample_interval` segundos.
