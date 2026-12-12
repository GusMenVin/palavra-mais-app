# Palavra + 1.0.5 — projeto Android (Capacitor)

## O que você precisa instalar
- Node.js 20 ou mais novo
- JDK 21
- Android Studio (ele instala o Android SDK)

## Passo a passo (terminal, dentro desta pasta)
```
npm install
npm run add        # cria a pasta android/
npm run assets     # gera os ícones a partir de resources/icon-only.png
npm run sync       # copia www/ e os plugins para o Android
npm run apk        # compila o APK de teste
```
O APK fica em:
`android/app/build/outputs/apk/debug/app-debug.apk`

Se o `npm run apk` reclamar do SDK, abra o projeto uma vez no Android Studio (`npm run open`),
espere o Gradle sincronizar e use **Build > Build APK(s)**. Ele cria o arquivo `local.properties` sozinho.

## Observações
- Esta versão do Capacitor já define minSdk e targetSdk modernos, então o erro de instalação do APK anterior não acontece.
- O app fica em `www/index.html`. Depois de editar, rode `npm run sync` e compile de novo.
- No Android, Exportar abre o menu de compartilhar (para salvar em Arquivos, Drive, etc.).
- As palavras ficam salvas dentro do app. Elas NÃO vêm do site: exporte o .json no site e importe no app.
- Para instalar, ative “instalar apps desconhecidos” para o app que abrir o APK.

## Assinatura de release
A keystore e as senhas NÃO estão neste repositório. Para compilar a versão
assinada, crie um arquivo `signing.properties` na raiz do projeto (ele está no
`.gitignore`) com storeFile, storePassword, keyAlias e keyPassword apontando
para a keystore guardada em local seguro.
