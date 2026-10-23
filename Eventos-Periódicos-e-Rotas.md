# Eventos Periódicos e Rotas

A `periodicCmdThread` roda a cada **0,1 s** (um *ciclo*). Os eventos periódicos são comandos que ela enfileira sozinha quando o contador de ciclos (`cmd_count`) é múltiplo do período do evento.

## `add_periodic_event(cmd, period, info="", interval=10)`

| Argumento | Significado |
| --- | --- |
| `cmd` | Um comando, ou vários separados por **` e `** (com espaços): `"forward 50 e cw 90"` |
| `period` | Período em **ciclos de 0,1 s**: `100` = a cada 10 s. A docstring diz "frames", mas a contagem é em ciclos de tempo. |
| `info` | Descrição, só para log |
| `interval` | Segundos entre os comandos de uma rota (veja abaixo) |

### Evento simples (um comando)

```python
tello.add_periodic_event("battery?", 300, "Lê a bateria a cada 30 s")
```

A cada `period` ciclos, o comando é enfileirado com `add_command`.

### Rota (vários comandos)

```python
tello.add_periodic_event("forward 50 e cw 90", 200, "Patrulha", interval=3)
```

A cada `period` ciclos, se nenhuma rota estiver ativa, uma thread enfileira os comandos com `delay interval` entre eles:

```text
forward 50 → delay 3 → cw 90
```

Regras importantes:

- **`interval` precisa ser > 0.** Com `interval=0`, um evento de vários comandos **nunca dispara**.
- `is_route_active` só fica `True` enquanto a rota está sendo **enfileirada**, o que é quase instantâneo, e não enquanto ela é executada. Se `period` for menor que o tempo de execução da rota, as repetições se acumulam na fila. Escolha `period` maior que a duração da rota.
- Se a separação for só `"e"` sem espaços (`"forward 50e cw 90"`), o texto não é dividido.

## Removendo eventos

### `remove_last_event(qtd=1) -> list[dict] | None`

Remove os `qtd` últimos eventos adicionados. O keep-alive (primeiro da lista) nunca é removido.

### `remove_periodic_event(cmd)`

Compara `cmd` com a **lista** de comandos do evento. Por isso, passe uma lista:

```python
tello.add_periodic_event("forward 50 e cw 90", 200, "Patrulha", 3)
tello.remove_periodic_event(["forward 50", "cw 90"])   # remove
tello.remove_periodic_event("forward 50 e cw 90")      # NÃO remove (string ≠ lista)
```

Esse método também remove o keep-alive se você passar `["command"]`. Não faça isso durante o voo.

## Inspecionando

`tello.event_list` é a lista de eventos, cada um um `dict` com `commands`, `period`, `interval` e `info`. O primeiro é sempre o keep-alive:

```python
{'commands': ['command'], 'period': 100, 'interval': 0, 'info': 'keep alive'}
```

## Exemplo completo

Veja `examples/periodic_commands.py` em [[Exemplos]].
