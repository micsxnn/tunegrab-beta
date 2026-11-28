# Design: migração da UI do TuneGrab para Jetpack Compose + Material 3 Expressive

- Data: 2026-11-28
- Projeto: `tunegrab-beta/` (app completo; `TuneGrab-stable/` permanece intacto)
- Status: aguardando aprovação do autor

## Intenção

Trocar toda a interface feita em XML/fragments por telas Compose usando Material 3 Expressive, mantendo a identidade dourada atual. O pedido original foi "componentes do Android 15, tipo o Android Harness", interpretado pelo autor como migração completa da UI, não apenas retheme. A.meta é uma UI mais fluida e moderna, sem perder funcionalidade.

## Objetivos

- Todas as telas do app em Compose: Início, Busca, YouTube, Downloads, Favoritos, Biblioteca, Configurações, Player e Letras.
- Navigation Compose substituindo `BottomNav` + `FragmentTransaction`.
- Material 3 Expressive aplicado de forma consistente: botões com formatos variados, botões de carga/progresso, chips de filtro, cards, FAB, segmented buttons, sliders,_bottom sheet e nav bar com o "gestalt" do Expressive (formas, tamanhos e peso visual).
- Cores dinâmicas (Monet) no Android 12+ com a paleta dourada como fallback; contraste AA preservado.
- Edge-to-edge com insets e predictive back (Android 15 / API 35).
- Nenhuma funcionalidade de download/player/letras regredida.
- Build passa **somente na CI** (workflow `.github/workflows/build.yml`); nenhum APK é gerado no dispositivo.

## Não-objetivos

- Reescrever a lógica de yt-dlp/InnerTube, download, player, letras ou persistência.
- Mudar `compileSdk`/versões de dependências além do necessário para o M3 Expressive (a menos que a CI exija).
- Atualizar `TuneGrab-stable/`.
- Novas telas, novos fluxos de produto.

## Anti-objetivos (o que seria falha mesmo com build verde)

- Tela em branco ou navegação presa após trocar de aba ou rotação.
- Perder o link compartilhado (intent) ou o autoplay de favorito.
- Perder o Mini Player, PIP, notificações de download ou a rotação anti-bot.
- "Fog roxa" do Material 3 voltar: primary/secondary/container roles precisam continuar dourados.
- Quebrar a acessibilidade (touch targets < 48dp, contraste AA).

## Restrições

- `minSdk = 24`, `targetSdk = 34`, Compose BOM `2026.06.01`, Kotlin 2.x com plugin Compose já ligado.
- O app já tem Compose e bibliotecas de vidro (`backdrop:2.0.1`, `shapes:1.2.1`) nas dependências, mas **nenhum `@Composable` em produção** — a pré-instalação não foi usada.
- A MainActivity é `AppCompatActivity`; hospedar Compose nela exige `ComponentActivity`/`AppCompatActivity` com `setContent` ou migrar para `ComponentActivity`.
- O Projeto tem testes JVM em `src/test`; a CI roda `gradle` (ver workflow).
- Nenhum build local. Toda verificação de compilação acontece na CI.

## Abordagens consideradas

1. **Migração total direta, big-bang.** Reescrever todas as telas de uma vez.
   - Prós: uma só transição, sem misturar paradigms.
   - Contras: impossível testar incrementalmente na CI; risco alto de regressed funcionais.

2. **Migração por fases, com Interop temporário (escolhida).** Uma `NavHost` Compose substitui a navegação; cada fase troca um grupo de fragments por composables, com `AndroidView` pontuais onde uma view nativa complexa ainda não tem equivalente (ex.: `LedTextView`, `VisualizerView`, superfície de vídeo do Player). Cada fase deixa o app funcional e a CI verde.
   - Prós: entrega funcional em cada fase, isola regressions, mantém o autor no loop.
   - Contras: convivência temporária de XML e Compose; custo de wrapping de views nativas.

3. **Re-theme apenas (sem Compose)** — descartada pelo autor.

## Decisões já tomadas

- **Fase 1 — Início:** `HomeScreen` em Compose; NavHost com 7 rotas; substituir `BottomNav` por `NavigationBar` do M3 Expressive (comportamento expandido preservado via `NavigationBarItem` com largura animada). `LedTextView` e `ExpandingNavBar` migram ou são preservados via `AndroidView` conforme necessidade.
- **Fase 2 — Busca e YouTube:** `SearchScreen`, `YoutubeScreen`; ViewModels atuais adaptados ou reimplementados com `collectAsState`.
- **Fase 3 — Downloads, Favoritos e Biblioteca:** `DownloadsScreen`, `FavoritesScreen`, `LibraryScreen`; reciclagem via `LazyColumn` + `item` com `DismissibleBox`/swipe.
- **Fase 4 — Configurações, Player e Letras:** `SettingsScreen`, `PlayerScreen`, `LyricsScreen`. Player mantém `PlaybackService` e usa `AndroidView` para `FitVideoView`/`VisualizerView` até reescrita em `Canvas`.
- **Tema:** `Theme.TuneGrab` (M3 XML) continua para activities ainda não migradas; um `TuneGrabTheme` Compose com `ColorScheme` derivado de `colors.xml` + `dynamicColor` em API ≥ 31. Tipografia Poppins via `FontFamily`.
- **Componentes Expressive:** usar `Button`/`FilledTonalButton`, `FilterChip`, `SegmentedButton`/`SingleChoiceSegmentedButtonRow`, `LoadingIndicator`/`CircularProgressIndicator`, `Card`, `FloatingActionButton`, `Slider`, `ModalBottomSheet`. Onde o M3 Expressive ainda não estiver na versão estável do BOM, usar equivalente do M3 padrão equivalente visualmente e anotar no plano.
- **Build:** CI continua sendo a única fonte de build; cada fase termina com workflow verde antes da próxima.
- **Navegação de intents:** `MainActivity` continua recebendo `ACTION_SEND`/`ACTION_VIEW`; um `SharedUrlViewModel` (ou estado no NavHost) substitui `pendingSharedUrl`/`pendingAutoPlay`.

## Pendente para o builder

- Nomes exatos de composables, arquivos e assinaturas ficam no plano de implementação.
- A ordem detalhada das fases e os testes JVM de cada fase ficam no plano.
- A decisão final sobre `LedTextView`/`VisualizerView`/`FitVideoView` (portar para Compose vs `AndroidView`) será registrada no plano após inspeção do código.
