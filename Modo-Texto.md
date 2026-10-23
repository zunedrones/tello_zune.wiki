# Modo Texto

Com o modo texto, você digita comandos no terminal enquanto o seu script mostra o vídeo. É útil para testes e demonstrações.

## Ativando

Passe `text_input=True` **no construtor**:

```python
tello = TelloZune(text_input=True)
tello.start_tello()          # inicia a thread do terminal no final
```

O `start_tello()` só lê `enable_text_input` no final da inicialização. Mudar `tello.enable_text_input = True` **depois** do `start_tello()` não tem efeito.

## Comandos aceitos

| Digitado | Ação |
| --- | --- |
| `takeoff` | `takeoff()` (fila) |
| `land` | `land()` (bloqueia a thread do terminal até o pouso) |
| `emergency` | Enfileira `emergency`. **Passa pela fila** e espera os comandos na frente. |
| `up x`, `down x`, `left x`, `right x`, `forward x`, `back x`, `cw x`, `ccw x` | Enfileira o comando |
| `exit` | Encerra o modo texto (o drone continua conectado) |

O texto é convertido para minúsculas. Comandos com número errado de argumentos geram uma mensagem de erro e não são enviados. Qualquer outro texto aparece como "Comando desconhecido".

## Limitações

- O `input()` disputa o terminal com os `print` das outras threads, então o prompt `Comando >` pode aparecer no meio de outras mensagens.
- `Ctrl+D` (fim de entrada) encerra só o modo texto. Já o `Ctrl+C` vai para a thread principal do Python e interrompe o **seu script**, não o modo texto.
- Para emergência real, tenha uma tecla no seu loop principal chamando `emergency_stop()` (veja [[Segurança]]).
