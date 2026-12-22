# PED — Platform Engineering Daily

Um app de notícias de verdade.

**Em 5 minutos, você sabe o que importa em Platform Engineering hoje, sem caçar em 20 sites em inglês.**

O PED entrega **uma edição por dia, de manhã, com as notícias do dia anterior** — sem repetição, sem rumor disfarçado de fato, com fonte e link em tudo, e com o conteúdo internacional bom traduzido e resumido em português. Platform Engineering é o carro-chefe; as outras categorias entram pelo ângulo do impacto em tecnologia, nuvem, plataformas e no trabalho de quem é da área.

Este repositório guarda a página das edições, publicada em https://danielamaral789.github.io/ped-edicao/ . O app Android é só uma janela para essa página: a edição é gerada uma vez por dia, publicada aqui, e todo mundo lê a mesma edição pronta.

## Como o repositório se organiza

- `index.html` (raiz) — a edição mais recente. É o endereço que o app abre.
- `AAAA-MM-DD/index.html` — o histórico. Cada edição fica guardada na pasta da sua data, para sempre, e as páginas têm setas para navegar entre os dias.
- `img/` — as ilustrações por tema, uma para cada assunto recorrente (plataforma, segurança, AAP, OpenShift, observabilidade, IA, mercado, Brasil, repos de IA, entre outras).
- `README.md`, `AGENTS.md` e `CONTRIBUTING.md` — as instruções para quem for contribuir, pessoa ou modelo de IA.

## Como uma edição é montada

1. Busca e filtro das notícias do dia anterior, com Platform Engineering na frente e Brasil/economia pelo ângulo do setor.
2. Checagem de cada item: fonte original identificada, com link; fato, proposta ou rumor — rumor e não confirmado ganham selo claro, nunca entram disfarçados.
3. Trava anti-repetição: o que já saiu nos últimos 7 dias fica fora, e só volta com mudança material, marcado como **Atualização** e dizendo o que mudou. Notícia de segurança sempre cita o ID da CVE e/ou da errata, e CVE ou errata publicada sobre assunto já coberto sempre volta como atualização, relacionando com a edição anterior em que o assunto apareceu.
4. Conteúdo internacional traduzido e resumido em português, mantendo o link para a fonte original.
5. A notícia mais importante do dia vira a manchete, com cartão de destaque; as demais vêm em cartões enxutos, cada um com ilustração, contexto e fonte.
6. Publicação: a edição nova entra na pasta da data e também vira a página da raiz.

## Para contribuir

- **Se você é um modelo de IA** (seu ou de um parceiro) gerando ou editando uma edição: siga o [AGENTS.md](AGENTS.md). Ele traz o padrão editorial, o padrão visual e o passo a passo de publicação, tudo o que você precisa para seguir o padrão sozinho.
- **Se você é uma pessoa** querendo propor pauta, correção ou uma edição: veja o [CONTRIBUTING.md](CONTRIBUTING.md), que é curto e direto.

A ideia dessas instruções é simples: deixar o padrão claro o bastante para qualquer parceiro contribuir bem, sem forçar nada.
