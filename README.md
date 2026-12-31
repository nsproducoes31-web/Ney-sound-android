# NEY SOUND Android — versão 1.3.1

Projeto Android que abre a versão HTML do NEY SOUND dentro de uma WebView.

## Gerar APK pelo GitHub

1. Envie **todo o conteúdo desta pasta** para a raiz do repositório `Ney-sound-android` (incluindo a pasta oculta `.github`).
2. Confirme que o workflow está em `.github/workflows/build-apk.yml`.
3. Abra a aba **Actions** no GitHub.
4. Selecione **Gerar APK NEY SOUND** e aguarde o job terminar com sucesso.
5. Abra a execução concluída e baixe o artefato **NEY-SOUND-APK**.
6. Extraia o ZIP do artefato e instale `app-debug.apk` no Android.

O workflow baixa Gradle 8.9 diretamente na máquina do GitHub Actions. Por isso, este projeto não depende de um arquivo `gradlew` no repositório.

## Observações

- O app precisa de internet para acessar a biblioteca Supabase.
- A URL e a chave pública anon do Supabase devem ser configuradas dentro do próprio NEY SOUND.
- Nunca coloque a chave `service_role` no aplicativo.
- O APK de debug é destinado a testes e instalação manual; para publicação na Play Store será necessário gerar uma versão assinada.
