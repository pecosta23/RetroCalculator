# RetroCalcApp

Calculadora Android em Kotlin com Jetpack Compose, visual retrô-minimalista e arquitetura MVVM reativa com `StateFlow`.

## Estrutura

- `:app`: bootstrap do Android, `MainActivity` e inicialização do Hilt.
- `:core:ui`: tema, tokens de cor e componentes compartilhados como `AutoSizeText`.
- `:feature:calculator`: engine, `ViewModel`, UI Compose, previews e testes.
- `:data`: modelos de estado compartilhados entre UI e domínio.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0e3999fd-ac0d-4d07-9a3f-8c6faadbe294" width="22%" />
  <img src="https://github.com/user-attachments/assets/bde43a8e-9bfd-4c75-9597-1ac4d3f0899d" width="22%" />
  <img src="https://github.com/user-attachments/assets/4e514a8e-b686-41e3-8619-6b69d3587ed8" width="22%" />
</p>
