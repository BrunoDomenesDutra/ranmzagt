# 9. Modo Legenda — tradução automática contínua

Para cenas com diálogo contínuo (cutscenes, modo automático de visual novels, vídeos com
legenda), o Modo Legenda traduz **sozinho**, sem você precisar apertar nada a cada fala.

## Como configurar

1. Aperte **Selecionar área da legenda** (padrão `Numpad1`) e desenhe um retângulo sobre onde a
   legenda aparece no jogo. Essa área é separada da área da captura de tela.
2. Aperte **Ligar/desligar legenda** (padrão `Numpad0`) para ligar. Um alerta na tela confirma.

O programa sempre abre com a legenda desligada. As opções ficam em **Overlay › Legenda**, e os
padrões já funcionam bem para a maioria dos casos.

<p align="center"><img src="media/overlay-legenda-captura.png" alt="Aba Overlay › Legenda — Captura e alfabeto" width="820"></p>

A partir daí, o programa fica de olho naquela área várias vezes por segundo e traduz cada texto
novo assim que ele aparece e se repete numa segunda leitura. Isso evita traduzir uma fala ainda
sendo escrita na tela. Se a área ficar igual, o programa nem relê o texto.

Por padrão, a tradução aparece **acima** da área selecionada e some sozinha alguns segundos
depois de a legenda sumir do jogo. Dá para pôr a tradução abaixo da área ou em qualquer ponto da
tela (veja *Escolhendo onde a tradução aparece*, logo abaixo), ou em cima da legenda original
(veja *Colar no texto detectado*).

Na horizontal, a tradução fica no **meio do monitor**, esteja a área onde estiver. Para deixar a
tradução no centro da área, desligue **Centralizar a tradução no monitor**, no card *Posição da
tradução* de Overlay › Legenda. Com mais de uma fala na tela, ela fica sempre no meio do monitor.
Na posição **Livre**, a tradução fica centrada no ponto escolhido, e essa opção fica apagada.

<div style="position:relative;padding-top:56.25%;max-width:820px;margin:0 auto">
  <iframe src="https://player.vimeo.com/video/1217784520"
          style="position:absolute;top:0;left:0;width:100%;height:100%;border:0"
          allow="fullscreen; picture-in-picture" allowfullscreen
          title="Modo Legenda traduzindo sozinho"></iframe>
</div>

<p align="center"><i>Modo Legenda traduzindo sozinho, com a tradução acima da área selecionada.</i></p>

## Escolhendo onde a tradução aparece

Em **Overlay › Legenda**, no card *Posição da tradução*, a lista **Onde a tradução aparece** tem
três opções:

| Opção | Onde a tradução fica |
|---|---|
| **Acima da área** (padrão) | Logo acima da área selecionada |
| **Abaixo da área** | Logo abaixo da área selecionada |
| **Livre** | No ponto da tela que você escolher com o atalho **Mover a legenda** |

A lista fica apagada com *Colar no texto detectado* ligado, porque aí a tradução fica em cima da
fala original.

## Movendo a legenda com o mouse

O atalho **Mover a legenda** (padrão `Ctrl + Numpad1`) mostra onde a tradução vai aparecer e
deixa você arrastar ela com o mouse. É o jeito mais fácil de escolher a posição.

1. Marque a área da legenda (`Numpad1`), se ainda não marcou.
2. Com o jogo em primeiro plano, aperte `Ctrl + Numpad1`. Aparecem duas caixas:
   - a **Área da legenda**, com contorno verde;
   - uma caixa laranja pontilhada escrita **Tradução da legenda**, no lugar onde a tradução
     aparece hoje.
3. Arraste a caixa laranja para onde quiser. Dá para arrastar quantas vezes precisar.
4. Aperte `Ctrl + Numpad1` de novo para salvar. Um alerta confirma: *Posição da legenda salva*.

<p align="center"><img src="media/legenda-mover.png" alt="Mover a legenda: área da legenda e caixa da tradução" width="820"></p>

<p align="center"><i>Logo depois de apertar Ctrl + Numpad1: a área da legenda em verde e, acima
dela, a caixa que mostra onde a tradução aparece.</i></p>

O lugar onde você solta a caixa decide a posição salva:

| Onde a caixa fica | Posição salva |
|---|---|
| Fora da área da legenda | **Livre**, no ponto onde a caixa ficou |
| Em cima da área, na metade de cima | **Acima da área**: a caixa encaixa sozinha acima dela |
| Em cima da área, na metade de baixo | **Abaixo da área**: a caixa encaixa sozinha abaixo dela |

<p align="center"><img src="media/legenda-mover-livre.png" alt="Caixa da tradução arrastada para fora da área" width="820"></p>

<p align="center"><i>Caixa arrastada para longe da área: ao salvar, a posição vira Livre e a
tradução passa a aparecer ali.</i></p>

- **Tradução longa:** na posição Livre, com a caixa solta abaixo da área, uma tradução de várias
  linhas cresce para baixo. Nos outros lugares, ela cresce para cima. Assim a tradução não cobre
  a legenda original.
- **Sair sem salvar:** clique na caixa com o botão direito. Apertar o atalho sem ter arrastado a
  caixa também sai sem mudar nada.
- **Clicar na janela de configurações** sai do modo e salva a posição, como o atalho.
- **Cada monitor guarda a própria posição**, junto com as áreas. Ao trocar de monitor, a posição
  daquele monitor volta.
- Com *Colar no texto detectado* ligado, o atalho só mostra um alerta, porque a tradução já fica
  em cima da fala original.
- O atalho não tem botão na barra flutuante.

> A tradução pode sair da tela. Exemplo: **Abaixo da área** com a legenda do jogo no pé da tela.
> O programa não puxa a tradução de volta, porque ela cairia em cima da legenda original e seria
> lida de novo. Se isso acontecer, escolha outra posição.

## Ignorar texto fora do centro da área

A opção **Ignorar texto fora do centro da área**, no card **Captura**, vem ligada. Com ela, o
programa ignora o texto perto das bordas da área, como placas, letreiros e textos do jogo que
aparecem ao lado da legenda.

- Quanto mais justa a área estiver em volta da legenda, melhor funciona. Marque só a faixa onde
  a legenda aparece.
- Em jogos com diálogo alinhado à esquerda, como alguns RPGs e visual novels, deixe essa opção
  desligada.

## Esperar a fala terminar de aparecer

Alguns jogos escrevem a legenda letra por letra, como uma máquina de escrever. Sem ajuda, o
programa traduz pedaços da fala enquanto ela ainda está sendo escrita, e às vezes o final fica de
fora.

Ligue **Esperar a fala terminar de aparecer**, no card **Captura**, nesses jogos. O programa espera
a fala parar de crescer e traduz a fala inteira uma vez só.

- A tradução sai um pouco depois, em toda fala: cerca de 0,2 s a mais. Se a fala não termina em
  ponto, exclamação ou interrogação, a espera é de quase 1 s, porque ela pode continuar.
- Vem desligada. Deixe desligada nos jogos em que a legenda aparece inteira de uma vez.
- A opção fica salva no perfil, então dá para ligar só no perfil do jogo que precisa.

## Colar no texto detectado

Em **Overlay › Legenda**, o primeiro card (*Posição da tradução*) tem a opção **Colar no texto
detectado**. Ligada, a tradução deixa de aparecer acima da área e passa a ser desenhada **em
cima da fala original**, com as mesmas quebras de linha, cobrindo a legenda do jogo — como se o
jogo estivesse legendado no seu idioma.

- Nesse modo o programa mostra **uma fala por vez**, e *Falas na tela* fica em 1.
- A tradução **não é encolhida para caber**: fonte maior transborda a área, de propósito. É assim
  que dá para deixar a legenda maior que a do jogo.
- A área selecionada continua sendo o que o programa lê. Ela precisa caber a legenda inteira do
  jogo.

> Nesse modo a legenda fica **escondida das capturas de tela**. É isso que impede o OCR de reler
> a própria tradução no ciclo seguinte. Funciona só com programas rodando **NESTE PC** (OBS, Game
> Bar, NVIDIA ShadowPlay, etc). Gravando por placa de captura, a tradução aparece assim mesmo.

<div style="position:relative;padding-top:56.25%;max-width:820px;margin:0 auto">
  <iframe src="https://player.vimeo.com/video/1218094053"
          style="position:absolute;top:0;left:0;width:100%;height:100%;border:0"
          allow="fullscreen; picture-in-picture" allowfullscreen
          title="Tradução cobrindo a legenda original"></iframe>
</div>

<p align="center"><i>A tradução desenhada por cima da legenda original. O vídeo foi gravado com
celular porque, nesse modo, a legenda fica escondida das capturas de tela — uma gravação normal
não mostraria a função funcionando.</i></p>

## Mais de uma fala na tela

Com *Colar no texto detectado* desligado, **Falas na tela** (1 a 8, padrão 1) define quantas
falas ficam visíveis ao mesmo tempo. Com mais de uma, cada fala fica numa linha, começando com um
traço, no meio do monitor. Fala comprida demais para a largura diminui a fonte do bloco, em vez de
quebrar a linha.

## Deixando a IA "lembrar" das falas anteriores

Com uma IA (OpenAI, Anthropic, Gemini, Groq ou Compatível com OpenAI), **Tradução › I.A** tem o controle **Falas
anteriores** (5 a 10, padrão 5). A IA recebe as últimas falas já traduzidas como referência antes
de traduzir a próxima — isso ajuda a manter os mesmos nomes, termos e tom ao longo de uma
conversa. Cada fala a mais custa tokens em toda tradução.

> O **DeepL** recebe só o texto original dessas falas, como contexto, e não cobra por ele. Os
> outros tradutores dedicados (Google Translate, Google Cloud e Azure) traduzem cada fala sozinha.

## Aparência separada

Overlay › Legenda tem suas próprias opções de fonte, cor, fundo e contorno — independentes da
captura de tela — então você pode deixar a legenda contínua menor e mais discreta e a tradução da
captura de tela maior, por exemplo.

O card **Fundo e Contorno** da legenda também tem o **Efeito de vidro**: a imagem do jogo atrás
da legenda fica borrada, no lugar da caixa escura. Sobre vídeo no navegador e em muitos jogos, o
borrado mostra a cena de um instante antes e se atualiza de tempos em tempos. A
*Opacidade* controla o quanto ela escurece. O vidro precisa que as linhas formem um bloco só;
falas com fundos separados ficam com a caixa escura.

Com *Colar no texto detectado* ligado, a legenda não aparece nas gravações. Para mostrar ela no
OBS, use o endereço **Legenda — OBS** da aba Web (veja a seção 10).

## Desligando

Aperte **`Numpad0`** novamente, ou o botão de ligar/desligar a legenda na barra flutuante. A
legenda na tela é limpa imediatamente.

O modo também **se desliga sozinho** depois de um tempo sem texto na área, para não ficar rodando
à toa quando você sai da cutscene e esquece de desligar. O tempo é escolhido em
*Overlay › Legenda → Desligar a legenda sem texto na área*: Nunca, 1, 2, 5 ou 10 minutos (padrão
1 minuto). Legenda parada na tela conta como texto. Repare que isso **desliga o modo**, não só
esconde a legenda — para religar, aperte `Numpad0`.

---
