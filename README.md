# 50 frases, cinco línguas

Aplicativo web para aprender 200 frases, em 10 níveis, ao mesmo tempo em **inglês, espanhol, italiano, francês e alemão**, tendo o português do Brasil como base. O latim e o grego antigo aparecem como curiosidades. Feito para José Cardoso.

## O que tem
- **Aprender:** cada frase em português com as cinco traduções, áudio (normal e lento), pronúncia adaptada ao português, explicação de cada trecho ao passar o mouse, formas alternativas e quadros como *O que esta frase ensina*, *Comparando as cinco* e *Curiosidades das palavras*. Cada frase traz também uma história (com foto ou desenho) sobre o latim ou o grego.
- **Treinar:** revisão espaçada, montar, ditado, qual língua, lacuna, transforme, fala e sessão do dia.
- **Gramática:** tópicos ligados às frases que os mostram.
- **Biblioteca:** dicionário e conjugações das palavras já conhecidas.
- **Progresso:** sequência de dias, XP, medalhas e "Minhas frases".
- **Temporizador:** relógio ao lado do botão "?", com barra de progresso colorida.

## Como usar
Abra o `index.html` no Chrome ou no Edge. Não precisa instalar nada. A voz usa as vozes do computador e, quando falta a voz de uma língua, busca uma voz online (precisa de internet); o microfone usa o reconhecimento de voz do Chrome ou do Edge (o Brave não oferece esse recurso). O progresso fica salvo no próprio navegador. As fotos das histórias vêm do Wikimedia Commons, então precisam de internet.

## Arquivos
- `index.html`: o aplicativo completo.
- `data/`: as frases e os textos de cada nível (`t` = frases, `n`/`u` = notas, `x` = explicações longas, `w` = dicionário, pronúncia e histórias), mais `ptdef.js`, `extra.js` e `hph2.js` (fotos).
