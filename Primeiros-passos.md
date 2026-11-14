# Baixar e preparar o pendrive

## Antes de começar

- Use Windows 11 x64 como usuário padrão.
- Conecte um pendrive NTFS de pelo menos 32 GB, com 12 GiB livres.
- Tenha acesso à internet para baixar as ferramentas durante a preparação.
- Se usar leitor de tela, abra o leitor já disponível no computador antes do assistente.

## Download

**[Baixar blind-dev-setup-windows-x64.exe](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.exe)**

1. Clique no link acima para baixar a versão mais recente do executável.
2. Conecte o pendrive.
3. Abra `blind-dev-setup-windows-x64.exe`.

Você não precisa compilar o projeto diretamente em sua máquina. Somente se você quiser contribuir com o projeto. Se preferir o pacote com os links dos guias e as licenças, [baixe o ZIP](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.zip), extraia-o e abra o mesmo executável na pasta extraída.

O executável não possui assinatura digital. O Windows pode apresentar um aviso de segurança. Confira a origem do download. Para conferir o arquivo, [baixe SHA256SUMS.txt](https://github.com/woliveiras/blind-dev-setup/releases/latest/download/SHA256SUMS.txt) e compare a linha do executável com o resultado deste comando no PowerShell, na pasta do download:

```powershell
Get-FileHash -Algorithm SHA256 .\blind-dev-setup-windows-x64.exe
```

## Executando o assistente

Conecte o pendrive e abra `blind-dev-setup-windows-x64.exe`. Na pergunta inicial, pressione Enter ou `1` para usar a opção com leitor de tela/NVDA, `2` para o modo sem leitor de tela ou `0` para sair.

Essa escolha ajusta a apresentação do assistente; não inicia nem encerra o leitor de tela. Para a opção `1`, abra o leitor que já esteja disponível no computador antes de iniciar o assistente. O NVDA Portable no pendrive estará disponível apenas após a instalação.

O assistente tem cinco etapas:

1. **Escolher pendrive:** confira nome, letra, capacidade e espaço livre. Escolha explicitamente a unidade, mesmo quando houver apenas uma.
2. **Revisar aplicativos e licenças:** leia o resumo e abra os detalhes quando desejar consultar a lista completa, versões e links. Aceite as licenças somente se concordar.
3. **Confirmar destino:** confira a unidade novamente e confirme a preparação. Nada é instalado sem aceite e confirmação.
4. **Preparar e verificar:** acompanhe as mensagens curtas de progresso. Essa etapa pode demorar um pouco.
5. **Concluir:** após a instalação completa, escolha **Iniciar ambiente** (`I` no modo com leitor de tela) para iniciar o NVDA Portable e o VS Code. Essa ação exige sua escolha explícita e mantém o menu disponível. As outras opções seriam `1` para abrir a pasta no Explorador, `2` para outro pendrive, `D` para detalhes e `0` para sair. Abrir a pasta não inicia os aplicativos; dentro dela, procure por `START.cmd` para iniciá-los depois.

No modo com leitor de tela, as opções são anunciadas em texto e respondidas com Enter: `R` atualiza os destinos, `0` sai, `D` abre detalhes quando oferecido, `ACEITO` aceita as licenças e `SIM` confirma o destino. O modo sem leitor de tela usa formulários por teclado; siga as opções e teclas indicadas na tela. Os dois modos mantêm as mesmas confirmações e proteções.

A conclusão confirma preparação e verificação estrutural. A avaliação de uso com NVDA ainda exige o protocolo prático; o nome “modo com leitor de tela” descreve o formato de interação, não uma aprovação empírica. As extensões Python permanecem opcionais e têm um guia próprio dentro do pendrive.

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
