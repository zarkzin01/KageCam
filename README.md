# KageCam

Aplicativo Android nativo de câmera baseado em Kotlin, CameraX e interface Android Views.

## Projeto
O código-fonte inicial está no arquivo `KageCam-com-presets.zip`. Extraia-o para obter a pasta `KageCam/`.

## Compilar localmente
Requisitos: JDK 17 e Gradle 8.9.

```bash
unzip KageCam-com-presets.zip
cd KageCam
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`

## GitHub Actions
Acesse **Actions → KageCam Android Debug → Run workflow**. O APK será publicado como artifact quando a compilação terminar com sucesso.

## Presets e IA
A versão inicial contém looks visuais e uma sugestão local de preset baseada no texto informado. Isso ainda não é uma integração com um modelo OpenAI; nenhuma chave de API deve ser colocada no aplicativo.
