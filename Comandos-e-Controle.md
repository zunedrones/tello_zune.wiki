# Comandos e Controle

Há dois estilos de controle:

1. **Comandos discretos** pela fila: "ande 50 cm para frente", "gire 90°". O drone executa e responde `ok` ao terminar.
2. **Controle contínuo** com `rc`: você manda velocidades várias vezes por segundo, como um joystick. É o que se usa em seguimento de alvo, PID e navegação.

Não misture os dois ao mesmo tempo. Um `rc` enviado durante um `forward 100` pode ser ignorado ou interromper o movimento.

## Fila de comandos

### `add_command(command: str)`

Enfileira um comando do SDK. A `movesThread` envia um por vez e espera a resposta (8 s para movimentos, 2 s para o resto) antes de mandar o próximo. O método não bloqueia.

```python
tello.add_command("takeoff")
tello.add_command("delay 5")
tello.add_command("forward 100")
tello.add_command("cw 180")
tello.add_command("forward 100")
tello.add_command("land")
```

A resposta de cada comando é impressa no terminal (`forward 100\tok`).

### Pseudo-comando `delay N`

`delay N` não é enviado ao drone. A `movesThread` dorme `N` segundos (aceita float) antes do próximo comando. Lembre que o Tello pousa sozinho depois de **15 s sem comandos**. Delays longos só funcionam porque o keep-alive continua rodando (veja [[Arquitetura]]).

### `clear_command_queue()`

Descarta todos os comandos pendentes. O comando que já está em execução não é cancelado.

### `current_command`

Último comando retirado da fila (string), útil para debug.

## Comandos do SDK mais usados

| Comando | Faixa | Descrição |
| --- | --- | --- |
| `takeoff` / `land` | — | Decolar / pousar |
| `up x`, `down x`, `left x`, `right x`, `forward x`, `back x` | x = 20–500 cm | Movimento relativo |
| `cw x`, `ccw x` | x = 1–360 graus | Girar horário / anti-horário |
| `flip d` | d = `l`, `r`, `f`, `b` | Flip (precisa de bateria > 50%) |
| `go x y z s` | ±20–500 cm, s = 10–100 cm/s | Ir até (x, y, z) no frame do corpo |
| `speed x` | 10–100 cm/s | Velocidade dos movimentos discretos |
| `battery?`, `speed?`, `time?`, `sdk?`, `sn?` | — | Leitura, com resposta em texto |

Lista completa no *Tello SDK User Guide* da DJI/Ryze.

Os eixos dos movimentos discretos são do **corpo do drone**: `forward` vai para onde a câmera aponta, e `right` vai para a direita da câmera.

## Envio direto

### `send_cmd(cmd: str) -> None`

Envia e **não espera** resposta. Não passa pela fila nem pelo lock.

### `send_cmd_return(cmd: str, timeout: float = 1.0) -> str`

Envia e **bloqueia** até a resposta ou o timeout. Retorna `''` se não houver resposta.

```python
print("SDK:", tello.send_cmd_return("sdk?"))
print("Bateria:", tello.send_cmd_return("battery?"))
```

Ele disputa o `cmd_lock` com a fila. Se um `forward 500` estiver em execução, a chamada espera até ele terminar (até 8 s) antes de enviar.

## Controle contínuo com `send_rc_control`

```python
tello.send_rc_control(left_right, forward_backward, up_down, yaw)
```

| Argumento | Positivo | Negativo |
| --- | --- | --- |
| `left_right` | direita | esquerda |
| `forward_backward` | frente | trás |
| `up_down` | sobe | desce |
| `yaw` | gira horário | gira anti-horário |

- Os valores vão de **−100 a 100**, em percentual da velocidade máxima.
- O Tello **não responde** ao `rc`, e na prática continua com o **último** `rc` recebido. Para parar, envie `send_rc_control(0, 0, 0, 0)`.
- Chamadas com menos de `TIME_BTW_RC_CONTROL_COMMANDS` segundos de intervalo (padrão 0,001 s) são **descartadas em silêncio**, inclusive um `rc 0 0 0 0`.
- Na `main` atual, valores fora de −100 a 100 e floats são enviados como estão (o drone pode rejeitar).
- 🆕 **PR #34**: valores são saturados em −100 a 100 e floats são arredondados.

Exemplo de controle proporcional de yaw para centralizar um alvo:

```python
KP = 0.25
while True:
    frame = tello.get_frame()
    cx_alvo = detectar(frame)                 # sua função; None se não achou
    if cx_alvo is None:
        tello.send_rc_control(0, 0, 0, 0)
        continue
    erro = cx_alvo - frame.shape[1] / 2       # pixels
    yaw = int(max(-40, min(40, KP * erro)))
    tello.send_rc_control(0, 0, 0, yaw)
```

Envie `rc` a uma taxa constante (10–30 Hz). Também é envio de comando, então mantém o drone acordado sem precisar do keep-alive.

### 🆕 Watchdog do rc (PR #34)

Se o seu programa travar no meio de um `rc` diferente de zero, o drone continua se movendo. O watchdog resolve isso:

```python
tello.set_rc_watchdog(0.5)   # para o drone se ficar 0,5 s sem rc
...
tello.set_rc_watchdog(None)  # desativa (padrão)
```

- A verificação roda na `periodicCmdThread`, a cada 0,1 s. A reação acontece entre `timeout` e `timeout + 0,1` s.
- O watchdog só age se o último `rc` foi diferente de zero, e envia `rc 0 0 0 0` uma única vez.
- Só funciona depois de `start_tello()`.

## Decolagem, pouso e emergência

| Método | Bloqueia? | O que faz |
| --- | --- | --- |
| `takeoff()` | Não | Enfileira `takeoff`. Coloque um `delay` depois, porque a decolagem leva alguns segundos. |
| `land()` | Sim, até ~20 s | Envia `land` direto e espera `ok`. Tenta mais 3 vezes, com 1 s entre as tentativas e timeout de 5 s em cada uma. |
| `emergency_stop()` | Não | Limpa a fila e envia `emergency` direto. **Corta os motores na hora: o drone cai.** Use só para evitar colisão ou ferimento. |
| `end_tello()` | Não | Encerra vídeo e comunicação. **Não pousa.** |

No [[Modo Texto]], o comando `emergency` passa pela **fila**. Se houver comandos na frente, ele espera. Para emergência de verdade, use `emergency_stop()` no código.
