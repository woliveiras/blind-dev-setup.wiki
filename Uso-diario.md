# Usar o ambiente no dia a dia

## Abrir as ferramentas

Depois da preparação e verificação, escolha **Iniciar ambiente** no assistente (`I` no modo com leitor de tela). Essa ação inicia NVDA Portable e VS Code; o menu continua disponível.

Nas próximas vezes, conecte o pendrive, abra a pasta `blind-dev-setup` e escolha o inicializador desejado:

| Arquivo | O que abre |
| --- | --- |
| `START.cmd` | NVDA Portable e VS Code |
| `START-VSCODE.cmd` | VS Code com o ambiente de desenvolvimento |
| `DEV-SHELL.cmd` | PowerShell com Python, Node.js, Git, uv e pnpm |
| `START-NVDA.cmd` | NVDA Portable |
| `START-NOTEPADPP.cmd` | Notepad++ |
| `START-DBEAVER.cmd` | DBeaver com os dados no pendrive |

Use os inicializadores do pendrive para carregar as ferramentas portáteis. Execute como usuário padrão. DBeaver ainda exige validação prática de acessibilidade com NVDA.

## Criar e salvar projetos

Salve seu código em `blind-dev-setup\workspace\projects`. Os exemplos estão em `workspace\python-example` e `workspace\node-workspace`.

Abra um terminal no VS Code pela paleta Ctrl+Shift+P, procurando o comando de criar terminal. Para usar um terminal separado, abra `DEV-SHELL.cmd`.

mise instala e fixa Python, Node.js, uv e pnpm. Dentro de um projeto Python, use uv sync e uv run. Em Node.js, use pnpm install e workspaces definidos por pnpm-workspace.yaml.

.venv e node_modules são derivados. Uma mudança da letra do pendrive pode exigir sua recriação a partir de pyproject.toml, uv.lock, package.json e pnpm-lock.yaml.

Continue com [Python e uv](https://github.com/woliveiras/blind-dev-setup/wiki/Python-com-uv) ou [Node.js e pnpm](https://github.com/woliveiras/blind-dev-setup/wiki/Nodejs-com-pnpm). As [extensões Python](https://github.com/woliveiras/blind-dev-setup/wiki/Extensoes-Python) são opcionais e precisam ser instaladas por escolha do usuário.

## Conferir uma instalação existente

Abra o gerador, selecione o pendrive já preparado e confirme sua verificação com `SIM`. O assistente verifica a instalação sem reinstalar nem sobrescrever e apresenta o menu final quando a verificação passa.

## Desconectar e reconectar

Feche VS Code, terminais, NVDA portátil e os demais aplicativos do pendrive antes de ejetá-lo com segurança. Depois de reconectar, confira a letra atual da unidade. Se `.venv` ou `node_modules` parar de funcionar, siga a recuperação no guia da linguagem e preserve o código e os lockfiles.

## Pastas do ambiente

- tools contém os aplicativos portáteis;
- data contém mise, toolchains, store pnpm e workspace DBeaver;
- cache contém caches do mise e uv;
- config contém manifesto, mise, npm e ambiente dos launchers;
- workspace contém exemplos e a pasta projects;
- docs contém links para os guias e avisos de licença;
- READY.txt só existe em uma preparação concluída.

A pasta `docs` contém links para esta Wiki e avisos de licença. Os guias completos precisam de internet ou de uma cópia salva anteriormente.
