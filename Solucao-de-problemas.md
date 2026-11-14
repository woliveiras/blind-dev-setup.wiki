# Solução de problemas

## O pendrive não aparece

Confira a conexão, aguarde alguns segundos e use **Procurar novamente** (`R` no modo com leitor de tela). Confira no Windows se a unidade recebeu uma letra. O comando opcional `list-targets` também lista os dispositivos e seus impedimentos.

## O destino foi recusado

Leia o motivo exibido. O gerador exige NTFS, 12 GiB livres e um destino fora do disco do sistema. Ele não formata nem particiona a unidade. Use outro pendrive compatível ou resolva o impedimento antes de tentar novamente.

Se já existe a pasta `blind-dev-setup`, escolha a verificação da instalação existente. Não apague seus projetos para contornar a recusa de sobrescrita.

## A preparação ou a abertura do ambiente falhou

Use **Ver detalhes** (`D`, quando oferecido) para consultar o trecho e o caminho do log. Guarde a mensagem e a etapa em que ocorreu a falha. Confira a conexão com a internet e a disponibilidade do pendrive antes de tentar novamente.

Ao escolher **Iniciar ambiente**, o assistente verifica outra vez o destino e os arquivos. Uma mudança de dispositivo, retirada do pendrive ou verificação malsucedida impede a abertura. Se necessário, volte à seleção e escolha a unidade novamente.

A mensagem de inicialização solicitada significa que o inicializador terminou; confira se NVDA e VS Code realmente abriram. Se já havia NVDA ou VS Code em execução, registre qual instância está ativa ao testar.

## Uma configuração do mise foi recusada

`mise.toml` e `mise.lock` são gerenciados e conferidos antes de autorizar o ambiente. Registre o erro e preserve seus projetos. Use um pacote confiável para reconstruir o ambiente; não desative a conferência para contornar a falha.

## Python ou Node.js parou após mudar a letra

Os ambientes derivados podem guardar caminhos absolutos. Consulte [Python com uv](https://github.com/woliveiras/blind-dev-setup/wiki/Python-com-uv) para recriar `.venv` e [Node.js com pnpm](https://github.com/woliveiras/blind-dev-setup/wiki/Nodejs-com-pnpm) para recuperar `node_modules`. Confira a recuperação antes de excluir a cópia anterior.

## NVDA não lê login ou uma janela elevada

A cópia portátil não cobre login, UAC, telas seguras nem aplicativos elevados. Use os aplicativos portáteis como usuário padrão. Para os fluxos que exigem essas telas, use uma instalação permanente oficial do NVDA no computador.

## Relatar um problema

[Abra uma issue no projeto](https://github.com/woliveiras/blind-dev-setup/issues) com os passos, resultado esperado, mensagem de erro, versão do Windows e identificação do pacote. No ZIP, `BUILD-INFO.txt` registra o commit; o comando `version` mostra a versão do gerador.

Remova credenciais e informações pessoais desnecessárias dos logs antes de compartilhar. Para problemas de segurança, siga a [política de segurança](https://github.com/woliveiras/blind-dev-setup/blob/main/SECURITY.md).
