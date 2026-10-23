# Referência da API

Classe `tello_zune.TelloZune`. Os métodos começados com `_` são internos (rodam nas threads) e não aparecem aqui.

Legenda: ⏳ bloqueia · 🧵 não bloqueia · 🆕 PR #34

## Construtor

```python
TelloZune(
    TELLOIP: str = '192.168.10.1',
    UDPPORT: int = 8889,
    VIDEO_SOURCE: str = "udp://@0.0.0.0:11111",
    UDPSTATEPORT: int = 8890,
    text_input: bool = False,
)
```

Abre e faz bind dos sockets de comando (`UDPPORT`) e de estado (`UDPSTATEPORT`). Ainda não fala com o drone. Lança `OSError` se as portas estiverem em uso.

## Conexão e ciclo de vida

| Método | | Descrição |
| --- | --- | --- |
| `start_tello() -> bool` | ⏳ | `wait_till_connected()`, `start_communication()` e `start_video()`. Inicia o modo texto se `text_input=True`. Retorna `False` se não conectar. |
| `wait_till_connected(timeout: int = 10) -> bool` | ⏳ | Envia `command` a cada 0,5 s até receber `ok`. Define `ready = True`. |
| `start_communication() -> None` | 🧵 | Inicia as threads de resposta, eventos periódicos, estado e fila. |
| `start_video() -> None` | ⏳ 1 s | `streamon`, abre o `VideoCapture` e inicia a thread de vídeo. |
| `stop_video() -> None` | 🧵 | `streamoff` e para a thread de vídeo. |
| `stop_communication() -> None` | 🧵 | Para as threads e fecha os sockets. |
| `end_tello() -> None` | 🧵 | `stop_video()` e `stop_communication()`. **Não pousa.** |

## Comandos

| Método | | Descrição |
| --- | --- | --- |
| `add_command(command: str) -> None` | 🧵 | Enfileira um comando do SDK ou `delay N`. |
| `clear_command_queue() -> None` | 🧵 | Esvazia a fila. |
| `send_cmd(cmd: str) -> None` | 🧵 | Envia sem esperar resposta. |
| `send_cmd_return(cmd: str, timeout: float = 1.0) -> str` | ⏳ | Envia e espera a resposta; `''` no timeout. |
| `send_rc_control(lr, fb, ud, yaw) -> None` | 🧵 | Envia `rc lr fb ud yaw` (−100 a 100). 🆕 Satura e arredonda. |
| 🆕 `set_rc_watchdog(timeout: float \| None) -> None` | 🧵 | Envia `rc 0 0 0 0` se ficar `timeout` s sem `rc` em movimento. `None` desativa. |
| `takeoff() -> None` | 🧵 | Enfileira `takeoff`. |
| `land() -> None` | ⏳ | Envia `land` direto, com até 3 retentativas. |
| `emergency_stop() -> None` | 🧵 | Limpa a fila e envia `emergency` (corta os motores). |

## Vídeo

| Método | | Descrição |
| --- | --- | --- |
| `get_frame(timeout: float = 1.0) -> np.ndarray` | ⏳ | Frame BGR `uint8` `(h, w, 3)`. Frame preto no timeout. |
| 🆕 `get_frame_stamped(timeout: float = 1.0) -> tuple[np.ndarray, float] \| None` | ⏳ | Frame novo + `time.time()` da decodificação; `None` no timeout. |
| `set_image_size(image_size: tuple[int, int] = (960, 720)) -> None` | 🧵 | Tamanho `(largura, altura)` dos frames. |
| `calc_fps() -> int` | 🧵 | Chamadas por segundo deste método. |

## Telemetria

| Método | | Descrição |
| --- | --- | --- |
| `get_state_field(key: str) -> str` | 🧵 | Valor bruto do campo; `''` se ausente. |
| 🆕 `get_state() -> dict[str, float]` | 🧵 | Todos os campos numéricos. |
| `get_battery() -> int` | 🧵 | Bateria em %. `ValueError` antes do primeiro pacote. |
| `get_speed() -> tuple[float, float, float]` | 🧵 | `(vgx, vgy, vgz)`; zeros se inválido. |
| `get_info() -> tuple` | 🧵 | `(bat, tof, temph, baro, time)` como strings, atualizados a cada N pacotes. |
| `is_vertical_moving(height_threshold: float = 5.0, sample_interval: float = 0.1) -> bool` | ⏳ | Compara o `tof` em dois instantes. |

## Eventos periódicos

| Método | | Descrição |
| --- | --- | --- |
| `add_periodic_event(cmd: str, period: int, info: str = "", interval: int = 10) -> None` | 🧵 | Adiciona evento. `period` em ciclos de 0,1 s. Vários comandos separados por `" e "`. |
| `remove_periodic_event(cmd: list[str]) -> None` | 🧵 | Remove eventos cuja lista de comandos é igual a `cmd`. |
| `remove_last_event(qtd: int = 1) -> list[dict] \| None` | 🧵 | Remove os últimos eventos (preserva o keep-alive). |

## Atributos públicos

| Atributo | Tipo | Descrição |
| --- | --- | --- |
| `ready` | `bool` | `True` depois de conectar |
| `frame` | `np.ndarray \| None` | Último frame decodificado |
| 🆕 `frame_stamp` | `float \| None` | `time.time()` do último frame |
| 🆕 `frame_seq` | `int` | Contador de frames decodificados |
| `image_size` | `tuple[int, int]` | Tamanho dos frames `(w, h)` |
| `state_value` | `list[str]` | Último pacote de estado separado em chave/valor |
| 🆕 `state_stamp` | `float \| None` | `time.time()` do último pacote de estado |
| `state_list` | `list[dict]` | Campos usados por `get_info()` |
| `event_list` | `list[dict]` | Eventos periódicos (o primeiro é o keep-alive) |
| `command_queue` | `Queue[str]` | Fila de comandos |
| `current_command` | `str \| None` | Último comando retirado da fila |
| `is_route_active` | `bool` | Rota periódica sendo enfileirada |
| `enable_text_input` | `bool` | Valor de `text_input` |
| `TIME_BTW_RC_CONTROL_COMMANDS` | `float` | Intervalo mínimo entre `rc` (padrão 0,001 s) |
| 🆕 `rc_watchdog_timeout` | `float \| None` | Timeout do watchdog do `rc` |
| `fps` | `int` | Último valor de `calc_fps()` |
