# Alterações (DaX RP Mobile)

## Novo
- `launcher/activity/MainActivity` (reescrita): tela inicial DaX RP. Layout `main_activity.xml`.
- `launcher/activity/NickActivity` + `activity_nick.xml`: tela de Nick (valida, salva, grava ini, inicia o jogo).
- `launcher/activity/SettingsActivity` + `activity_settings.xml`: alterar Nick, contador de FPS, informações, voltar.
- `launcher/activity/DaxBaseActivity`: insets (edge-to-edge Android 15+), abertura de links.
- `launcher/dax/DaxConfig`, `NickValidator`, `NickStore`, `SettingsIni`, `ServerQuery`, `StorageGuard`.
- Recursos: `dax_logo.png` (logo com fundo removido), ícone do app (coroa) em todas as densidades + adaptativo,
  `dax_colors.xml`, `dax_config.xml`, drawables `dax_*`, ícones vetoriais genéricos, tema `Theme.Dax.Launcher`.
- `.github/workflows/build-apk.yml`, `tools/gerar-keystore.sh`, `README-DAX.md`.

## Modificado
- `game/ui/LoadingScreen.java` + `loadingscreen.xml`: removida a barra falsa de 10 s; agora indeterminada,
  some ao conectar, com tela de falha após 45 s.
- `game/SAMP.java`: `showLoadingScreen()` implementado; limpeza no `onDestroy`.
- `cpp/samp/net/netgame.cpp` (**1 linha**, em `Packet_ConnectionSucceeded`): chama o método Java já existente
  `HideLoadingScreen()` quando a conexão é confirmada. **Não compilado** — compile e teste.
  O protocolo de rede, RPCs e sincronização **não foram alterados**.
- `AndroidManifest.xml`: launcher em retrato, novas Activities, ícone/rótulo "DaX RP Mobile";
  removidas permissões sem uso (FCM, referrer, instalar pacotes, boot, permissão fantasma).
- `strings.xml`: `app_name` = DaX RP Mobile + textos do launcher.
- `app/build.gradle.kts`, `build.gradle.kts`: removidos Firebase/Crashlytics/google-services e repositórios
  mortos; APK com nome `DaXRP-Mobile-<tipo>.apk`; assinatura release via `keystore.properties`.

## Removido
- `app/google-services.json`: era de um projeto Firebase de terceiros (`gta-2-11`); manter enviaria telemetria
  do app para o dono dessa conta. O código não usava Firebase (só linhas comentadas).

## NÃO implementado (e por quê)
- **Ajustar tamanho/posição dos botões, sensibilidade, analógico/correr/pular customizados**: os controles de
  toque são desenhados pelo código nativo do GTA (`TouchInterface`, libGame/libGTASA) e não há opção de
  configuração exposta; implementar exigiria alterar C++ e testar no aparelho, o que não foi possível aqui.
  Em vez de colocar botões que não funcionam, eles foram omitidos das Configurações.
- **Configurações gráficas**: só o contador de FPS tem efeito comprovado no código nativo (`CDebugInfo`);
  as demais chaves do `settings.ini` (FPSLimit, skybox etc.) são lidas mas não são usadas pelo cliente.
- **Vídeo de fundo na tela de carregamento**: nenhum vídeo foi fornecido. Fundo em gradiente + logo animada.
- **HUD da mockup (ID | Nick | hora | local)**: é desenhado pelo cliente nativo; não alterado.
- **Ícones oficiais de Discord/YouTube/Instagram**: usei ícones genéricos com rótulo; substitua se quiser.
- **Links sociais**: não foram informados; ficam vazios em `dax_config.xml`.

## Não testado
Compilação, abertura no aparelho, conexão ao servidor e funcionamento do jogo (chat, dialogs, TextDraws etc.).
