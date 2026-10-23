# Problemas Conhecidos e Solução de Problemas

## Solução de problemas

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| `start_tello()` retorna `False` | Não está no Wi-Fi do Tello, ou o drone está desligado ou ocupado com outro app | Confira a rede `TELLO-XXXXXX`, feche o app oficial e reinicie o drone |
| `OSError: [Errno 98] Address already in use` | Outro processo (ou outro `TelloZune`) usando as portas 8889/8890 | Feche o outro script. No Linux, veja quem usa com `ss -ulpn \| grep 889` |
| Vídeo preto | Firewall bloqueando a UDP 11111, ou `streamon` perdido | Libere a porta; reinicie o drone |
| `get_info()` mostra 80% / 10 cm fixos | Ainda não chegou o pacote de número N; os valores iniciais são marcadores | Espere alguns segundos ou use `get_state_field()` |
| `get_battery()` lança `ValueError` | Nenhum pacote de estado ainda (firewall na UDP 8890?) | Espere a telemetria chegar |
| `cv_bridge` quebra com erro de NumPy | NumPy 2.x num ambiente ROS 2 Humble | Veja [[Integração com ROS 2]] |
| O drone ignora `forward 10` | O mínimo dos movimentos é 20 cm | Use valores de 20 a 500 |
| O drone deriva parado | Chão sem textura ou pouca luz | Melhore a iluminação; use um tapete com padrão |

## Limitações conhecidas da versão 0.7.7

Itens identificados na leitura do código. Os que já têm correção indicam o PR.

| Item | Efeito | Contorno / correção |
| --- | --- | --- |
| `get_frame()` descarta o frame **novo** quando a fila está cheia | Num loop lento, o frame recebido está atrasado em até um período do loop | 🆕 Corrigido no PR #34 |
| `get_frame()` devolve um frame preto no timeout | Algoritmos de visão recebem imagens pretas sem saber | 🆕 Use `get_frame_stamped()` (PR #34) |
| `send_rc_control()` não satura os valores | Valores fora de −100 a 100 vão para o drone | 🆕 Corrigido no PR #34 |
| `get_state_field()` com a chave no fim da lista | `IndexError` | 🆕 Corrigido no PR #34 |
| `takeoff` na fila usa timeout de 2 s | A decolagem demora mais. O `ok` atrasado pode ser lido como a resposta do comando seguinte. | Coloque `delay 5` logo depois do `takeoff` |
| `emergency` no modo texto passa pela fila | Espera os comandos na frente | Use `emergency_stop()` no código |
| `remove_periodic_event("a e b")` não remove nada | Compara uma string com a lista de comandos | Passe a lista: `["a", "b"]` |
| Rota periódica com `interval=0` | Nunca dispara | Use `interval >= 1` |
| `is_route_active` só cobre o enfileiramento | Rotas com período curto se acumulam na fila | `period` maior que a duração da rota |
| `end_tello()` não pousa, apesar da docstring | O drone continua voando sem comunicação | Chame `land()` antes |
| `text_input` mudado depois de `start_tello()` | Sem efeito | Passe `text_input=True` no construtor |
| Unidade de `vgx/vgy/vgz` | O README diz cm/s; na prática costuma ser dm/s | Confira com o drone |
| `setup.py` na versão 0.7.6 e README na 0.7.7 | Versão inconsistente | — |
| Exemplos desatualizados | Veja a coluna "Situação" em [[Exemplos]] | — |

Achou outro problema? Abra uma issue em [zunedrones/tello_zune/issues](https://github.com/zunedrones/tello_zune/issues).
