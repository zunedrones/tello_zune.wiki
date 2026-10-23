# Primeiros Passos

## Ver o vídeo e a telemetria (sem voar)

Antes do primeiro voo, confira se vídeo e telemetria estão chegando:

```python
import cv2
from tello_zune import TelloZune

tello = TelloZune()
if not tello.start_tello():
    raise SystemExit("Não conectou ao Tello")

try:
    while True:
        frame = tello.get_frame()                     # np.ndarray BGR, 720x960x3, uint8
        bat, altura, temp, baro, tempo = tello.get_info()
        cv2.putText(frame, f"Bateria: {bat}%  Altura: {altura} cm", (10, 30),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)
        cv2.imshow("Tello", frame)
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break
finally:
    tello.end_tello()
    cv2.destroyAllWindows()
```

## Primeiro voo

```python
from tello_zune import TelloZune

tello = TelloZune()
if not tello.start_tello():
    raise SystemExit("Não conectou ao Tello")

try:
    print("Bateria:", tello.get_battery(), "%")
    tello.takeoff()                 # enfileira 'takeoff'
    tello.add_command("delay 5")    # espera a decolagem terminar
    tello.add_command("up 30")      # sobe 30 cm
    tello.add_command("cw 90")      # gira 90° no sentido horário
    tello.add_command("delay 2")
    input("Enter para pousar...")
finally:
    tello.clear_command_queue()
    tello.land()                    # bloqueia até o 'ok' (com até 3 retentativas)
    tello.end_tello()
```

Algumas observações:

- `takeoff()` e `add_command()` **não bloqueiam**. Eles colocam o comando na fila, e uma thread envia um por vez, esperando a resposta de cada um. Veja [[Comandos e Controle]].
- `land()` **bloqueia** e é enviado direto, sem passar pela fila.
- Use `delay N` para esperar N segundos entre comandos da fila. É um comando da biblioteca e não é enviado ao drone.
- Coloque `land()` e `end_tello()` num `finally`. Se o script cair com exceção, o drone pousa mesmo assim.

## Ciclo de vida do objeto

```mermaid
flowchart LR
    A["TelloZune()"] -->|abre sockets 8889/8890| B["start_tello()"]
    B -->|"'command' até receber ok"| C[Conectado]
    C -->|inicia threads e 'streamon'| D[Vídeo + telemetria + fila]
    D --> E["land()"]
    E --> F["end_tello()"]
    F -->|"'streamoff', para threads, fecha sockets"| G[Fim]
```

| Método | O que faz |
| --- | --- |
| `TelloZune(text_input=False)` | Abre os sockets UDP. Ainda não fala com o drone. |
| `start_tello()` | Envia `command` até receber `ok` (máx. 10 s), inicia as threads e liga o vídeo. Retorna `True`/`False`. |
| `end_tello()` | Envia `streamoff`, para as threads e fecha os sockets. **Não pousa o drone**: chame `land()` antes. |

Crie **um único** `TelloZune` por processo, porque as portas UDP são exclusivas. Depois de `end_tello()` o objeto não pode ser reiniciado (as threads não reiniciam). Para reconectar, crie um objeto novo.

## Próximos passos

- [[Vídeo]] para processar imagens
- [[Telemetria]] para ler altura, atitude e bateria
- [[Comandos e Controle]] para controle contínuo com `send_rc_control`
- [[Segurança]] antes de voar em ambiente fechado
