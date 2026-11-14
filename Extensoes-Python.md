# Extensões Python: instalação opcional e registro

Este conjunto permite executar o protocolo de edição, diagnóstico e depuração. É só uma recomendação para você continuar praticando usando o conteúdo portátil.

## Conjunto mínimo para o protocolo

| Extensão | Identificador | Função |
| --- | --- | --- |
| [Python, Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-python.python) | `ms-python.python` | Seleção do interpretador e integração Python |
| [Python Debugger, Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy) | `ms-python.debugpy` | Breakpoints, passos e variáveis |
| [Pylance, Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) | `ms-python.vscode-pylance` | Símbolos e diagnósticos de código |

A extensão Python pode trazer dependências opcionais, incluindo `Python Environments`. Confira e registre também essas extensões. O workspace do exemplo mantém `python.useEnvironmentsExtension` desativado para usar o fluxo explícito de seleção do interpretador; ele não desinstala dependências.

## Instalar pelo teclado

1. Abra o VS Code usando `START-VSCODE.cmd` do pendrive. Não use um atalho do computador, nem pelo menu Iniciar.
2. Pressione `Ctrl+Shift+X` para abrir `Extensões`. Pesquise `@id:ms-python.python`.
3. Confira o identificador, o publicador Microsoft, a licença e a versão estável oferecida. Use Tab para chegar a Instalar e pressione Enter se concordar.
4. Repita a conferência para `@id:ms-python.debugpy` e `@id:ms-python.vscode-pylance`; elas podem já ter sido instaladas como dependências.
5. Abra o workspace do exemplo conforme [PYTHON-COM-UV.md](https://github.com/woliveiras/blind-dev-setup/wiki/Python-com-uv).

As extensões devem ficar em `tools\vscode\data\extensions` no pendrive.

Fontes oficiais: [depuração Python](https://code.visualstudio.com/docs/python/debugging), [edição Python](https://code.visualstudio.com/docs/python/editing) e [CLI do VS Code](https://code.visualstudio.com/docs/configure/command-line).
