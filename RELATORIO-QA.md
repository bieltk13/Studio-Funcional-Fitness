# START — Studio Funcional Fitness | Cascavel
**Versão:** V1.0 — prévia privada para revisão do operador, 22/12/2026.
**SHA256 index.html:** 01541dca6ff09a7cc39c1d451c41609cdce0bf4129a2d0b3e0a6c01d95766827

## Dossiê e abordagem
- Lead confirmado pelo operador: o cliente solicitou o desenvolvimento da prévia. Não há pagamento ou venda fechada.
- Localização: Rua da Bandeira, 467, Centro, Cascavel–PR. Telefone comercial: (45) 99123-1365.
- Fontes pesquisadas em 22/12/2026:
  - https://wellhub.com/pt-br/search/partners/studio-funcional-fitness-centro/ — S45, sessões de 45 min, grupos reduzidos de até 5 por treinador, modalidades, comodidades e telefone.
  - https://localtreino.com/estudios-de-treinamento-funcional/cascavel/studio-funcional-fitness/ — confirmação de telefone, endereço e Instagram.
  - https://www.findglocal.com/BR/Cascavel/933596493421347/Studio-Funcional-Fitness — publicações atribuídas ao Studio, SFF Premium e SFF Power, fotografias, método e identidade.
  - https://www.instagram.com/studiofuncionalfitness/ — canal comercial indicado pelas fontes.
- Oportunidade: complementar Instagram e plataformas parceiras com uma página única que explique seu método e facilite a solicitação de aula experimental. Não foi comprovada ausência absoluta de site próprio, deficiência financeira ou prejuízo de conversão. Proposta de valor é uma hipótese comercial baseada nos canais e na autorização já obtida.
- Não foram inventados valores, planos, depoimentos, disponibilidade, promoções, números de alunos ou promessas de resultado. Horários divergentes entre fontes: exibido apenas o início de atendimento (seg. a sex. a partir de 06h15) com pedido para confirmar disponibilidade.
- Score de qualificação indicativo (não automatizado): necessidade 23/30, adequação 24/25, evidência 18/20, assets 10/15 (reprodução pública pendente), canal 10/10 (interesse relatado, sem autorização de envio pelo agente): 85/100. Não houve deduplicação em CRM: o operador já trouxe o lead específico e não autorizou alterações no sistema.

## Direção visual e jornada
- Logo original circular recuperada da imagem de perfil vinculada ao Studio no diretório. Verde luminoso #8CCE35, preto #151816, branco levemente neutro #F1F3EB como aproximações editoriais a partir da marca.
- Tipografia Arial/Helvetica como aproximação, não apresentada como fonte oficial. Layout dividido na home preserva fotografia em retrato, sem ampliação excessiva; contraste de seções e composição específica para S45.
- Jornada: proposta de valor → método e diferenciais → formatos → estrutura → solicitação de aula experimental → dúvidas e contato.
- Formulário prepara mensagem via WhatsApp com nome, modalidade e período. Não coleta dados em servidor, não confirma reservas e não envia mensagem automaticamente. Usuário revisa e envia no aplicativo.
- SEO básico: título, descrição, idioma pt-BR e conteúdo semântico; noindex/nofollow na prévia. Sem dependências de CDN. HTML autocontido; basta abrir index.html no navegador.
- Sem integração com CRM, pagamento, agenda proprietária ou analytics, pois não foram solicitados.

## Manifesto de ativos
Disponíveis publicamente em postagens atribuídas ao Studio através do FindGlocal, verificados visualmente e baixados via navegador no dia da pesquisa. Nenhuma fotografia é de banco genérico ou gerada por IA. Resolução original das fotos: 720×960; logo: 200×200. Autorização de trabalho para prévia informada pelo operador; direitos de reprodução e imagem de pessoas para publicação/uso comercial definitivo não foram confirmados individualmente. Solicitar validação do cliente e fotos originais em maior resolução antes de publicação comercial, se necessário.

| Ativo | Origem | SHA256 | Uso |
|---|---|---|---|
| 0 | https://img3.findglocal.com/649/371/1756378646493719.jpg | 191243c4b80a17ffadf20d18c1ff9992dd5c692fce3a60c5df5f2811babf6704 | Premium |
| 1 | https://img3.findglocal.com/003/963/1754252810039636.jpg | 6dfa1613cd62c9b5d6a9b316eb308b94f34fc0fc5e41900b69ac000a9d251e88 | Hero |
| 2 | https://img4.findglocal.com/244/714/1730177682447149.jpg | a27701e8fe4fe5ef1b6660468a8289febc4a5dbd0f266f41b021a5c68494ce87 | S45 |
| 3 | https://img3.findglocal.com/950/631/1726252689506315.jpg | 63a9e9cdf9d82b43aa995d104c3ebd0cfba0a976901484cb4eb3885b15725e50 | Power e estrutura |
| 4 | https://graph.facebook.com/933596493421347/picture?type=large | b1c8e5c352126064897046b2ba69ff563930d84cc946812b4990479e9e2b182c | Logo |

## QA real
Chrome em prévia local, harness com iframes de 1440, 1024, 768, 390 e 360 px de largura. Versão final retestada após correção de recortes; resultados gravados em evidencias/qa-results.txt. Capturas segmentadas mostram desktop 1280/1348 e mobile 390 em múltiplas posições; primeira dobra e as seções foram inspecionadas. A captura única de página inteira não completou por timeout da ferramenta; substituída por capturas segmentadas. Não houve capturas individuais nas outras larguras, mas testes de layout executados.

| Teste | 1440 | 1024 | 768 | 390 | 360 |
|---|---|---|---|---|---|
| Imagens carregam | OK | OK | OK | OK | OK |
| Sem overflow horizontal | OK | OK | OK | OK | OK |
| Âncoras internas válidas | OK | OK | OK | OK | OK |
| Menu mobile abre/fecha | n/a | n/a | OK | OK | OK |
| Seleção de programa atualiza formulário | OK | OK | OK | OK | OK |
| Nome obrigatório | OK | OK | OK | OK | OK |
| URL do WhatsApp gerada corretamente (simulada, abertura interceptada) | OK | OK | OK | OK | OK |
| FAQ expande | OK | OK | OK | OK | OK |

Console da revisão: nenhum erro de aplicação observado; mensagens de erro de extensão do navegador não são da página. Sem teste real de envio, deliberadamente. Acessibilidade básica: labels explícitos, alt, foco visível, skip link, menu com aria-expanded, suporte a reduced motion. Não executada auditoria completa com leitor de tela, teclado ou Lighthouse. Não confirmada entrega externa de WhatsApp. 
Correções: primeira dobra mobile reorganizada para mostrar foto real antes do texto longo, e enquadramentos de modalidades/estrutura ajustados para não cortar o rosto. Reteste de cinco larguras passou.
Matriz qualitativa preliminar, autoavaliação não independente: design 23/25, identidade 17/20, responsividade 14/15, funcionalidade 14/15, conversão 9/10, personalização 10/10, desempenho/acessibilidade 4/5. Total indicativo 91/100; NÃO constitui homologação definitiva. A autorização de imagem/publicação, resolução original e validação final pelo operador ainda são gates pendentes; ausência de revisão independente registrada.

## Estado final
PRÉVIA DESENVOLVIDA — QA funcional executado — AGUARDANDO REVISÃO DO OPERADOR E CONFIRMAÇÃO DE DIREITOS PARA PUBLICAÇÃO. Não houve publicação em GitHub, hospedagem pública, mensagens reais, cobrança ou gastos. Próximo passo: operador revisa o HTML e valida com cliente os ativos, modalidades e autorização de divulgação, depois aprova versão e destino de publicação.

## Revisão V2.0 — 22/12/2026
Solicitação: fotografia de ponta a ponta na home e mais interatividade/animações.
SHA256 da versão atual: 2a140def1575b3cabf09f3365b817266b7ee52439c69fb796dfeb9d94ca44870.
- Home full-bleed com fotos originais, contraste em camadas, carrossel de três imagens, botões anterior/próximo, indicadores, legendas, teclado e gesto horizontal implementado. Sem autoplay, para não distrair do CTA.
- Animações de entrada, revelação ao rolar, seleção das cinco áreas, estados de foco/hover, indicador de rolagem e navegação com seção ativa. Respeito à preferência de movimento reduzido por CSS.
- Controles do carrossel reposicionados em mobile para ficarem acima da barra fixa.
- QA em Chrome via harness de 1920, 1440, 1024, 768, 390 e 360 px: carregamento de imagens, ausência de overflow, âncoras, menu aplicável, seleção de planos, validação do formulário, WhatsApp interceptado, FAQ, imagem full-bleed, carrossel anterior, próximo e indicadores, seleção das áreas: todos os testes passaram. Evidências atuais na pasta evidencias-v2. As capturas históricas do primeiro QA estão em evidencias-v1. Foram inspecionadas as novas seções visualmente no desktop e mobile. Não realizada auditoria integral de acessibilidade, gesto físico, desempenho ou leitor de tela; direitos para uso público das fotos continuam pendentes. As imagens originais em retrato têm resolução 720×960; o recorte ampliado na home é deliberado e pode perder nitidez em telas muito largas. Substituição por fotografia horizontal original de maior resolução depende de material do cliente.
- Estado: prévia local para aprovação do operador. Sem publicação, gastos ou envio de mensagens.

## Revisão V3.0 — 22/12/2026
- Três fotografias horizontais reais extraídas da galeria oficial do parceiro no [Wellhub](https://wellhub.com/pt-br/search/partners/studio-funcional-fitness-centro/): treino, equipamento e fachada. Resolução disponível: 639×359; AVIF original recebido, sem reamostragem ou geração artificial. Melhorias de percepção por composição e recorte adaptativo, não por aumento real de resolução. Para telas grandes, permanece a limitação de nitidez da fonte.
- Home com ambiente fotográfico de ponta a ponta, foco no lado direito, miniaturas interativas, transição suave e contraste responsivo. Controles mobile posicionados abaixo do rosto da aluna.
- Cartões de treino e CTAs refinados, fotografias reais de equipamento e fachada na seção Studio, acesso à localização, acabamento de formulário.
- Teste em seis larguras (1920, 1440, 1024, 768, 390 e 360 px) com 13 indicadores de funcionalidade/layout: todos aprovados; sem overflow. WhatsApp interceptado localmente; nenhuma mensagem enviada. Capturas de home em desktop e mobile na pasta evidencias-v3. Não se trata de auditoria independente nem teste físico em seis dispositivos.
- O ZIP contém index.html autocontido, código editável em fonte/index.html e ativos separados em fonte/assets/. O arquivo HTML de revisão permanece noindex.
- A resolução e os direitos de reprodução dos materiais devem ser validados com o cliente antes de publicação. Nenhum gasto, publicação ou envio efetuado.

SHA256 V3 autocontido: ec266bddf4d4263154a32478d3833f85a5ee8c61734d7d019378b7620ce369db

Ativos Wellhub: 
9372cb51286f87985ed77d47d3ffd981779ca6285f462d4df54653be54326438  studio/dist/assets/facade.avif
c996c0dbb3faa5bc8a1e9154c669633718eb892e1d50132f407756b00456233f  studio/dist/assets/space.avif
eec4180b7189b0d5b63d977be07c46243ea86839e4e8d56b72c5dab5c871f32d  studio/dist/assets/training.avif
