---
name: qa-de-produto
description: QA (quality assurance) de site, app, Space, protótipo ou página antes de entregar ao Bruno — testar como usuário de verdade no celular e no computador, caçar bug de navegação, filtro que não filtra, gráfico ilegível, imagem faltando, texto de bastidor e cara de IA, com evidência em print e reteste depois da correção. Use sempre que uma tela/site/app for criado ou alterado e for ser entregue, quando o Bruno pedir "testa", "faz QA", "revisa", "confere se está funcionando", e antes de publicar qualquer coisa. O Bruno não é o QA: quem constrói, testa; ele só valida o resultado.
---

# QA de Produto — testar antes de entregar

Regra de ouro, dita pelo Bruno em 27/12/2026: **"Não era eu pra estar fazendo isso."**
Quem constrói entrega testado. O Bruno valida gosto e rumo; bug básico quem acha é o QA.

## Quando roda

- Antes de entregar qualquer site, app, Space, protótipo ou página nova/alterada.
- Antes de publicar (domínio, link público, loja).
- Depois de cada correção: retestar o que quebrou **e** o caminho ao redor (regressão).
- Quando o Bruno relatar um problema: reproduzir, corrigir, retestar o cenário exato dele.

## Como testar

Teste como usuário, não como autor. Abra a coisa de verdade, clique em tudo, nos dois tamanhos:

- **Celular 390px** (iPhone do Bruno manda no desenho) e **computador 1440px**.
- **Modo claro e modo escuro**, se existirem.
- Com dado real e com os piores casos: nome mais longo, lista mais longa, item sem imagem, filtro sem resultado.
- Capture print de cada tela principal nos dois tamanhos. Print é evidência; "testei" sem print não vale.

### Teste como humano, antes do checklist

Checklist acha defeito de tela. Humano acha defeito de caminho. Rode nesta ordem:

1. **Primeira visita, sem contexto.** Abra limpo, sem login e sem cache, como quem caiu ali agora. Em 5 segundos tem que dar pra dizer: o que é, pra quem é e onde clica primeiro. Se precisar de explicação de quem fez, falhou.
2. **Jornadas ponta a ponta.** Escolha as 3 a 5 coisas que a pessoa veio fazer e faça do começo ao fim, sem atalho e sem pular etapa: entrar, achar, filtrar, abrir, comparar, voltar, concluir. Conte cliques e tempo. Anote onde você hesitou, voltou atrás ou procurou um botão que não estava onde a mão esperava. Hesitação repetida é bug de desenho, não do usuário.
3. **Três personas, mesma jornada.**
   - **Apressado:** só lê título e número grande, clica no primeiro botão que parece certo. Se ele entende errado, o título está errado.
   - **Leigo:** não sabe o jargão da área. Todo termo que ele não conhece precisa de tradução na mesma tela, em português claro.
   - **Dedo gordo no celular:** toca rápido, erra o alvo, rola com o polegar. Botão pequeno, colado no vizinho ou escondido atrás de gesto reprova aqui.
4. **Maldade leve, de propósito.** Humano erra; o teste também: digitar nome errado e sem acento, colar texto com espaço sobrando, voltar no meio do caminho, atualizar a página no meio, fechar e reabrir, clicar duas vezes rápido no mesmo botão, tocar fora do modal, deixar campo vazio e mandar. Nada disso pode travar, duplicar ação, perder o que já foi preenchido ou mostrar erro cru de sistema.

## Roteiro de caça (o que o Bruno achou na mão e não devia ter achado)

### 1. Navegação e volta
- [ ] Toda tela interna tem botão "Voltar" visível e fácil de tocar, dizendo pra onde volta.
- [ ] Voltar cai **no mesmo lugar**: mesma aba, mesmos filtros, mesma altura da lista. Teste o cenário: rolar o ranking até o nº 80, abrir o item, voltar — tem que cair no nº 80, não no topo.
- [ ] Voltar do navegador/gesto do iPhone funciona igual, sem prender nem sair do site.
- [ ] Menu principal sempre alcançável no celular; nenhuma conclusão principal a mais de 2 cliques.

### 2. Botão e filtro fazem o que prometem
- [ ] Clique em **cada** botão/chip/pergunta pronta, um por um: o resultado muda de verdade e bate com o rótulo? (Bug real: todos os botões traziam o primeiro recorte.)
- [ ] Estado ativo visível no botão selecionado.
- [ ] Filtro sem dado mostra vazio honesto — ou o botão sai da tela. Botão que não cumpre o que promete não fica.
- [ ] Busca acha pelo nome que o usuário digitaria, com e sem acento.

### 3. Gráfico legível sem clicar
- [ ] Nome direto ao lado dos pontos extremos (cima, direita, baixo, esquerda) e do destaque. Leitura principal nunca depende de clicar na bolinha.
- [ ] Entrar no gráfico a partir de um item (ex.: "ver dispersão" no card) abre com **esse item destacado**: ponto maior, cor de destaque, nome visível, resto apagado.
- [ ] Cor com significado declarado: multidão cinza, destaque numa cor só, segunda cor só com segunda série e legenda nomeando. **Nada de verde × vermelho** no mesmo gráfico; nada pintado sem critério escrito no gráfico.
- [ ] Nenhum elemento visual órfão de significado: barrinha, sparkline, ícone ou selo sem rótulo do que mede sai da tela ou ganha legenda em português claro na mesma tela. Se o usuário precisa perguntar "isso quer dizer o quê?", falhou.
- [ ] Título de eixo sem sobrepor número nem comer o gráfico; no celular, eixo Y na horizontal no topo.
- [ ] Nenhuma reticência escondendo nome/indicador: texto inteiro, quebrando linha ou usando nome curto definido.

### 4. Responsivo de verdade
- [ ] Nada vazando, sem rolagem horizontal da página, em 390px.
- [ ] Tabela funciona no celular (primeira coluna fixa ou vira lista); chips em linha rolável com o ativo visível.
- [ ] Alvo de toque mínimo 44×44px; campo de texto sem zoom forçado no iPhone (fonte ≥16px).
- [ ] Gráfico grande e legível no celular, não miniatura de computador.
- [ ] Nenhum texto espremido em coluna estreita com uma palavra por linha (bug real no painel de destaque da dispersão: frase inteira em coluna de ~80px com botões flutuando ao lado). No celular, texto ocupa a largura toda e botão vem embaixo, em linha própria.

### 5. Imagem completa
- [ ] Escudo/ícone de **todos** os clubes/entidades de todas as competições carregadas — escudo é fácil, sem exceção.
- [ ] Foto de pessoa com cobertura máxima, validada por nome + contexto (nunca homônimo).
- [ ] Sem imagem: substituto limpo (iniciais/sigla), nunca imagem quebrada nem foto errada.
- [ ] Relatório de cobertura com número real: X/Y por grupo, quem ficou sem e por quê.
- [ ] Coleta nova já nasce buscando imagem, pra item novo não entrar pelado.

### 6. Texto de visitante, não de bastidor
- [ ] Nada de "carregando as ligas", status de coleta, lote, fila, rotina ou jargão interno em tela pública.
- [ ] Cobertura/limitação dita em linguagem de visitante, no lugar certo (ex.: aba Base), sem esconder o que falta.
- [ ] Sem dado = "— Sem dado", nunca zero falso nem espaço em branco misterioso.

### 7. Cara de IA (passada anti-slop, com a Marcela)
- [ ] Sem gradiente, glow, glassmorphism, emoji na interface, selo/bolinha decorativa, caixa-alta decorativa, numeração decorativa.
- [ ] Uma cor de destaque; sem card dentro de card; título que diz a conclusão, sem subtítulo repetindo o título.
- [ ] Olhe os prints com olho de estranho: simetria demais, card tudo igual, texto genérico e espaçamento uniforme entregam IA. Corrija antes de entregar.
- [ ] Número limpo na tela, explicação embaixo: só "88" no chip/gráfico/comparar, sem "percentil" e sem "de 100" repetido em tudo; o texto explicativo abaixo da visão traduz ("melhor que 88 de cada 100 atacantes — isso é o percentil"). Não partir do ponto que o público sabe o termo técnico.

### 8. Dado certo
- [ ] Confira 3 números da tela contra a fonte, na mão. Ranking ordena pelo que diz ordenar.
- [ ] Nome de pessoa/clube conferido contra a fonte e contra o senso comum de quem acompanha: nome trocado (ex.: goleiro do Palmeiras como "Carlos Eduardo" sendo Carlos Miguel) é bloqueante. Amostra obrigatória: os mais conhecidos de cada lista/tela, homônimos e nomes parecidos.
- [ ] Total exibido bate com a lista; data/fonte do dado visível onde o número importa.
- [ ] Dinheiro sempre com fonte + data; sem fonte confiável, o bloco some, nunca estima disfarçado.

### 9. Estado vazio, erro e recuperação
- [ ] Busca sem resultado, filtro sem dado, lista com 1 item só e lista vazia: a tela diz o que aconteceu e qual é o próximo passo, com botão pra sair dali. Tela em branco ou "nenhum registro" seco reprova.
- [ ] Erro de rede, dado que não carregou e permissão negada: mensagem em português de gente, sem código nem pilha de erro, e um jeito de tentar de novo sem recomeçar do zero.
- [ ] Carregando não parece travado: sinal visível de que está trabalhando, e o resto da tela continua legível.

### 10. Tempo percebido e conexão lenta
- [ ] Teste uma vez com conexão lenta simulada (4G fraco). Primeira tela útil em poucos segundos; tela branca longa reprova.
- [ ] Clique responde na hora: botão muda de estado, gira, desabilita. Botão que parece morto faz a pessoa clicar de novo e duplicar a ação.
- [ ] Imagem e gráfico pesado não empurram o texto pra baixo quando chegam. A tela não pode pular na mão de quem já está lendo ou tocando.

### 11. Acessibilidade básica
- [ ] Contraste: texto pequeno legível no claro e no escuro, inclusive cinza sobre cinza. Se precisa apertar o olho, reprova.
- [ ] Nada comunicado só por cor: subiu/desceu, certo/errado e ativo/inativo também têm texto, ícone ou posição.
- [ ] Teclado: dá pra chegar em tudo com Tab, na ordem que a tela lê, com foco visível, e Enter/Espaço acionam. Modal fecha com Esc e devolve o foco pra onde estava.
- [ ] Leitor de tela: botão e imagem têm nome que faz sentido fora de contexto ("Voltar para ranking", não "botão 3"). Zoom de 200% sem cortar conteúdo nem esconder botão.

### 12. Consistência entre telas
- [ ] O mesmo número, nome e status batem em lista, detalhe, gráfico, comparativo e exportação. Divergiu entre telas, é bloqueante mesmo se uma delas estiver certa.
- [ ] Trocar filtro, aba ou período atualiza **tudo** que está na tela: título, total, gráfico e lista contam a mesma história, sem resto do recorte anterior.
- [ ] Rótulo igual quer dizer a mesma coisa em todo o produto. Se o significado muda, o nome muda junto.

## Regressão: bugs que já morderam

Antes de entregar, rode esta lista curta. Cada item aqui já foi achado na mão pelo Bruno e não pode voltar:

- [ ] Botões diferentes trazendo o mesmo recorte.
- [ ] Voltar caindo no topo e perdendo filtro, aba e altura da lista.
- [ ] Texto espremido em coluna estreita no celular, uma palavra por linha.
- [ ] Gráfico que só se entende clicando na bolinha, sem nome nos extremos.
- [ ] Nome de pessoa ou clube trocado por parecido.
- [ ] Imagem faltando ou quebrada sem substituto limpo.
- [ ] Texto de bastidor em tela pública.
- [ ] Percentil ou índice parecendo quantidade comum.
- [ ] Entrega dita "pronta" sem ter sido vista funcionando onde o Bruno vê: publicado e em largura de celular.

Bug novo achado pelo Bruno entra nesta lista na hora, com o cenário exato. A lista cresce; o erro não se repete.

## Relatório de QA

Entregue curto, nesta ordem:

1. **Veredito**: pode entregar / não pode, e por quê em uma frase.
2. **Bloqueantes** (impede uso ou engana): o quê, onde, print, correção exata.
3. **Importantes** (atrapalha): idem.
4. **Menores** (acabamento): lista rápida.
5. **O que foi testado**: jornadas ponta a ponta e personas rodadas, telas × tamanhos × modos, cenários de erro proposital, conexão lenta, cobertura de imagem em números.
6. **Regressão**: a lista de bugs que já morderam passou inteira, sim ou não, item a item se algo falhar.
7. **O que não foi testado** e por quê — nunca fingir cobertura.

## Portão de entrega

- Bloqueante aberto = não entrega como pronto. Corrige, retesta o cenário e só então entrega.
- Correção sem reteste não conta. Reteste inclui o caminho do Bruno quando ele relatou.
- Se algo ficar pendente por depender dele (token, aprovação, conta), diga o único bloqueio real, uma vez, sem transformar em lista de tarefas pra ele.
