# RetroCalcApp

Calculadora Android em Kotlin com Jetpack Compose, visual retrô-minimalista e arquitetura MVVM reativa com `StateFlow`.

## Estrutura

- `:app`: bootstrap do Android, `MainActivity` e inicialização do Hilt.
- `:core:ui`: tema, tokens de cor e componentes compartilhados como `AutoSizeText`.
- `:feature:calculator`: engine, `ViewModel`, UI Compose, previews e testes.
- `:data`: modelos de estado compartilhados entre UI e domínio.

