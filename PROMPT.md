# Prompt — "uma cartinha pra julinda" 💌

> Prompt de produção da cartinha digital. Escrito antes de codar; o site em `index.html` é a execução dele.

---

## 0. Contexto

Crie uma **cartinha digital de amor**, de página única, que um garoto vai mandar por link (hospedada na Vercel) para a namorada, **Julia** (apelido: **julinda**). Eles namoram desde **08/11/2026 às 21:16**. Não é uma data especial: é uma cartinha **"só por mandar"**, aleatória, do tipo "lembrei de você e quis te fazer sorrir". O tom é **adolescente, leve, fofo e engraçadinho**, nunca formal nem meloso demais.

Ela vai abrir **no celular**, provavelmente pelo WhatsApp ou Instagram (navegador embutido). Então tudo é **mobile-first** e tem que funcionar em uma tela de 360×640 ou mais, com uma mão, sem zoom.

## 1. Material disponível

| Arquivo | O que é | Como usar |
|---|---|---|
| `foto-cachorrinhos.webp` | Selfie dos dois com filtro de cachorrinho rosa (orelhas e focinho rosas, coraçõezinhos), parede de tijolinho laranja | Polaroid principal. **É a inspiração dos mascotes** (ver §4) |
| `foto-cachecol.webp` | Os dois com filtro de cachecol xadrez vermelho e óculos escuros estilosos | Polaroid "estilosos no frio". O xadrez vermelho combina com a paleta |
| `foto-balaclava.webp` | Os dois com filtro de balaclava preta, num parque com palmeiras | Polaroid "a dupla mais perigosa (de fofa)" |
| `beijinho.mp4` | Vídeo de 3s, sem som, 360×640: ele dá um beijinho no rosto dela, que está com filtro de balaclava | **Polaroid viva** em loop, mudo, autoplay e `playsinline` |
| `faded.mp3` | Alan Walker, "Faded" | Trilha de fundo. Começa **quando ela toca no envelope** (gesto do usuário = autoplay liberado). Fade-in suave e botão de mutar |

O que ele ama nela, para entrar na carta: **o cabelo, os olhos, o rostinho fofinho e ela ser engraçada**.

## 2. Direção de arte: "papelaria de quarto, tinta vermelha"

### Referências pesquisadas
- **Scrapbook / sticker UI**: linhas imperfeitas, ícones rabiscados, textura de papel, letra manuscrita, anotações brincalhonas ([daisyUI trends: scrapbook-sticker-ui](https://trends.daisyui.com/trend/scrapbook-sticker-ui/)).
- **Polaroids tortinhas presas com fita** (washi tape) e papel rasgado com `clip-path` ([Retro Scrapbook playground](https://drjulsgilliam.github.io/HTML-CSS-Visual-Playground/retro-scrapbook.html)).
- **Estética de scrapbook**: cada elemento parece um recorte de papel, acompanhado de desenhos e letras feitas à mão ([Designmodo: Scrapbook style](https://designmodo.com/scrapbook-website-design)).
- **Envelope interativo** que abre e solta a carta ([DEV: Envelope of love](https://dev.to/vaibhav_rathod_51969d61cb/envelope-of-love-1ch7), [Medium: interactive envelope](https://medium.com/web-for-you/how-to-make-a-interactive-envelope-9df970614eea)).
- **Pergunta final com o botão "não" que foge** e o "sim" que cresce, um clássico das cartinhas virais ([dev.to](https://dev.to/saurabhnemade/valentine-day-ask-your-girlfriend-out-in-a-geeky-way-m61), [github wannabemyvalentine](https://github.com/izabela-marcinkowska/wannabemyvalentine)). Aqui ele ganha uma **reviravolta própria** (ver §5.6).

### A sensação
Parece que ele **fez à mão no quarto**: um papel de caderno com caneta vermelha, polaroids coladas com fitinha, rabiscos de coração na margem, um selo de cera. Tudo **levemente torto**, como se uma pessoa tivesse feito. **Não** pode parecer um template de app nem "site gerado por IA".

### Paleta: vermelho romântico, quente e de papel
```
--papel:      #FFF6EC   (fundo, creme quente)
--papel-2:    #F6E6D6   (sombra/dobra do papel)
--cereja:     #C8102E   (vermelho principal, tinta da caneta, envelope)
--vinho:      #7A0A1E   (sombras do vermelho, texto de destaque)
--rosado:     #F4B6B9   (bochechas, orelhas dos mascotes, fita)
--blush:      #FBDADB   (fundos suaves)
--tinta:      #2B1416   (texto, quase preto e quente, nunca #000)
--fita:       rgba(200,16,46,.18) com listras (washi tape)
```
O vermelho é **tinta e recorte**, não gradiente neon. Use bastante creme e respiro, com o vermelho como protagonista.

### Tipografia (Google Fonts, só 2)
- **"Caveat"**: a letra manuscrita do namorado, usada na carta, nas legendas e nos rabiscos. Pesos 500 a 700.
- **"Fraunces"** (itálico, *soft*, `opsz` alto): títulos e números grandes do contador. É uma serifa arredondada e charmosa, que contrasta com a letra à mão.
- Fallback: `cursive` e `Georgia, serif`.

### Proibido (anti "AI slop")
- ❌ Gradiente roxo/azul, glassmorphism, blur de vidro, neon, "✨ sparkles" genéricos
- ❌ Fonte Inter/Roboto/Poppins, cards de cantos arredondados com sombra cinza padrão
- ❌ Emoji usado como ícone de interface. Use **SVG desenhado à mão** (traço irregular). Emoji só dentro do texto da carta, com moderação, como um adolescente escreveria
- ❌ Texto em gradiente, botões "pill" brilhantes, partículas aleatórias por toda a tela
- ❌ Frases de cartão de loja ("você é a luz da minha vida"). A carta tem que soar como ELE falando

### Texturas e detalhes
- Grão de papel com **SVG `feTurbulence`** inline, em opacidade baixa, no `body`
- Folha da carta: **papel de caderno** (pautas azul-clarinho bem suaves e **margem vermelha**), com borda inferior **rasgada** (`clip-path` em zigue-zague irregular)
- Polaroids: moldura branca-creme, base mais larga, rotação de −4° a +5°, **fita washi listrada** atravessando o topo, sombra quente e curta
- Rabiscos SVG (corações tortos, estrelinhas, setinhas, espiral) **se desenham sozinhos** quando entram na tela (`stroke-dasharray` + `stroke-dashoffset`)

## 3. Estrutura (rolagem vertical, 6 cenas)

### Cena 1: O envelope (tela cheia, 100dvh)
- Fundo creme com grão e uns 6 coraçõezinhos rabiscados, bem espalhados e discretos
- Título manuscrito: **"uma cartinha pra julinda"**, com um coração rabiscado se desenhando ao lado
- **Envelope vermelho cereja** (CSS puro): corpo, aba triangular de cima e abas laterais com tons diferentes de vermelho. No centro, um **selo de cera** vinho com um coração em relevo, irregular e com borda "derretida"
- Os **dois cachorrinhos-mascote** (ver §4) espiam por trás do envelope
- Dica: "*toca no selinho* ↓", em Caveat, pulsando bem devagar
- **Ao tocar**: o selo dá um "pop" (escala e rotação), a aba abre com `rotateX(180deg)` (perspective), a carta sobe de dentro do envelope, a música começa com fade-in de 0 a 0.6 em 2s, a tela rola suavemente até a carta e o envelope some

### Cena 2: A carta
- Folha de caderno com margem vermelha, levemente rotacionada (−1°), presa no topo por fita
- Cabeçalho manuscrito: "julinda," e no canto a data de hoje, escrita por extenso em minúsculas (ex.: "9 de dezembro")
- O texto aparece **linha por linha, como se fosse escrito na hora**: cada parágrafo é revelado com `clip-path: inset(0 100% 0 0)` → `inset(0 0 0 0)`, da esquerda pra direita, com atraso escalonado, disparado por IntersectionObserver
- Algumas palavras são **sublinhadas a caneta** (SVG ondulado que se desenha) e **um "erro riscado"** dá o toque humano (ex.: ~~linda~~ julinda)
- Doodles na margem: coração, estrelinha, setinha apontando "você ↓"
- Assinatura no final: "com amor, **seu namorado**" + rabisco de coração

**Texto da carta** (bem informal, jeito de mensagem: "vc", "mt", "kkkk", com os apelidos fofinho, fofis, gatinha, lindinha e cuti):

> oi ~~julia~~ julinda,
>
> então, não tem motivo nenhum pra essa carta. não é mêsversário nem nada, eu só tava aqui de boa e pensei em vc. tipo sempre kkkk
>
> aí resolvi te falar umas coisas. teu cabelo é lindo demais, sério, fico reparando toda hora. teus olhos então nem se fala, vc olha pra mim e eu fico meio bobo. e esse rostinho fofinho?? dá vontade de apertar o dia inteiro, sua fofis
>
> e vc é engraçada demais, gatinha. a gente ri de cada besteira nada a ver que nem faz sentido e eu amo mt isso
>
> enfim, era só isso msm. te amo mt, lindinha. vc é mt cuti 🥺
>
> bjss,
> murillo ♡

### Cena 3: Nosso álbum (polaroids)
- Título: "*nosso álbum oficial*" com uma setinha rabiscada
- Quatro polaroids empilhadas em zigue-zague (uma à esquerda, a próxima à direita, sobrepondo um pouco), cada uma com legenda manuscrita:
  1. foto-cachorrinhos → "*os cachorrinhos mais fofos do brasil*"
  2. beijinho.mp4 (vídeo em loop) → "*flagra do beijinho roubado*" + selo "AO VIVO" vermelho rabiscado
  3. foto-cachecol → "*estilosos até no frio*"
  4. foto-balaclava → "*a dupla mais perigosa (de fofa)*"
- Entram com animação **"colando no papel"**: vêm de escala 1.15 e rotação maior, assentam com um leve quique, ao entrar na tela
- **Ao tocar** numa polaroid: ela dá um "wiggle" e solta 3 coraçõezinhos que sobem
- Imagens com `loading="lazy"`, `aspect-ratio` fixo (sem pulo de layout), `object-fit: cover` e `alt` descritivo

### Cena 4: O contador
- Fundo vermelho cereja com textura, texto creme: um **"bilhete" vermelho** rasgado nas bordas de cima e de baixo
- "juntos há" (Caveat) / **número gigante de dias** (Fraunces itálico) / "dias" (Caveat)
- Embaixo, menor: "**X** horas, **Y** minutos e **Z** segundos..." atualizando a cada segundo, e depois "**...e contando** ♡" escrito à mão
- Cálculo ao vivo desde `2026-11-08T21:16:00-03:00` (horário de Brasília), **sempre correto** em qualquer dia em que ela abrir
- Um coração rabiscado batendo (`scale` 1 → 1.12, ritmo de batimento: duas batidas e uma pausa)

### Cena 5: A pergunta
- Fundo creme. Os dois mascotes sentados lado a lado, olhando pra ela
- Pergunta em Fraunces itálico: **"você vai ser minha babyzinha pra sempre?"**
- Dois botões que parecem **recortes de papel** (borda irregular, sombra dura deslocada, leve rotação):
  - **"sim ♡"**: vermelho cereja, texto creme
  - **"não"**: creme com borda tinta
- **A brincadeira do "não"**:
  1. Ao tocar (ou chegar perto, no desktop), o "não" **foge** para uma posição aleatória dentro da área da pergunta, sem sair da tela
  2. A cada fuga, o texto do "não" muda: "não" → "tem certeza?" → "pensa bem, julinda" → "erro 404: opção não encontrada" → "as corujinhas vão chorar 🥺" → "tá bom, vira sim então"
  3. A cada fuga, o "não" **encolhe** e o "sim" **cresce** um pouco
  4. Na última fuga, o "não" **vira um segundo "sim ♡"**
  5. Um dos mascotes faz carinha triste (as orelhas abaixam) a cada "não" e volta a ficar feliz no "sim"

### Cena 6: O "sim" (a recompensa)
Ao tocar em "sim":
1. **Chuva de coraçõezinhos** em SVG (variações de vermelho e rosado, tamanhos e rotações diferentes) caindo por ~4s. São 40 corações, sem lib externa
2. As **duas corujinhas se aproximam** e dão um **beijinho de bico**, e um coração "pop" aparece entre eles (é a homenagem ao vídeo do beijinho)
3. Aparece o **"certificado oficial de babyzinha"**: um papel creme com borda vermelha ondulada, título em Fraunces, e o texto:
   > certifico, para os devidos fins, que **julia (julinda)** é oficialmente minha **babyzinha pra sempre**.
   > emitido em: [data de hoje] · válido até: **nunca expira**
4. Um **carimbo vermelho** "APROVADO ♡" bate no certificado: entra em escala 3 e opacidade 0, bate em escala 1 com rotação de −12°, e a tela treme levemente (`translate` de 2px)
5. Vibração curta no celular (`navigator.vibrate([30,40,30])`, se disponível)
6. Linha final: "*agora é oficial. te amo, julinda* ♡"

## 4. Mascotes originais: "as corujinhas"

Duas **corujinhas MUITO fofas** em SVG inline, com traço manuscrito irregular (filtro `feTurbulence`):
- Corpo redondinho em forma de ovo, barriguinha creme com peninhas em "u", **olhões brilhantes** (dois reflexos), biquinho laranja, bochechas rosadas, tufinhos de orelha, asinhas e pezinhos
- **Ela (julinda)**: rosinha, com cabelão escuro comprido e lacinho vermelho
- **Ele (murillo)**: cor de café com leite e franjinha bagunçada
- Animações: quicar de leve, piscar, bater as asinhas e mexer os tufinhos. Quando ficam tristes, os tufos abaixam, as pupilas olham pra baixo e cai uma lagrimazinha
- Aparecem no envelope, na pergunta (soltando coraçõezinhos) e no final (beijinho de bico)

**Mais corações**: corações flutuando no fundo da página inteira, uma explosão de corações quando o selo abre, um coraçãozinho em cada toque na tela e os coraçõezinhos da intro balançando.

## 5. Requisitos técnicos

- **Um único `index.html`** com CSS e JS inline, sem framework, sem build, sem dependências. A pasta `assets/` tem as mídias
- Fotos otimizadas: largura máxima de 900px, WebP de qualidade ~78 e menos de 120KB cada
- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `100dvh` e `env(safe-area-inset-*)`
- Meta tags de **preview do link** (`og:title` "uma cartinha pra julinda 💌", `og:description` "abre com carinho", `og:image` = foto dos cachorrinhos), porque é o que aparece no WhatsApp
- `theme-color` vermelho cereja e favicon SVG de coração
- Áudio: `<audio loop preload="auto">` que só toca depois do toque no envelope. Botão flutuante redondo no canto superior direito (um disquinho de vinil com coração) para pausar/tocar, com `aria-label`
- Vídeo: `muted autoplay loop playsinline` (obrigatório para o autoplay no iOS)
- `prefers-reduced-motion`: desliga a chuva de corações, o tremor e os quiques (o conteúdo continua todo lá)
- Áreas de toque de no mínimo 44px, contraste AA e `alt` em todas as fotos
- Sem scroll horizontal em nenhum momento (`overflow-x: clip`)
- Leve: tirando a música, a página toda pesa menos de 1MB

## 6. Checklist de aceite
- [ ] Abre bonito num iPhone SE (375×667) e num Android de 360px
- [ ] Tocar no selo abre o envelope e a música começa
- [ ] O texto da carta "se escreve" ao rolar
- [ ] As 4 polaroids aparecem e o vídeo roda em loop sem som
- [ ] O contador mostra os dias corretos desde 08/11/2026 21:16 e os segundos andam
- [ ] O "não" foge, muda de texto, encolhe e vira "sim" no fim
- [ ] O "sim" mostra chuva de corações, o beijinho dos mascotes, o certificado e o carimbo
- [ ] Nada parece template: papel, tinta vermelha, rabiscos e coisas tortinhas

---

# Parte 2 — "nosso cantinho" 🏡♡

## 0. A ideia

Depois que a julinda aceita ser a **babyzinha pra sempre**, a cartinha deixa de ser só uma carta e vira **um lugarzinho de vocês dois**: o **"nosso cantinho"**. É uma página que ela pode abrir **a qualquer hora**, no ônibus, antes de dormir ou num dia ruim, pra rever as fotinhas, ver há quanto tempo vocês namoram, pegar um bilhetinho e mandar um beijinho.

Tem que parecer um **quartinho aconchegante de papel**, como um diário ou um scrapbook vivo. A sensação é de *"que fofo, ele fez isso pra mim"*, e não a de um app ou de um template.

## 1. Como se chega lá
- No final, embaixo do certificado carimbado, aparece um botão em formato de recorte de papel: **"entrar no nosso cantinho →"**, com uma corujinha pequena ao lado.
- Ao tocar, uma cortina de corações cobre a tela e o cantinho aparece no lugar da carta, já no topo da página.
- **Ela não precisa aceitar de novo**: o site lembra (via `localStorage`) que ela já aceitou. Da próxima vez que ela abrir o link, cai **direto no cantinho**. *(Se o murillo testar no celular dele, o celular dele também vai lembrar.)*
- No rodapé do cantinho fica o link **"reler a cartinha ↺"**, que volta ao envelope fechado pra ela reviver tudo desde o começo.

## 2. Direção de arte do cantinho
- **Mesma paleta** da carta (creme, cereja, vinho, rosado), com o mesmo grão de papel e a mesma letra à mão (Caveat) e serifa itálica (Fraunces).
- **Fundo de toalha de piquenique xadrez rosinha** (gingham) bem suave, ligando com a foto do cachecol xadrez. É feito com dois `repeating-linear-gradient` cruzados, sem imagem.
- Cada bloco é um **recorte de papel** levemente torto, com fita washi, sombra curta e quente e bordas irregulares.
- Muito movimento **sutil**: tudo balança, respira, pisca e flutua, mas nada pisca rápido nem cansa.
- Tudo é mobile-first, pensado pro polegar.

## 3. As cenas do cantinho

### 3.1 O céu e o galhinho (topo)
- Um **céu de papel recortado** que muda com o horário em que ela abre:
  - **dia (6h–18h)**: sol rabiscado com raios que giram devagar e nuvenzinhas de papel
  - **noite (18h–6h)**: lua crescente e estrelinhas que piscam em tempos diferentes
- Uma saudação manuscrita que muda com a hora: **"bom dia, julinda" / "boa tarde, julinda" / "boa noite, julinda"**, com um coraçãozinho rabiscado que se desenha sozinho.
- As **duas corujinhas sentadas juntinhas num galho** (SVG desenhado à mão, com folhinhas). Ela inclina a cabeça no ombro dele e as duas soltam coraçõezinhos que sobem.
- Embaixo vem o título **"nosso cantinho"** em Fraunces itálico.

### 3.2 O bilhete do tempo (contador)
- Um cartão em formato de **ingresso de cinema** (recortes semicirculares nas laterais, picote pontilhado) com:
  - **"juntos há 31 dias"**, com o número grande ao vivo, contando desde **08/11/2026 às 21:16**
  - linha pequena com horas, minutos e segundos
  - **"faltam N dias pro nosso mêsversário ♡"**: calcula o próximo dia 8 às 21:16. No próprio dia 8 aparece **"hoje é nosso mêsversário!!"** com corações piscando

### 3.3 O varal de fotinhas (carrossel)
O destaque do cantinho:
- Um **varal de barbante** atravessa a tela em curvinhas (cada foto "pesa" o barbante, formando ondinhas), com **pregadores de madeira** desenhados em CSS segurando cada polaroid.
- Tem **luzinhas de varal**: bolinhas quentes que piscam devagar ao longo do barbante.
- O carrossel é de **arrastar pro lado** (`scroll-snap`, nativo e suave no celular). A foto do meio fica reta, um pouco maior e iluminada; as dos lados ficam tortinhas, menores e balançando com o vento (cada uma num ritmo).
- **Ao tocar numa foto, a polaroid vira** (flip 3D) e mostra **o verso**: papel de caderno com um bilhetinho manuscrito sobre aquela foto, com data rabiscada e um coraçãozinho.
- Embaixo ficam **bolinhas em formato de coração** (a do meio cheia, as outras vazadas) e duas **setinhas rabiscadas** pra quem não arrasta.
- Fotos e versos:
  1. cachorrinhos → "o dia que a gente virou cachorrinho e vc ficou a coisa mais fofa do mundo (com focinho e tudo)"
  2. vídeo do beijinho (em loop) → "flagra oficial do beijinho roubado. roubaria de novo 1000x"
  3. cachecol → "estilosos até no frio, admite kkkk"
  4. balaclava → "a dupla mais perigosa do brasil (perigosa de fofa)"

### 3.4 O potinho de bilhetinhos
- Um **potinho de vidro** em SVG com tampinha de pano xadrez vermelho e lacinho, cheio de **papeizinhos dobrados coloridos**.
- Legenda: *"pega um bilhetinho quando sentir saudade"*.
- **Ao tocar**: o pote dá uma chacoalhada, um papelzinho voa pra fora e abre em um **cartãozinho** com uma mensagem sorteada, sem repetir a anterior. Exemplos:
  - "lembrete do dia: vc é linda demais"
  - "o murillo tá pensando em vc agora (fato comprovado)"
  - "vale um abraço bem apertado. não expira"
  - "vale um beijinho. pode cobrar"
  - "bebe água, lindinha 💧"
  - "vc é a pessoa mais engraçada que eu conheço kkkk"
  - "se o dia tiver ruim, lembra que alguém aqui acha vc incrível"
  - "teu sorriso é meu favorito, só isso"
  - "vc é mt cuti, nem adianta negar"
  - "julinda + murillo = ♡"
  - "vale um rolê com o murillo, é só chamar"
  - "obrigado por existir, fofis"

### 3.5 Mandar beijinho
- Um botão grande e redondo, de **recorte de papel com coração**: **"mandar beijinho pro murillo 😚"**.
- Ao tocar: as **corujinhas do galho dão um beijinho de bico**, explodem coraçõezinhos do botão e o contador sobe: **"beijinhos mandados: 12"**, salvo no aparelho dela.
- Legenda pequena: *"(ele sente daqui, juro)"*.

### 3.6 Rodapé
- "feito com muito amor pelo **murillo** ♡" e o link **"reler a cartinha ↺"**.
- O botão do disquinho de música continua no canto. No cantinho a música **não toca sozinha** quando ela volta (o navegador não deixa); ela toca no disquinho quando quiser.

## 4. Técnico
- Continua sendo **um único `index.html`**, sem libs. O cantinho é uma `<section id="cantinho">` escondida até ela aceitar ou voltar.
- O `localStorage` fica protegido com `try/catch` (navegador de rede social às vezes bloqueia). Se falhar, ela só não pula direto pro cantinho.
- O carrossel usa **scroll nativo** (`scroll-snap-type: x mandatory`) e um IntersectionObserver para marcar a foto do meio. Nada de lib de carrossel.
- `prefers-reduced-motion` continua desligando os balanços e flutuações.
- Áreas de toque de no mínimo 44px, `alt` nas fotos e `aria-label` nos botões de ícone.

## 5. Checklist de aceite da parte 2
- [ ] O contador conta desde 08/11/2026 21:16 (hoje, 09/12, dá 31 dias)
- [ ] Depois do "sim", o botão "entrar no nosso cantinho" leva pro cantinho
- [ ] Recarregando a página, ela cai direto no cantinho
- [ ] O varal arrasta, centraliza a foto e a foto vira ao tocar
- [ ] O potinho sorteia bilhetinhos sem repetir o anterior
- [ ] O beijinho anima as corujinhas e o contador fica salvo
- [ ] O céu muda entre dia e noite
- [ ] "reler a cartinha" volta pro envelope

---

# Parte 3: cantinho mais fofo e mais interativo 🦉🎀

## 0. Objetivo
O cantinho deixa de ser só pra **ver** e passa a ser pra **brincar**. Cada bloco tem que ter algo pra ela tocar, arrastar, raspar ou descobrir, e cada interação termina com uma recompensa fofa: coração, frase, animação ou vibração. Tudo continua no mesmo estilo de papel, tinta vermelha e corujinhas, sem cara de app e sem "AI slop".

## 1. Mais fotos: o álbum vira um varal de 11 fotinhas
Fotos novas, com legenda na frente e bilhetinho no verso (escrito à mão, informal):

| foto | legenda (frente) | verso |
|---|---|---|
| abraçadinhos (coraçõezinhos rosa) | abraçadinhos | minha foto favorita: vc encostadinha em mim |
| cachorrinhos | os cachorrinhos | o dia que a gente virou cachorrinho e vc ficou a coisa mais fofa do mundo |
| vídeo do beijinho | o beijinho roubado | flagra oficial do beijinho roubado. roubaria de novo 1000x |
| chupeta + óculos redondos | os bebezinhos | a babyzinha e o babyzinho de chupeta kkkk |
| peruca rosa + biquinho | biquinho de franjinha | esse biquinho aí é pra mim né |
| bochechas infladas | bochechudos | a gente de baiacu kkkk eu amo essa |
| toalha na cabeça + óculos | spa day | saindo do banho chiques demais |
| cachecol xadrez | estilosos no frio | estilosos até no frio, admite kkkk |
| banana + morango | banana e morango | eu banana, vc morango. combinação perfeita |
| balaclava | a dupla perigosa | a dupla mais perigosa do brasil (perigosa de fofa) |
| filtro vermelho com laser nos olhos | modo vilão | a dupla do mal (só que fofa) |

- Com 11 fotos, as bolinhas de coração viram um contadorzinho manuscrito **"3 de 11"** entre as setinhas.
- Abre na foto **abraçadinhos** (a mais fofa).

## 2. Corujinhas que respondem ao toque
- No galho do céu aparece a dica *"toca nas corujinhas ↓"*.
- **Tocou na corujinha dela**: ela dá um pulinho, fica com as bochechas mais vermelhas e aparece um balãozinho de fala de papel, como "hihi 🥰", "cadê o murillo?", "tô com soninho" ou "me dá um beijinho".
- **Tocou na corujinha dele**: pulinho e balão com "te amo julinda", "vc é linda", "quer namorar comigo? ah é, já namora kkkk" ou "babyzinha ♡".
- Cada toque solta um coraçãozinho. O balão some sozinho depois de ~2s.

## 3. Saudadômetro 📲
- Título: **"quanta saudade vc tá sentindo?"**
- Um **slider** grosso e fofo: trilho de papel e um bolinho de coração como botão de arrastar.
- Uma corujinha grande muda de humor conforme o valor: **de boa 😌 → com saudadinha 🥺 → com muita saudade 😢 → SAUDADE NÍVEL MÁXIMO 😭**, com a porcentagem escrita à mão.
- Botão **"avisar o murillo 📲"**: abre o WhatsApp com a mensagem pronta, *"murillo, minha saudade tá em 87% 🥺 vem cá"*, e ela só escolhe o contato dele (`wa.me/?text=`). É a única coisa do cantinho que chega de verdade até ele.

## 4. Jogo da memória das fotinhas 🧠
- Doze cartinhas (6 pares) com as fotos de vocês, viradas pra baixo. O verso de cada carta é um papel creme com coraçãozinho vermelho.
- Ela vira duas por vez. Se formar par, as duas ficam com borda de coração e dão um pulinho; se não, desviram depois de ~0,9s.
- Contador de **jogadas** e de **recorde** (guardado no aparelho).
- Ao achar todos os pares: chuva de corações e a mensagem **"achou todos!! vc ganhou um beijinho de verdade 😚"**, com o botão "jogar de novo" (embaralha outra vez).

## 5. Raspadinha da sorte 🎟️
- Um bilhetinho prateado em `<canvas>` com coraçõezinhos e o texto "raspa aqui ♡".
- Ela **raspa com o dedo**. Quando já raspou mais ou menos metade, o resto some sozinho e o prêmio aparece com coraçõezinhos:
  - "vale um abraço de urso 🐻"
  - "vale um sorvete pago pelo murillo 🍦"
  - "vale escolher o filme 🎬"
  - "vale 10 beijinhos 😚"
  - "vale um dia inteiro de carinho 🥰"
  - "vale um passeio com o murillo 🌳"
- Embaixo vem *"(apresentar ao murillo pra resgatar)"* e o botão "raspar outra".

## 6. Potinho de bilhetinhos (textos novos)
Os bilhetes passam a ser exatamente estes, no jeitinho dele:
- "te amo meu amorzinhooo"
- "to morrendo de saudades"
- "grrrrr 😡 😡"
- "fofis"
- "queria tar com a babyzinha agr..."
- "vc eh a menina mais linda do mundoo"
- "cadê minha julindaaa 🥺"
- "me da um beijinhooo 😚"

## 7. Ordem do cantinho
1. céu + corujinhas interativas
2. ingresso (contador + mêsversário)
3. varal de fotinhas (11)
4. saudadômetro
5. jogo da memória
6. raspadinha
7. potinho de bilhetinhos
8. mandar beijinho
9. rodapé

## 8. Técnico e checklist
- Continua sendo um `index.html` só, sem libs. O canvas da raspadinha usa `destination-out` e calcula quanto já foi raspado por amostragem de pixels.
- Tudo funciona com o dedo (pointer events) e cada botão tem área de no mínimo 44px.
- [ ] As 11 fotos aparecem no varal, com contador "N de 11"
- [ ] As corujinhas respondem ao toque com balãozinho
- [ ] O saudadômetro muda o humor e abre o WhatsApp com o texto certo
- [ ] O jogo da memória funciona até o fim e guarda o recorde
- [ ] A raspadinha revela o prêmio depois de raspar mais ou menos metade
- [ ] O potinho usa os 8 bilhetes novos
