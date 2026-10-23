# Tello Zune

Biblioteca Python para controlar o drone **DJI Tello**, ler a telemetria e receber o vídeo da câmera. Toda a comunicação UDP roda em threads de fundo. O seu código só enfileira comandos e lê frames e estado, sem precisar lidar com sockets.

```python
from tello_zune import TelloZune

tello = TelloZune()
if tello.start_tello():       # conecta, inicia telemetria e vídeo
    tello.takeoff()
    tello.add_command("forward 50")
    tello.add_command("delay 2")
    tello.land()
    tello.end_tello()
```

## Por onde começar

| Página | Conteúdo |
| --- | --- |
| [[Instalação]] | `pip`, Wi-Fi do Tello, portas e conflitos com ROS 2 |
| [[Primeiros Passos]] | Primeiro voo, ciclo de vida do objeto e boas práticas |
| [[Arquitetura]] | Threads, sockets, filas e como um comando chega ao drone |
| [[Vídeo]] | `get_frame`, `get_frame_stamped`, tamanho da imagem e latência |
| [[Telemetria]] | Campos de estado do Tello, unidades e métodos de leitura |
| [[Comandos e Controle]] | Fila de comandos, `rc`, watchdog, decolagem, pouso e emergência |
| [[Eventos Periódicos e Rotas]] | Comandos e rotas que se repetem sozinhos |
| [[Modo Texto]] | Pilotar digitando comandos no terminal |
| [[Referência da API]] | Todos os métodos e atributos públicos |
| [[Exemplos]] | Scripts da pasta `examples/` |
| [[Integração com ROS 2]] | Publicar câmera e estado em ROS 2 Humble |
| [[Segurança]] | Checklist antes de voar |
| [[Problemas Conhecidos e Solução de Problemas]] | Erros comuns e limitações atuais |
| [[Contribuindo]] | Testes, CI e fluxo de pull requests |

## Sobre as versões

Esta wiki descreve a branch `main` (versão **0.7.7**). Recursos que ainda estão num pull request aberto aparecem marcados assim:

> 🆕 **PR #34**: disponível após o merge de [zunedrones/tello_zune#34](https://github.com/zunedrones/tello_zune/pull/34).

## Licença

GPL-3.0. Veja o arquivo `LICENSE` do repositório.
