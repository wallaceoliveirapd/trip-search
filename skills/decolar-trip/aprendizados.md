# Aprendizados da navegacao na Decolar

Registro vivo. Leia antes de buscar; acrescente ao final de cada uso tudo que for novo (modal, erro, mudanca de URL, seletor). Formato: `- [AAAA-MM-DD] onde | o que aconteceu | como resolver`.

## Modais e popups
- [2026-11-25] qualquer pagina, 1a visita | "Aviso importante - Voce esta navegando no Decolar Brasil" com "Buscar em USA" | clicar "Continuar no Decolar Brasil" (find "Continuar no Decolar Brasil")
- [2026-11-25] canto sup. direito | "Inicie sessao e descubra beneficios" (Facebook/Google) | ignorar ou clicar "Nao quero beneficios"; nunca logar
- [2026-11-25] resultados de hotel | "E so fazer login! economiza ate R$ X" | ignorar; nao bloqueia a lista
- [2026-11-25] rodape | "Inscreva-se para receber ofertas" | ignorar
- [2026-11-25] resultados de voo | banner "SOFIA" (IA da Decolar) e cupons patrocinados ("Com cupom VOUDECOLAR61BF", "AZULBF") | ignorar o banner; anotar cupons como dica, sem garantir validade

## Erros
- [2026-11-25] voo | URL com `/NA/NA/NA/NA` -> 404 | usar `.../roundtrip/ORIG/DEST/IDA/VOLTA/ADT/CHD/INF`
- [2026-11-25] voo | 1a carga "Detectamos um erro - nao encontramos resultados" | recarregar mesma URL, esperar 10 s; funcionou na 2a
- [2026-11-25] pacote | `/trip/results/...` montado a mao -> 404 "Recalculando! sinal do GPS perdido" | usar formulario; URL real e `/trip/accommodations/results/PV<token>?...` (sessao)
- [2026-11-25] browser embutido estreito | layout mobile abre modal tela cheia e perde o texto digitado | `resize_window` 1280x900 antes; viewport e resetado se o painel mudar de largura
- [2026-11-25] Chrome extension | "Claude in Chrome is not connected" | usar browser embutido

- [2026-11-25] resultados de voo | modal central "Inicie sessao e descubra beneficios" (Facebook/Google/e-mail) cobrindo a lista | clicar "Nao quero beneficios"
- [2026-11-25] /carros/ | banner de cookies no rodape ("Entendi") | ignorar ou clicar "Entendi"
- [2026-11-25] /carros/ | campo de retirada vem preenchido com outra cidade (ex. Miami) e datas da ultima busca | focar o input `data-cy="origin-input"` via JS (`focus(); select()`), Backspace, digitar
- [2026-11-25] voo | preco "Final ida" e so da ida (modo ida-depois-volta) | desligar toggle "Ver primeiro a ida e depois a volta" ou usar URL em minusculo; ler "Preco final"
- [2026-11-25] pacote | "Total 2 pessoas" sem impostos/taxas | somar taxas antes de comparar com voo+hotel separados
- [2026-11-25] calendario | apos clicar a data de ida o calendario desloca um mes (dez vai pra esquerda) | tirar screenshot/zoom de novo antes de clicar a volta
- [2026-11-25] /pacotes/ em pane estreito (<1000px) | formulario vira so "Insira seu destino" | viewport 1366x900

- [2026-11-25] voo | wait fixo de 10 s as vezes le pagina vazia (NONE) | usar leitor com polling ate 25 s (no SKILL.md)
- [2026-11-25] voo | API `/shop/flights-busquets/api/v1/web/search` exige param `h` (token anti-bot); sem ele 400 | NAO usar; reusar token foi bloqueado (contorno de protecao)

- [2026-11-25] hotel | card diz "Opcoes com cancelamento gratis" mas a tarifa MAIS BARATA do quarto e "Nao permite alteracoes ou cancelamentos" | sempre abrir detalhe; reportar as 2 tarifas (nao reembolsavel vs cancelamento gratis ate DD/MM) com preco de cada
- [2026-11-25] hotel | lista sem controle de ordenacao | coletar todos os cards (scroll) e ordenar no codigo; card tem 2 precos: cartao (1o) e Pix (2o "No Pix"); "ou N pontos" vem depois - nao confundir com preco
- [2026-11-25] chat | usuario NAO quer mensagens de progresso | silencio total ate o relatorio final

## Estrutura das paginas
- [2026-11-25] voo | "Ver opcoes" no card abre "Selecione a sua tarifa": Light/Classic/Flex (Gol) com +R$/pessoa, multa de alteracao, reembolso, assento, bagagem. Clique "Ver mais" de cada tarifa. Incluido = texto escuro rgb(50,52,57); NAO incluido = cinza rgb(114,119,127). Light Gol: item pessoal + mao inclusos; sem despachada, sem reembolso, sem assento
- [2026-11-25] hotel detalhe | blocos: "Horarios da hospedagem" (check-in/out/cafe), tabela "TIPO DE QUARTO | OPCOES | PRECO" (m2, camas, comodidades, regime, politica, preco cartao/Pix, por noite), notas por quesito (Atencao, Localizacao, Internet, Limpeza, Custo/beneficio)
- [2026-11-25] hotel | aba Alugueis = `?accommodation_type=vacation_rental`; card traz tipo (Apartamento/Residencial), m2, banheiros, quartos, capacidade
- [2026-11-25] detalhe de hotel: sem hotel_id no DOM da lista; clicar "Ver detalhe" via JS com setTimeout(click,50) e ler na proxima chamada; voltar com navigate back
- [2026-11-25] cupons | fonte boa: `https://www.decolar.com/black-friday` (cards com "Seu cupom CODIGO | X% extra | Limite R$ Y", por produto/destino); `/beneficios` (cupons Passaporte, "Ver codigo" exige login); `/promocoesvigentes` = T&C antigos, pouco util. Banners nas paginas de resultado: AZULBF (Azul, 10% ate R$200), VOUDECOLAR61BF/NAC62 ja aplicados no preco do voo
- [2026-11-25] teste "sem data" SP-REC 2 adt 7 noites (amostra 1 data/mes): set/out-27 R$1.760, mai R$1.762, fev/mar/abr/jun R$1.821, ago R$2.362, dez-26 R$3.098, jan R$3.490, jul R$3.629, nov-27 R$3.933. Vencedor 05-12/10/27 Gol (ida direta, volta 1 parada). Varredura 12 meses + refino = ~16 buscas, ~6 min
- [2026-11-25] "Mais baratos" pode ser card "Patrocinado" - ainda e preco real; anote o selo
- [2026-11-25] pontos | hotel mostra "ou 77.241 pontos" (R$ 2.188 -> ~R$ 0,028/ponto); carro mostra "Voce acumularia 119 pontos" (Passaporte Decolar)
- [2026-11-25] pacote | `searchParams` e base64 de `FH/{CIT_orig}/{CIT_dest}/{IDA}/{VOLTA}/{CIT_hotel}/{IDA}/{VOLTA}/{ADT}|H0:H,F1:F,XS:XS` (montar URL a mao ainda nao testado)
- [2026-11-25] pacote | ORDENAR POR: Preco menor a maior, Melhor pontuacao, Melhores descontos
- [2026-11-25] carro | filtros: Menor preco, Melhor pontuacao, locadoras (Alamo, Foco, Localiza, Locarx), categorias com "A partir de R$"; "Retirada: Transporte ate a loja" = loja fora do aeroporto
- [2026-11-25] hotel | link do card = `/accommodations/detail/{HOTEL_ID}/{IDA}/{VOLTA}/{ADT}`; "Ver detalhe" nao e <a>, abre na mesma aba
- [2026-11-25] teste SP-REC dez 7 noites 2 adt: melhor data 04-11/12 (voo R$ 3.098 Gol direto), hotel Anahi 8.6 R$ 1.934, pacote Dan Inn R$ 3.934 s/ taxas, carro Mobi R$ 707/7d
- [2026-11-25] voo | topo tem abas "Recomendados R$ / Mais baratos R$ / Mais rapidos R$" com precos totais; lista "Selecione o seu voo de ida" (aeroporto, hora, escalas, duracao, preco)
- [2026-11-25] voo | redirect roundtrip -> `multioneway/...?isRedirectFromRoundtrip=true` e normal (ida e volta escolhidas separadas)
- [2026-11-25] hotel | cards sem `<a href>`; nome em CAIXA ALTA, nota "9.3 Excelente (19)", "A 554 m do centro"
- [2026-11-25] carros | links da landing: `/carros/a-{IATA}` (aeroporto) e `/carros/c-{IATA}` (cidade) com oferta
- [2026-11-25] /suggestions?locale=pt-BR&profile=sbox-cp-vh&hint=X&fields=city -> CIT_id + IATA (funciona via fetch dentro de decolar.com)
