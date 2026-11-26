# Trip Search — Skill `decolar-trip`

Skill para agentes de IA (Claude Code e compatíveis) que realiza **buscas reais no navegador** por voos, hospedagens, pacotes, aluguel de carros, cupons e comparação com pontos — sempre com preços reais da página carregada e links funcionais.

---

## Instalação

### Opção 1 — Instalação rápida (recomendada)

```bash
npx skills add wallaceoliveirapd/trip-search
```

### Opção 2 — Instalação manual para Claude Code (`~/.claude/skills/decolar-trip`)

```bash
git clone https://github.com/wallaceoliveirapd/trip-search.git /tmp/trip-search \
  && mkdir -p ~/.claude/skills/decolar-trip \
  && cp -r /tmp/trip-search/skills/decolar-trip/* ~/.claude/skills/decolar-trip/ \
  && rm -rf /tmp/trip-search
```

### Pré-requisitos

- **Claude Code** (ou agente compatível com skills e navegação web)
- **Extensão Claude in Chrome** conectada (recomendado) ou navegador embutido do agente

---

## Como usar

Depois de instalar, basta chamar a skill no chat com `/decolar-trip` ou pedir naturalmente:

- `"Quero viajar de São Paulo para Recife em dezembro, 7 noites, 2 adultos. Acha o voo mais barato e o melhor hotel nota 8+."`
- `"Busca na Decolar a semana mais barata dos próximos 12 meses para Maceió, 2 adultos, 6 noites."`
- `"Compara pacote vs voo + hotel separado para Gramado de 10 a 15 de maio, mais aluguel de carro."`

A skill faz uma breve entrevista inicial (origem, destino, datas ou flexibilidade, viajantes, orçamento e pontos Passaporte), executa todas as buscas em silêncio no navegador e entrega o relatório completo com comparativos, fichas técnicas, cupons encontrados e links diretos.

---

## Aviso de Compliance e Independência

> **Esta skill não possui qualquer vínculo, parceria, patrocínio, afiliação ou ligação oficial com a Decolar (Decolar.com).**

O projeto é totalmente independente e de caráter prático/educacional. A escolha da plataforma na automação se dá **exclusivamente por facilidade e comodidade**, já que ela reúne em um só lugar os principais produtos de viagem (voos, hospedagens, pacotes e aluguel de carros), permitindo comparar tudo na mesma jornada.

- A skill **nunca** faz login, reserva, pagamento nem coleta dados pessoais.
- Preços mudam em tempo real; sempre confirme o valor final no link antes de comprar.

---

## Cupom de desconto e comunidade

- **Cupom:** `HUANFALCAO` — até **R$ 100 de desconto** em hospedagens e pacotes.
- **Instagram:** [@uolac1](https://instagram.com/uolac1) — siga para mais dicas, automações e novidades.
