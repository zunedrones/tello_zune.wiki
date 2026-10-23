# Segurança

O Tello é pequeno, mas as hélices cortam e o drone pode bater em pessoas ou objetos se o código errar. Antes de rodar algo que faz o drone voar sozinho:

## Antes de voar

- [ ] **Protetores de hélice** instalados.
- [ ] Ambiente com **boa iluminação** e chão com **textura**. O Tello se estabiliza com a câmera de baixo e o sensor ToF, e deriva sobre chão liso, escuro ou espelhado.
- [ ] Ninguém no raio de voo. Quem opera fica atrás do drone.
- [ ] **Bateria acima de 30%** (`tello.get_battery()`). Abaixo de ~10% o drone não decola, e flips exigem mais de 50%.
- [ ] Teste o script primeiro **sem decolar**: vídeo, telemetria e os comandos impressos.
- [ ] Comece com movimentos curtos e velocidades baixas (`rc` de ±20 a 30, `speed 20`).

## No código

- **Pouso no `finally`:**

  ```python
  try:
      voar(tello)
  finally:
      tello.clear_command_queue()
      tello.send_rc_control(0, 0, 0, 0)
      tello.land()
      tello.end_tello()
  ```

- **Tecla de emergência** no loop principal:

  ```python
  tecla = cv2.waitKey(1) & 0xFF
  if tecla == ord(' '):        # espaço: pousa
      tello.land()
  elif tecla == 27:            # Esc: corta os motores (o drone CAI)
      tello.emergency_stop()
  ```

- **Controle contínuo:** ative o 🆕 `set_rc_watchdog()` (PR #34), sature as velocidades e envie `rc 0 0 0 0` quando perder o alvo ou a localização.
- **Monitore a bateria** e pouse automaticamente abaixo de um limite.
- **Telemetria parada** (🆕 `state_stamp`, PR #34) ou vídeo parado (`get_frame_stamped()` retornando `None`) por mais de ~1 s são sinais de que o Wi-Fi caiu. Pare o drone e pouse.

## Comportamentos do drone que você precisa conhecer

| Situação | O que o Tello faz |
| --- | --- |
| 15 s sem receber comandos | Pousa sozinho (o keep-alive da biblioteca evita isso) |
| Wi-Fi cai durante o voo | Para e paira; depois de um tempo, pousa |
| Último comando foi `rc` com velocidade | Continua se movendo até receber outro `rc` |
| `emergency` | Corta os motores na hora |
| Bateria muito baixa | Pousa sozinho |
