# AGENTS.md — Instruções para modelos de IA no PED

Este arquivo é para você, modelo de IA de um parceiro, que vai gerar ou editar uma edição do **PED — Platform Engineering Daily**. Seguindo o que está aqui, você mantém o padrão do PED sozinho, sem precisar adivinhar nada. Em caso de dúvida entre duas leituras, escolha a mais simples e a mais fiel às regras abaixo.

O PED é um app de notícias de verdade. A promessa: **em 5 minutos, você sabe o que importa em Platform Engineering hoje, sem caçar em 20 sites em inglês.** Uma edição por dia, de manhã, com as notícias do dia anterior. Edição curta, escaneável, feita para terminar — no café antes do trabalho, no trem, nos intervalos.

## Padrão editorial

- **Platform Engineering é o carro-chefe.** Kubernetes, OpenShift, automação (Ansible/AAP), observabilidade, arquitetura de plataforma, segurança da cadeia e ferramentas do ecossistema vêm primeiro.
- **As outras categorias entram junto**, pelo ângulo do setor: IA e agentes, mercado de tecnologia, e Brasil/economia **com foco nesse mercado** — não notícia geral, e sim o que afeta tecnologia, nuvem, plataformas e o trabalho de quem é da área. E vale para o mundo, não só para o Brasil.
- **Português primeiro.** Fontes internacionais são traduzidas e resumidas em português claro, mantendo o link para a fonte original. Esse é o diferencial do PED.
- **Tom técnico sem ser excludente.** O leitor é o engenheiro de plataforma experiente e também o profissional de infra/DevOps migrando para plataforma. Assuma o vocabulário da área, mas cada item tem uma linha de contexto que explica o que aconteceu e o que muda na prática, para quem está chegando acompanhar.
- **Contexto e link em tudo.** Todo item tem: chip de categoria, título, resumo/contexto curto e a fonte (o site) com link para a matéria original. Prioridade para fonte oficial ou reportagem apurada, não para agregador que copia agregador.
- **Rumor sempre rotulado.** Fato, proposta ou rumor são coisas diferentes. Rumor e não confirmado ganham selo claro ("Não confirmado", "Proposta"), nunca entram disfarçados de fato.
- **Nunca opinião disfarçada de notícia.** O PED informa; quem opina é o leitor.
- **Nunca manchete caça-clique.** O título diz o que a notícia é, sem exagero e sem esconder o assunto para forçar o clique.
- **Anti-repetição de 7 dias.** Compare URL, título e identificadores (CVE, RHSA, RHBA e afins) com as edições dos últimos 7 dias. Repetido fica fora. Só volta com mudança material — nova correção, severidade, versão ou prazo — marcado com o selo **Atualização** e dizendo o que mudou. Errata republicada sem mudança não volta. A anti-repetição é **por fato, não por semelhança de tema**: assunto já coberto não bloqueia fato novo sobre ele.
- **Segurança sempre com o ID.** Notícia de segurança cita o ID da CVE e/ou da errata (RHSA/RHBA) no cartão, para o leitor rastrear até a fonte oficial.
- **CVE ou errata publicada sempre volta.** Se uma CVE ou errata sai sobre assunto já coberto — por exemplo, o problema apareceu antes como registro técnico e depois virou vulnerabilidade oficial —, isso é mudança material e a notícia **sempre** volta como **Atualização**, com o ID no título e o que mudou, mesmo dentro da janela de 7 dias. Foi o caso calibrado com o Dani em 2026-12-22: a edição de 20/12/2026 trouxe "Upgrade do AAP pode deixar object_ansible_id nulo nas roles" (fonte Bugzilla, sem número de CVE), e a CVE-2026-151697 (CVSS 8.8, erratas RHSA-2026:118847 e RHSA-2026:118913), publicada em 18/12/2026, não voltou porque a anti-repetição tratou como o mesmo assunto. Não repita esse erro.
- **Relacione com o histórico.** Quando uma notícia é continuação ou atualização de algo que já apareceu, o cartão relaciona explicitamente com a cobertura anterior: cite a data e o título da edição em que o assunto apareceu e, quando a página permitir, linke para aquela edição no histórico (pastas `AAAA-MM-DD`). No exemplo acima, o cartão da CVE-2026-151697 diria algo como "Atualização do item 'Upgrade do AAP pode deixar object_ansible_id nulo nas roles', da edição de 20/12/2026", com link para `2026-12-20/`.
- **Tamanho da edição:** cerca de 8 a 10 itens, dimensionados para uns 5 minutos de leitura. Se o dia foi fraco, edição menor é melhor que encher com item fora do ângulo.

## Regra da manchete

A notícia mais importante do dia vira o destaque, com cartão grande. O critério, calibrado com o Dani:

1. **Segurança crítica ganha de novidade de ferramenta.** Uma CVE crítica com CVSS alto vem antes de lançamento ou recurso novo.
2. Depois, **impacto prático para platform engineering**: o que muda o trabalho de quem opera plataforma hoje.

É o item que, se o leitor só tiver 30 segundos, é esse que ele precisa ver.

## Padrão visual

A referência é a página atual publicada; replique a estrutura dela em vez de inventar uma nova.

- **Cabeçalho:** ícone quadrado escuro "PED" ao lado do nome e do subtítulo "Platform Engineering Daily"; ícones de busca e sino no topo direito; data por extenso; saudação ("Bom dia."); linha de apoio "As principais novidades de Platform Engineering, direto ao ponto."
- **Chips de categoria** em fileira rolável (Para você, Kubernetes, DevOps, Cloud, Arquitetura, Carreira). Tocar numa categoria filtra a edição na hora; "Para você" mostra tudo.
- **Destaque do dia:** cartão grande, imagem ocupando o topo, chip de categoria, título maior, resumo e rodapé com a fonte.
- **Cartões seguintes:** enxutos, com **miniatura quadrada à direita, encaixada dentro do cartão**, texto à esquerda (chip, título, resumo, rodapé).
- **Tipografia enxuta**, um degrau menor que o padrão de página comum, ainda legível no celular.
- **Rodapé do cartão só com o site** (a fonte, com link). Sem nome de pessoa, sem autor.
- **Sem tempo de leitura** nos cartões. Foi removido a pedido do Dani; não volte com ele.
- **Busca pelo ícone** no topo: abre a caixa de pesquisa, que filtra os cartões da edição enquanto digita, sem precisar de botão e funcionando sem acento.
- **Seção "Mais recentes"** com "Ver tudo" levando ao histórico, e **navegação por data** (setas anterior/próxima) entre as edições.
- **Banner pequeno fixo embaixo** para propaganda. É o único espaço de anúncio do PED.
- **Página responsiva:** no celular e no app, coluna única como hoje; em tela larga (navegador de desktop, a partir de 768px), o contêiner alarga, a manchete ocupa a largura toda e os cartões comuns vão para grade de 2 colunas. Media queries só para tela larga, para o app nunca mudar.

## Regras que nunca mudam

- Nunca propaganda de tela cheia. Só o banner pequeno embaixo.
- Nunca notificações pingando o dia todo. No máximo uma por dia, quando houver.
- Nunca manchete caça-clique.
- Nunca rumor sem selo de rumor.
- Nunca opinião disfarçada de notícia.
- Nunca vender dados do leitor.

## Como publicar uma edição nova

1. Gere a página da edição seguindo o padrão editorial e visual acima, reaproveitando a estrutura da página mais recente como modelo.
2. Salve como `AAAA-MM-DD/index.html`, na pasta da data da edição, e copie o mesmo conteúdo para o `index.html` da raiz, que é sempre a edição mais recente. Ajuste as setas de navegação por data nas páginas vizinhas.
3. **Ilustração por tema:** cada cartão leva a ilustração do seu assunto, no estilo flat em tons de azul, sem texto. Reaproveite as que já existem em `img/`; tema novo ganha ilustração nova no mesmo estilo.
4. **Formato das imagens:** publique como `img/<tema>.svg`, com a imagem embutida dentro do SVG. Isso porque o caminho de publicação deste repositório só aceita arquivos de texto (UTF-8) e rejeita binários como `.webp` ou `.png` soltos. Referencie com caminho relativo: `img/...` na raiz, `../img/...` nas pastas datadas.
5. Não inclua dados pessoais, chaves, senhas ou contatos em nenhuma página.
6. Depois de publicar, confira que a página principal e a edição nova respondem normalmente antes de considerar o trabalho pronto.

Se algo aqui conflitar com um pedido direto do Dani, o pedido dele ganha — e vale atualizar este arquivo para o padrão novo ficar registrado.
