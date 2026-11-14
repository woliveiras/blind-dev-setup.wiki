# Usar o ambiente no dia a dia

## Abrir as ferramentas

Abra a pasta `blind-dev-setup` dentro do seu pendrive dev e escolha o inicializador desejado:

| Arquivo | O que abre |
| --- | --- |
| `START.cmd` | NVDA Portable e VS Code |
| `START-VSCODE.cmd` | VS Code com o ambiente de desenvolvimento |
| `DEV-SHELL.cmd` | PowerShell com Python, Node.js, Git, uv e pnpm |
| `START-NVDA.cmd` | NVDA Portable |
| `START-NOTEPADPP.cmd` | Notepad++ |
| `START-DBEAVER.cmd` | DBeaver com os dados no pendrive |

Use os inicializadores do pendrive para carregar as ferramentas portáteis. Execute como usuário padrão.

## Criar e salvar projetos

Lembre-se de salvar seu código em `blind-dev-setup\workspace\projects`. Temos alguns exemplos em `workspace\python-example` e `workspace\node-workspace`.

Abra um terminal no VS Code pela paleta de comandos (`Ctrl+Shift+P`) e procure o comando para criar um terminal. Para usar um terminal separado, abra `DEV-SHELL.cmd`.

O mise instala e fixa Python, Node.js, uv e pnpm. Dentro de um projeto Python, use `uv sync` e `uv run`. Em Node.js, use `pnpm install` e workspaces definidos por `pnpm-workspace.yaml`.

`.venv` e `node_modules` são derivados. Uma mudança da letra do pendrive pode exigir sua recriação a partir de `pyproject.toml`, `uv.lock`, `package.json` e `pnpm-lock.yaml`. Porém, normalmente tudo funciona sem essa configuração manual.

Continue com [Python e uv](https://github.com/woliveiras/blind-dev-setup/wiki/Python-com-uv) ou [Node.js e pnpm](https://github.com/woliveiras/blind-dev-setup/wiki/Nodejs-com-pnpm). As [extensões Python](https://github.com/woliveiras/blind-dev-setup/wiki/Extensoes-Python) são opcionais e devem ser instaladas por escolha do usuário.

## Conferir uma instalação existente

Abra o gerador, selecione o pendrive já preparado e confirme a verificação com `SIM`. O assistente verifica a instalação sem reinstalar nem sobrescrever e apresenta o menu final quando a verificação for bem-sucedida.

## Desconectar e reconectar

Feche o VS Code, os terminais, o NVDA portátil e os demais aplicativos do pendrive __antes de ejetá-lo__ com segurança. Depois de reconectar, confira a letra atual da unidade. Se `.venv` ou `node_modules` parar de funcionar, siga a recuperação no guia da linguagem e preserve o código e os lockfiles.

## Pastas do ambiente

- __tools__ contém os aplicativos portáteis;
- __data__ contém mise, toolchains, store pnpm e workspace DBeaver;
- __cache__ contém caches do mise e uv;
- __config__ contém manifesto, mise, npm e ambiente dos launchers;
- __workspace__ contém exemplos e a pasta projects;
- __docs__ contém links para os guias e avisos de licença;
- __READY.txt__ só existe em uma preparação concluída.
