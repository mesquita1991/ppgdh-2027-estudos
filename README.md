# Horizonte PPGDH 2027

PWA estático com uso offline. O progresso, o projeto, o Laboratório, a inscrição, o Caderno de Erros e os arquivos recebidos permanecem no armazenamento local do navegador.

## Google Drive

A página **Google Drive** é a única área para criar e restaurar backups. Qualquer conta Google pode conectar, escolher **Salvar backup no Drive** e criar uma cópia privada na pasta **Horizonte - Backups** dessa conta. Cada salvamento cria um arquivo JSON versionado, sem senha adicional e sem criptografia própria. O token fica somente na memória da aba.

O backup inclui estados do app e arquivos recebidos no Horizonte. A restauração guarda uma cópia dos estados atuais antes de substituir os dados. Backups antigos criptografados não são restauráveis nesta versão. O escopo OAuth é `drive.file`; o app só acessa arquivos que cria ou que o usuário seleciona para ele.

O Horizonte continua funcionando offline. O Drive só é acessado depois de conectar uma conta e os dados só são enviados quando a pessoa solicita salvar.

A política pública está em [privacidade.html](privacidade.html).

## Caderno de Erros

O Caderno de Erros está no Painel e é incluído em `horizonte-ppgdh-line3-v3.errors`, portanto entra no backup do Google Drive.

## Publicação

GitHub Pages serve a versão estática; o service worker guarda os arquivos do app para uso offline.