# Exemplos

Os scripts ficam em `examples/`. Rode-os a partir da **raiz do repositório**, porque alguns usam caminhos relativos a ela:

```bash
python examples/tellocam.py
```

Todos abrem uma janela com o vídeo. Aperte **`q`** para sair.

| Script | O que mostra | Situação na `main` |
| --- | --- | --- |
| `tellocam.py` | Vídeo com HUD de bateria, altura, temperatura, barômetro e tempo | ✅ funciona |
| `text_commands.py` | HUD com FPS + comandos digitados no terminal | ⚠️ ativa o modo texto **depois** do `start_tello()`, então o terminal não aceita comandos. Troque por `TelloZune(text_input=True)`. |
| `periodic_commands.py` | Rota periódica `forward 50 e cw 90` a cada 10 s, com intervalo de 10 s | ✅ funciona. **O drone voa**: decole antes, por exemplo com `tello.add_command("takeoff")`. |
| `detectionfaces_tello.py` | Detecção de rostos com Haar cascade | ✅ funciona (rode da raiz, por causa do caminho do `.xml`) |
| `frame_picture.py` | Salva **todos** os frames como JPEG | ⚠️ grava ~30 arquivos por segundo na pasta atual |
| `video_record.py` | Grava `output.avi` | ⚠️ o `VideoWriter` foi criado com 544x306, mas os frames têm 960x720, então o arquivo sai vazio. Use `tello.image_size` (veja [[Vídeo]]). |
| `tello_qr.py` | Leitura de QR codes com `pyzbar` | ⚠️ faz `ret, frame = tello.get_frame()`, mas `get_frame()` retorna só o frame |
| `qr-code/` | Seguir QR codes com controle PD em `rc` | ⚠️ usa `TelloZune(simulate=True)` e o módulo `ui.display_utils`, que não existem na versão atual |

## Padrão comum

Todos seguem a mesma estrutura:

```python
import cv2
from tello_zune import TelloZune

tello = TelloZune()
tello.start_tello()

try:
    while True:
        frame = tello.get_frame()         # captura
        # ... processamento ...
        cv2.imshow("Tello", frame)        # exibição
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break
finally:
    tello.end_tello()                     # finalização
    cv2.destroyAllWindows()
```

Se o drone estiver voando, chame `tello.land()` antes do `end_tello()`.

## Seguindo um alvo (ideia do `qr-code/`)

O `qr-code/modules/tracking_base.py` calcula o erro entre o centro do QR code e o centro da imagem, e aplica um controle **PD**:

```text
erro_x = cx_alvo - 480                    # pixels
yaw    = Kp * erro_x + Kd * (erro_x - erro_x_anterior)
tello.send_rc_control(0, frente_tras, sobe_desce, yaw)
```

A distância é controlada pela largura da caixa detectada: caixa pequena, o drone avança; caixa grande, ele recua. O padrão serve para qualquer detector (YOLO, ArUco, rostos). Veja [[Comandos e Controle]].
