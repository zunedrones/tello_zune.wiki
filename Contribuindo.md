# Contribuindo

## Ambiente de desenvolvimento

```bash
git clone https://github.com/zunedrones/tello_zune.git
cd tello_zune
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Testes

Os testes ficam em `test/test_tello_zune.py` e usam `unittest` com `unittest.mock`. Os sockets são substituídos por mocks, então **não é preciso ter o drone**:

```bash
python -m unittest discover -s test -v
```

Como testar cada parte sem hardware:

| O que testar | Como |
| --- | --- |
| Envio de comandos | Verifique `tello.sock_cmd.sendto` (mock) com `assert_called_once_with(b'...', ('192.168.10.1', 8889))` |
| Resposta do drone | Faça `patch` em `threading.Event.wait` e preencha `udp_cmd_ret` no `side_effect` |
| Telemetria | Defina `tello.sock_state.recvfrom.return_value = (b'pitch:1;...', None)` e chame `tello._state_receive()` |
| Vídeo | Defina `tello.video = MagicMock()` com `read.side_effect = [(True, frame), ...]` e chame `tello._video()` |

Chame as funções das threads (`_state_receive`, `_video`, `_read_queue`…) **diretamente** no teste, sem iniciar as threads. Assim o teste fica determinístico.

## CI

O workflow `TelloZune CI` (`.github/workflows/`) roda os testes com **Python 3.14** em todo push e pull request para `main`.

## Fluxo de pull request

1. Crie uma branch a partir da `main`: `feat/...`, `fix/...` ou `docs/...`.
2. Para cada mudança de comportamento, escreva um teste que **falha antes** e **passa depois** da mudança.
3. Mantenha a compatibilidade: não mude assinaturas nem retornos existentes sem combinar antes. Os exemplos e projetos como o `tello_ros` dependem deles.
4. Atualize o `README.md` e esta wiki quando a API mudar.
5. Use mensagens de commit no formato `tipo: descrição` (`feat:`, `fix:`, `docs:`, `test:`).
6. Abra o PR para a `main` e confira se o CI ficou verde.

## Estilo

- Docstrings em português, no formato `Args:` / `Returns:`, como no resto do código.
- Type hints nos métodos públicos.
- Unidades no nome ou na docstring (cm, graus, segundos). O SDK mistura unidades.

## Publicando no PyPI

Atualize a versão no `setup.py` e no título do `README.md` (hoje estão diferentes: 0.7.6 × 0.7.7), crie a tag `vX.Y.Z` e publique:

```bash
python -m pip install build twine
python -m build
twine upload dist/*
```
