# Plano: migração da UI para Jetpack Compose + Material 3 Expressive

- Data: 2026-11-28
- Spec: `docs/superpowers/specs/2026-11-28-compose-m3expressive-design.md`
- Projeto: `tunegrab-beta/`

## Estrutura de arquivos

```
app/src/main/java/com/tunegrab/app/
├── theme/
│   ├── Color.kt            # Cores douradas (sem Monet: identidade preservada)
│   ├── Type.kt             # Poppins como FontFamily
│   └── Theme.kt            # TuneGrabTheme (M3 Expressive)
├── navigation/
│   ├── TuneGrabNavHost.kt  # NavHost com 7 rotas de aba
│   └── Destinations.kt     # sealed class de rotas
├── ui/
│   ├── home/HomeScreen.kt
│   ├── search/SearchScreen.kt
│   ├── youtube/YoutubeScreen.kt
│   ├── downloads/DownloadsScreen.kt
│   ├── favorites/FavoritesScreen.kt
│   ├── library/LibraryScreen.kt
│   └── settings/SettingsScreen.kt
├── components/
│   ├── TuneGrabBottomBar.kt  # NavigationBar Expressive
│   ├── EmptyState.kt
│   └── CommonComponents.kt   # cards, chips, progress buttons
├── MainActivity.kt           # setContent { TuneGrabTheme { ... } }
├── PlayerActivity.kt         # game: mantém activity (PIP/configChanges), só conteúdo em Compose
└── LyricsActivity.kt         # mantém activity, só conteúdo em Compose
```

**Decisão de escopo:** Player e Letras continuam como activities. Trocar isso por rotas do NavHost perderia `supportsPictureInPicture`, `configChanges` e o ciclo de vida isolado do player — risco alto, ganho visual baixo. O conteúdo das duas telas é convertido para Compose (Fase 4), mas a activity permanece como casca. Assim as 9 telas são Compose, sem regressão de PIP/service.

Arquivos XML antigos permanecem no repo até o fim da Fase 4 (evita quebrar um build intermediário); os fragments viram cascas vazias ou são removidos quando a rota correspondente migrar.

## Convenções

- Todo composable com estado usa `remember`/`rememberSaveable`; estado de negócio vem de `StateFlow` via `collectAsStateWithLifecycle`.
- ViewModels atuais (`SearchViewModel`, `DownloadBus`) são reutilizados — já expõem `StateFlow`, sem bridge.
- Nenhuma lógica de rede/download/player é reescrita.
- `AndroidView` é permitido apenas para `WebView` (YoutubeScreen), `VisualizerView` e superfície de vídeo (PlayerScreen), e `LedTextView` (HomeScreen).
- Expressivo: usar `FilledTonalButton`, `ButtonGroup`, `SplitButton`, `FilterChip`, `CircularWavyProgressIndicator`, `FlexibleTopAppBar`, `NavigationBar` do M3 1.5.0-alpha29 (com `OptIn` onde a API ainda for experimental).
- Cada fase termina com `git commit`; CI valida.

---

## Fase 0 — Fundação (tema + dependências + build)

### T0.1 — Atualizar build
Arquivo: `app/build.gradle.kts`
- `targetSdk = 35`.
- Adicionar dependência explícita `implementation("androidx.compose.material3:material3:1.5.0-alpha29")` (sobrepõe BOM 2026.06.01 para Expressive).
- Adicionar `implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.4")` (já presente), `androidx.activity:activity-compose:1.9.1` (já presente).
- Adicionar `implementation("androidx.compose.material:material-icons-extended")` para ícones da nav bar.

### T0.2 — Tema Compose
Arquivos: `theme/Color.kt`, `theme/Type.kt`, `theme/Theme.kt`
- `Color.kt`: `GoldTheme` com mesmos valores de `colors.xml` (background #14120D, primary #E8C158, etc). `darkColorScheme(...)` e `lightColorScheme(...)` com roles de container dourados. **Sem dynamic color**: a identidade dourada é fixa (Monet devolveria roxo e quebraria a marca).
- `Type.kt`: `FontFamily(Font(R.font.poppins_regular))`, medium, semibold, bold; `Typography` com escala M3.
- `Theme.kt`: `@Composable fun TuneGrabTheme(content: @Composable () -> Unit)` aplicando `MaterialTheme` + `CompositionLocalProvider`.

### T0.3 — Teste de tema
Arquivo: `app/src/test/java/com/tunegrab/app/theme/ThemeColorsTest.kt`
- Verifica que `GoldTheme.primary == Color(0xFFE8C158)` e que `onPrimary` tem contraste AA com primary. Teste roda na JVM (sem Compose runtime).

---

## Fase 1 — Navegação + Início

### T1.1 — NavHost
Arquivos: `navigation/Destinations.kt`, `navigation/TuneGrabNavHost.kt`
- `sealed class Destination` com `route`: Home, Search, Youtube, Downloads, Favorites, Library, Settings.
- `NavHost(navController, startDestination = Home.route)` com `composable` para cada rota + `bottomBar` Expressive.
- `LaunchedEffect` observando um `SharedFlow<SharedUrlEvent>` para abrir Player/Lyrics (ainda activities) vindos de intents.

### T1.2 — MainActivity
Arquivo: `MainActivity.kt`
- Trocar `AppCompatActivity` por `ComponentActivity`; `setContent { TuneGrabTheme { TuneGrabNavHost() } }`.
- Manter `handleIntent`: `pendingSharedUrl`/`pendingAutoPlay` viram eventos no mesmo `SharedFlow` do NavHost.
- Remover `binding`/`BottomNav.setup` (XML de `activity_main.xml` fica órfão, mas inofensivo).

### T1.3 — HomeScreen
Arquivo: `ui/home/HomeScreen.kt`
- Reproduzir `fragment_home.xml`: `LedTextView` via `AndroidView`, card de atualização, campo de URL, botão de download/ouvir, seletor de formato/qualidade (reutilizar `DlpPickerSheet`/`FormatPickerSheet` via `AndroidView` temporário ou convertê-los a `ModalBottomSheet` nesta fase).
- `ButtonGroup` Expressive para "Baixar"/"Ouvir"; `FilledTonalButton` com `LoadingIndicator` durante extração.
- `LazyColumn` para resultados de formatos.

### T1.4 — Bottom bar Expressive
Arquivo: `components/TuneGrabBottomBar.kt`
- `NavigationBar` com 7 itens; item selecionado usa `NavigationBarItem` com `alwaysShowLabel = true` (substitui `ExpandingNavBar` — perda da animação de expansão aceita em troca do padrão Expressive; registrar no changelog).

### T1.5 — Teste de navegação
Arquivo: `app/src/test/java/com/tunegrab/app/navigation/DestinationTest.kt`
- Verifica rotas únicas e que DeepLink de `sharedUrl` mapeia para Player.

---

## Fase 2 — Busca e YouTube

### T2.1 — SearchScreen
Arquivo: `ui/search/SearchScreen.kt`
- `SearchViewModel` (StateFlow) via ` viewModel()`/`collectAsStateWithLifecycle`.
- `SearchBar` ou `TextField` Expressive, `FilterChip` para filtros, `LazyColumn` de resultados com `Card` + AsyncImage (usar Coil? decidir: **adicionar `io.coil-kt:coil-compose`** para capas — o app já tem Palette, mas sem loader de imagem; decidir na implementação).
- Reutilizar `SearchJsonParser`/`HybridSearchService` sem alteração.

### T2.2 — YoutubeScreen
Arquivo: `ui/youtube/YoutubeScreen.kt`
- `AndroidView(factory = { WebView(it) })` com o mesmo `WebViewClient` de `YoutubeFragment` (cookies, histórico, progresso).
- Botões Expressive de voltar/avançar/recarregar fora da WebView.

### T2.3 — Testes
- Manter testes JVM existentes de busca rodando; adicionar teste de mapeamento de estado quando necessário.

---

## Fase 3 — Downloads, Favoritos, Biblioteca

### T3.1 — DownloadsScreen
Arquivo: `ui/downloads/DownloadsScreen.kt`
- `DownloadBus.items` (`StateFlow`) via `collectAsStateWithLifecycle`.
- `LazyColumn` com `Card` por item, `CircularProgressIndicator` por download ativo, `DismissibleBox` para remover.
- Botão de limpar concluídos com `ButtonGroup`.

### T3.2 — FavoritesScreen
Arquivo: `ui/favorites/FavoritesScreen.kt`
- `FavoritesStore` (StateFlow/Flow) via collect; card com capa + título + botão de play que chama `openPlayFor` no NavHost.

### T3.3 — LibraryScreen
Arquivo: `ui/library/LibraryScreen.kt`
- `LibraryFiles`/`LibraryFolders` via collect; lazy columns com seleção múltipla (manter `sel_card` como cor de seleção).

### T3.4 — Teste
- Teste JVM para filtro/ordenação de itens se houver lógica pura extraída.

---

## Fase 4 — Configurações, Player, Letras

### T4.1 — SettingsScreen
Arquivo: `ui/settings/SettingsScreen.kt`
- `Column` com `verticalScroll`, seções com `SegmentedButtonRow`/`SingleChoiceSegmentedButtonRow`, `Switch`, `Slider`, `ListListItem`.
- Persistência atual (`SharedPreferences`) mantida.

### T4.2 — PlayerScreen
Arquivos: `ui/player/PlayerScreen.kt`, `PlayerActivity.kt`
- `PlayerActivity` **continua `AppCompatActivity`** (mantém `configChanges`/PIP intactos) mas troca `setContentView` por `setContent { TuneGrabTheme { PlayerScreen() } }`.
- Superfície de vídeo via `AndroidView` (`FitVideoView`), `VisualizerView` via `AndroidView`, controles Expressive (`IconButton`, `Slider`, `FloatingToolbar` onde couber).
- Manter `PlaybackService`, PIP e `PipActionReceiver` intactos.

### T4.3 — LyricsScreen
Arquivos: `ui/lyrics/LyricsScreen.kt`, `LyricsActivity.kt`
- `LyricsActivity` continua activity, troca `setContentView` por `setContent`.
- Trocar `TextView` por `Text` com `AnnotatedString`; auto-scroll via `rememberLazyListState` + `LaunchedEffect` na linha ativa.
- Manter `LyricsFetcher`/`LyricsRepository` e o scroll manual do usuário.

### T4.4 — Limpeza
- Remover referências a fragments/XML não usados; manter `viewBinding = true` apenas se algum `AndroidView` ainda depender de binding.

---

## Fase 5 — Verificação e release

### T5.1 — Push e CI
- `git push` para `origin/main`; aguardar `.github/workflows/build.yml` terminar.
- Verificar que `testDebugUnitTest` e `assembleRelease` passaram.

### T5.2 — Release
- Se CI verde: criar tag `v<nova-versão>` seguindo `RELEASE_NOTES.md` e o modelo das releases antigas (`softprops/action-gh-release`, nome `"<tag> — Stable"`).
- Release no repo `micsxnn/tunegrab-beta` (repo atual, `origin`); o pedido citou `/TuneGrab`, que é o nome do produto — usar o repo de origem quando não houver outro remote.

## Riscos conhecidos

- APIs Expressive em alpha podem mudar entre BOMs; fixar versão explícita no build.
- `WebView` e `FitVideoView` via `AndroidView` mantêm comportamento, mas não ganham visual Expressive — aceito.
- Perda da animação de expansão da `ExpandingNavBar` — aceito em troca do NavigationBar padrão.
- HomeFragment tem ~1173 linhas de lógica de download/extração; portar tudo para Compose é o maior risco do plano. Estratégia: extrair a lógica para um `HomeViewModel` (StateFlow + eventos) e manter a UI fina. Se a extração mostrar acoplamento forte com `Activity`/Context, usar `AndroidView` do fragment antigo como fallback temporário (registrado como dívida técnica).
- Sem build local, erros de compilação só aparecem na CI; correções iterativas via push.
