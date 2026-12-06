# DaX RP Mobile

Cliente SA-MP 2.11 (Android, ARM64) personalizado para o servidor **DaX RP**
(`172.96.140.62:4613`). Baseado no projeto original SAMP-Mobile-GTA-2.11: o cliente multiplayer
nativo (C++), o protocolo e o jogo **não foram substituídos nem simulados**. O que mudou é o
launcher (telas Java/XML), a tela de carregamento e a configuração de build.

> ⚠️ **Estado da validação:** as alterações foram feitas e verificadas estaticamente (XML, referências
> de recursos, sintaxe Java). **O APK ainda não foi compilado nem testado em aparelho/servidor** —
> o ambiente onde o trabalho foi feito não tem Android SDK/NDK nem acesso ao Google Maven.
> Siga "Como compilar" abaixo; a primeira compilação é o teste real.

## Como funciona

1. **Tela inicial** → mostra logo, IP/porta, COPIAR IP, JOGAR, redes sociais, CONFIGURAÇÕES.
   Status e jogadores online vêm de uma **consulta UDP real** (protocolo de query do SA-MP);
   se o servidor não responder aparece "Sem resposta do servidor".
2. **JOGAR** → tela de Nick (3–20 caracteres; letras, números e `_ [ ] $ = @ ( ) .`). Não há campo de senha.
   O Nick fica salvo no aparelho.
3. Ao confirmar, o launcher pede permissão de armazenamento, grava
   `/storage/emulated/0/GTA/SAMP/settings.ini` (`[client] name/host/port/version`) — o **mesmo arquivo que o
   cliente nativo já lia** — e inicia `SAMP` (o cliente de jogo). O login/senha é o diálogo normal da GameMode.
4. **Carregamento** → logo animada + barra indeterminada (sem porcentagem inventada). Some quando o
   cliente nativo recebe a confirmação de conexão do servidor. Se em 45 s isso não ocorrer, mostra a
   tela de falha com "Fechar jogo" / "Ver o jogo" (o chat nativo mostra as tentativas de reconexão).

## Configuração (um único lugar)

`app/src/main/res/values/dax_config.xml`: nome, IP, porta, versão enviada e **links de Discord, YouTube e
Instagram** (estão **vazios** — preencha com as URLs reais; vazio = o botão avisa "link não configurado").

## Pré-requisito do jogo

Os dados do GTA San Andreas (cache) precisam estar em `/storage/emulated/0/GTA/` (como no projeto original).
O launcher avisa se a pasta não existir.

## Como compilar

### Opção A — Android Studio (recomendado)
1. Instale Android Studio (Ladybug+), JDK 17.
2. `File > Open` na pasta do projeto. Em `SDK Manager` instale: **Platform 36**, **NDK 26.2.11394342**, **CMake**.
3. `Build > Build Bundle(s)/APK(s) > Build APK(s)`.
4. APK: `app/build/outputs/apk/debug/DaXRP-Mobile-debug.apk`.

### Opção B — linha de comando
```bash
export ANDROID_HOME=$HOME/Android/Sdk      # com platform 36, NDK 26.2.11394342, cmake
./gradlew assembleDebug                    # APK de teste
./gradlew assembleRelease                  # APK release
```

### Opção C — GitHub Actions (sem instalar nada)
Suba o projeto para um repositório GitHub → aba **Actions** → *Build DaX RP Mobile APK* → **Run workflow**.
Baixe o APK em *Artifacts*. (`.github/workflows/build-apk.yml`)

## Assinar o APK release
```bash
./tools/gerar-keystore.sh      # cria dax-release.jks + keystore.properties (GUARDE os dois!)
./gradlew assembleRelease      # sai assinado em app/build/outputs/apk/release/
```
Sem `keystore.properties`, o release é assinado com a chave de debug (instala, mas não serve para publicar).
No GitHub Actions, use os *secrets* `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

## Instalar
`adb install -r app/build/outputs/apk/debug/DaXRP-Mobile-debug.apk` (ou copie o APK ao celular).
Requer Android 9+ (minSdk 28), ARM64. No primeiro JOGAR, conceda "acesso a todos os arquivos".

## Lista de alterações
Veja `CHANGELOG-DAX.md`.
