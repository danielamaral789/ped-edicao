# AGENTS.md — Instruções para modelos de IA no PED

Este arquivo é para você, modelo de IA de um parceiro, que vai gerar ou editar uma edição do **PED — Platform Engineering Daily**. Seguindo o que está aqui, você mantém o padrão do PED sozinho, sem precisar adivinhar nada. Em caso de dúvida entre duas leituras, escolha a mais simples e a mais fiel às regras abaixo.

O PED é um app de notícias de verdade. A promessa: **em 5 minutos, você sabe o que importa em Platform Engineering hoje, sem caçar em 20 sites em inglês.** Uma edição por dia, de manhã, com as notícias do dia anterior. Edição curta, escaneável, feita para terminar — no café antes do trabalho, no trem, nos intervalos.

## Padrão editorial

- **Platform Engineering é o carro-chefe.** Kubernetes, OpenShift, automação (Ansible/AAP), observabilidade, arquitetura de plataforma, segurança da cadeia e ferramentas do ecossistema vêm primeiro.
- **AAP é subtema permanente** (regra do Dani, 2026-12-25, a partir de uma notícia do feed dele sobre o portal do AAP): Ansible Automation Platform entra sempre que houver fato novo relevante — portal do AAP (instalação, sincronização, catálogo, operador), upgrades e migrações, roles e acessos, execution environments, erratas e CVEs. É o tipo de notícia prática, de quem opera a plataforma no dia a dia, que o PED não pode deixar passar; na dúvida entre um item genérico de mercado e um fato novo de AAP, o AAP ganha o cartão.
- **Componentes do AAP são notícia de primeira classe** (ênfase do Dani, 2026-12-27: "Esse tipo de notícia de componentes que fazem parte do AAP são muito importantes para mim. Muuuuuito"): tudo que faz parte do ecossistema AAP entra com prioridade alta, não só o produto em si — Ansible Galaxy (queda, manutenção, mudanças), Automation Hub (Private Automation Hub e o hub público), execution environments e imagens, ansible-core e collections certificadas, Automation Controller/EDA/Analytics, operator e catálogo de plugins do portal, registry e dependências externas que quebram pipeline (Galaxy fora do ar quebrando CI foi o exemplo calibrado). Indisponibilidade, manutenção sem prazo, mudança de API/URL ou depreciação de qualquer componente vira cartão mesmo em dia cheio; na dúvida entre item genérico e componente do AAP, o componente ganha.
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

Visual **v3**, aprovado pelo Dani em 2026-12-25 depois de prévia (auditoria de acessibilidade/toque/leitura). A referência é a página atual publicada; replique a estrutura dela em vez de inventar uma nova. Os tokens de cor/tipografia/espaçamento e o checklist pré-publicação vivem na skill **ped_design** (`~/workspace/custom-skills/ped_design/SKILL.md`); antes de publicar qualquer mudança visual, rode o checador dela (`scripts/checar.py`) na página e só publique com zero achados ou resto justificado.

- **Cabeçalho:** ícone quadrado escuro "PED" ao lado do nome e do subtítulo "Platform Engineering Daily"; ícones de busca e sino no topo direito; data por extenso; saudação ("Bom dia."); linha de apoio "As principais novidades de Platform Engineering, direto ao ponto."
- **Sino com aviso honesto:** enquanto as notificações não existirem, tocar no sino abre o aviso de que ainda não estão ativas e de que, quando existirem, será no máximo uma por dia, com a edição da manhã. Botão sem função não fica na página.
- **Chips de categoria pelas categorias reais** em fileira rolável: Para você, Segurança, AAP, OpenShift, Kubernetes, DevOps, Terraform, Observabilidade, Mercado, Brasil, Repos de IA. Tocar numa categoria filtra a edição na hora; "Para você" mostra tudo. Chip de categoria sem cartão na edição pode ficar, mostrando a mensagem de vazio ("Nada na edição de hoje com esse termo.") — foi assim na prévia aprovada. Chips com `aria-pressed` atualizado no clique.
- **Destaque do dia:** cartão grande, imagem ocupando o topo, chip de categoria, título maior, resumo e rodapé com a fonte.
- **Cartões seguintes:** enxutos, com **miniatura quadrada à direita, encaixada dentro do cartão**, texto à esquerda (chip, título, resumo, rodapé). Miniatura com largura fixa: 96px no celular, 120px no desktop, para não apertar o texto em tela estreita.
- **Tipografia de leitura:** resumo a 14px (destaque 14,5px), nenhum texto importante abaixo de 12px, input de busca a 16px (sem zoom automático no iOS).
- **Toque e teclado:** todo alvo clicável (chips, setas de data, ícones, links de fonte, "Ver tudo") com no mínimo 44px de altura; foco visível de teclado (`:focus-visible`, contorno de 2px) em tudo que é clicável; `aria-label` nas navegações e nos ícones, `aria-expanded` em busca e sino, ilustrações decorativas com `alt=""`.
- **Contraste:** todo texto com no mínimo 4,5:1 sobre o fundo, inclusive textos miúdos, rodapés e chips coloridos de categoria — cores conforme os tokens da skill ped_design. Cinza claro ilegível não entra.
- **Dark mode** via `prefers-color-scheme`, seguindo o tema do aparelho, sem botão novo; tokens escuros e chips recalculados para manter o contraste mínimo sobre o cartão escuro.
- **Compartilhar notícia** (pedido do Dani, 2026-12-27): todo cartão tem botão "Compartilhar" no rodapé, ao lado da fonte. Ele usa a Web Share API do aparelho (folha nativa de compartilhamento) e, onde ela não existe, copia o link. O link compartilhado é o da edição com âncora para o cartão (`#slug-do-titulo`, gerado pelo script a partir do título), para quem recebe cair direto na notícia, com o cartão destacado. O script que cria os botões e os ids vive no fim da página; replique-o em toda edição nova.
- **Rodapé do cartão só com o site** (a fonte, com link). Sem nome de pessoa, sem autor.
- **Sem tempo de leitura** nos cartões. Foi removido a pedido do Dani; não volte com ele.
- **Busca pelo ícone** no topo: abre a caixa de pesquisa, que filtra os cartões da edição enquanto digita, sem precisar de botão e funcionando sem acento.
- **Seção "Mais recentes"** com "Ver tudo" levando ao histórico, e **navegação por data** (setas anterior/próxima) entre as edições.
- **Banner pequeno fixo embaixo** para propaganda, com `safe-area-inset-bottom` e largura contida (480px no celular, 1080px no desktop, alinhado ao conteúdo). É o único espaço de anúncio do PED e nunca cobre o conteúdo.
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
