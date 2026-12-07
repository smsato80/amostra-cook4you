# Auditoria e validação — amostra COOK4YOU (07/12/2026)

Skills aplicadas: `landing_premium_local`, `efeitos_em_site`, `pente_fino_publicacao`.
ST-037. Nenhum contato feito; funil não editado (registro fica pra hora do envio, com o pai).

## Dados e fontes (só dados reais públicos)

- **Identidade e endereço:** COOK4YOU, restaurante brasileiro, café e izakaya em 〒472-0044 Aichi, Chiryu, Hiromi 2-63, Hiromi Town 3F. Fonte: ficha do Tabelog publicada pelo próprio estabelecimento (https://tabelog.com/aichi/A2305/A230503/23095428/), confirmada no Ekitan/Gurunavi.
- **Abertura:** 21 de fevereiro de 2026 (Tabelog e NAVITIME).
- **Telefone do salão (CTA da página): 090-4792-2281**, publicado pela casa no Tabelog, no Hitosara e na página da casa no owst/HotPepper. WhatsApp desse número não confirmado em fonte pública; nenhum botão de WhatsApp foi criado.
- **Telefone de pedidos e marmitas: 090-1744-1843**, exposto pela casa na página oficial do Uber Eats e no Instagram @cook4you.jp; linha compartilhada com a Force Gym (mesmo grupo e prédio). A página explica os dois números, sem esconder nenhum.
- **Horários do jantar (fonte usada):** todos os dias, 17:00 às 23:00, último pedido 22:30. Ficha do Tabelog atualizada pela própria casa em março de 2026. Os horários divergentes do Uber Eats (operação de delivery) não foram usados pro salão.
- **Estrutura (Tabelog):** 25 lugares; reserva máxima de 30 pessoas sentadas; salão disponível pra reserva de grupo; pagamento com cartão e PayPay (dinheiro eletrônico não aceito).
- **Acesso:** 692 m da estação Mikawa Chiryu (Tabelog).
- **Faixa de gasto do jantar:** ¥3.000 a ¥3.999 por pessoa (Tabelog). Nenhum preço de prato do jantar foi publicado: não há cardápio de salão com preços em fonte pública.
- **Cardápio com preços (fonte única usada):** página oficial da casa no Uber Eats (COOK4YOU Cook for You / Healthy Food): marmitas de ¥850 a ¥1.550, pratos avulsos de ¥970 a ¥1.140, bolo de banana integral ¥540, bolo de cenoura com whey ¥600, suco detox ¥650, açaí bowl ¥1.010. Nomes dos itens traduzidos dos nomes japoneses oficiais da loja no Uber Eats.
- **Avaliações:** Google 5,0 com apenas 7 avaliações e Tabelog 3,01 com 1: números finos demais, ficaram FORA da página de propósito (sem destaque desproporcional).
- **Instagram oficial:** @cook4you.jp (cadastrado pela casa no Tabelog).
- **Presença atual (a dor):** página modelo de plataforma (owst, raiz retorna 404; existem subpáginas de cupom e ficha), cardápio no Demae-can e reserva no HotPepper. Nenhum site próprio completo.

## Fotos (7, todas reais, olhadas uma a uma)

- Origem: avaliação de cliente no Tabelog (Rvw/345745, CDN tblg.k-img.com), baixadas na versão 640x640 e usadas sem edição além do enquadramento CSS. **Zero foto ilustrativa, zero foto gerada por IA.**
- Uso: hero = feijoada completa com arroz, couve, farofa e sopa; assinatura = sopa de couve com baguete; interior = salão da casa; galeria = colher de feijoada, couve e farofa, baguete torrada; acesso = prédio do Hiromi Town à noite (letreiro do COOK4YOU no 3º andar, sobre a placa da Force Gym).
- Não usadas: 2 closes repetidos da feijoada e do arroz (ângulos redundantes das fotos escolhidas) e 1 colher da sopa (repetia a foto da sopa).
- SHA-256 das fotos: hero-feijoada 7383a088…, sopa-couve f58c69ac…, interior 4ad32c0c…, galeria-feijoada 44ed6276…, galeria-couve-farofa d8e0c574…, galeria-baguete eaf597d6…, fachada 302a81ab…
- Crédito na página: "Fotos reais da casa e dos pratos, publicadas por clientes no Tabelog."

## Fundação (antes dos efeitos)

- Página nova: variáveis CSS conferidas no render; cabeçalho sticky com fundo opaco medido rgba(12,20,14,0.96); zero erros de script da página no console (os 3 erros de rede registrados são o carregamento das fontes do Google, bloqueado pelo túnel desta VM, com fallback pra fontes do sistema).
- Selo obrigatório no topo e no rodapé: "Site demonstrativo criado pela SatoTech. Esta não é a página oficial da loja."

## Pacote de impacto forte (contextualizado, repertório próprio)

Identidade verde folha + amarelo milho + creme, tipografia Fraunces. Combinação diferente das amostras anteriores (Braza = brasa, Roots = mostarda, Marley = roxo e amarelo).

1. **Split reveal por palavras com máscara** nos 6 títulos de seção (stagger 55 ms, respiro pra descendentes).
2. **Marquee contínuo** (30 s, pausa no hover, separadores em losango amarelo milho, clone com aria-hidden) com 7 itens que já existem na página.
3. **Cortina clip-path** nas 4 fotos principais (hero, interior, sopa e fachada).
4. **Tilt 3D (máx. 7°) + brilho que segue o mouse** nos 2 cards de momento do dia e nas 3 fotos da galeria; só com mouse (pointer: fine).
5. **Ken Burns contido** na foto do hero (26 s alternado) + **feixe de luz amarelo milho** varrendo o hero uma vez (1 s após a carga).
6. **Linha de progresso de leitura** em gradiente verde folha e milho no topo (scaleX via rAF).
7. **Pulso de brilho no CTA principal** de telefone (halo respirando em verde folha).

Endurecimento (skill `efeitos_em_site`): nada nasce escondido no HTML/CSS (classes de esconder só via JS); IntersectionObserver com threshold 0; varreduras na carga, no load, aos 1,8 s e 4 s; rede final aos 7 s força o estado final; contadores terminam exatamente no valor do texto (25 / 30 / 692 / 3, conferidos no DOM); só transform/opacity/clip-path; prefers-reduced-motion = estado final imediato, animações desligadas.

## Teste do salto (instantâneo pro fim da página)

- Medido por estado computado assentado (2,3 s) nas larguras 1280, 390 e 360, sobre os bytes servidos: **0 elementos presos** (data-fx e palavras do split) nas três.

## Pente fino (390px e 360px, capturas olhadas)

- `scrollWidth == innerWidth` em 1280, 390 e 360. Os únicos elementos fora da viewport são internos clipados por overflow hidden dos pais (trilho do marquee e feixe do hero), sem efeito na página.
- Capturas olhadas: topo, meio (cardápio) e fim em 390 e 360, topo desktop. Preços alinhados à direita no cardápio, selo legível, CTA de telefone sem corte, rodapé completo.
- Render sem JS conferido: página inteira legível (os 2 itens abaixo de opacidade 0,9 são os créditos do rodapé, com opacidade 0,85 de estilo, legíveis).

## Texto e fatos

- Grep de travessão (—) no HTML final e no servido: **0 ocorrências**.
- Todo fato da página tem fonte nomeada acima; preço de jantar, nota de avaliação e depoimento ficaram fora por falta de fonte pública suficiente.

## Publicação

- Repo público `smsato80/amostra-cook4you` (git, branch main) + GitHub Pages (build legacy, https enforced).
- URL: https://smsato80.github.io/amostra-cook4you/
- **SHA-256 do HTML servido = validado local: `c9efc092dfea6309067f392c33e8f874ee7cac90a8372b99854a5cd14fdcd2b5` (25.090 bytes)**, conferido por curl na URL pública. As 7 fotos servidas retornam HTTP 200.
- Validação repetida sobre os bytes servidos (cópia local idêntica): salto assentado 0 presos, overflow zero, contadores exatos, 0 imagens quebradas em 1280/390/360.
- Limitação de ambiente registrada: o Chrome headless desta VM não abre a URL pública direto (túnel bloqueia github.io e as fontes do Google); a conferência na URL foi feita por curl (SHA e fotos) e a suíte interativa rodou sobre os bytes idênticos baixados da URL.

## Estado

- Amostra pronta e pública. **Nada enviado. Funil intocado.** Mensagem de abordagem em `MENSAGEM.md` nesta pasta.
