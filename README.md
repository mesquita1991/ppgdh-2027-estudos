# Horizonte PPGDH 2027

PWA estático com uso offline. O progresso, o projeto, o Laboratório, a inscrição e o Caderno de Erros continuam no armazenamento local do navegador.

## Google Drive

Na página **Google Drive**, qualquer pessoa pode conectar uma conta Google e escolher **Salvar backup**. Cada salvamento cria um novo arquivo JSON na pasta privada **Horizonte - Backups** da conta conectada. Os dados não recebem criptografia adicional; o acesso fica protegido pelas permissões dessa conta Google. Para restaurar, conecte a mesma conta e confirme. O app preserva o estado local antes de qualquer substituição.

O token Google fica apenas na memória da aba. Backups novos não pedem senha; backups antigos criptografados ainda podem ser restaurados com a senha original. O app solicita apenas o escopo `drive.file`, voltado aos arquivos criados ou abertos por ele. O backup não é automático: salvar e restaurar são ações explícitas. Offline, o app continua funcionando como antes.

A política pública está em [privacidade.html](privacidade.html). O acesso de contas fora da lista de teste depende da publicação e da verificação configuradas no Google Auth Platform.

## Caderno de Erros

Já existe no Painel e é incluído em `horizonte-ppgdh-line3-v3.errors`, portanto entra no backup do progresso.

## Publicação

GitHub Pages serve a versão estática; o service worker guarda os arquivos do app para uso offline. Os dados pessoais só saem do navegador quando o titular solicita um backup no Google Drive.
