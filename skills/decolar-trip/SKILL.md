---
name: decolar-trip
description: 'Use when the user wants to search Decolar (decolar.com) for a trip - cheapest flight (fixed dates or flexible period/"sem data"/"qualquer semana de dezembro"), cheapest well-rated hotels, flight+hotel package vs buying separately, car rental, tours - and wants real prices with working Decolar links. Triggers: "busca na decolar", "viagem para X", "voo mais barato", "pacote mais barato", "hotel + voo", "aluguel de carro em X", "/decolar-trip".'
---

# Decolar Trip

Busca REAL no site da Decolar pelo navegador e entrega a viagem montada. Preco, hotel e link so saem da pagina carregada: inventar quebra a confianca do usuario, que vai clicar e comprar.

## Modo de trabalho

- **Silencio durante a busca**: depois da entrevista, nao escreva nada no chat ate o relatorio final (nem resultados parciais, nem "agora vou..."). So ferramentas. Excecao: captcha/bloqueio que exija o usuario.
- **Idioma do usuario**: o relatorio sai no idioma em que o usuario escreveu (pt, es, en...), incluindo cabecalhos das tabelas.
- **Velocidade**: agrupe acoes em `browser_batch` (4-6 paginas por chamada), use o leitor com polling, nao tire screenshot quando `innerText` basta. Nada de API interna nem ferramentas que replayam APIs privadas (ex. api-anything): a busca de voo da Decolar exige token anti-bot `h`, e reusa-lo e contornar protecao.

## 0. Memoria de navegacao

Leia `aprendizados.md` (mesma pasta) antes de abrir o navegador: tem modais, erros e URLs ja vistos.
Ao terminar, acrescente nele toda novidade (modal novo, erro, mudanca de URL/layout, truque que funcionou) e corrija entradas que ficaram falsas. A skill melhora a cada uso so se isso for feito.

## 1. Entrevista (antes de qualquer busca)

Pergunte tudo de uma vez (AskUserQuestion ou lista curta), pulando o que o usuario ja disse:
- Origem e destino (ou "me sugira destinos baratos")
- Datas: **fixas**, **mes(es)**, **periodo** ou **sem data** (a skill acha o mes mais barato) + quantas noites
- Viajantes: adultos, criancas + idades
- O que buscar: voo / hotel / pacote / carro / passeios (padrao: voo+hotel+pacote; carro so se pedir ou destino pedir)
- Orcamento total, nota minima de hotel (padrao 8), preferencias (praia, centro, cafe, voo direto, bagagem)
- Tem pontos **Passaporte Decolar**? Quantos? (para calcular quanto da para abater)

So comece a buscar depois das respostas.

## 2. Navegador

Preferir Claude in Chrome (carregue numa unica ToolSearch: tabs_context_mcp, tabs_create_mcp, navigate, get_page_text, javascript_tool, find, computer). Se nao conectar, use o browser embutido (`mcp__Claude_Browser__*`) e avise em 1 linha.
- Janela estreita vira layout mobile (formularios quebram): no browser embutido rode `resize_window` 1280x900 antes de usar formularios.
- Popup "Voce esta navegando no Decolar Brasil" -> clique "Continuar no Decolar Brasil".
- Resultados carregam por XHR: espere 8-10 s. Se vier "nao encontramos resultados", recarregue a MESMA URL uma vez (acontece com frequencia; na 2a tentativa costuma vir).
- Leia com `javascript_tool`: `document.body.innerText` (mais confiavel que get_page_text nessas paginas).

## 3. IDs de cidade (verificado)

Endpoint de autocomplete (rode via javascript_tool numa aba em decolar.com):
```js
await (await fetch('/suggestions?locale=pt-BR&profile=sbox-cp-vh&hint=recife&fields=city')).json()
```
Retorna `CIT_6322` (id hotel) e `code: "REC"` (IATA voo). Use para qualquer destino.

## 4. URLs (verificadas em 2026-11)

| Produto | URL / fluxo |
|---|---|
| Voo ida+volta | `https://www.decolar.com/shop/flights/results/roundtrip/{orig}/{dest}/{IDA}/{VOLTA}/{ADULTOS}/{CRIANCAS}/{BEBES}` (IATA em minusculo, ex. `sao/rec`) |
| Voo so ida | `.../shop/flights/results/oneway/{orig}/{dest}/{IDA}/{ADULTOS}/{CRIANCAS}/{BEBES}` |
| Hotel (lista) | `https://www.decolar.com/accommodations/results/{CIT_ID}/{IDA}/{VOLTA}/{ADULTOS}` |
| Hotel (link do item) | `https://www.decolar.com/accommodations/detail/{HOTEL_ID}/{IDA}/{VOLTA}/{ADULTOS}` - pegue HOTEL_ID clicando em "Ver detalhe" (abre na mesma aba; volte com navigate back) |
| Pacote voo+hotel | Formulario em `https://www.decolar.com/pacotes/` (resultado = `/trip/accommodations/results/PV<token>?...`, sessao). O primeiro card ja vem com hotel+voo montados e "Total 2 pessoas" |
| Carro | `https://www.decolar.com/cars/shop/airport/{IATA}/{IDA}T{HH:MM}/airport/{IATA}/{VOLTA}T{HH:MM}` (verificado). Horas em passos de 30 min; retirada = chegada do voo +1h, devolucao = partida -2h |
| Passeios | Formulario em `https://www.decolar.com/atividades/` (nao verificado) |

Nao acrescente `/NA/NA/...` na URL de voo: da 404.

### Precos: leia certo
- Voo: o site pode abrir no modo "Ver primeiro a ida e depois a volta" (URL vira `multioneway`); ai o preco e **so da ida** ("Final ida"). Desligue o toggle (canto direito acima da lista) ou use a URL em minusculo: o modo combinado mostra **"Preco final R$ X"** = ida+volta, todos os adultos, com taxas e cupom. Compare datas sempre no modo combinado: a ordem das datas muda.
- Hotel: "7 noites, 2 pessoas R$ X" ja e o total com impostos. "No Pix" = preco com desconto Pix.
- Pacote: "Total 2 pessoas R$ X" vem **sem impostos e taxas**; some ~R$ 230/pessoa de taxa do voo (ou abra "Ver detalhe" para o valor final) antes de comparar.
- Carro: "Preco final por N dias R$ X"; "ilimitada" = km livre.

## 5. Datas: sempre caçar a mais barata

Escolha o modo pelo que o usuario disse (sem duracao informada, pergunte; padrao 7 noites):

| Usuario disse | O que fazer |
|---|---|
| **Nada de data/mes** | Varra os proximos 12 meses: 2 amostras por mes (ida ~dia 5 e ~dia 20, fora de feriados) -> ranking de meses. Pegue os 2-3 meses mais baratos e faca o modo "mes" neles. Avise meses de alta (dez/jan/jul, Carnaval, feriados). |
| **Mes(es)** ("dezembro", "marco ou abril") | Em cada mes citado: ida a cada 3-4 dias (ex. 01, 04, 08, 11, 15, 18, 22, 25) + refinar +-1/+-2 dias em volta da melhor. Ranking por mes e geral. |
| **Datas fixas** | Busque as datas exatas (resultado principal) E alternativas: ida/volta +-1, +-2, +-3 dias mantendo a duracao, e duracao +-1 noite. Mostre "Suas datas: R$ X" vs "Alternativa mais barata: R$ Y (economia R$ Z, %)" - nunca troque as datas sem o usuario aceitar. |
| **Periodo** ("qualquer semana de marco", "fim de semana") | Gere as combinacoes que cabem no periodo (fim de semana = sex-dom / qui-dom) e varra todas. |

Atalhos da Decolar para conferir (use quando funcionarem, registre em aprendizados.md):
- Formulario de `https://www.decolar.com/passagens-aereas/` com toggle **"Buscar pela data mais barata"** (mostra calendario/matriz de precos por dia).
- Resultados de voo podem ter barra/matriz "datas vizinhas" com precos +-3 dias: leia-a antes de abrir URL por URL.
- Calendario de pacotes/hoteis tem aba **"Selecao por mes"**.

Procedimento por combinacao:
1. Monte a lista de combinacoes (orcamento: ate ~25 buscas; ~20 s cada; avise o usuario do tempo se passar de 10).
2. Para cada, `navigate` para a URL de voo (modo combinado, ver "Precos") e, logo em seguida, rode este leitor (espera o preco aparecer; nao use wait fixo - carga varia de 3 a 20 s):
   ```js
   let m;for(let i=0;i<25&&!(m=document.body.innerText.match(/Mais baratos\s*R\$ ?[\d.]+/));i++)await new Promise(r=>setTimeout(r,1000)); m?m[0]:'NONE'
   ```
   Agrupe 4-6 datas por `browser_batch` (navigate + leitor). "NONE" = recarregue 1x. Preco igual em varias datas e normal (tarifa promocional piso), nao e cache - confira a data no topo se desconfiar.
   Nao chame a API interna (`/shop/flights-busquets/api/...`): exige token anti-bot `h`; reusar e contornar protecao. So paginas normais.
3. Refine em volta da data vencedora (+-1 e +-2 dias).
4. Alternativa/confirmacao: no formulario de `https://www.decolar.com/passagens-aereas/`, ligue o toggle **"Buscar pela data mais barata"**; no calendario de pacotes/hoteis existe a aba **"Selecao por mes"** (busca pelo mes inteiro).
5. Busque hotel/pacote/carro so nas datas vencedoras (e na 2a melhor se a diferenca de voo for < 10%).
Mostre: ranking de meses (se varreu meses) + tabela de todas as datas testadas (ida, volta, noites, preco total, por pessoa, cia mais barata), destacando a vencedora e as suas datas originais.

## 6. O que coletar

Colete TODOS os atributos que o card/detalhe mostrar (o usuario quer comparar tudo). Campo que a pagina nao mostra = "—" (nunca chute). Se o card nao tem o dado e ele importa (cancelamento, bagagem, parcelas), abra o "Ver detalhe".

Textos da pagina -> campo:
- "Cancelamento gratis" / "Cancelamento gratis ate 24 horas antes" / "Reserva flexivel" -> Cancelamento
- "Reserve sem pagar nada agora" / "pague no destino" -> Pagamento depois
- "Pague em ate 10x sem juros" / "Em ate 3x sem juros" -> Parcelas
- "No Pix" (preco menor) -> Preco Pix; preco riscado "R$ 2.920" + "- 25 %" -> Preco cheio / desconto
- "Cupom VOUDECOLAR61BF -R$109", "Com cupom X" -> Cupom aplicado
- "ou 77.241 pontos" -> Preco em pontos; "Voce acumularia 119 pontos" -> Pontos ganhos
- "Buffet de cafe da manha" / "Cafe da manha continental" / nada -> Cafe
- "Restam apenas 2", "Oferta Black Friday", "Escolhido por casais", "Desconto ao fazer login" -> Alertas
- Icones de bagagem no voo: item pessoal / mao / despachada (leia no detalhe "Bagagem")

**Ficha completa de cada vencedor** (voo, hospedagem, pacote, carro de CADA categoria): abra o "Ver detalhe"/"Ver opcoes" e copie tudo:
- Voo: cia e n do voo, aeronave se houver, aeroportos, horarios de partida/chegada (com +1), duracao, escalas (cidade e tempo de conexao), tarifa/classe (ex. Light, Plus, Top), bagagem incluida por trecho (item pessoal, mao 10 kg, despachada 23 kg - quantidade), custo para adicionar bagagem / mudar de tarifa, marcacao de assento, alteracao e reembolso (multa), preco por adulto, impostos, cupom, preco final, parcelas.
- Hospedagem: tipo, estrelas, nota e n avaliacoes, endereco/bairro/distancia, tipo de quarto e camas, capacidade, regime (cafe/meia/all inclusive), politica de cancelamento (ate quando, gratis ou multa), pagar agora/no destino, check-in/out, comodidades principais (wi-fi, piscina, estacionamento, ar, cozinha), taxas extras no local, preco cheio, desconto, Pix, por noite, total, parcelas, pontos.
- Pacote: tudo do voo + tudo da hospedagem + o que mais esta incluso (transfer, passeio, seguro) e impostos.
- Carro: tudo da secao Carros + seguro/franquia (valor), deposito/caucao, condutor adicional, combustivel.

**Hospedagem - tarifas do quarto**: o card pode dizer "cancelamento gratis" e a tarifa mais barata ser nao reembolsavel. No detalhe, reporte as duas: menor preco (com politica) e menor preco com cancelamento gratis (com data limite).

**Cupons**: alem dos banners, abra `https://www.decolar.com/black-friday` (ou a campanha vigente linkada na home) e `https://www.decolar.com/beneficios`, role ate o fim e extraia "Seu cupom CODIGO | X% extra | Limite R$ Y" junto com produto/destino do card. Filtre os que servem ao destino/cia/locadora da viagem. Anote todo codigo que aparecer (banners "Usando o cupom: AZULBF", "Com cupom VOUDECOLAR61BF", "Cupom VOUDECOLARNAC62 -R$405", carrosseis "Ver cupons", "MOVIDA250", "SEGURO200"). Para cada: abra o banner/"Ver cupons" (ou a pagina de cupons da Decolar se houver link) e registre codigo, desconto, produto, condicoes (valor minimo, cia, datas, pagamento) e validade. Diga se ja esta aplicado no preco mostrado ou se o usuario precisa digitar. Nao invente cupom nem prometa que funciona.

**Pontos Passaporte**: valor do ponto = preco em R$ / pontos do mesmo item (ex. R$ 2.188 / 77.241 = ~R$ 0,028/ponto). Com o saldo do usuario: desconto possivel = min(saldo, pontos do item) x valor do ponto; mostre "paga X pontos + R$ Y" quando o saldo nao cobre tudo (Decolar permite combinar; confirme no detalhe). Sem saldo informado, mostre so a coluna "ou N pontos".

- **Voos**: 3 mais baratos + melhor custo-beneficio (direto/horario bom). Cia, horarios, escalas, duracao, bagagem, preco total.
- **Hoteis - vencedores por categoria** (cada linha = o MAIS BARATO daquela categoria; um hotel pode vencer mais de uma, marque todas):
  1. Mais barato de todos (sem filtro nenhum)
  2. Mais barato com nota >= 9 (excelente)
  3. Mais barato com nota 8-8.9 (muito bom)
  4. Mais barato com nota 7-7.9 (media/confortavel)
  5. Mais barato com cafe da manha
  6. Mais barato com cancelamento gratis
  7. Mais barato perto da praia / centro (o que o usuario preferir; use "A X km do centro", "Perto da praia")
  8. Mais barato por estrelas (3, 4, 5 estrelas) se a pagina mostrar
  9. Mais barato de CADA tipo de hospedagem que existir no destino: hotel, pousada, resort, hostel, apartamento, casa/aluguel por temporada, flat/apart-hotel, chale, bed & breakfast, all inclusive. Fonte: abas "Todos / Hoteis / Alugueis" no topo da lista e o filtro lateral "Tipo de hospedagem" (abra-o e liste as opcoes que o site oferecer; elas variam por destino). Para cada tipo, leia o 1o resultado ordenado por menor preco. Para alugueis, anote tambem quartos, camas, cozinha e se e a unidade inteira.
  10. Melhor custo-beneficio = maior nota / (preco/1000), com nota >= 8 e >= 100 avaliacoes
  Como achar: ordene "Preco: menor a maior" (menu ORDENAR POR) e role/leia ate ~60 hoteis com `document.body.innerText`; extraia nome, nota, n avaliacoes, local, cafe, cancelamento, preco e escolha os vencedores no codigo, nao a olho. Se nao tiver ordenacao na lista simples, use os filtros laterais (Pontuacao, Refeicoes, Estrelas, Tipo de hospedagem) e leia o 1o resultado de cada.
  Tambem: nomes, nota e preco de todos os lidos entram num "ranking completo" opcional (top 15 por preco).
- **Hoteis (atributos)**: Nome, nota (n avaliacoes), bairro/distancia, cafe, cancelamento gratis, total da estadia. Cards nao sao `<a>`: clique no card e copie a URL da aba/nova aba para o link do hotel.
- **Pacotes**: 3 mais baratos (hotel, nota, voo, total). Link = URL da pagina de resultado (pode expirar; tambem entregue o link do formulario).
- **Carros - vencedores por categoria** (ordene "Menor preco"; leia todos os cards):
  1. Mais barato de todos
  2. Mais barato de cada categoria que a pagina lista (Pequenos, Medios, Grandes, SUVs e Caminhonetes, Vans/Minivans, Luxo) - o topo da pagina ja mostra "A partir de R$" por categoria
  3. Mais barato automatico
  4. Mais barato retirando NO aeroporto (sem "Transporte ate a loja")
  5. Mais barato com cancelamento gratis e km ilimitado
  6. Melhor custo-beneficio = carro que cabe o grupo + malas (pessoas/malas do usuario) com menor preco por dia; desempate: nota da locadora, automatico, ar, retirada no aeroporto. Diga em 1 linha por que ganhou (ex.: "Polo: +1 mala grande por R$ 1/dia a mais que o Mobi")
  Atributos por carro: modelo, categoria, locadora, nota, pessoas, malas grandes/pequenas, cambio, ar, km, retirada, seguro/franquia, cancelamento, por dia, total, parcelas, pontos ganhos.

## 7. Comparacao

BRL, total para todos os viajantes:
- Separado = voo + hotel (+ carro)
- Pacote = pacote com hotel equivalente (mesma nota/regiao)
Diga o vencedor, economia em R$ e %, e o porque.

## 8. Saida

1. **Resumo**: melhor combinacao, total, por pessoa, economia vs alternativa.
2. Tabela de datas testadas (se flexivel).
3. Uma tabela por produto, com estas colunas (nessa ordem; "—" quando a pagina nao mostra):
   - **Voos**: Cia | Ida (aeroporto, hora, escalas, duracao) | Volta (idem) | Bagagem (pessoal/mao/despachada) | Preco cheio | Cupom | Preco final (todos) | Por pessoa | Parcelas s/ juros | Em pontos / desconto com seus pontos | Pontos ganhos | Cancelamento/alteracao | Alertas | Link
   - **Hospedagens**: Categoria (ex. "Mais barato", "Mais barato nota 9+", "Mais barato apartamento", "Custo-beneficio") | Tipo (hotel/pousada/apto/casa...) | Nome | Nota (n avaliacoes) | Bairro / distancia | Cafe | Cancelamento gratis | Pagar depois | Preco cheio | Desconto % | Preco final estadia | Pix | Por noite | Parcelas s/ juros | Em pontos / desconto com seus pontos | Alertas | Link
   - **Pacotes**: Hotel | Nota | Cafe | Voo (cia, horarios, direto?) | Por pessoa | Total | Impostos inclusos? | Economia vs separado (site) | Reserva flexivel | Parcelas s/ juros | Pontos | Link
   - **Carros**: Vencedor em (ex. "Mais barato", "Mais barato SUV", "Custo-beneficio") | Modelo / categoria | Locadora | Nota | Pessoas / malas | Cambio | Ar | Km | Retirada (no aeroporto ou transporte ate a loja) | Seguro / franquia | Cancelamento | Por dia | Total | Parcelas s/ juros | Pontos ganhos | Link
   Tabela larga demais pro terminal? Divida em 2 (essencial + detalhes) mantendo a mesma ordem de linhas, ou gere o Artifact.
4. Abaixo de cada tabela, a **ficha completa** de cada vencedor (lista compacta com todos os campos da secao 6).
5. **Cupons encontrados**: tabela Codigo | Desconto | Vale para | Condicoes | Validade | Ja aplicado? | Onde apareceu.
6. Dicas (bagagem, cancelamento, melhor forma de pagar: Pix vs parcelas vs pontos).
5. Data/hora da consulta + "precos mudam; confirme no link antes de comprar".
Ofereca gerar uma pagina (Artifact) com os cards.

## Limites

- Nunca login, reserva, pagamento ou dados pessoais.
- Captcha/bloqueio: pare e peca ao usuario resolver na aba.
- Feche as abas que abriu ao terminar.

## Erros comuns

| Sintoma | Causa | Correcao |
|---|---|---|
| 404 no voo | `/NA/NA` na URL ou codigo errado | Use formato da tabela; pegue IATA no /suggestions |
| "nao encontramos resultados" | XHR lento/primeira carga | Recarregue a mesma URL 1x, espere 10 s |
| Formulario vira tela cheia e perde digitacao | Layout mobile | Viewport 1280x900 |
| Link de pacote nao abre depois | Token de sessao expirou | Entregue tambem o link do formulario + parametros |
