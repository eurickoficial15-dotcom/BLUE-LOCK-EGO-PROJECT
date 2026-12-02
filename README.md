# BLUE LOCK: EGO PROJECT — ALPHA 0.1

Protótipo inicial Android/WebView. Esta versão inclui:
- Menu principal e apresentação narrativa original.
- Elenco inicial inspirado no universo de Blue Lock (representações textuais, sem artes oficiais).
- Partida 2D tática funcional com decisões, probabilidades, energia, foco e resultado.
- Treino de atributos, progressão local e salvamento no dispositivo.
- Efeitos sonoros sintetizados via Web Audio (sem arquivos de música protegidos).
- Configurações simples de áudio e vibração visual.
- Compilação APK via GitHub Actions.

## Gerar APK pelo celular
1. Crie um repositório no GitHub.
2. Envie o conteúdo desta pasta para a raiz do repositório, incluindo `.github/workflows/android.yml`.
3. Abra Actions e aguarde `Build EGO PROJECT APK`.
4. Baixe o artifact `EGO-PROJECT-ALPHA-APK`.
5. Extraia o ZIP do artifact e instale `app-debug.apk`.

## Testar sem APK
Abra `app/src/main/assets/index.html` em um navegador moderno. O modo de áudio precisa de um toque inicial para ativar o áudio do navegador.

## Limitações desta Alpha
- A partida 2D é jogável; o modo 3D ainda não está implementado.
- Personagens são representados por fichas textuais provisórias, sem modelos ou artes oficiais.
- Trilha musical longa, cutscenes animadas, multiplayer e elenco completo ainda não estão incluídos.
- O APK é de depuração, não uma publicação de loja.

Projeto de fã/protótipo não oficial. Blue Lock e seus personagens pertencem aos respectivos titulares. Para distribuição comercial, obtenha as licenças necessárias.
