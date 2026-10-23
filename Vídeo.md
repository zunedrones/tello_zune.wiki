# Vídeo

O Tello transmite H.264 em **960x720 a ~30 fps** pela porta UDP 11111. A biblioteca decodifica com o OpenCV (backend FFmpeg) numa thread própria.

## Ligando e desligando

`start_tello()` já liga o vídeo. Para controlar à parte:

| Método | O que faz |
| --- | --- |
| `start_video()` | Envia `streamon`, espera 1 s, abre o `VideoCapture` e inicia a `videoThread`. |
| `stop_video()` | Envia `streamoff` e para a `videoThread`. |
| `set_image_size((w, h))` | Tamanho dos frames entregues. Padrão `(960, 720)`. Pode ser chamado a qualquer momento. |

## Lendo frames

### `get_frame(timeout=1.0) -> np.ndarray`

Retorna o próximo frame da fila: `np.ndarray` BGR, `uint8`, shape `(h, w, 3)`.

- Se nenhum frame chegar em `timeout` segundos, retorna um **frame preto** do tamanho configurado. Assim o `cv2.imshow` nunca quebra, mas o seu algoritmo pode receber imagens pretas sem perceber.
- A fila tem tamanho 1. Na `main` atual, se ela já estiver cheia, o frame **novo** é descartado. Num loop lento você pode receber um frame com até um período do loop de atraso.
- 🆕 **PR #34**: a fila passa a guardar sempre o frame **mais recente**.

```python
frame = tello.get_frame()
cinza = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)   # (720, 960) uint8
```

### 🆕 `get_frame_stamped(timeout=1.0) -> tuple[np.ndarray, float] | None` (PR #34)

Para visão computacional, SLAM e ROS:

- Espera um frame **mais novo** que o último entregue por este método. Nunca repete frame.
- Retorna `(frame, stamp)`, com `stamp` = `time.time()` (segundos, época Unix) no momento em que o frame saiu do decodificador.
- Retorna `None` no timeout. Nunca devolve frame preto.

```python
resultado = tello.get_frame_stamped(timeout=0.5)
if resultado is None:
    print("Sem vídeo")
else:
    frame, stamp = resultado
    idade = time.time() - stamp   # tempo desde a decodificação
```

O `stamp` **não** inclui a latência do Wi-Fi e da decodificação, que costuma ficar na casa de 100 a 300 ms. Se o seu controle depende do instante real da captura, meça essa latência (por exemplo, filmando um cronômetro na tela) e subtraia.

### Atributo `frame`

`tello.frame` guarda o último frame decodificado, sem esperar e sem consumir a fila. Pode ser `None` antes do primeiro frame.

## Tamanho da imagem

```python
tello.set_image_size((480, 360))   # frames entregues em 480x360
```

O redimensionamento roda na `videoThread` com `cv2.resize` (interpolação bilinear). Atenção:

- Para **calibração de câmera**, calibre no mesmo tamanho que vai usar, ou escale a matriz intrínseca: `fx, fy, cx, cy` mudam na mesma proporção da imagem.
- Mudar a proporção (por exemplo 960x720 → 640x360) distorce a imagem.

## FPS

`calc_fps()` conta quantas vezes **ele mesmo** foi chamado por segundo. Chame uma vez por iteração do seu loop para medir a taxa de processamento:

```python
while True:
    frame = tello.get_frame()
    fps = tello.calc_fps()
```

## Gravando vídeo

```python
fourcc = cv2.VideoWriter_fourcc(*'XVID')
w, h = tello.image_size
gravador = cv2.VideoWriter('voo.avi', fourcc, 30.0, (w, h))   # mesmo tamanho dos frames!
while True:
    frame = tello.get_frame()
    gravador.write(frame)
```

O `VideoWriter` ignora em silêncio os frames com tamanho diferente do configurado.

## Problemas comuns

| Sintoma | Causa provável |
| --- | --- |
| Só frames pretos | Firewall bloqueando a UDP 11111, ou `streamon` sem resposta. Reinicie o drone. |
| Imagem com blocos cinza ou verdes | Perda de pacotes no Wi-Fi. Aproxime o computador e evite redes em 2,4 GHz congestionadas. |
| Atraso crescente | O seu loop é mais lento que 30 fps e o frame entregue é antigo. Use `get_frame_stamped()` (PR #34) e meça a idade. |
