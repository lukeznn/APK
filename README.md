# Relatório Em PDF — Android

Aplicativo Android offline que incorpora o HTML original em uma WebView. O botão **Gerar PDF**
usa o serviço nativo de impressão do Android, permitindo salvar o relatório como PDF.

## Gerar o APK pelo GitHub

1. Extraia este ZIP.
2. Envie o conteúdo da pasta para a raiz de um repositório GitHub (incluindo a pasta `.github`).
3. Abra **Actions** e execute **Build Relatorio Em PDF APK** (ou aguarde o build após o push).
4. Quando terminar, abra a execução e baixe o artefato **Relatorio-Em-PDF-APK**.
5. Extraia o artefato e instale `app-debug.apk` no Android.

O APK é de depuração, adequado para instalação e testes. Para publicar na Play Store, é necessário
gerar uma versão de release assinada.

## Identidade
- Nome do aplicativo: Relatório Em PDF
- ID: `br.com.relatorioempdf`
- Ícone: documento com linhas e selo PDF em verde-petróleo.
- Min SDK: Android 6.0 (API 23)
