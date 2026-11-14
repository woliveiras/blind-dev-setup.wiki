# Baixar e preparar o pendrive

## Antes de começar

- Use Windows 11 x64 como usuário padrão.
- Conecte um pendrive NTFS de pelo menos 32 GB, com 12 GiB livres.
- Tenha acesso à internet para baixar as ferramentas durante a preparação.
- Se usar leitor de tela, abra o leitor já disponível no computador antes do assistente.

## Download direto

**[Baixar blind-dev-setup-windows-x64.exe](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.exe)**

1. Clique no link acima e salve o arquivo.
2. Conecte o pendrive.
3. Abra `blind-dev-setup-windows-x64.exe` diretamente, sem argumentos.

Você não precisa instalar Go, Git nem compilar o projeto. Se preferir o pacote com os links dos guias e as licenças, [baixe o ZIP](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.zip), extraia-o e abra o mesmo executável na pasta extraída.

O executável não possui assinatura digital. O Windows pode apresentar um aviso de segurança. Confira a origem do download. Para conferir o arquivo, [baixe SHA256SUMS.txt](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/SHA256SUMS.txt) e compare a linha do executável com o resultado deste comando no PowerShell, na pasta do download:

```powershell
Get-FileHash -Algorithm SHA256 .\blind-dev-setup-windows-x64.exe
```

## Assistente na mesma janela

Conecte o pendrive e abra `blind-dev-setup-windows-x64.exe` diretamente, sem argumentos. Na pergunta inicial, pressione Enter ou `1` para usar a opção com leitor de tela/NVDA, `2` para o modo sem leitor de tela ou `0` para sair. Você não precisa conhecer comandos para escolher o modo.

Essa escolha ajusta a apresentação do assistente; não inicia nem encerra o leitor de tela. Para a opção `1`, abra o leitor que já estiver disponível no computador antes de iniciar o assistente. O NVDA Portable do pendrive estará disponível depois da preparação.

O assistente tem cinco etapas:

1. **Escolher pendrive:** confira nome, letra, capacidade e espaço livre. Escolha explicitamente a unidade, mesmo quando houver apenas uma.
2. **Revisar aplicativos e licenças:** leia o resumo e abra os detalhes quando desejar consultar a lista completa, versões e links. Aceite as licenças somente se concordar.
3. **Confirmar destino:** confira a unidade novamente e confirme a preparação. Nada é instalado sem aceite e confirmação.
4. **Preparar e verificar:** acompanhe as mensagens curtas de progresso. A saída técnica dos instaladores fica separada no log; a opção de detalhes mostra seu caminho depois da operação.
5. **Concluir:** após a verificação bem-sucedida, escolha **Iniciar ambiente** (`I` no modo com leitor de tela) para iniciar NVDA Portable e VS Code com o mesmo fluxo de `START.cmd`. Essa ação exige sua escolha explícita e mantém o menu disponível. As outras opções continuam sendo `1` para abrir a pasta no Explorador, `2` para outro pendrive, `D` para detalhes e `0` para sair. Abrir a pasta não inicia os aplicativos; nela, `START.cmd` também permite iniciá-los depois.

No modo com leitor de tela, as opções são anunciadas em texto e respondidas com Enter: `R` atualiza os destinos, `0` sai, `D` abre detalhes quando oferecido, `ACEITO` aceita as licenças e `SIM` confirma o destino. O modo sem leitor de tela usa formulários por teclado; siga as opções e teclas indicadas na tela. Os dois modos mantêm as mesmas confirmações e proteções.

Se a unidade já tiver uma instalação, o assistente oferece verificá-la, sem preparar novamente nem sobrescrever. Na conclusão ou em caso de falha, a opção de detalhes mostra um trecho do log e permite continuar na mesma janela. O resumo não mistura a saída extensa de downloads e instaladores com as perguntas.

Ao escolher **Iniciar ambiente**, o assistente confere novamente o destino e verifica o ambiente antes de executar `START.cmd`. Se essa etapa falhar, consulte `D` para ver os detalhes; o menu continua disponível. A mensagem de inicialização solicitada não comprova que as janelas abriram corretamente: confirme a abertura de NVDA e VS Code.

A conclusão confirma preparação e verificação estrutural. A avaliação de uso com NVDA ainda exige o protocolo prático; o nome “modo com leitor de tela” descreve o formato de interação, não uma aprovação empírica. As extensões Python permanecem opcionais e têm um guia próprio.

Para selecionar um modo diretamente ao iniciar pelo terminal, use `wizard --accessible` ou `wizard --visual`. Com entrada redirecionada, o assistente usa o modo com leitor de tela. Consulte os [comandos de automação e diagnóstico](https://github.com/woliveiras/blind-dev-setup/wiki/Linha-de-comando).

## Segurança do destino

O gerador:

- exige um destino explícito;
- pode listar pendrives conectados, mas nunca formata, particiona ou escolhe uma unidade;
- recusa o disco do sistema;
- exige NTFS e 12 GiB livres;
- recusa sobrescrever uma pasta blind-dev-setup existente;
- monta tudo em uma pasta temporária na mesma unidade;
- publica a pasta final somente depois de concluir todas as etapas;
- baixa cada aplicativo da fonte oficial e confere tamanho e SHA-256;
- exige aceite explícito das licenças de terceiros.

Use um pendrive de pelo menos 32 GB. A preparação inicial baixa aproximadamente 607 MiB de aplicativos, além dos toolchains instalados pelo mise.

Depois da preparação, siga o [guia de uso diário](https://github.com/woliveiras/blind-dev-setup/wiki/Uso-diario).
