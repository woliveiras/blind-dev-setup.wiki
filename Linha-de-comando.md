# Linha de comando

Os comandos abaixo permanecem disponíveis para automação e diagnóstico. Para usá-los, abra o PowerShell na pasta do executável pelo teclado:

1. abra a pasta no Explorador de Arquivos;
2. pressione Ctrl+L;
3. digite powershell e pressione Enter.

Procure os pendrives conectados:

    .\blind-dev-setup-windows-x64.exe list-targets

O comando mostra nome, letra, nome do volume, sistema de arquivos, tamanho, espaço livre e situação de cada unidade USB. Ele não modifica nada e explica o próximo passo. Compare o nome e o tamanho apresentados com o pendrive conectado antes de usar a letra indicada.

Os exemplos seguintes usam E:. Troque E: pela letra mostrada para o seu pendrive.

Mostre o plano sem escrever:

    .\blind-dev-setup-windows-x64.exe plan --target E:\

Prepare um ambiente novo depois de ler as licenças exibidas:

    .\blind-dev-setup-windows-x64.exe prepare --target E:\ --accept-licenses

Um cache específico pode ser informado:

    .\blind-dev-setup-windows-x64.exe prepare --target E:\ --cache C:\blind-dev-cache --accept-licenses

Verifique uma preparação sem modificá-la:

    .\blind-dev-setup-windows-x64.exe verify --target E:\

Depois, abra E:\blind-dev-setup\START.cmd para iniciar NVDA e VS Code, ou DEV-SHELL.cmd para abrir o shell portátil. Os launchers de desenvolvimento preparam o mise no caminho atual e conferem suas configurações gerenciadas antes de autorizá-las. Se uma configuração tiver sido alterada, registre o erro em vez de contornar a conferência.

`verify` confere estrutura, executáveis esperados e configurações gerenciadas sem executar programas. Ele não prova a integridade completa de todos os arquivos extraídos nem substitui a execução dos exemplos e o teste com NVDA.

Se `list-targets` não encontrar nada, desconecte o pendrive, conecte-o novamente, aguarde alguns segundos e repita o comando. Se o Windows não atribuir uma letra ou o sistema de arquivos não for NTFS, a ferramenta explicará o problema sem tentar formatar a unidade.

## Selecionar o modo do assistente

```powershell
.\blind-dev-setup-windows-x64.exe wizard --accessible
.\blind-dev-setup-windows-x64.exe wizard --visual
```

Com entrada redirecionada, o assistente usa o modo com leitor de tela.

## Downloads pelo terminal

### Download com curl

No PowerShell ou Prompt de Comando do Windows:

```powershell
curl.exe -fL "https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.exe" -o "blind-dev-setup-windows-x64.exe"
```

### Download com wget

Se `wget` estiver instalado:

```powershell
wget --https-only -O "blind-dev-setup-windows-x64.exe" "https://github.com/woliveiras/blind-dev-setup/releases/latest/download/blind-dev-setup-windows-x64.exe"
```
