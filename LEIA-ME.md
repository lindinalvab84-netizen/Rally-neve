# Rally na Neve - app Android

## Testar (gera um APK)
- No computador: abra esta pasta no Android Studio e use Build > Build APK.
- Ou envie a pasta (inclusive .github) para um repositório do GitHub; em Actions, baixe o arquivo RallyNaNeve-apk.

## Antes de publicar na Play Store
1. Troque `com.exemplo.rallyneve` por um nome seu (app/build.gradle, pacote do MainActivity e pasta java). Depois de publicado não muda.
2. No Android Studio: Build > Generate Signed App Bundle (AAB). Guarde bem a chave.
3. Crie a conta no Play Console e preencha política de privacidade, classificação etária, segurança dos dados e imagens da loja.
4. Confira no Play Console as regras atuais (versão mínima de Android alvo e teste fechado para contas novas).
