# Auditoria visual do PED — 2026-12-25

Auditoria do `index.html` atual (edição de 24/12/2026) contra boas práticas de UX/acessibilidade (categorias da skill ui-ux-pro-max: acessibilidade, toque/interação, tipografia, layout/espaçamento, hierarquia) e contra o padrão do `AGENTS.md`. **Nenhuma página foi alterada e nada foi publicado.**

> **Bloqueio na instalação da skill:** o repositório `nextlevelbuilder/ui-ux-pro-max-skill` foi clonado para área temporária, mas o conteúdo reprovou numa verificação de risco de execução do ambiente. Por regra de segurança, os scripts não foram executados e os arquivos não foram copiados para `~/workspace/custom-skills/`. A auditoria abaixo foi feita manualmente sobre o HTML/CSS reais, usando as categorias de regras da skill. Para instalar de verdade, o Dani precisa autorizar explicitamente processar esse conteúdo mesmo assim.

## O que está bom

- **Hierarquia clara:** saudação 27px → destaque 20px → títulos 15px → resumo 13px. Dá pra escanear em segundos, que é a promessa dos 5 minutos.
- **Contraste do texto principal excelente:** #111827 sobre #fbfbfc ≈ 17,2:1; resumo #4b5563 sobre branco ≈ 7,6:1; links #2563eb ≈ 5,2:1. Tudo acima do mínimo WCAG AA (4,5:1).
- **Meta viewport correta** (`width=device-width, initial-scale=1`), `lang="pt-BR"`, imagens com `alt` e `loading="lazy"` nas miniaturas.
- **Banner não cobre o fim do conteúdo:** banner fixo de 56px e `padding-bottom: 72px` no body — sobra respiro.
- **Responsivo conforme o padrão:** coluna única no celular, grade de 2 colunas a partir de 768px, manchete em largura total.
- **Botões de ícone com `aria-label`** (busca e notificações) e busca que foca o input ao abrir.
- **Cartões consistentes:** raio, sombra leve e espaçamento regulares; miniatura quadrada à direita como manda o AGENTS.md.

## Problemas encontrados

### Alta severidade

1. **Alvos de toque pequenos demais.** Chips de categoria (`.cat`, padding 7px) e botões de data (`.navbtn`) têm ~29px de altura; ícones do topo têm 40px. A recomendação é mínimo de 44×44px (Apple) / 48dp (Material). No trem, com o celular balançando, chip de 29px é erro de toque esperando acontecer.
2. **Sem foco visível de teclado.** Só o input de busca tem `:focus` (e com `outline: none`, só muda a borda). Chips, ícones e links não têm `:focus-visible` — quem navega por teclado no desktop (colegas no Bradesco) não vê onde está.
3. **Contraste insuficiente nos textos miúdos.** `.leitura` e `.navhoje` usam #9ca3af sobre branco/fundo ≈ 2,5:1 (mínimo 4,5:1). Chips coloridos de categoria a 9,5px: Mercado #ca8a04 ≈ 2,7:1, OpenShift #ea580c ≈ 3,2:1, DevOps/Observabilidade ≈ 3,3:1, Segurança #dc2626 ≈ 4,1:1 — todos abaixo de AA para texto pequeno.

### Média severidade

4. **Texto de leitura pequeno.** Resumo dos cartões a 13px e rodapé a 12px, abaixo dos 14–16px recomendados para leitura confortável. É decisão registrada no AGENTS.md ("tipografia enxuta"), mas custa legibilidade para quem tem vista cansada; 14px no resumo manteria o visual e ganharia leitura.
5. **Input de busca a 14px** dispara zoom automático no iOS ao focar (abaixo de 16px). No Android/WebView não zooma, mas se um dia abrir no Safari, a página pula.
6. **Chips de filtro não cobrem as categorias reais dos cartões.** Os chips são Kubernetes/DevOps/Cloud/Arquitetura/Carreira, mas os cartões usam Segurança, Terraform, OpenShift, Observabilidade, Mercado, Brasil, Repos de IA (via `data-cats` mapeado para as 5 categorias). Funciona, mas o leitor não consegue filtrar por "Segurança" — justamente a categoria da manchete e a mais importante pela regra editorial. E AAP, agora subtema permanente, também não tem chip.
7. **Sino sem função.** O botão de notificações não faz nada ao tocar. Botão que não responde passa sensação de app quebrado; ou ganha função, ou sai até existir notificação.
8. **Sem `aria-pressed` nos chips** nem `aria-label` nas navegações (`nav.categorias`, `nav.navdata`): leitor de tela não sabe qual filtro está ativo nem distingue as duas navegações.

### Baixa severidade

9. **Sem dark mode** (`prefers-color-scheme`). Leitura no café da manhã cedo / trem à noite em tela branca pura cansa; é o pedido mais comum em app de notícias.
10. **Banner sem `env(safe-area-inset-bottom)`:** em iPhone com barra de gestos, o banner de 56px pode ficar colado na área do gesto.
11. **Banner estica a largura toda no desktop**, enquanto o conteúdo para em 1080px — no monitor do trabalho o anúncio vira uma faixa gigante desproporcional.
12. **Miniatura de 32% aperta o texto** em telas estreitas (~360px): sobram ~200px para título+resumo, gerando muitas linhas. Limitar a miniatura a ~96px no celular devolveria largura ao texto.
13. **`alt` genérico repetido** ("Ilustração de segurança" em dois cartões). Como são ilustrações decorativas de tema, `alt=""` seria mais correto para leitor de tela não repetir ruído.

## Recomendações priorizadas

**Rápidas (CSS pontual, sem mudar o visual aprovado):**
- Chips e navbtn: `min-height: 44px` (padding vertical maior), ícones 44×44.
- `:focus-visible` global com contorno de 2px #2563eb.
- Escurecer #9ca3af para #6b7280 nos textos miúdos (4,7:1) e escurecer um tom os chips Mercado/OpenShift/DevOps/Brasil.
- Input de busca para 16px.
- `aria-pressed` nos chips via JS que já existe; `aria-label` nas duas navegações.
- Banner: `padding-bottom: env(safe-area-inset-bottom)` e largura máxima alinhada ao contêiner no desktop.

**Estruturais (decisão do Dani antes):**
- Chip "Segurança" (e talvez "AAP") na fileira de filtros, alinhando filtro com as categorias reais dos cartões.
- Resumo de 13px → 14px e rodapé 12px → 12,5/13px.
- Dark mode via `prefers-color-scheme`, mantendo a identidade escura do ícone.
- Resolver o sino: implementar notificação diária ou remover o botão até lá.

## Design system sugerido (resumo, para registro)

Baseado no visual atual aprovado, formalizado em tokens para as próximas edições saírem consistentes:

- **Cores:** fundo #fbfbfc, cartão #ffffff, texto #111827, secundário #4b5563, apoio #6b7280, link/ação #2563eb, banner/identidade #111827, selo de anúncio #fbbf24. Chips por categoria em fundo 10% da cor + texto escurecido até ≥4,5:1.
- **Tipografia:** fonte do sistema; escala 27/20/15/13,5/12,5 (saudação/destaque/título/resumo/apoio), títulos com letter-spacing levemente negativo, resumo line-height 1,5.
- **Espaçamento:** grade de 4px; cartões com padding 15px, gap 10px (celular) / 16px (desktop), raio 18px.
- **Toque:** alvo mínimo 44px em tudo que é tocável.
- **Movimento:** nenhum hoje — correto para leitura rápida; se entrar, só transições de 150–200ms em filtro/busca, respeitando `prefers-reduced-motion`.
