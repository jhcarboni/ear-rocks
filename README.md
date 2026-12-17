# earRocks 🎸

Treine seu ouvido, nota por nota.

App web de treino auditivo (ear training) pensado para celular: ouça a nota ou o intervalo e responda tocando no nome certo. Cada nota mostra a cifra em destaque (C, D, E, F, G, A, B) com o nome abaixo. Dá para trocar o instrumento: piano, violão e flauta, todos sintetizados com a Web Audio API. Progresso salvo no aparelho, níveis que desbloqueiam conforme você acerta. É um PWA instalável: no celular, abra o link e toque em "Instalar app" para usar como aplicativo, inclusive offline.

## Níveis

0. **Treinador livre** — sem quiz: toque numa nota e ouça, com escolha de oitava
1. **Notas naturais** — uma oitava, com Dó de referência antes
2. **Sem referência** — notas naturais, oitava variando
3. **Com sustenidos** — as 12 notas, oitava variando
4. **Intervalos simples** — 2ª, 3ª, 5ª e 8ª subindo
5. **Intervalos completos** — todos, subindo e descendo

Acertou, avança sozinho; errou, tenta de novo até acertar. Acerte 10 de primeira em um nível para desbloquear o próximo.

## Como rodar

É um arquivo único: abra o `index.html` em qualquer navegador, ou acesse pela página publicada no GitHub Pages. O som é gerado com a Web Audio API, sem arquivos de áudio.

## Roteiro

- [x] Treino local com progresso no aparelho
- [ ] Conta opcional com OTP por e-mail e progresso sincronizado em banco de dados
