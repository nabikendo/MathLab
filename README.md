# MathLab — Laboratório da Escola

Jogos e simulações de **Matemática, Química, Física e Biologia** para a escola:
mexer, ver acontecer e aprender. Feito para todos, com adaptação desde o
nascimento: alto contraste, letra grande (botão A+), alvos de toque grandes e
cor nunca sozinha (sempre com forma e texto).

## O que tem
- **Matemática — Frações:** monte a fração nos controles e veja a barra pintar.
- **Química — Monte a molécula:** junte átomos e descubra a fórmula (água, CO₂, CH₄).
- **Física — Pêndulo:** mude o fio e a gravidade (Lua, Terra, Júpiter) e veja o ritmo.
- **Biologia — Dentro da célula:** toque em cada parte e saiba o que ela faz.
- **Jogos de Turma — Passa ou Paga:** equipe contra equipe, com modo professor
  (matéria, ano e quantidade), tempo, placar e torta virtual no erro.
  Perguntas próprias, ligadas aos objetos de conhecimento da BNCC.

> Nomes: a mecânica é inspirada em jogos de perguntas conhecidos, mas o nome
> do jogo é próprio (**Passa ou Paga**) e nenhuma marca de terceiros é usada.

## Como abrir
- Web: abra `index.html` no navegador, ou sirva a pasta:
  `python3 -m http.server 8765` e acesse `http://localhost:8765`.
- Funciona offline depois de aberto; o progresso fica salvo no aparelho.
- Android: empacotado com Capacitor (`br.com.nabikendo.mathlab`), mesma interface.

## Android e publicação
- Build: Node.js 22, Java 21 e Android SDK — `npm install`, `npx cap add android`,
  `npx cap sync android`, `cd android && ./gradlew assembleDebug`.
- Publicar uma versão: altere `version.json`, `package.json` e `MATHLAB_VERSION`
  em `index.html` e `www/index.html`, com push na main. O workflow gera o pacote.
- APK de testes usa chave debug efêmera e não garante atualização por cima.
  Para produção atualizável, configure os secrets `ANDROID_KEYSTORE_BASE64`,
  `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` e `ANDROID_KEY_PASSWORD`
  (guarde o JKS fora do repositório) e preserve applicationId e chave.

## Limites honestos
Casca inicial: uma simulação por matéria e um banco de 24 perguntas.
Ainda não há currículo completo, contas, sincronização nem avaliação validada.

## Próximos passos
1. Mais simulações por matéria (gráfico arrastável, circuito, cadeia alimentar).
2. Banco de perguntas maior, por ano e habilidade.
3. Sons e vibração configuráveis; modo tela cheia para projetor.
4. APK release assinado e registro do pacote na Play.
