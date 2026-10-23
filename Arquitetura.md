# Arquitetura

O `TelloZune` é um objeto com **dois sockets UDP**, uma **captura de vídeo do OpenCV** e **seis threads cíclicas** (`SafeThread`). Cada thread chama a sua função alvo em loop até receber `stop()`.

```mermaid
flowchart TB
    subgraph Seu código
        U1["add_command() / takeoff()"]
        U2["send_rc_control() / send_cmd()"]
        U3["land() / send_cmd_return()"]
        U4["get_frame()"]
        U5["get_info() / get_state_field()"]
    end

    subgraph TelloZune
        Q[(command_queue)]
        M[movesThread<br/>_read_queue]
        P[periodicCmdThread<br/>_periodic_cmd · 10 Hz]
        R[receiverThread<br/>_response_cmd_receive]
        S[stateThread<br/>_state_receive]
        V[videoThread<br/>_video]
        T[textInputThread<br/>_text_input]
        FQ[(fila de frames<br/>maxsize=1)]
        SV[(state_value)]
        L{{cmd_lock}}
    end

    D[(DJI Tello<br/>192.168.10.1)]

    U1 --> Q
    T --> Q
    P -->|keep-alive e eventos| Q
    Q --> M
    M --> L
    U3 --> L
    L -->|UDP 8889| D
    U2 -->|UDP 8889, sem esperar resposta| D
    D -->|UDP 8889: ok / error / valor| R
    R -->|cmd_recv_ev| L
    D -->|UDP 8890: estado| S --> SV --> U5
    D -->|UDP 11111: H.264| V --> FQ --> U4
```

## Threads

| Thread | Função | Quando inicia | O que faz |
| --- | --- | --- | --- |
| `receiverThread` | `_response_cmd_receive` | `wait_till_connected()` | Lê respostas na porta 8889, guarda em `udp_cmd_ret` e sinaliza `cmd_recv_ev`. |
| `periodicCmdThread` | `_periodic_cmd` | `start_communication()` | A cada 0,1 s incrementa `cmd_count` e dispara os eventos periódicos, incluindo o keep-alive. |
| `stateThread` | `_state_receive` | `start_communication()` | Lê os pacotes de estado da porta 8890 e atualiza `state_value` e `state_list`. |
| `movesThread` | `_read_queue` | `start_communication()` | Tira um comando da fila, envia e espera a resposta. Trata o pseudo-comando `delay N`. |
| `videoThread` | `_video` | `start_video()` | Lê frames do `cv2.VideoCapture`, redimensiona e entrega para a fila de frames. |
| `textInputThread` | `_text_input` | `start_tello()` se `text_input=True` | Lê comandos do terminal. Veja [[Modo Texto]]. |

Todas são `daemon`: se o programa principal terminar, elas morrem junto.

## Dois jeitos de enviar comandos

| Caminho | Métodos | Espera resposta? | Usa a fila? | Quando usar |
| --- | --- | --- | --- | --- |
| **Fila** | `add_command`, `takeoff`, eventos periódicos, modo texto | Sim, um por vez, pela `movesThread` | Sim | Movimentos discretos (`forward 50`, `cw 90`) e sequências |
| **Síncrono** | `send_cmd_return`, `land`, `wait_till_connected` | Sim, bloqueia quem chamou | Não | Quando você precisa da resposta agora |
| **Direto** | `send_cmd`, `send_rc_control`, `emergency_stop` | Não | Não | Controle contínuo (`rc`) e emergência |

Os caminhos *fila* e *síncrono* passam pelo `cmd_lock`. Assim só um comando que espera resposta fica "no ar" por vez, e a resposta não é atribuída ao comando errado. O caminho *direto* não usa o lock. Por isso o `rc` nunca espera atrás de um `forward 100` que leva segundos.

### Timeouts da fila

A `movesThread` espera a resposta por:

- **8 s** para `forward`, `back`, `left`, `right`, `up`, `down`, `cw`, `ccw`;
- **2 s** para todo o resto (inclusive `takeoff`).

Se o tempo acabar, o comando é dado como concluído (a resposta vazia aparece no log) e a fila continua. Veja a ressalva sobre o `takeoff` em [[Problemas Conhecidos e Solução de Problemas]].

## Keep-alive

O Tello pousa sozinho se ficar **15 s sem receber comandos**. Para evitar isso, um evento periódico enfileira `command` a cada 100 ciclos (10 s). Se outro evento periódico estiver programado para os próximos 150 ciclos (15 s), o keep-alive é pulado, porque esse evento já mantém o drone ativo.

## Vídeo

`start_video()` envia `streamon`, espera 1 s e abre `cv2.VideoCapture("udp://@0.0.0.0:11111", cv2.CAP_FFMPEG)`. A `videoThread` lê continuamente, o que mantém o buffer interno do FFmpeg vazio. Detalhes em [[Vídeo]].

## Concorrência: o que é seguro

- Chamar `add_command`, `send_rc_control`, `get_frame` e `get_info` de threads diferentes é seguro.
- `state_value` é substituído inteiro a cada pacote (atribuição atômica em Python), então uma leitura nunca vê um pacote pela metade.
- Não chame `send_cmd_return` de dentro de um callback que roda na `receiverThread`, porque isso causa deadlock esperando a si mesmo.
