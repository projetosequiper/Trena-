# Equiper Medição — histórico e ponto de continuação

Documento de passagem de bastão. Foi escrito ao final da conversa de 11/12/2026 para que outra conversa com o Claude continue o projeto exatamente de onde parou. Não é a transcrição literal das mensagens: é o resumo completo do que foi pedido, decidido, construído, testado e do que falta.

**Para o Claude que vai continuar:** leia este arquivo inteiro e o `index.html` (versão atual do app) antes de mexer em qualquer coisa. Não reescreva do zero. O código publicado é a fonte da verdade; este arquivo explica o porquê de cada parte.

---

## 1. O que é o projeto

A Equiper (projetos e instalações: piscina, sauna, hidráulica, elétrica etc.) quer um aplicativo próprio de levantamento em obra, no estilo do **Bosch MeasureOn**, mas melhor que ele. Requisitos ditos pelo usuário, na ordem em que apareceram:

1. Conectar por Bluetooth na trena a laser profissional da Bosch e receber as medidas automaticamente, de forma prática e fácil.
2. Aceitar **paredes inclinadas** (fora de esquadro).
3. Ter a **planta baixa numa parte e um corte em outra**, para já registrar pé-direito e outras alturas.
4. Desenhar a planta **ao vivo, à mão livre**: as linhas se endireitam sozinhas (ou ficam inclinadas), o usuário seleciona a parede e, ao apertar o botão da trena, a medida entra no desenho.
5. Poder **desenhar por cima** do desenho já feito (ex.: um quadrado no meio do cômodo).
6. Poder colocar **espessura de parede** nas linhas.
7. Marcar **porta e janela** com um desenho padrão, que se ajusta quando o tamanho é informado.

Na v1.0 (12/12/2026) todos estão implementados, inclusive o corte. Ver a seção 11 para o que entrou na v1.0.

## 2. Equipamento e ambiente de uso

- **Trena:** Bosch GLM 50-27 CG, artigo 3 601 K72 U00 (laser verde, Bluetooth 4.2 Low Energy, desliga sozinha após 5 minutos).
- **Celular:** iPhone. O Safari não tem Web Bluetooth, então o app é aberto no navegador **Bluefy** (gratuito na App Store). No Android funcionaria no Chrome.
- **Formato do app:** página web de arquivo único (`index.html`), sem dependências externas, hospedada no GitHub Pages. O Bluetooth exige endereço https; por isso não roda como artifact dentro do Claude (a página fica num quadro isolado sem acesso a Bluetooth).

## 3. Onde está publicado

- Repositório público: `github.com/projetosequiper/Trena-` (o nome termina com hífen), branch `main`, GitHub Pages ligado.
- App: `https://projetosequiper.github.io/Trena-/` (arquivo `index.html`)
- Página de teste da conexão: `https://projetosequiper.github.io/Trena-/trena.html` (v0.3). Fica lá de propósito: serve para descobrir se um problema é da trena ou do app.
- Código bruto, para o Claude ler: `https://raw.githubusercontent.com/projetosequiper/Trena-/main/index.html`

**Versão publicada:** a mais recente das seções de versão mais abaixo (v3.2 em 15/12/2026). Para conferir: o botão redondo no alto, ao lado do `⋯`, mostra o número da versão. Tocar nele busca uma versão nova no site e oferece "Atualizar agora" (os dados ficam no aparelho). Também aparece no rodapé do menu `⋯`.

### Como se publica (importante)

**Atualização de 12/12/2026, 19h:** a conversa do claude.ai passou a publicar direto: commit no `main` com autor "Claude", e o site atualiza em cerca de um minuto. Isso só funcionou depois que o usuário instalou o app "Claude" do GitHub na conta `projetosequiper` com acesso a todos os repositórios (ter a conta como colaboradora não bastou). O envio à mão continua possível. O outro chat (Claude Code no Windows, clone local) precisa de `git pull` antes de cada `git push`. O que segue descreve como era antes.

O usuário publica **à mão, pelo celular**: no repositório, Add file → Upload files → envia o arquivo com o mesmo nome → Commit changes. Em 1 a 2 minutos está no ar.

O Claude **não conseguiu** publicar sozinho nesta conversa: a conexão do Claude com o GitHub estava em outra conta e o GitHub recusou toda gravação (inclusive depois de o usuário tentar reconectar). Para o Claude publicar, são necessárias duas coisas: a conta do GitHub ligada ao Claude ter permissão de escrita no repositório, e o app "Claude" do GitHub instalado nesse repositório (`github.com/apps/claude`). Se numa conversa nova o push funcionar, ótimo; se não, o caminho é o upload manual.

Regras de entrega combinadas:

- Mandar **só o arquivo que mudou** (normalmente só o `index.html`).
- A cada versão, subir o número (rodapé do menu e linha de log) e dizer ao usuário como conferir.
- Dar sempre o link pronto para abrir no Bluefy.
- Respostas curtas: ele lê no celular.

## 4. Bluetooth: o que foi descoberto e validado

A Bosch não tem API pública para essas trenas. O protocolo ("MT protocol") foi levantado pela comunidade (projetos de código aberto para GLM 50C / 50-27 / 100). O que está em uso e **funcionou com a trena real** no iPhone/Bluefy:

- Serviço GATT: `02a6c0d0-0451-4000-b000-fb3210111989`
- Característica (escrita + indicação): `02a6c0d1-0451-4000-b000-fb3210111989`
- Alternativas tentadas como reserva: serviço `0000fde8-0000-1000-8000-00805f9b34fb`, característica `02a6c0d2-…`
- Depois de assinar as indicações, escrever `C0 55 02 01 00 1A`. Sem isso a trena não envia as medidas.
- Cada medida chega como `C0 55 10 06 .. .. .. [float32 little-endian nos bytes 7 a 10] …`. O valor é a distância em **metros**. Exemplo real: `c0 55 10 06 08 54 05 6f 81 04 3f …` = 0,5176 m.
- O byte 5 funciona como contador. O app ignora mensagem repetida comparando "byte 5 + valor".
- Disparo remoto: escrever `C0 56 01 00 1E`. Pela documentação da comunidade, o 1º envio liga o laser e o 2º mede. **Não confirmado pelo usuário** se funciona (é o botão "Medir").

### Particularidades do Bluefy (custaram três versões da página de teste)

- A lista de aparelhos é uma tela do próprio Bluefy; a página não consegue pôr busca nela. Aparelhos sem nome aparecem como códigos longos.
- O que resolveu: abrir a lista **filtrada pelo serviço da trena** (`filters: [{ services: [SVC_GLM] }]`). A trena anuncia esse serviço, então só ela aparece.
- O Bluefy rejeita promessas com valores que não são `Error` (texto solto ou `undefined`). Toda mensagem de erro passa por uma função que trata isso (`txtErro`).
- Não depender de `characteristic.properties` nem de `getCharacteristics()`: usar `getCharacteristic(uuid)` direto.
- Escrita: tentar `writeValueWithResponse`, depois `writeValue`, depois `writeValueWithoutResponse`, e guardar o método que funcionou.
- UUIDs sempre como texto completo (não usar o atalho numérico `0xfde8`).
- Antes de conectar: Bluetooth da trena ligado, MeasureOn fechado, Bluetooth permitido para o Bluefy nos Ajustes do iPhone.

O usuário confirmou "Funcionou" com a página de teste v0.3 e depois abriu o app v0.4. Não disse por qual dos três modos conectou (sinal da trena, nome ou "todos"); o padrão do app é o filtro pelo sinal.

## 5. Como o app funciona (v0.5)

### Uso

1. Desenhar o contorno do cômodo com o dedo, num traço só. As linhas ficam retas sozinhas; o que for desenhado bem inclinado fica inclinado.
2. A parede 1 (onde o traço começou) fica selecionada, em vermelho. Tocar em outra parede a seleciona.
3. Apertar o botão da trena: a medida entra na parede selecionada, o desenho se ajusta e a seleção pula para a próxima parede sem medida. Ao terminar o contorno, pula para o pé-direito.
4. "+ Desenhar": novo traço por cima. Fechado = forma no meio (pilar, quadrado). Aberto = parede interna; as pontas encostam na parede mais próxima.
5. Parede selecionada → "+ Porta" / "+ Janela" (entra no ponto tocado, com símbolo padrão) e "Espessura" (em cm; "Todas" aplica na forma inteira; 0 tira).
6. Porta/janela selecionada → "Larg." e "Canto" escolhem qual medida a trena vai preencher; "⇄ Canto" troca o canto de referência; "Inverter" gira a porta (4 posições).
7. "Inclinada" libera o ângulo de uma parede fora de esquadro: o ângulo passa a sair das medidas.
8. Também há: digitar medida, limpar, desfazer (40 passos), novo desenho, copiar lista de medidas, pé-direito, área e perímetro.

Sinais no desenho: `✓` medida real (3 casas), `≈` estimada (2 casas), `∠` parede inclinada, preto = medida, cinza = sem medida, vermelho = selecionada. Se as medidas não fecham, aparece uma faixa com a diferença em cm.

### Modelo de dados

```
sala = {
  formas: [ { pts: [{x,y}…], paredes: [ {tipo, med, esp, ab:[…]} … ], fechado } … ],
  pe: número | null,          // pé-direito (m)
  temEscala: bool             // falso até a primeira medida
}
```

- `formas[0]` é o contorno do cômodo (sempre fechado). As demais são desenhadas por cima.
- A parede `i` vai de `pts[i]` a `pts[i+1]`. Forma fechada tem n paredes; linha aberta tem n−1.
- Coordenadas em metros, eixo y para baixo (como na tela).
- `tipo`: `'h'` ou `'v'` (reta, presa ao eixo) ou `'i'` (inclinada, ângulo livre). `med`: medida real em metros ou `null`. `esp`: espessura em metros (0 = sem).
- Abertura: `{ tipo:'porta'|'janela', frac, larg, dist, ref:'a'|'b', giro }`. `frac` é a posição pelo toque (usada enquanto `dist` não foi medida); `dist` é a distância do canto `ref` (a = início da parede, b = fim) até a borda da abertura; `giro` 0–3 = dobradiça em A/B × abre para dentro/fora. Larguras padrão: porta 0,80 m, janela 1,20 m.
- Seleção: `{t:'parede', f, i, u}` | `{t:'ab', f, i, k, campo:'larg'|'dist'}` | `{t:'pe'}`.
- Gravação no aparelho: `localStorage`, chave `equiper-medicao-v1`. A função `normalizar` converte plantas salvas pela v0.4 (formato antigo `sala.pts` / `sala.paredes`). **Manter essa compatibilidade em qualquer mudança de formato.**

### Do traço à planta (`processar`)

1. Simplificação Ramer–Douglas–Peucker.
2. Fecha o traço se início e fim estão próximos (no primeiro desenho, sempre fecha).
3. `limpar` / `limparAberto`: remove cantos que são linha reta (< 16°) e lados curtos demais (tremor).
4. `tirarChanfros`: lado inclinado curto entre uma parede horizontal e uma vertical é canto arredondado do traço, vira um canto só.
5. Funde paredes seguidas de mesma direção.
6. `classificar`: até 20° do eixo é reta. Lado curto entre duas paredes paralelas é perpendicular a elas; outros lados curtos têm tolerância de 32°.
7. A parede 1 é a que contém o ponto onde o traço começou.
8. Primeiro desenho: escala provisória (maior dimensão = 5 "m"). Desenhos por cima: convertidos pela vista atual (tela → modelo).

### Ajuste das medidas (`ajustar`)

*(Descrição da v0.5. O ajuste de hoje está na seção 11: cantos Esquadro/Presumido/Livre na v1.0 e a ordem das medidas na v2.6.)*

Mínimos quadrados não lineares (Levenberg–Marquardt, jacobiano numérico) sobre as posições dos vértices, com `pts[0]` fixo. Resíduos por parede:

- parede reta: componente fora do eixo, peso 30;
- medida real: (comprimento − medida), peso 30;
- sem medida: (comprimento − comprimento atual), peso 0,3;
- inclinada: desvio do ângulo atual, peso 0,3.

Consequências: o polígono está sempre fechado; uma parede inclinada sem medida é deduzida das outras; medidas incompatíveis com paredes a 90° viram um compromisso, e `desvioDe` informa o erro de fechamento real (quanto sobra colocando as medidas exatas nos eixos).

- A **primeira medida** só dá escala: multiplica todas as formas pelo fator.
- Ao recalcular o contorno, as formas internas mantêm a posição relativa (pela caixa do contorno) e as linhas abertas voltam a encostar nas paredes (`grudarPontas`). Forma fechada interna cresce em torno do próprio centro.

### Tela

- SVG redesenhado por inteiro a cada mudança; a vista se ajusta sozinha ao tamanho da planta.
- Espessura: no contorno e em formas fechadas vai para fora, com cantos em meia-esquadria; em linha aberta fica centrada.
- Número da parede e cota procuram um trecho livre da parede, sem cair sobre porta ou janela. Em forma pequena, a cota só aparece no lado selecionado.
- O painel de baixo tem **altura fixa** (duas filas de botões) para o desenho não pular quando a seleção muda. Não quebrar isso.
- Identidade visual Equiper: preto para estrutura, branco de fundo, cinza para secundário, vermelho só como destaque e ação; linha vermelha sob o cabeçalho. Aparência no estilo iOS (cartões brancos, cantos suaves, bordas finas).
- Tudo em português do Brasil, vírgula decimal.

### Ganchos de teste

`window.__app` expõe `processar`, `ajustar`, `receberMedida`, `estado`, `desenhar`, `modoDesenho`, `tocar`, `selecionar`, `abertura`, `espessura`, `inverter`, `outroCanto`, `desfazer`, `limpar`, `abGeo`, `texto`. São usados só nos testes e não atrapalham o uso.

## 6. Como foi testado (e como testar as próximas versões)

O Claude não tem como testar com a trena nem com o dedo num iPhone. O que foi feito a cada versão:

- **Geometria, em Node:** o `<script>` é extraído do HTML e executado com um DOM de mentira. Traços à mão são simulados (polígono amostrado a cada poucos pixels, com ruído, começando no meio de um lado e passando do fim). Casos: retângulo, L, trapézio com parede inclinada deduzida, a forma de 8 paredes da foto do MeasureOn, retângulo fora de esquadro corrigido com "Inclinada", 300 contornos aleatórios, 200 quadrados e 200 linhas por cima, porta/janela/espessura, desfazer, recarregar e abrir planta salva pela v0.4. Tudo passando na v0.5.
- **Bluetooth, simulado:** um `navigator.bluetooth` falso que imita o Bluefy (sem `properties`, sem `writeValueWithResponse`, erros como texto) e entrega mensagens no formato real.
- **Tela:** Playwright com o Chrome do ambiente, em 390×700, desenhando com o mouse e conferindo capturas.

Com a trena e o iPhone de verdade, o teste é sempre do usuário.

## 7. O que ainda não foi confirmado em obra

- Se o reconhecimento do traço com o dedo acerta o número de paredes no uso real.
- Se o botão "Medir" dispara a trena pelo celular.
- Se a trena manda alguma mensagem extra (por exemplo ao ligar o laser) que o app possa confundir com medida. Na página de teste não apareceu nada estranho.
- A v0.5 inteira (desenhar por cima, espessura, porta e janela) só foi testada em simulação.

## 8. Limitações conhecidas da v0.5

- A **posição** das formas desenhadas por cima vem do desenho, não de medida. Os lados ficam exatos; a distância até as paredes é aproximada.
- Porta e janela têm largura e posição, mas não têm altura nem peitoril.
- Não dá para arrastar cantos nem corrigir um traço mal reconhecido: é preciso desfazer e desenhar de novo.
- Um cômodo por vez.
- A área é a do contorno, sem descontar formas internas.
- Sem exportação além de "Copiar medidas" (texto).

## 9. Próximos passos (em aberto, a combinar com o usuário)

1. **Amarrar a forma do meio por medida**: distância até duas paredes. Foi o próximo passo sugerido ao final.
2. **Vista em corte**: pé-direito, altura e peitoril de janela, altura de porta, outras alturas. É o requisito original ainda não atendido.
3. Arrastar cantos e corrigir o desenho sem refazer.
4. Medir diagonais, para cômodos com várias paredes inclinadas.
5. Vários cômodos no mesmo levantamento.
6. Exportar em PDF no padrão visual da Equiper, e em DXF.
7. Resolver a conexão do GitHub para o Claude publicar sozinho.

A ordem depende do que o usuário relatar depois de usar em obra. Antes de construir o item seguinte, vale perguntar como a v0.5 se comportou.

## 10. Linha do tempo da conversa (11/12/2026)

1. Pedido inicial: um app como o MeasureOn, com paredes inclinadas e planta + corte. Pesquisa mostrou que não há API oficial, mas há protocolo levantado pela comunidade.
2. O usuário mandou a foto da etiqueta da trena (GLM 50-27 CG). Decisão: pular o app da Bosch e falar direto com a trena por Web Bluetooth. Entregue a página de teste v0.1.
3. Publicação: o Claude não conseguiu gravar no GitHub; o usuário criou o repositório `Trena-` na conta projetosequiper e publicou sozinho.
4. v0.1 deu "Não deu certo: undefined" no Bluefy. v0.2: erros detalhados e código tolerante ao Bluefy. v0.3: lista filtrada pelo sinal da trena e busca por nome. **Funcionou.**
5. v0.4 (`index.html`): desenho da planta à mão livre com a medida entrando na parede selecionada. Publicada; o usuário abriu por engano o endereço antigo (`trena.html`), depois abriu o certo e confirmou.
6. v0.5: desenhar por cima, espessura de parede, porta e janela. Publicada pelo usuário e conferida no ar; teste em obra pendente.
7. Pedido deste documento, para continuar em outra conversa.
8. 12/12/2026: v1.0 completa (seção 11), publicada pelo Claude Code.


## 11. v1.0 (12/12/2026): o que mudou

Feita a partir de uma conversa no Claude Code (Windows, pasta `C:\Equiper\Sync_Claude_Equiper\Medição`, clone do repositório). O usuário pediu, e foi feito tudo de uma vez (v0.6 a v1.0):

- **Vistas numeradas:** abas "① Planta baixa", "② Corte 1", "③ Corte 2"… A bola sob cada desenho tem o número sequencial do desenho; a linha de corte na planta mostra a mesma bola.
- **Editar arrastando:** arrastar os nós da forma selecionada (com lupa e ímã que alinha com outros nós); arrastar a parede selecionada (move paralela); "+ Nó" divide a parede onde foi tocada; "Apagar nó" junta. Forma já definida pelas medidas volta ao lugar.
- **Esquadro por canto:** cada canto é Esquadro (90° travado, conferido), Presumido (padrão, cede às medidas) ou Livre. "Todos 90°" trava todos de uma vez. Diagonais de canto a canto.
- **"Falta medir":** selo no canto do desenho conta o que falta (graus de liberdade só com medidas e cantos travados) e leva ao próximo item. A trena segue essa fila sozinha.
- **Tipos de ambiente:** genérico, sauna seca, sauna úmida, piscina, cisterna, depósito/casa de máquinas. Mudam ferramentas, alturas e cálculos.
- **Piso elevado / rebaixo / níveis e rampas** (regiões de nível desenhadas com o dedo).
- **Sauna:** banco aberto ou fechado (fechado desconta do volume; 1 ou 2 níveis), aquecedor, saída de vapor, entradas/saídas de ar. Volume corrigido = volume + fator × m² de vidro/pedra/alvenaria. **Fator padrão 1,2 m³/m², a confirmar no catálogo do fabricante** (pergunta ao usuário ainda sem resposta).
- **Portas e janelas:** altura, peitoril, tipo de abertura, folha (maciça, veneziana, vidro, mista), material, 1 ou 2 folhas, códigos P1/J1, quadro de esquadrias. Porta de depósito nasce veneziana; de sauna, vidro.
- **Cisterna:** tampa simples ou dupla (retangular ou redonda) com o vão e a distância até cada parede, que dão o tamanho da cisterna (desde a v3.0); altura total (do piso até embaixo da laje, sem o pescoço), profundidade útil (do piso até o extravasor), pescoço (da boca da tampa até embaixo da laje) e ressalto da boca sobre o piso externo (desde a v3.1); laje e nível da água opcionais; entrada, extravasor, saída, dreno. Volume total, útil e atual em litros.
- **Piscina:** ralos de fundo, retorno, hidro, aspiração, ladrão, coadeira, refletor, nivelador, cascata, escada. Profundidade, nível d'água (ou o ladrão mais alto), níveis/rampas, volume em litros. Conferência com a NBR 10339 (ralo único, 1,5 m entre ralos, coadeiras e retornos por área/volume, profundidade de retornos e aspiração), escrita com palavras próprias.
- **Outros:** pilares/muretas amarrados por medida às paredes, vigas, parede curva (corda + flecha), círculo (diâmetro), fotos presas a um ponto da planta (guardadas no IndexedDB), notas.
- **Levantamento (≡):** cliente, obra, endereço, data, técnico, observações; vários ambientes; vários levantamentos guardados no aparelho.
- **Exportar:** resumo, PDF (gerador próprio: capa/resumo, planta e cortes em escala-padrão com carimbo Equiper, dados, fotos), DXF R12 em metros com camadas, texto, backup .json (com fotos) e importação.
- **Uso sem internet:** `sw.js` (segundo arquivo do site). Pode não funcionar no Bluefy; no Safari/Chrome funciona.
- **Botão de versão:** redondo, no alto; busca atualização no site.

### v1.1 (12/12/2026)

"Novo desenho" virou **"Apagar desenho"**: apaga na hora (planta, cortes, itens) e mostra um aviso com o botão **Desfazer** por 8 segundos. O botão Desfazer de baixo também traz de volta.

### v1.2 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v1.1 publicada. **Só o `index.html` mudou** (o `sw.js` continua o da v1.1). Como essa conversa não consegue publicar, o usuário sobe o arquivo à mão no GitHub; **o clone local do Claude Code precisa de `git pull` antes do próximo `git push`**, senão a v1.2 é sobrescrita.

- **Zoom do desenho:** pinça com dois dedos, botões ⤢ − + no canto de baixo do desenho e roda do mouse. Com zoom, arrastar um dedo no vazio anda pelo desenho (no modo de desenhar, usar dois dedos). O zoom multiplica o enquadramento automático (`zoomV = {k, dx, dy, chave}`, aplicado em `aplicarZoom` logo depois de `enquadrarPlanta/Corte`); textos e alvos de toque não crescem, então os detalhes ficam mais fáceis de tocar. Zera ao trocar de aba ou de ambiente. PDF e DXF não dependem do zoom. O título da vista some enquanto há zoom.
- **Porta espelhada nos dois sentidos:** com a porta selecionada, o painel ganhou ⇄ (lado da dobradiça, bit 1 de `giro`) e ⇅ (abre para dentro ou para fora, bit 2). Os mesmos dois botões estão em Detalhes, no lugar do antigo "Inverter o lado de abrir". Porta de correr e pivotante também espelham.
- **Banco de sauna a partir das linhas desenhadas:** linha reta aberta de um trecho, em ambiente que aceita banco, mostra o botão **"Virar banco"** (painel e Detalhes). O app acha a parede em que o banco encosta (`paredeDoBanco`: entre as paredes paralelas, a de menor salto no caminho parede → frentes de banco/outras linhas → esta linha) e cria o item Banco nessa parede. Duas linhas paralelas da mesma parede entram juntas e viram banco de 2 níveis; linha nova na frente de um banco de 1 nível vira o 2º nível. A distância do desenho fica só como estimativa para desenhar (`profEst`, `prof2Est`, `compEst`); **só medida real entra no volume**, e o aviso de banco fechado sem medida continua.
- **Aberto / Fechado no painel:** com o banco selecionado, um botão alterna na hora (e avisa o efeito no volume). Banco novo nasce aberto em sauna seca e fechado nos outros ambientes.
- **Sauna a vapor:** "Saída de vapor" passou a se chamar **"Entrada de vapor"** (sigla EV; a chave interna continua `gerador`). Tem **bitola do tubo** (`bitola`, em polegadas, lista `BITOLAS`), escolhida no botão "Bitola ?" do painel ou em Detalhes; aparece na planta, no texto e no PDF. O resumo avisa se a sauna a vapor não tem entrada de vapor marcada ou se falta a bitola. Os outros pontos de tubulação (água, ralos, bocais da piscina, pontos da cisterna) também aceitam bitola (`tubo: 1` no catálogo `ELEM`).
- **Cisterna:** o pescoço já existia desde a v1.0 (campo "Pescoço" nas alturas, pedido na fila "Faltam" e desenhado no corte junto com a tampa); nada mudou.

Testes da v1.2 (Chrome sem interface, tela de 390 px, toques simulados): roteiro só com recursos antigos comparado entre v1.1 e v1.2 (planta, DXF, PDF e cálculos iguais; a única diferença é o aviso novo da sauna a vapor); zoom por botão, pinça, roda e arrasto; espelhos da porta nos quatro tipos; linhas viram banco (1 nível, 2 níveis de uma vez, 2º nível depois, trecho parcial com medida), desfazer, recarregar a página; volume com banco aberto, fechado sem medida e fechado medido (2,4 × (0,50 × 0,90 + 0,45 × 0,45) = 1,566 m³ descontados); bitola da entrada de vapor; exportação igual com e sem zoom. **Ainda não testado no aparelho** (pinça no Bluefy).

### v1.3 (12/12/2026)

Também feita na conversa do claude.ai, em cima da v1.2. **Só o `index.html` mudou.** Vale o mesmo aviso: `git pull` no clone local antes do próximo `git push`.

- **Equipamentos Incisor / Namarra (catálogo `EQUIP`):** geradores de vapor Hot Max 6 e 9 kW, Hot Max Pro 12, 15 e 18 kW, Hot Max Extreme 21, 24, 27, 33 e 36 kW; aquecedores Hot Dry Pro 6, 9 e 12 kW e Hot Dry Extreme 15, 18 e 24 kW. Cada modelo tem A (frente) × B (profundidade) × C (altura), saída de vapor e o volume máximo da cabine em região fria ou inverno e em região quente. Fontes: prints do site incisor.com.br mandados pelo usuário (Hot Max e Hot Max Pro completos; dimensões de Extreme e Hot Dry) e os manuais em PDF do fabricante. **A confirmar** (`ok: 0` no catálogo, asterisco na tela): faixas de volume do Hot Max Extreme (29/37, 37/41, 41/47, 47/56, 56/61 m³) e do Hot Dry Pro (5/10, 10/15, 15/22 m³), lidas do texto dos manuais; **faltam** as faixas do Hot Dry Extreme. O manual do Hot Max dá A = 57 cm para 6 e 9 kW e o site dá 60 cm: ficou o do site.
- **Volume corrigido pela regra do fabricante:** cada m² de **vidro** (parede, porta ou janela) soma **2 m³**. O fator provisório 1,2 virou 2 (ambientes antigos com 1,2 migram sozinhos) e pedra, alvenaria e azulejo deixaram de somar (`NAO_ISOLADO = {vidro}`). Pendência antiga do fator: resolvida.
- **Indicação do modelo:** no botão "✓ n/N" do painel, o primeiro grupo mostra o volume para dimensionar, o clima da obra (`lev.cab.regiao`: 'q' quente, 'f' fria ou inverno) e o modelo indicado (menor modelo cuja faixa cobre o volume). Escolher grava `amb.equip`, aplica A, B, C nos itens do desenho e leva a bitola da saída de vapor para a entrada de vapor. O resumo, o texto e o PDF trazem o indicado e o escolhido; há aviso se o escolhido não cobre o volume.
- **Equipamento em todas as vistas:** aquecedor (`aquecedor`) e o novo item **Gerador de vapor** (`maq_vapor`, sigla GE, em sauna a vapor, casa de máquinas ou genérico) são "caixas" (`caixa: 1`): retângulo com X na planta e, nos cortes, caixa cortada (com X) ou vista (contorno), na altura real. O gerador aceita "altura acima do piso" (opcional). O botão "Modelo ?" do painel troca o modelo do item.
- **Conferência de obra (`CONF` por tipo de ambiente, respostas em `amb.conf`, observações em `amb.confObs`):** tensão, pontos de água e esgoto, distâncias, local do comando etc. Respostas por botão (com "N/A"), número ou texto. Sai no texto e no PDF, com "?" no que ficou sem resposta. Lista inicial proposta pelo Claude: o usuário ainda vai revisar os itens.
- **Som a cada medida** (preferência `equiper-som` no localStorage: off, bipe, voz): bipe agudo duplo quando a medida entra, grave quando fica sem destino, três notas quando a fila acaba; "Voz" fala o item e a medida (síntese de voz do navegador; se não houver, cai no bipe). O áudio só é liberado depois de um toque na tela. Ajuste em "⋯ Trena e ajuda".
- **Fotos com cotas e setas (`foto.riscos`, coordenadas de 0 a 1):** editor em tela cheia (botão "Riscar" com a foto selecionada): cota (seta dupla com medida), seta com texto, traço livre e texto. Com uma cota selecionada ou vazia, a medida da trena vai para ela; medida recebida antes fica guardada para a próxima cota. As anotações são queimadas na imagem ao ver a foto e no PDF (`fotoRiscada`).

Testes da v1.3 (Chrome sem interface, 390 px): sauna a vapor 2,40 × 2,00 × 2,10 com porta de vidro (13,44 m³ → Hot Max 9 kW em região quente, Hot Max Pro 12 kW em região fria; bitola 3/4" na entrada de vapor); casa de máquinas com o gerador em planta e dois cortes; sauna seca com aquecedor; conferência (botões, número, N/A, texto exportado); som (estado do áudio e tipo de aviso); editor de foto (cotas com a trena antes e depois de riscar, seta, traço, texto, desfazer, salvar, PDF de 3 ambientes com foto anotada); recarregar a página; roteiro antigo comparado com a v1.2 (planta e DXF iguais; mudam só o fator do vidro e as linhas novas). **Ainda não testado no aparelho:** som e voz no Bluefy, editor de foto com o dedo.

**Ficou de fora, aguardando decisão do usuário:** mandar o levantamento direto para o escritório (precisa de um banco na nuvem: qual projeto Firebase e quem pode ler).

### v1.4 (12/12/2026)

Feita no Claude Code (Windows), em cima da v1.3 trazida do GitHub (`git pull`). Mudaram `index.html`, `sw.js` (só o nome do cache) e este arquivo.

- **Banco na planta em vista, não em corte:** o banco fica abaixo do plano de corte da planta, então não leva hachura diagonal. Aberto = ripas paralelas à parede; fechado = tampo cinza claro; cada nível com o seu contorno; rótulo com as alturas (`h 0,90 / 0,45`). O desenho é recortado pelas paredes vizinhas nos cantos convexos (antes as ripas passavam por fora da sala em cantos fora de esquadro). No corte, banco cortado continua hachurado.
- **Entrada de vapor (`gerador`): onde fica** (`pos`): em nicho na parede (padrão para as novas; larg., alt. e prof. do nicho opcionais, desenhado dentro da espessura da parede, tracejado), sob o banco (afastamento opcional; círculo tracejado embaixo do banco) ou na face da parede (as antigas ficam assim).
- **Aquecedor e gerador de vapor (itens em caixa):** afastamento da parede de trás (`afast`, opcional, medível) e ângulo com a parede (`ang`, graus, com sinal; botões 0/15/30/45/60/90°, campo livre e "girar para o outro lado"). Com ângulo, o afastamento vale para o ponto mais próximo da peça e a distância do canto vale para a peça antes de girar (`quadCaixa`, usada na planta e no corte).
- **Piso da sauna (`amb.piso = {mat, sent, desn}`):** material (cerâmica/porcelanato, pedra, estrado de madeira, madeira, outro) e posição em relação ao piso de fora (mesmo nível, mais alto, mais baixo) com o degrau medível ("Degrau piso" nas alturas). O corte mostra o piso de fora do outro lado das paredes; sai no texto e no PDF. O pé-direito continua medido do piso de dentro.
- **Caimento do forro (`forro.pct`):** sauna a vapor nasce com forro inclinado de 10% (também ao trocar o tipo para sauna a vapor). Em Alturas: parede para onde cai (lista das paredes) e caimento em %. Se o pé-direito mínimo for medido, a medida manda (e o app mostra o caimento real). Seta "forro cai 10%" na planta; corte e volume seguem o caimento.
- **Porta maciça com visor de vidro** (folha `visor`, campos `vlarg` e `valt`): padrão das portas novas de sauna seca (madeira). Só o vidro do visor entra no volume teórico; até medir, usa 0,25 × 0,60 m. O visor aparece na vista da porta no corte.
- **Painel da sauna:** grade com Planta (área), Vidro (m²), Volume e Teórico (volume + 2 × área de vidro). "Volume corrigido" passou a se chamar **volume teórico** em todo o app, no texto e no PDF, que também ganhou a linha "Área de vidro".
- **PDF sem folha quase vazia:** o texto continua até o pé da folha, na faixa à esquerda do carimbo (antes parava na altura do carimbo e sobrava uma linha para a folha seguinte).
- **Correção:** depois de digitar num campo de uma folha (ex.: espessura) o primeiro toque num botão da mesma folha se perdia ("Usar esta espessura em todas as paredes" só funcionava na segunda vez). A folha agora não é remontada ao sair da caixa de texto (`semRemontar`/`adiarFolha`).

Testes da v1.4 (navegador do Claude Code, 375 px): sauna seca em trapézio com banco aberto de 2 níveis e banco fechado (recorte nos cantos), aquecedor a 30° com afastamento, porta com visor (vidro 0,18 m²), piso 0,12 m acima; sauna a vapor 2,40 × 2,00 × 2,30 com caimento 10% (mínimo 2,06 m, volume 9,92 m³ conferido à mão, teórico 12,58 m³), entrada de vapor sob o banco e em nicho; cortes das duas; folhas de Detalhes e Alturas; espessura em todas as paredes no primeiro toque; PDF de 6 ambientes (texto ao lado do carimbo). **Ainda não testado no iPhone.**

### v3.28 (17/12/2026): catálogo do Revit (etapa 1 do caminho Revit ⇄ app)

Feita no chat do Claude (nuvem), em cima da v3.27 (commit 14a63aa), junto com o pacote AutomacoesRevit2025 v914, que ganhou o botão "Catálogo para o app" (aba Equiper EL, painel "App Medição").

- **Arquivo** (formato `equiper-catalogo-revit`, versão 1, gravado pelo Revit): `{ formato, versao, pacote, projeto, gerado, itens: [ { grupo, categoria, cat, familia, tipo, hosp, larg?, alt?, esp? } ] }`. `grupo`: tomada, interruptor, luminaria, quadro, dados, porta, janela, peca_sanitaria, equipamento, registro, eletroduto, eletrocalha, parede, laje, tubo. `hosp`: parede, piso, teto, telhado, face, hospedeiro, plano, nivel, dois_niveis, linha, sistema, outro. Medidas em metros (porta e janela: largura e altura; parede e laje: espessura).
- **Importar:** Exportar → grupo "Catálogo do Revit" → "Importar o catálogo" (input `#arqCatalogo`, `aoImportarCatalogo`, `importarCatalogoTexto`). `normalizarCatalogo` lê só o que entende (textos até 200 letras, medidas positivas), tira repetidos, recusa arquivo sem itens válidos e avisa quando é um backup de levantamento. Versão de formato maior que 1: lê assim mesmo e avisa para atualizar o app.
- **Guardado só no aparelho:** `localStorage['equiper-catalogo-revit']` (`lerCatalogo`). Não entra no levantamento, no backup, no PDF nem no ERP (o repositório é público). Importar outro troca o anterior; "Apagar o catálogo" pede um segundo toque.
- **Mostrar:** descrição (projeto, número de itens, quando foi gravado no Revit, versão do pacote), resumo por grupo e "Ver o catálogo" (folha com os grupos na ordem e cada item como "família · tipo · onde se apoia · medidas"); grupo desconhecido vai em "Outros".
- Hooks novos para teste: `window.__app.catalogo` (`ler`, `importar`, `ver`, `resumo`, `linha`). Ajuda: parágrafo "Catálogo do Revit". Nada mudou no bloco do ERP nem nos dados dos levantamentos.

Testes (Chrome do ambiente do Claude, 390 px): t58 (29 verificações, com um catálogo gerado pelo próprio código do pacote v914) e todas as séries anteriores sem falha; levantamento antigo idêntico ao da v3.27. **Não testado no iPhone nem com um arquivo gravado de verdade pelo Revit.**

**Próximas etapas (não feitas):** escolher no app a família e o tipo de cada ponto (padrão por tipo de ponto, troca ponto a ponto em "Detalhes") e o comando do Revit que importa o levantamento como elementos nativos (pergunta quais plantas, casa dois cantos, prévia antes de criar).

### v3.27 (17/12/2026): tomada de piso

Feita no chat do Claude (nuvem), em cima da v3.26 (commit 5dcfe72). Pedido do usuário ("as tomadas são na parede, salvo as tomadas de piso que são no piso"; "pode colocar as tomadas de piso").

- **Item novo** `tomada_piso` em `amb.elems` (como a luminária de teto: `x`, `y`, amarração `am` em duas paredes), com `cx` ('4x2' | '4x4'), `uso` ('tue' ou ausente), `apar`, `circ`, `pot`. Entra na **mesma numeração** das tomadas de parede (TUG1… / TUE1…: `ehTom`, `sigEl`).
- **Marcar:** "+ Adicionar" → Elétrica → "Tomada de piso"; toque no piso. No painel de marcar: botão TUG/TUE, caixa e "Circuito…".
- **Símbolo** (`desenharTomadaPiso`, camada ELETRICA): o triângulo da tomada dentro de um quadrado (cheio na TUE). Rótulo como o das outras ("TUG3 -5- 100VA 4x2").
- **Eletroduto:** a ponta liga na tomada de piso como nos outros pontos; embutido no piso chega direto (sem trecho de subida: `quedaCx` com folga de 12 cm); vindo do teto, desce até o piso.
- **Texto e resumo:** "TUG3 Tomada de piso (piso): circuito 5, 100 VA, caixa 4x2…"; no resumo "1 TUG de piso" (a TUE de piso soma nas TUE).
- **3D e IFC:** tampa da caixa rente ao piso (tamanho da placa 4x2 ou 4x4); `IfcFlowTerminal` + `IfcOutletType` POWEROUTLET, tipo "TUG de piso · caixa 4x2", propriedade Nível = "Piso".
- Nada mudou no bloco do ERP nem nos dados dos levantamentos existentes.

Testes (Chrome do ambiente do Claude, 390 px): t57 (23 verificações: marcar, numeração, TUE, detalhes, eletroduto no piso ligado, texto, DXF, 3D, IFC validado no IfcOpenShell) e todas as séries anteriores sem falha; levantamento antigo idêntico ao da v3.26 (DXF, PDF, SVG, painel, cálculos). **Não testado no iPhone.**

### v3.26 (17/12/2026): nomenclatura típica nos pontos elétricos

Feita no chat do Claude (nuvem), em cima da v3.25 (commit 94a3433). Pedido do usuário: "os pontos elétricos sigam a nomenclatura típica"; a proposta foi mostrada na conversa e aprovada.

- **Códigos** (`sigEl`, `codigosEl`, dentro de `codigos()`): tomada de uso geral **TUG1…**, de uso específico **TUE1…** (`tomada.uso = 'tue'`, com `apar`, o aparelho: "TUE1 AC"); o antigo `ponto_forca` continua lendo e exportando, mas sai como TUE (mesmo triângulo da tomada) e saiu do menu, que ganhou "TUE (uso específico)"; interruptor leva a sigla no lugar do número (`rotuloS`): **S, S2, S3** pelas teclas, **S3w** paralelo e **S4w** intermediário (`tint` 'p' | 'i'; simples não grava nada), com as letras do que comanda (`cmd`: "Sa", "S2ab", "S3w a"); luminária de teto e arandela **L1…** com a letra de comando (`cmd`); quadro **QDC** quando é um só, QDC1… quando há mais, ou o nome dado (`nome`).
- **Circuito e potência:** `circ` (texto; sai entre traços: "-3-") e `pot` (número; VA na TUG, W na TUE e na luminária: `unPot`). Rótulo na planta (`rotuloPontoEl`): "TUG1 -3- 100VA 4x2", "TUE1 AC -6- 1500W 4x2", "L1 a -1- 100W".
- **Onde informar:** em "Detalhes" do ponto (`detalhesEl`: uso, aparelho, tipo do interruptor, comanda, letra de comando, nome do quadro, circuito, potência) ou antes de marcar, no painel do modo de marcar: botão "Circuito…" (`folhaDadosCarimbo`; o botão passa a mostrar o que está valendo, ex.: "-3- 100VA") e, no interruptor, o botão da sigla (S → S3w → S4w). Os dados do modo entram em cada ponto marcado até trocar (`iniciarEl`).
- **"Marcar ▾"** (no painel de um ponto, com o modo de marcar ligado) agora volta para o painel de marcar em vez de abrir a lista de tipos; a lista abre pelo primeiro botão desse painel.
- **Texto e resumo:** descrição com uso, aparelho, tipo do interruptor, comando, circuito e potência; "Elétrica: 3 TUG baixas, 1 TUE, …"; linha nova "Circuitos: -1- 2 pontos, 200 VA; -3- 1 ponto, 100 VA" (soma dos pontos com circuito informado, fora interruptores e quadro).
- **IFC:** nomes de tipo "TUG média · caixa 4x4", "TUE", "Interruptor paralelo 1 tecla · caixa 4x2"; propriedades novas Uso, Aparelho, Tipo de interruptor, Comando, Circuito, Potência e Unidade da potência.
- **Levantamentos antigos:** nenhum dado muda; só os códigos na tela e no texto (T1 → TUG1, I1 → S, LU1 → L1, PF1 → TUE1, QE1 → QDC). Nada mudou no bloco do ERP.

Testes (Chrome do ambiente do Claude, 390 px): t56 (34 verificações: modo de marcar com circuito/potência, TUE com aparelho, S/S2ab/S3w/S4w, luminárias, quadro com nome, Detalhes, texto, circuitos, IFC validado no IfcOpenShell com as propriedades novas), t54 atualizado para os códigos novos (135) e todas as séries anteriores sem falha; levantamento antigo sem pontos elétricos sai idêntico ao da v3.25 (DXF, PDF, SVG, painel, cálculos). **Não testado no iPhone nem no Revit.**

**Em discussão, nada feito:** levar o levantamento para o Revit como elementos nativos por um comando do add-in da Equiper (arquivo exportado pelo app; a exportação pergunta quais plantas vão; posição casando dois cantos; paredes, portas e janelas, pontos elétricos, eletrodutos e eletrocalhas, tubulação, caixas e bombas), com os pontos indo como famílias escolhidas num catálogo: um comando do Revit exporta a lista de famílias e tipos, o app importa e guarda só no aparelho (fora do repositório, que é público), e o arquivo exportado leva o nome exato da família e do tipo. O usuário aprovou o caminho do catálogo e pediu para **não executar ainda**. Observação dele: tomada é hospedada na parede, salvo a tomada de piso (que o app ainda não tem).

### v3.25 (17/12/2026): tomada apontando para fora da parede

Correção pedida pelo usuário ao ver a legenda: o triângulo com a ponta encostada na parede, que a v3.24 desenhava para a tomada, é o símbolo de **telefone** na NBR 5444; a tomada aponta para fora. Agora o traço sai da parede e chega no meio da base do triângulo, e a ponta fica para dentro do ambiente (baixa vazado, média com a metade cheia do meio da base até a ponta, alta cheio). Só mudou o desenho da tomada (`desenharPontoEl`) e o texto da ajuda; o resto é igual à v3.24. Testes: `t55.py` (orientação nas paredes de cima e da direita, traço no meio da base, metade cheia da média), `t54.py`, `t53.py`, `t52.py`; `reg.py` e `cis1.py` iguais à v3.24. A nomenclatura típica nos pontos, que estava em discussão, entrou na v3.26.

### v3.24 (17/12/2026): elétrica na planta — tomadas, interruptores, luminárias, eletrodutos e eletrocalha

Feita no chat do Claude (nuvem), em cima da v3.23 (commit 9282420). Pedido do usuário: pôr na planta os símbolos de luminária, tomada baixa, média e alta e interruptor; informar a caixa 4x2" ou 4x4" das tomadas e interruptores; luminária de teto ou arandela em caixa 3x3"; lançar eletrodutos de 1/2", 3/4", 1" etc.; e ter eletrocalha na biblioteca. Mudaram o `index.html` e o `sw.js`.

- **Catálogo:** `tomada` ganhou `nivel` ('baixa' | 'media' | 'alta') e `cx` ('4x2' | '4x4'); novo `interruptor` (sigla I, `teclas` 1 a 3, `cx`); `luminaria` (na parede) passou a se chamar **Arandela** (`cx` '3x3'); nova `luminaria_teto` (item de piso em `amb.elems`, amarrada a duas paredes como o ralo, `cx` '3x3', sigla LU como a arandela). Os pontos elétricos têm `ELEM[k].ele = 1` (com ponto de força e quadro).
- **Altura padrão** (`altPadraoEl`, NBR 5444): tomada baixa 0,30, média 1,30, alta 2,00; interruptor 1,10; arandela 2,20 (do piso até o centro da caixa). Altura em branco vale a padrão e não entra em "Faltam"; medida diferente aparece no rótulo ("T1 4x4 h 1,10"); a altura medida da tomada acerta o nível (abaixo de 0,80 baixa, até 1,65 média, acima alta). Ponto de antes da v3.24 (sem nível e sem caixa) continua pedindo a altura, com o texto de antes; o botão "Caixa ?" o atualiza.
- **Símbolos na planta** (`desenharPontoEl`, camada ELETRICA; rótulos em ELETRICA_TXT, escondidos na planta geral): tomada = triângulo ligado à parede por um traço (baixa vazado, média meio cheio, alta cheio); interruptor = bolinha cheia, uma por tecla; arandela = círculo com X ligado à parede; luminária de teto = círculo maior com X (`desenharLuzTeto`). Ponto de força e quadro seguem o desenho de antes. No corte, a caixa aparece no tamanho real (`placaEl`); no 3D e no IFC, o espelho da caixa (4x2 = 7,2 × 11,6 cm; 4x4 = 11,6 × 11,6; 3x3 = 10 × 10) e a luminária de teto como disco de 25 cm colado no teto.
- **Marcar tocando na planta** ("+ Adicionar" → grupo Elétrica; `modo = { t: 'el', tipo, nivel, cx, teclas }`): cada toque junto a uma parede (até 40 px) põe o ponto ali (`frac` pelo toque; a distância é medida do canto mais perto, `ref` a ou b); a luminária de teto vai em qualquer ponto dentro do ambiente. O modo continua (dá para marcar vários), o ponto novo fica selecionado no campo do canto, e tocar num ponto já marcado seleciona. Depois da medida, o app vai para o próximo ponto elétrico que falta (`proximoEl`) ou volta a marcar. Painel do modo: tipo ▾, caixa e teclas; painel do ponto: nível, caixa (e teclas) em botões. "+ Item" da parede também tem o grupo Elétrica.
- **Eletroduto e eletrocalha** são tubos (`amb.tubos`) dos sistemas novos `ele` (roxo, camada ELETRODUTO) e `cal` (cinza-azulado, ELETROCALHA), marcados `SIS_TUBO[s].el`: a mesma ferramenta, alturas, nós, saídas, arrastar, corte, 3D e IFC. A ferramenta guarda a família em `famTubo` ('h' ou 'e'); os padrões dos próximos ficam em `amb.tbe` (`tbp()` devolve `amb.tbe` na elétrica; `tbpH()` é o de antes). Bitolas do eletroduto: 1/2" a 4" (`DE_ELE`, diâmetro externo do rígido); eletrocalha em 16 tamanhos de 50×50 a 500×100 mm (`CALHAS`; `deTubo` devolve a altura dela e `largTubo` a largura). Botões "No teto" (eletroduto: altura = pé-direito; eletrocalha: encostada no teto) e "No piso" (embutido, altura negativa, tracejado na planta como na NBR 5444). Sem registro. Numeração por família (`codTubo`): T1, T2… na hidráulica, E1, E2… na elétrica (levantamento só com hidráulica sai igual ao de antes). Eletroduto e tubo de água não se ligam nem servem de guia um para o outro.
- **Ligação no ponto:** a ponta do eletroduto que termina perto (26 px) de um ponto elétrico gruda nele e fica ligada (`lg0`/`lg1` com key 'e', por `pontosPecas`/`religarPecas`: medir ou arrastar o ponto leva a ponta junto). Do eixo do eletroduto até o centro da caixa ele desce, ou sobe (`quedaCx`): aparece no corte, no 3D, no IFC ("Descida até a caixa T1") e no comprimento; na luminária de teto, com o eletroduto no teto, não há descida.
- **Texto e resumo:** cada ponto com nível, teclas, caixa e "altura padrão"; seção "Eletrodutos e eletrocalhas" com os trechos ("no teto", "no piso"), as ligações ("liga em T1 (tomada média, caixa 4x4), desce 1,41 m até a caixa") e o total por bitola; no resumo, "Elétrica: …", "Caixas: …" e os metros de eletroduto e eletrocalha. A linha "Tubulação" do resumo conta só os tubos da hidráulica.
- **IFC:** tomada e ponto de força `IfcFlowTerminal` + `IfcOutletType` POWEROUTLET; interruptor `IfcFlowController` + `IfcSwitchingDeviceType` TOGGLESWITCH; arandela e luminária de teto `IfcFlowTerminal` + `IfcLightFixtureType` (DIRECTIONSOURCE / POINTSOURCE); quadro `IfcElectricDistributionPoint` (DISTRIBUTIONBOARD); eletroduto e eletrocalha `IfcFlowSegment` + `IfcCableCarrierSegmentType` (CONDUITSEGMENT / CABLETRAYSEGMENT; a eletrocalha com perfil em U aberto para cima, chapa de 3 mm); propriedades Nível, Caixa, Teclas e "Altura padrão (não medida)". Antes a tomada saía como `IfcBuildingElementProxy`.
- **DXF:** camadas ELETRICA, ELETRICA_TXT, ELETRODUTO e ELETROCALHA.
- **Também mudou:** no 3D, a plaquinha dos pontos na parede (tomada, ponto de água, entrada de vapor, grelha…) virou um objeto pintado depois das paredes e que some junto com a parede cortada (`daParede`); antes, longe do meio da parede, ela podia ficar escondida atrás da própria parede. O quadro elétrico sem altura medida passou a ser desenhado com o centro a 1,50 (antes 0,40) e, no corte, no 3D e no IFC, com a porta de 0,40 (ou a largura medida) × 0,45. No corte (aba do corte) não se desenha eletroduto: aparece um aviso (`tuboNoCorte`).

Testes: `t54.py` (134 conferências) sobre o `fix53.json`: marcar tomadas baixa, média (caixa 4x4) e alta, interruptor de 2 teclas, arandela, luminária de teto, quadro e ponto de força pela tela (toque de verdade), recusas (longe da parede, fora do ambiente), toque em ponto já marcado, medidas e o pulo para o próximo ponto, níveis e caixas pelos botões, símbolos e rótulos, eletroduto no teto da luminária à tomada (liga e desce 1,41 m), eletroduto no piso do quadro ao interruptor (sobe), eletrocalha 100×50, tubo de água ao lado sem ligação, texto e resumo, mexer e excluir a tomada ligada (e desfazer), painel e folha do eletroduto, ponto antigo, 3D, corte, DXF, PDF, planta geral, guardar e recarregar, e o IFC validado no IfcOpenShell (esquema, regras, atributos, volumes, classes, tipos, propriedades, perfil da eletrocalha). Todas as baterias anteriores passam (`t53` só trocou a contagem: a tomada agora é `IfcFlowTerminal`); `reg.py` e `cis1.py` saem iguais à v3.23; o IFC dos ambientes sem ponto elétrico sai igual ao da v3.23. Não testado no iPhone nem no Revit.

### v3.23 (16/12/2026): exportar IFC (BIM, Revit) — arquitetura e hidráulica

Feita no chat do Claude (nuvem), em cima da v3.22 (commit 5311d6d). O usuário perguntou se dava para exportar IFC além de PDF e DXF; propus duas etapas (arquitetura, depois hidráulica) em IFC 2x3, que é o que o Revit 2025 lê com menos problema, e ele pediu as duas. Mudaram o `index.html` e o `sw.js`.

- **Onde:** Exportar → Arquivos → “IFC deste ambiente (BIM, Revit)”, logo depois do DXF (só aparece com o ambiente desenhado). Abre a folha “Arquivo pronto” (`prontoParaCompartilhar`, tipo `application/x-step`, nome `<ambiente>.ifc`) com o resumo de `resumoIFC()`: o que vai, “Abra no Revit em Inserir → Vincular IFC” e os avisos (sem medidas; quantas medidas faltando entram com o valor de partida).
- **Gerador próprio, sem biblioteca:** `gerarIFC()` escreve o STEP (ISO-10303-21) IFC2X3, CoordinationView 2.0. `ifcNum` (real sempre com ponto, micrômetro), `ifcStr` (apóstrofo, barra e acentos em `\X2\hhhh\X0\`; o arquivo sai só em ASCII), `ifcGuid(semente)` (GlobalId de 22 letras tirado de um hash de `lev.id|amb.id|chave do elemento`: exportar de novo dá os mesmos ids, e o Revit, ao recarregar o vínculo, casa os elementos pelos ids). Metros; X = x do desenho, **Y = −y** (a planta sai como na tela, sem espelhar), Z = altura. Projeto (nome do levantamento) → terreno (endereço) → edificação (obra) → pavimento (nome do ambiente, elevação 0) → espaço (`IfcSpace` sem sólido: no Revit o IfcSpace vira um bloco de modelo genérico que tampa o ambiente; nome, áreas e volume vão em propriedades e em `BaseQuantities`). Os elementos ficam no pavimento (`IfcRelContainedInSpatialStructure`).
- **Geometria:** prisma vertical por elemento (`prisma`): com as alturas iguais em todos os pontos vira `IfcExtrudedAreaSolid` de perfil poligonal; senão (forro inclinado, rampa, viga debaixo do forro inclinado) vira `IfcFacetedBrep` fechado, com topo e fundo planos ou em triângulos (`triangular`, por orelhas). Caixa d'água: `IfcRevolvedAreaSolid` (base mais estreita, borda, tampa; diâmetro da base do catálogo quando há). Tubos e registros: cilindros (`IfcCircleProfileDef`) ao longo do eixo. Cores por item (`IfcStyledItem`; tubo na cor do sistema, laranja sem altura, vidro transparente).
- **Etapa 1, arquitetura:** paredes do contorno com a espessura informada (0,12 sem medida, como no 3D) para fora da linha medida e **cantos em meia-esquadria** (`paredesContornoIFC`/`cantosOffset`; canto muito agudo ou quase alinhado fica sem esquadria); parede curva em trechos; do piso (o menor nível encostado nela) até o teto, que segue o plano do forro inclinado (`zTetoPlano`, o `alturaForro` sem limitar ao contorno), ou na altura da meia parede/mureta (a céu aberto, todas). Vãos de portas e janelas: `IfcOpeningElement` atravessando a parede (`IfcRelVoidsElement`) com `IfcDoor`/`IfcWindow` dentro (`IfcRelFillsElement`; placa no meio da espessura, largura e altura nos atributos `OverallWidth/Height`); também nas paredes internas (o 3D não mostra). Formas por cima: fechada = pilar (`IfcColumn`) ou, se meia, mureta (`IfcWall`) em bloco; aberta = parede interna centrada na linha, um `IfcWall` por lado com meia-esquadria nos nós, e o trecho debaixo da laje apoiada para embaixo dela (como no 3D); parede do meio da cisterna. Piso (`IfcSlab` FLOOR) com o contorno de fora das paredes, 12 cm (20 cm em piscina e cisterna, como no corte); nível mais alto = bloco do piso até o nível; rebaixo = vão no piso e piso mais baixo; rampa inclinada; laje para a caixa (cota e espessura). Laje do teto 12 cm sobre o contorno de fora (inclinada no forro inclinado; não há a céu aberto nem na piscina). Cisterna: laje do pescoço (−pesc) até `zLajeTopo`, furada em cada tampa, pescoço de 10 cm até a boca (`IfcArbitraryProfileDefWithVoids`) e a tampa (3 cm). Vigas (`IfcBeam`) penduradas no teto. Bancos (`IfcFurnishingElement`; aberto = só o assento). Peças em caixa: louças `IfcFlowTerminal` + `IfcSanitaryTerminalType` (vaso TOILETPAN etc.), eletrodomésticos + `IfcElectricApplianceType`, aquecedor/gerador `IfcEnergyConversionDevice`, móveis `IfcFurnishingElement`. Pontos de parede: plaquinha de 2 cm (`IfcFlowTerminal` se é ponto de água/vapor/bocal, senão `IfcBuildingElementProxy`); ralos no piso.
- **Etapa 2, hidráulica:** caixas d'água (`IfcFlowStorageDevice` + `IfcTankType` PREFORMED, nome do catálogo), flanges (`IfcFlowFitting` + `IfcPipeFittingType` CONNECTOR, na altura da marcação, na bitola), bombas (`IfcFlowMovingDevice` + `IfcPumpType`), tubos (`IfcFlowSegment` + `IfcPipeSegmentType` “AF 1.1/2"” etc.; eixo a h + meia bitola, como no corte; meia bitola a mais nos nós para o canto fechar), subidas e descidas nos nós, prumadas (sobe 1 m; desce até −0,12, atravessando o piso), ligações entre tubos em alturas diferentes, registros (`IfcFlowController` + `IfcValveType`: gaveta e esfera ISOLATING, pressão REGULATING, retenção CHECK; corpo, haste e manopla como no 3D, na vertical também) e ventilação (tubo que sobe). Tubos, registros e flanges entram no `IfcSystem` do sistema (AF, AQ, REC, EXT, INC, AP, ES, GÁS), ligado à edificação.
- **Propriedades** (grupo `Equiper_Levantamento`, visível no Revit nos parâmetros IFC): comprimento, espessura, alturas, peitoril, bitola, sistema, volume e marca da caixa, marcações, alturas dos flanges e registros, e para cada medida um “… medida” Sim/Não: o que não foi medido sai com o mesmo valor de partida do 3D e fica marcado.
- **Refatoração:** as partes das peças em caixa (o `switch` de `peca` dentro de `construir3D`) passaram para `partesPeca(tipo, Q, zf, h, d)`, usada pelo 3D e pelo IFC. O 3D continua idêntico (o modelo de `construir3D` dos 5 ambientes de teste sai igual, byte a byte, na v3.22 e na v3.23).

Limites: um ambiente por arquivo (a planta geral, com os cômodos juntos, ainda não sai em IFC); no Revit o IFC vinculado vira geometria de referência (DirectShape): não são paredes, tubos ou famílias editáveis do Revit; portas e janelas são uma placa no vão; piso e laje do teto com espessura convencional; o banco e as peças são caixas simplificadas como no 3D. Não testado no Revit nem no iPhone.

Testes: `fix53.py` monta um levantamento com 5 ambientes (cobertura a céu aberto com muretas, laje para a caixa, 2 caixas Fortlev 1.000 L com flanges, Twin, 6 tubos com barrilete, saídas que descem, subida, ventilação, registros deitados e na descida, tubo sem altura; sala com pé-direito, paredes de 0,15 e 0,25, porta, janela, pilar, parede interna com porta, vaso, tomada, mesa, degrau, rebaixo, viga, ralo; sauna úmida com forro inclinado, banco de 2 níveis, entrada de vapor; cisterna com tampa e parede do meio; piscina com prainha e rampa) e grava `fix53.json`. `t53.py`, 121 conferências: botão e folha; arquivo igual ao exportar de novo (fora data e hora); só ASCII; número de atributos de cada entidade igual ao do esquema IFC2X3 (`conta53.py`); GlobalIds diferentes; validação do IfcOpenShell 0.9 com as regras EXPRESS sem erro; geometria de todos os produtos com volume; medidas (volume da parede com meia-esquadria e o vão, porta, janela, viga, lajes, rebaixo, caixas em cima da laje, flanges, barrilete, subida, prumada, ventilação, registros), planta sem espelhar, tipos, sistemas e propriedades. `t53b.py`, 29 conferências de casos de borda (contorno redondo, parede curva, parede interna em L, mureta fechada, ambiente sem medidas, sauna seca com banco aberto e aquecedor, tubo inclinado de 110 mm com registro). `ren53.py` desenha o IFC (z-buffer) para conferir a olho. `t52`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.22 e na v3.23.

### v3.22 (16/12/2026): botão “Foto” à vista, galeria e foto sem desenho

Feita no chat do Claude (nuvem), em cima da v3.21 (commit e7b822b). O usuário abriu o app num ambiente vazio e não achou onde pôr a foto: ela só entrava por “+ Adicionar” → Registro → Foto, com o ambiente já desenhado, e só pela câmera. Ofereci o botão à vista, sem exigir desenho e com galeria; ele aceitou. Mudaram o `index.html` e o `sw.js`.

- **Botão “Foto”** (`#btnFoto`, canto de baixo à esquerda da área de desenho, com o número de fotos do ambiente): aparece na planta e também no ambiente vazio; some enquanto há um modo ativo e nos cortes. Abre a folha **Fotos** (`abrirFotos`): “Tirar foto”, “Escolher da galeria” e as miniaturas das fotos do ambiente (tocar abre a folha da foto).
- **Galeria:** segunda entrada de arquivo, `#arqGaleria`, sem `capture` (a `#arqFoto` continua abrindo a câmera direto). “+ Adicionar” → Registro passou a ter “Tirar foto” e “Foto da galeria”.
- **Foto fora da planta:** a foto agora é gravada assim que é escolhida, com `foto.solta = true` (e `x`, `y` = 0, sem uso). Com desenho, o app entra no modo `foto` (`fotoPendente` passou a guardar o **id** da foto, não mais a imagem) e pede lugar e direção; “Cancelar” deixa a foto guardada fora da planta em vez de perdê-la. Sem desenho, ela fica só no ambiente. Depois, a folha da foto tem “Pôr na planta (lugar e direção)” (`porFotoNaPlanta`). Ao entrar na planta, `solta` é apagado.
- Foto `solta` não é desenhada, não entra no enquadramento da planta, não é alvo de toque nem de arrasto. `folhaFoto(k)` substitui o bloco da foto em `abrirDetalhes` e não depende da seleção (serve no ambiente sem desenho); `excluirFoto(k)`.
- **Texto e PDF:** `linhasFotos()` (tirado de `textoAmbiente`) lista também as fotos fora da planta (“Foto F2: fora da planta”; no ambiente sem desenho, “sem lugar na planta”) e passa a valer para ambiente sem desenho; no PDF, as fotos de um ambiente sem desenho também saem (antes o ambiente inteiro era pulado).

Limites: “Apagar desenho” continua apagando as fotos do ambiente; a foto fora da planta não tem lugar nem direção no relatório; a galeria depende do seletor de arquivos do navegador (no iPhone, o do sistema).

Testes: `t52.py`, 26 conferências (ambiente vazio: botão, galeria pelo seletor de arquivos, foto guardada, miniatura, editor e escala sem desenho, texto, PDF; depois de desenhar: a foto não mexe no enquadramento, “Pôr na planta” com lugar e direção mantendo a escala; foto nova + “Cancelar” fica fora da planta; excluir; reabrir). `t51`–`t33`, `t26`, `t25` passam (o `t50` depende de tempo no ajuste fino e pode falhar se rodar junto com outros; sozinho passa); levantamento antigo igual na v3.21 e na v3.22. Não testado no iPhone: falta confirmar no Bluefy que “Escolher da galeria” abre a galeria.

### v3.21 (16/12/2026): direção da foto na planta

Feita no chat do Claude (nuvem), em cima da v3.20 (commit 17df672). Ao pôr a primeira foto, o usuário estranhou que o app só pedia o ponto na planta: a foto tinha que ficar de onde foi tirada **e apontando para onde a câmera apontava**. Mudaram o `index.html` e o `sw.js`.

- **Modelo:** `foto.dir` = ângulo em radianos, nas coordenadas da planta, para onde a câmera apontava (vazio = não marcado; fotos antigas ficam como eram).
- **Pôr a foto:** depois de tirar, tocar de onde ela foi tirada e **arrastar o dedo para onde a câmera apontava** (prévia do cone enquanto arrasta; passos de 5°). Só tocar continua valendo: a foto entra sem direção. Em `aoMover`/`aoSoltar`, no modo `foto`, o arrasto do dedo deixa de deslocar a vista e passa `mira` para `colocarItem(p, mira)`.
- **Corrigir:** foto selecionada mostra uma alça (bolinha com seta; tracejada e com “?” enquanto não há direção) a 46 px do ícone (`alcaFoto`); puxar gira (`alcaEm` → arrasto `fotodir`, `dirDoDedo`). Arrastar pelo ícone continua mudando a foto de lugar. Folha da foto: “Tirar a direção”.
- **Desenho:** `desenharFotoPlanta` desenha o cone de visão (54° de abertura) saindo do ícone: translúcido na tela; no PDF e no DXF, só o contorno, na camada `FOTO`.
- **Texto:** `fotoOlha(o)` acha a primeira parede na frente da câmera (raio contra as paredes de todas as formas, menos as redondas) e `textoOlha` escreve “olhando para a parede 2”: aparece no painel da foto, no texto do levantamento (“Foto F1: olhando para a parede 2 · …”) e na legenda da foto no PDF.

Limites: a direção é aproximada (dedo, passos de 5°); não há inclinação para cima/para baixo; o cone tem abertura fixa (não é o campo de visão real da câmera); não aparece no corte nem no 3D.

Testes: `t51.py`, 20 conferências (sala 4,00 × 3,00; foto posta arrastando para a direita: lugar, direção 0°, parede a 2,00 m, painel, texto; alça girada 90°: parede a 1,50 m; desfazer; mover pelo ícone mantém a direção; foto só com toque fica sem direção e ganha pela bolinha “?”; PDF, DXF, reabrir). `t50`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.20 e na v3.21. Não testado no iPhone.

### v3.20 (16/12/2026): foto em escala (foto retificada por um retângulo medido)

Feita no chat do Claude (nuvem), em cima da v3.19 (commit 584e87a). O usuário perguntou se dava para fazer como o MeasureOn, que põe medidas na foto de forma a foto ficar em escala, como outra forma de documentação. O app já tinha foto com Cota/Seta/Traço/Texto e medida da trena na cota (“Riscar”); faltava a escala. Mudaram o `index.html` e o `sw.js`.

- **Como usar:** foto → “Riscar” → ferramenta **Escala**: aparece um retângulo azul tracejado com 4 cantos numerados. Arrastar cada canto para o canto de um retângulo de verdade que esteja na foto (porta, janela, a parede inteira, um azulejo grande); tocar num lado e medir com a trena (ou “Digitar”): a medida real entra no lado marcado e o app marca o outro; com as duas, a foto está em escala e a ferramenta volta para Cota. Daí em diante, cada cota riscada sem medida mostra a medida tirada da foto, em azul e com “≈” (`≈ 1,50 m`). Selecionar a cota e apertar a trena troca pela medida real (vermelha, sem “≈”), como antes. “Tirar a escala” remove.
- **Modelo:** `foto.ret = {q: [[x,y]×4], w, h}` (cantos em fração 0–1 da foto, em volta; `w` = lado 1–2 e 3–4, `h` = lado 2–3 e 4–1, em metros). Foto sem `ret` fica como era. O desfazer do editor passou a guardar `{r: riscos, q: ret}`.
- **Conta:** `homografiaFoto(ret)` resolve a homografia dos 4 cantos para o retângulo `w × h` (sistema 8×8, eliminação de Gauss com pivô; devolve nulo se os cantos estão cruzados/côncavos ou faltam medidas) e devolve uma função ponto da foto → ponto no plano, em metros (nula além do horizonte do plano). `distFoto(Hf, a, b)` é a distância no plano. Corrige a perspectiva: a foto não precisa ser de frente.
- **Cantos:** o canto pega a até 36 px do dedo e anda o que o dedo andou (não pula para baixo do dedo); a lupa (`edLupa`, aumento 2,6) mostra o ponto exato; arrastando devagar (menos de 40 px/s) o canto anda cerca de um terço do dedo, para o ajuste fino (ganho por velocidade, usando `ev.timeStamp`). A lupa também aparece ao riscar ou ajustar cota e seta.
- **Saída:** `desenharRiscos`/`fotoRiscada` desenham o retângulo de referência (`ref. 0,80 m`) e as cotas “≈” na foto do PDF e na exportada; o texto do levantamento diz “Foto F1: em escala (referência 0,80 × 2,10 m)”.

Limites (ditos ao usuário): vale só no plano do retângulo (o que está à frente ou atrás da parede sai errado); é precisão de foto, não de trena. Simulação com erro de dedo de 1,5 a 3 px da foto em cada ponto: referência grande (parede 5,00 × 2,80) dá erro típico de 1 a 2%; referência pequena (porta 0,80 × 2,10) dá 2 a 3% perto dela e 4 a 7% longe, com casos acima de 10%. Por isso o app avisa quando o retângulo é pequeno na foto (menos de 12% da área) e a ajuda recomenda o maior retângulo possível. Não corrige a distorção da lente (grande-angular). Não mede o que não está na foto; não liga a foto ao desenho.

Testes: `t50.py`, 24 conferências, com uma foto sintética (`gera_foto.py`: parede 5,00 × 2,80 em perspectiva, porta 0,80 × 2,10, janela 1,50 × 1,00, quadro 0,45 × 0,30): cantos arrastados até a porta, ajuste fino, duas medidas pela trena, cotas da janela, do quadro e da parede inteira saem com erro 0,0% (cantos exatos), trena substitui a cota, desfazer, Concluir guarda, texto, foto exportada, PDF, cantos cruzados sem escala, “Tirar a escala”. `t48`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.19 e na v3.20. Não testado no iPhone nem com foto de obra de verdade.

### v3.19 (16/12/2026): linha de alinhar ao arrastar o registro no corte

Feita no chat do Claude (nuvem), em cima da v3.18 (commits 9080165 e 8185c1b; o segundo é um commit vazio para republicar, porque a etapa de deploy do GitHub Pages falhou na primeira vez). O usuário gostou do registro na descida, mas faltava a linha de alinhar ao arrastá-lo no corte. Mudaram o `index.html` e o `sw.js`.

- No arrasto `tuboregv` (registro da vertical, no corte): a menos de 8 px da altura de outro registro que aparece no corte (da vertical ou deitado), o registro fica exatamente na altura dele (sem arredondar para o centímetro), aparece a linha-guia tracejada na horizontal e a lupa. Só alinha com alturas que cabem na vertical dele.
- `projRegsCorte` passa a listar também os registros deitados (`deitado: true`), só como alvo de alinhamento; eles não arrastam no corte.

Testes: `t48.py` ampliado, 25 conferências (registro arrastado de 1,00 até 5 px da altura do outro: linha-guia na altura do outro, lupa, fica em 0,60 exato; desfazer). `t47`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.18 e na v3.19. Não testado no iPhone.

### v3.18 (16/12/2026): registro na descida (e na subida) do tubo

Feita no chat do Claude (nuvem), em cima da v3.17 (commit 7e885de). O usuário quis pôr registro nos tubos que descem do barrilete e não havia como: o registro só entrava em trecho deitado e, no corte, as verticais não aceitavam toque. Mudaram o `index.html` e o `sw.js`.

- **Modelo:** registro com `rg.v = 1` fica na vertical do nó `noDoReg(rg)` (`rg.s`/`rg.u` apontam para o nó: `u` 0 ou 1); `rg.vh` = altura do piso até o registro (vazio = meio da vertical, mostrado como “altura estimada” no texto). `vertNo(t, k, n, J)` dá a vertical do tubo num nó: prumada da ponta (desce: do piso até o tubo; sobe: 1 m acima), mudança de altura entre trechos, ou ligação com outro tubo em altura diferente. Se a vertical deixa de existir (tirou o “↓ Desce”), `acertarRegsVert()` (no começo de `render`) devolve o registro ao trecho deitado.
- **Como pôr:** (1) planta: tocar no tubo e na ponta que desce → o painel do nó ganha “+ Reg.”; (2) “+ Reg.” no trecho deitado de um tubo que tem vertical → o aviso traz o botão “Pôr na descida” (ou subida); (3) corte: tocar no tubo em pé — as verticais agora são alvos de toque e selecionam o nó, guardando a altura tocada (`sel.zt`) — e “+ Reg.”: o registro entra na altura do toque. Em “Detalhes” do registro: “Passar para a descida / subida” e “Voltar para o trecho deitado”.
- **Altura:** campo “Altura” (do piso até o registro) por Medir ou Digitar; no corte, arrastar o registro pela vertical (`projRegsCorte`, arrasto `tuboregv`, passo de 1 cm, entre 3 cm das pontas da vertical).
- **Desenho:** planta: símbolo pequeno ao lado do nó, ligado por um tracinho, com “RG ↕ 0,60” (`posRegTela`; no nó do meio fica de lado); corte: símbolo em pé na altura, com a sigla e a altura; os registros (deitados também) passam a ser selecionáveis no corte; 3D: corpo em volta do tubo em pé, haste e manopla para o lado (“Virar” troca o lado). Texto: “RG na descida, a 0,60 m do piso”. Contam no total de registros.

Limites: na planta o registro da vertical não arrasta (a altura se acerta no corte ou medindo); ventilação não entra na vertical (vira gaveta); o comprimento do tubo continua sem contar a prumada (ela segue para outro pavimento).

Testes: `t48.py`, 22 conferências (barrilete a 1,18 com três saídas que descem; registro pela ponta na planta, no meio (0,59) e medido (0,60); botão “Pôr na descida”; no corte: toque a 0,80, “+ Reg.”, arrasto de 0,40 para baixo, toque no registro; texto; 3D; PDF; DXF; tirar a descida devolve o registro ao trecho; reabrir). `t47`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.17 e na v3.18. Não testado no iPhone.

### v3.17 (16/12/2026): 3D — o que está em cima da laje é pintado depois dela

Feita no chat do Claude (nuvem), em cima da v3.16 (commit 97cc593). O usuário duplicou a caixa em cima da laje e mandou o 3D: a cópia parecia estar no chão, atrás da laje, apesar de a altura estar certa na planta. Mudaram o `index.html` e o `sw.js`.

- **Causa:** não era a altura (no modelo 3D as duas caixas tinham a base em 1,10, em cima da laje; conferido na v3.16). Era a ordem de pintura: a laje é um objeto só, ordenado pela profundidade do centro dela; a caixa mais ao fundo que o meio da laje era pintada antes e a laje cobria a parte de baixo dela. Não tinha a ver com duplicar: qualquer peça na metade de trás da laje sofria o mesmo.
- **Correção:** a laje guarda o contorno e a cota (`o.laje`); no fim de `construir3D`, cada objeto da camada 3 com o centro dentro do contorno (folga de 8 cm) e nenhum ponto abaixo do topo da laje (folga de 3 cm) é marcado `o.sobre = laje` (caixas, flanges, tubos, bombas). Em `render3D`, quem tem `sobre` e ficaria antes da laje passa a ser pintado logo depois dela, mantendo a ordem entre eles. `v3.ult` guarda a última lista ordenada (para teste).

Testes: `t47.py` reproduz o caso (ambiente 3,88 × 3,00, laje a 1,10, caixa e cópia lado a lado): na v3.16 a base das duas caixas já estava em 1,10 no modelo e a imagem mostrava a do fundo escondida; na v3.17 as duas são pintadas depois da laje nas quatro vistas (Girar 90°), conferido também a olho. `t46`–`t33`, `t26`, `t25` passam; levantamento antigo igual na v3.16 e na v3.17. Não testado no iPhone.

### v3.16 (16/12/2026): vista de cima da caixa na folha dos flanges; duplicar peça

Feita no chat do Claude (nuvem), em cima da v3.15 (commit 130aa0f). O usuário mandou um print da folha dos flanges: os botões de girar são bons, mas a folha cobre o desenho e não dá para ver o resultado; pediu um ícone reduzido ou um trecho da caixa mostrando onde fica cada flange. Pediu também para duplicar a caixa com todas as características (não existia: só “Duplicar ambiente”). Mudaram o `index.html` e o `sw.js`.

- **Vista de cima** (`miniCaixa(o, tam, destaque)`, SVG feito na hora): a caixa vista de cima com o mesmo giro da planta na tela, as paredes por perto (número na parede; parede longe tem o número na borda do quadro, na direção dela, com contorno tracejado), muretas (tracejadas se debaixo de laje), tubos, outras caixas (tracejadas) e os flanges com a sigla e a cor do sistema. No começo da folha, uma grande (210 px) com todos os flanges; em cada flange marcado, uma pequena (104 px) entre “↺ girar” e “↻ girar”, com o flange em destaque e os outros em cinza. Como a folha é remontada a cada toque (mantendo a rolagem), o desenho muda na hora.
- **Direção em palavras** (`direcaoFlange`): “Na planta: embaixo, à direita · de frente para a parede 3 (a 2,07 m)” — oito direções da tela e a parede (ou mureta) que o flange encara, com a distância do flange até ela.
- **Duplicar** (`duplicarPeca`): cópia da peça em caixa selecionada com tudo (modelo, volume, medidas, base, marcações, flanges), com identificação nova (peça e flanges: os tubos ligados continuam na original). A cópia vai ao lado, na mesma parede e no mesmo afastamento, a 30 cm; se não couber, vai para a frente. Fica selecionada para arrastar; “↶ Desfazer” no aviso. Onde: caixa d’água selecionada → “Duplicar” no painel de baixo (no lugar do “↻ 90°”, que não serve para peça redonda); qualquer peça em caixa (bombas, móveis) → “Detalhes” → “Duplicar (com todas as características)”; e no fim da folha dos flanges.
- O roteiro antigo `t37.py` foi corrigido (pegava um botão escondido do menu e usava tolerância de posição apertada demais; falhava igual desde a v3.8): agora passa na v3.15 e na v3.16.

Testes: `t46.py`, 20 conferências (vista de cima com os números das paredes e EN/EX; desenho de cada flange; texto da direção; o desenho e o texto mudam ao girar; a folha não pula; duplicar pelo painel, pela folha e pelos Detalhes da Twin; cópia igual, com identificação própria, ao lado; desfazer). `t45`–`t33`, `t26`, `t25` passam; levantamento antigo e cisterna de uma tampa iguais na v3.15 e na v3.16. Não testado no iPhone.

### v3.15 (16/12/2026): cisterna com células (dupla ou mais)

Feita no chat do Claude (nuvem), em cima da v3.14 (commit 7357429). O usuário perguntou se duas tampas fazem uma cisterna dupla; não faziam (a segunda tampa ficava solta, o volume era um só). Aceitou a proposta: parede do meio, uma tampa por célula, volume por célula e total, passagem entre as células. Mudaram o `index.html` e o `sw.js`.

- **Parede do meio:** forma interna aberta, reta, com `F.div = true` e `F.id` (espessura em `F.paredes[0].esp`, padrão 0,15; comprimento calculado, `w.pt = true`). Criada por “+ Adicionar” → bloco “Cisterna” → “+ Célula (parede do meio)” (`modo = 'divisoria'`, `criarDivisoria`): o traço de parede a parede vira uma reta, alinhada às paredes do contorno quando está a menos de 12° delas, estendida até o contorno; em seguida o app pede a tampa da outra célula. Em “Detalhes” da parede do meio: espessura e passagem (`F.pass = { tipo: 'furo'|'tubo', h, tam }`).
- **O que cada tampa mede:** o vão, as paredes que ela enxerga (`paredesDaTampa`: trecho da parede do lado dela de todas as paredes do meio) e “Até meio” (`o.amd[id da parede do meio]`, da borda da tampa até a face da parede do meio; só as vizinhas, `divsDaTampa`). Obrigatórias: na primeira tampa, como antes (só as paredes que ela enxerga) mais “Até meio”; nas outras, “Até meio”, as paredes só da célula dela e a parede mais próxima que corre ao longo da parede do meio.
- **Cálculo em cadeia** (`resolverCelulas`): a primeira tampa dá as paredes que enxerga e a linha da parede do meio; a outra tampa se posiciona pela parede do meio e pelas paredes já conhecidas (mínimos quadrados) e dá as paredes do fundo da célula dela; repete até não mudar. `compPelaTampa(false)` usa isso quando há parede do meio; `pelaTampaDepois` termina com `posicionarCelulas()`, que põe as outras tampas e a parede do meio (de parede a parede do contorno) onde as medidas dão.
- **Volume:** a área útil desconta a parede do meio (comprimento × espessura). Células (`celulasCisterna`: o contorno cortado por cada parede do meio, nas faces) com área; o volume total e o útil são divididos pela área de cada célula. Texto/resumo: “Células (2): célula 1 9,00 m², 18.000 L (útil 14.400 L); …” e “Parede do meio: espessura …; tubo de interligação … a 0,10 m do fundo.” (`linhasCelulas`, dentro de `linhasResumo`, que também vai para o ERP).
- **Planta:** nome e volume de cada célula no canto mais longe da tampa, em duas linhas; marca da passagem na parede do meio; as linhas de amarração da tampa só vão até as paredes da célula dela, e a distância até a parede do meio é desenhada. 3D, corte e DXF mostram a parede do meio como parede interna (já existia).
- Sem parede do meio, nada muda (cisterna de uma tampa conferida igual na v3.14 e na v3.15: texto, cálculos, pendências e paredes).

Limites: as células têm a mesma altura e o mesmo fundo (profundidades da cisterna); cisterna redonda não divide; paredes do meio que se cruzam não foram testadas; a passagem aparece na planta e no texto, não no corte nem no 3D.

Testes: `t45.py`, 21 conferências (cisterna 6,15 × 3,00 com parede do meio de 0,15 desenhada torta e endireitada; tampas medidas: paredes 6,15 e 3,00, parede do meio a 3,075 m da esquerda, tampa 2 no lugar; nada faltando; 36.000 L total, 18.000 L e útil 14.400 L por célula; passagem por tubo; PDF; reabrir). `cis1.py` (cisterna de uma tampa igual nas duas versões). `t44`–`t38`, `t35`, `t34`, `t34b`, `t33`, `t26`, `t25` passam; levantamento antigo igual na v3.14 e na v3.15. Não testado no iPhone.

### v3.14 (16/12/2026): esticar a laje pelos lados; mureta e pilar debaixo da laje tracejados

Feita no chat do Claude (nuvem), em cima da v3.13 (commit 31f83fa). O usuário pediu para aumentar a laje da caixa arrastando qualquer lateral quando ela estiver selecionada, e que a laje, por cima de parede ou pilar, cubra a parte de cima (escolheu: na planta, o que fica debaixo aparece tracejado). Mudaram o `index.html` e o `sw.js`.

- **Arrastar o lado:** região selecionada (laje ou nível): pegar perto de um lado (20 px), fora dos cantos, devolve `{ tipo: 'regLado', k, i }`. O lado anda só na perpendicular (estica ou encolhe; a laje retangular continua retangular) e encosta (9 px) no eixo ou numa face das muretas e paredes internas, nos cantos das formas e nos cantos das outras regiões, com linha-guia. Pelos cantos continua o arrasto de canto (`regno`); pelo meio, o arrasto da região inteira.
- **Debaixo da laje:** `lajeSobre(p, tol)`, `trechosSobLaje(a, b, tol)` (amostra 48 pontos) e `topoSobLaje(p, z, tol)`; `tol` = metade da espessura da parede menos 5 mm (mínimo 1,5 cm), para a parede que fica bem na borda da laje contar como debaixo. Na planta, o trecho de mureta, parede interna ou pilar (formas 1 em diante) debaixo de uma laje apoiada é desenhado só com o contorno tracejado cinza. O contorno do ambiente (forma 0) não muda. No 3D e no corte, o trecho debaixo da laje para na face de baixo dela (a mureta mais alta que a laje não atravessa a laje).

Limites: o texto da altura da mureta continua mostrando a medida dela mesmo quando o 3D a corta na laje; a laje não fica presa às muretas (arrastar a mureta não leva a laje).

Testes: `t44.py`, 7 conferências (duas muretas, uma de 0,80 e outra de 1,20; laje de 0,90; muretas tracejadas; lado esquerdo arrastado 0,40 para fora; lado direito encostando na face da mureta; desfazer; 3D e corte). `t43`–`t38`, `t35` (27), `t34` (51), `t34b` (20), `t33` (21), `t26` (100), `t25` (21) passam; levantamento antigo igual na v3.13 e na v3.14. Não testado no iPhone.

### v3.13 (16/12/2026): mureta no chão debaixo da laje; mureta arrasta em qualquer direção

Feita no chat do Claude (nuvem), em cima da v3.12 (commit e3dd767). O usuário mandou o 3D de uma cobertura com uma mureta subindo para o nível da laje (a outra estava no chão) e disse que a parede selecionada só se mexia na horizontal da tela, o que impedia alinhar. Mudaram o `index.html` e o `sw.js`.

- **Causa da mureta subindo:** a base das paredes no 3D e no corte vinha de `zPiso` no ponto da parede; a mureta da esquerda ficava em cima da borda da laje apoiada e pegava a cota da laje. Paredes (contorno e internas), muretas, o limite inferior do corte, a vista das paredes e as portas passam a usar `zChao` (ignora só as lajes apoiadas). Sem laje apoiada, `zChao` = `zPiso`: nada muda nos levantamentos antigos.
- **Arrasto:** em forma interna aberta (`f > 0`, não fechada: mureta, parede interna solta), pegar na parede selecionada devolve `{ tipo: 'forma', livre: true }` e a forma inteira anda em qualquer direção, sem mudar de tamanho. As pontas alinham (linha-guia, 9 px) com os cantos e pontas das outras formas e com os cantos das regiões; a correção é feita na tela e levada ao modelo com `Tinv` (vale com a vista girada). Ao soltar, `grudarPontas` encosta a ponta numa parede próxima (já existia). Antes, a parede andava só na perpendicular a ela (`tipo: 'parede'`), o que continua valendo no contorno e nas formas fechadas.
- Forma com posição medida (amarração) não arrasta (aviso já existente).

Limites: a laje não acompanha quando a mureta é arrastada (os cantos dela ficam onde estavam; arrastar os nós da laje); para deslocar uma mureta só na perpendicular, basta arrastar nessa direção.

Testes: `t43.py`, 6 conferências (mureta arrastada 0,30 para o lado e para cima da tela, soltando 5 px fora do alinhamento: alinha a ponta com a da outra mureta sem mudar o comprimento; desfazer; 3D e corte com as duas muretas no chão). `t42`–`t38`, `t35` (27), `t34` (51), `t34b` (20), `t33` (21), `t26` (100), `t25` (21) passam; `t18_25` e `t13_17_26` dão o mesmo resultado na v3.12 e na v3.13 (falhas antigas conhecidas do próprio roteiro); levantamento antigo igual na v3.12 e na v3.13. Não testado no iPhone.

### v3.12 (16/12/2026): laje apoiada sobre muretas, para as caixas d’água

Feita no chat do Claude (nuvem), em cima da v3.11 (commit bf638d0). O usuário faz duas muretas e precisa de uma laje sobre elas para pôr as caixas em cima; não havia essa opção (a “laje elevada” da v3.6 era um piso maciço). Mudaram o `index.html` e o `sw.js`.

- **Laje apoiada:** região de nível com `r.laje = true` e `r.esp` (espessura, padrão 0,10 m). `cota` = do piso até em cima da laje. Embaixo fica o vão.
- **Como faz:** “+ Adicionar” → Hidráulica → “Laje para a caixa (sobre muretas)” (antes “Laje elevada (base da caixa)”). Contorna-se a laje com o dedo; os cantos grudam no contorno e agora também nas pontas das muretas e paredes internas (formas 1 em diante). Se há muretas com altura encostadas na laje (`muretasDaRegiao`), o aviso oferece “Usar X m” = mureta mais alta + 0,10.
- **Em “Detalhes” da região:** “Maciço (degrau, piso elevado)” ou “Laje apoiada (vão embaixo)”; campo “Espessura”.
- **Onde vale a laje:** `cotaPiso(p, semLaje)`; `zChao(p)` ignora as lajes apoiadas. Peças em cima (caixa, flanges) usam `zPiso` (ficam na laje). O chão do corte usa `zChao` (passa por baixo) e a laje é desenhada como placa (`CORTE_PISO`, cinza). No 3D a laje é uma placa da espessura, no ar.
- **Altura dos tubos:** passa a contar sempre do chão onde se pisa (`zChao`, embaixo da laje), na planta, no corte, no 3D e no tubo que nasce num flange. Sem laje apoiada é igual a antes. Ex.: caixa na laje a 0,90, flange a 0,10 da base, tubo de 1": h 0,98.
- Texto: “Laje: +0,90 m (laje apoiada, em cima; espessura 0,10 m, vão livre embaixo 0,80 m)”.

Limites: a laje não confere se as muretas a sustentam (é só desenho); o vão embaixo não é “ambiente” (não entra em volume); a marca de nível da laje fica no centro e pode ficar escondida debaixo da caixa (tocar na laje fora da caixa para selecioná-la).

Testes: `t42.py`, 15 conferências (duas muretas de 0,80; laje grudando nas pontas; “Usar 0,90 m”; chão a 0 embaixo; caixa em cima; tubo do flange a 0,98; corte com a placa; texto; PDF; troca para maciço). `t35.py` atualizado para o novo nome do botão (27). `t41`–`t38`, `t34`, `t34b`, `t33`, `t26`, `t25` passam; levantamento antigo igual na v3.11 e na v3.12. Não testado no iPhone.

### v3.11 (15/12/2026): arrastar o registro ao longo do tubo, alinhando com os outros

Feita no chat do Claude (nuvem), em cima da v3.10 (commit adab201). O usuário não conseguia alinhar os registros e pediu para clicar no registro e arrastar ao longo do tubo. Mudaram o `index.html` e o `sw.js`.

- **Arrastar:** pôr o dedo no registro (até 16 px; 26 px se ele já estiver selecionado) e arrastar (`alcaEm` devolve `{ tipo: 'tuboreg', k, r }`). O registro fica preso ao tubo: vai para o ponto do tubo mais perto do dedo, passa de um trecho para o outro nas curvas e não chega a menos de 6 cm dos nós. Não precisa selecionar antes; funciona também com a ferramenta de tubo aberta (pegar no registro não desenha tubo). Aparecem a lupa e, quando alinha, a linha-guia.
- **Alinhar:** a menos de 9 px da linha de outro registro (mesma altura no desenho para tubo em pé; mesma coluna para tubo deitado), o registro encaixa exatamente nela.
- O arrasto apaga a posição medida do registro (“Do nó”). O ↶ desfaz.

Testes: `t41.py`, 8 conferências (arrasto com o dedo 12 px fora do tubo, alinhamento soltando 6 px fora da linha do outro registro, passagem pela curva, desfazer, ferramenta aberta). `t40.py` (12), `t39.py` (11), `t38.py` (16), `t35.py` (27), `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100), `t25.py` (21) passam; levantamento antigo igual na v3.10 e na v3.11. Não testado no iPhone. Observação do teste: com o ambiente inteiro na tela, arrasto de menos de uns 8 px é lido como toque; para ajuste fino, aproximar.

### v3.10 (15/12/2026): o tubo acompanha a caixa e a bomba (como no Revit)

Feita no chat do Claude (nuvem), em cima da v3.9 (commit d7a26c4), a pedido do usuário (“se arrastarmos a caixa d’água o barrilete tinha que ir junto, como no Revit”). Mudaram o `index.html` e o `sw.js`.

- **Ligação gravada:** `t.lg0` / `t.lg1 = { o: id da peça, key }` quando a primeira / última ponta do tubo está num flange de caixa (`'f:' + id do flange`) ou num bocal de bomba (`'b:' + lado`). É marcada quando o tubo nasce (`ligarPontasEmPecas`), quando um nó é arrastado até a peça e, para desenhos antigos, pelo lugar (2 cm) no começo do arrasto da peça.
- **Sempre no ponto:** `religarPecas()` roda no começo de cada `render()` e leva a ponta ligada ao ponto da peça (`moverPontaTubo`: o trecho da ponta estica ou anda de lado, sem entortar). Vale para qualquer mudança na peça: arrastar, medir canto ou afastamento, girar o flange com ↺ ↻, trocar o modelo da caixa.
- **Arrastar a peça:** `redeDaPeca(id)` acha os tubos ligados nela e, de tubo em tubo, a rede inteira. Rede presa só nessa peça anda inteira com ela, sem deformar (o barrilete e as saídas vão junto). Rede presa também em outra peça (outra caixa, uma bomba) não anda: os tubos ligados esticam. O ↶ devolve tudo.
- Tirar a ponta do tubo de cima da peça (arrastando o nó) desfaz a ligação.

Limites: fora do arrasto (por exemplo, digitando a distância do canto da caixa) a rede não anda inteira, só estica; trecho com distância até a parede medida pode ser puxado de volta pela ligação; a ligação é só em planta (a altura do tubo não muda se a base da caixa mudar).

Testes: `t40.py`, 12 conferências (arrasto com o mouse: rede livre anda igual à caixa; rede presa numa bomba estica; flange girado leva a ponta; desfazer). `t39.py` (11), `t38.py` (16), `t35.py` (27), `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100), `t25.py` (21) passam; levantamento antigo igual na v3.9 e na v3.10 (o PDF só muda no número da versão). Não testado no iPhone.

### v3.9 (15/12/2026): tubos no corte (aparecem e podem ser desenhados de lado)

Feita no chat do Claude (nuvem), em cima da v3.8 (commit 452f064), a pedido do usuário (“podia deixar desenhar no corte também”). Mudaram o `index.html` e o `sw.js`.

- **Tubos aparecem nos cortes** (`desenharTubosCorte`, chamado no fim de `desenharCorte`): os que estão do lado para onde o corte olha e os que ele atravessa, na altura do eixo, com sobe/desce, prumadas, registros, ventilação e os flanges das caixas. Tubo perpendicular ao corte aparece como um círculo. Tocar num tubo no corte seleciona o tubo (mesmos campos da planta). Saem também no PDF e no DXF do corte.
- **Desenhar no corte:** na aba do corte o botão do canto é “+ Tubo”. O traço (`tuboNoCorte`) é simplificado (`rdp`) e endireitado: trecho deitado vira tubo na altura do traço; trecho em pé vira subida ou descida; inclinado fica inclinado. Traço em pé que chega ao piso vira descida (prumada). A altura gravada é a do traço menos meio diâmetro (embaixo do tubo), contada do piso.
- **Onde o tubo fica em planta:** na linha do corte. Se o traço começa (ou só termina) em cima de um tubo ou flange que aparece no corte (até 24 px), o tubo novo fica no plano desse tubo, paralelo ao corte, e nasce ligado nele (`projTubosCorte` guarda o que o corte desenhou, em pixels e em planta). Se o fim encosta num tubo de outro plano, o tubo termina na altura dele, sem ligação.
- Trechos em pé soltos (sem tubo de onde sair) são gravados com um toco de 3 cm na outra altura, para a subida existir no modelo.
- O ↶ e o “Desfazer” do aviso funcionam no corte e mantêm a ferramenta aberta.

Limites: no corte o ambiente inteiro fica pequeno na tela (30 cm de altura são poucos pixels): aproximar com dois dedos antes de desenhar; não há arrasto de tubo no corte; a altura sai do desenho, então vale conferir com a trena (tocar no tubo e medir).

Testes: `t39.py`, 11 conferências (tubos e flanges projetados, “+ Tubo”, descida desenhada a partir do barrilete, tubo saindo do flange do extravasor e descendo, desfazer, toque no corte, PDF e DXF). `t38.py` (16), `t35.py` (27), `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100), `t25.py` (21) passam; levantamento antigo igual na v3.8 e na v3.9. Não testado no iPhone.

### v3.8 (15/12/2026): achar os pontos hidráulicos, alinhar e arrastar tubos; desce / sobe; ventilação

Feita no chat do Claude (nuvem), em cima da v3.7 (commit 7cabc82). O usuário pediu: o tubo poder descer e também subir (ventilação depois do registro) e uma análise de como estava difícil achar os pontos hidráulicos e alinhar os tubos. Mudaram o `index.html` e o `sw.js`.

O que a análise achou (tela de 390 px, ambiente de 6 × 4 m inteiro na tela, cerca de 45 px por metro):

- O flange era uma bolinha de 3 px e o tubo só grudava a 18 px dele: menos do que a largura do dedo, que ainda cobre o ponto.
- As bombas não tinham ponto nenhum para ligar tubo.
- O traço era endireitado, mas ficava onde o dedo passou: nada o alinhava com flange, bomba ou outro tubo.
- Depois de desenhado, o tubo não podia ser arrastado; o único acerto era medir até a parede ou apagar.
- Traço começado perto de tubo e flange ao mesmo tempo podia grudar no errado.

O que mudou:

- **Alvos visíveis:** com a ferramenta de tubo aberta (ou arrastando um tubo), cada flange e cada bocal de bomba (meio de cada lado da peça) ganha um anel vermelho; as pontas dos tubos, um anel fino (`pontosHidro`, `desenharAlvosHidro`).
- **Grudar de mais longe:** 26 px para flange, 22 px para bocal de bomba (`bombaEm`), 18 px para outro tubo. Se um tubo estiver mais perto do dedo do que o flange, vale o tubo.
- **Alinhar sozinho:** trecho horizontal ou vertical que passa a menos de 10 px de um ponto hidráulico (flange, bocal, nó de outro tubo) se alinha com ele (`alinharCaminho`, `guiaHidro`).
- **Arrastar:** com o tubo selecionado, pegar pelo meio de um trecho faz o trecho andar de lado (os vizinhos esticam, os tubos ligados acompanham); pegar por um nó leva o nó (`arrastarNoTubo`: os trechos vizinhos continuam na direção em que estavam), com lupa, linha-guia quando alinha e encaixe em flange ou bocal. Vale também com a ferramenta aberta (só pelo nó; pelo meio do trecho o traço desenha uma saída). Trecho com distância até a parede medida não arrasta. O ↶ desfaz.
- **Desce / sobe:** o botão “↓ Desce” troca a cada toque: desce → sobe → desce e sobe → nada (`dir` −1, 1, 2). O 3D desenha os dois sentidos.
- **Ventilação:** novo tipo no tubo, “Ventilação (sobe)” (`vent`, VT): coluna que sobe 1 m, ou a altura informada em Detalhes, a partir do ponto tocado. Entra por “+ Reg.” e “trocar tipo”.

Testes: `t38.py`, 16 conferências com o dedo fora do alvo de propósito (traço começado 20 px fora do flange, barrilete 7 px desalinhado, ponta arrastada até 12 px do bocal da bomba), o ciclo desce/sobe, a ventilação e os arrastos. `t35.py` (27), `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100), `t25.py` (21) passam; levantamento antigo igual na v3.7 e na v3.8. Não testado no iPhone: o tamanho dos alvos e as distâncias de grudar foram escolhidos no simulador e podem precisar de ajuste com o dedo de verdade.

Não feito: altura dos bocais das bombas (o tubo ligado numa bomba não herda altura); ponto hidráulico na parede como alvo; arrastar flange com o dedo.

### v3.7 (15/12/2026): copiar ou espelhar os flanges para outra caixa

Feita no chat do Claude (nuvem), em cima da v3.6 (commit 86e7f6c), a pedido do usuário. Mudaram o `index.html` e o `sw.js`.

- Na folha “Flanges da caixa”, quando há outra caixa d’água no ambiente, aparece o bloco “Levar para outra caixa” com **Copiar para CXn** e **Espelhar para CXn** (`copiarFlanges(o, d, espelhar)`). Copiar repete os flanges nos mesmos lados; espelhar reflete cada flange num espelho posto entre as duas caixas (ângulo novo = 2φ + 180 − ângulo, com φ a direção de uma caixa para a outra), então vale para caixas lado a lado ou uma atrás da outra. Vão junto as alturas das marcações (`mc`, `mb`), a altura, a bitola e a marcação de cada flange. Os flanges que a caixa de destino tinha são substituídos; o desfazer volta.

Testes: `t37.py` (copiar, espelhar com duas caixas lado a lado, desfazer); `t35.py` (27), `t34.py` (51) e `t33.py` (21) passam; levantamento antigo igual na v3.6 e na v3.7. Não testado no iPhone.

### v3.6 (15/12/2026): flanges nas marcações do fabricante e laje elevada para a caixa

Feita no chat do Claude (nuvem), em cima da v3.5 (commit ee7dfd3). O usuário pediu: laje mais alta onde fica a caixa d’água; e lembrou que as caixas dos fabricantes têm a furação dos flanges marcada em cima e embaixo. Mudaram o `index.html` e o `sw.js`.

- **Marcações do fabricante:** a caixa tem `o.mc` e `o.mb` (altura da marcação de cima e da de baixo acima da base da caixa, até o centro do furo). Cada flange tem `fl.m` = `'c'`, `'b'` ou vazio (outra altura). Medindo uma marcação, todos os flanges dela acompanham (`hMarca`, `acertarFlanges`). Sem medida vale um valor de partida (15 cm abaixo do topo; 10 cm acima da base), mostrado como “estimada” na folha e no texto. Padrão: entrada e extravasor na de cima; saída, limpeza, incêndio e sucção na de baixo.
- **Bitola padrão do flange:** entrada 3/4", saída 1.1/2", extravasor 1", limpeza 1" (adaptadores usuais dos fabricantes; editável).
- **Laje elevada:** botão “Laje elevada (base da caixa)” no bloco Hidráulica (é a ferramenta de piso elevado, `modo = 'regiao'`). A caixa em cima dela sobe no 3D (já era assim, por `zPiso`). O tubo ligado num flange passa a contar a altura a partir do piso onde o tubo começa: laje + base da caixa + altura do flange (`flangeEm` devolve a altura absoluta; `criarTubo` desconta `zPiso` do começo do tubo).

Testes: `t35.py` atualizado, 27 conferências (marcação medida, bitolas padrão, laje de 0,60 m com tubo de extravasor saindo a 0,60 + 0,88). `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100), `t25.py` (21) passam; levantamento antigo igual na v3.5 e na v3.6. Não testado no iPhone. As alturas das marcações não foram achadas em catálogo: são medidas na obra.

### v3.5 (15/12/2026): Hidráulica fácil de achar, desfazer à vista, “↓ Desce” e flanges na caixa

Feita no chat do Claude (nuvem), em cima da v3.4 (commit 4a4d4dd), depois do primeiro uso do usuário em obra. Ele relatou: difícil achar as peças e os tubos; não conseguiu fazer os tubos descerem depois do barrilete; faltou um desfazer (erra-se muito no traço à mão); quer os flanges da caixa (extravasor, barrilete, boia de entrada e outros) já na altura, podendo trocar de lugar. Mudaram o `index.html` e o `sw.js` (nome do cache).

- **“+ Adicionar” começa pelo bloco Hidráulica:** Tubulação, Caixa d’água, Twin Scala2, Bomba Scala2 e Bomba genérica. A peça entra no meio do ambiente, sem precisar selecionar parede antes (`adicionarPecaHidro`: usa a parede 1 como referência, `afastC` até o centro), para arrastar.
- **Desfazer à vista:** botão ↶ ao lado do zoom (`btnDesfazer2`), “↶ Desfazer” no painel da ferramenta de tubo e no aviso de cada tubo criado. Desfazer com a ferramenta de tubo aberta continua nela (`desfazer` guarda o modo).
- **Descida:** tubo selecionado tem “↓ Desce” (`descerTubo`): põe a prumada descendo na ponta livre (a que não está ligada em outro tubo; com as duas livres, a mais perto do toque); tocar de novo tira. No painel da ferramenta, “Saídas descem ✓” (`amb.tbp.desce`): cada saída desenhada a partir de outro tubo já nasce descendo na ponta livre. O botão “Prumada” do nó passou a se chamar “↓ Desce”.
- **Traço curto:** traço de 14 a 26 px (saída pequena com o desenho inteiro na tela) vira um trecho reto em vez de “não entendi”.
- **Flanges da caixa d’água:** `o.fl = [{ id, tipo, ang, h, bit }]` na peça `cx_agua` (`FLANGE`: entrada/boia EN, saída/barrilete SA, extravasor EX, limpeza LI, saída de incêndio IN, sucção de recalque SR). A folha abre sozinha depois de escolher o modelo e fica em Detalhes → “Flanges”. Altura padrão acima da base da caixa (`hPadraoFlange`): entrada H − 0,15; extravasor H − 0,22; saída e sucção 0,10; incêndio 0,05; limpeza 0,04. São valores de partida, não de catálogo: conferir na obra. ↺ ↻ giram o flange em volta da caixa de 45° em 45°; altura e bitola editáveis. Aparecem na planta (camada `FLANGE`), no 3D (toco na altura) e no texto.
- **Tubo no flange:** ponta de tubo desenhada em cima de um flange gruda nele (`flangeEm`) e o tubo nasce na altura do flange (base da caixa + altura do flange − meio diâmetro do tubo). A altura dos próximos tubos não muda.

Limites: o flange não é arrastado com o dedo (gira pelos botões); se a caixa for movida depois, os tubos ligados nos flanges não acompanham; continuam valendo os limites da v3.4.

Testes (Chrome sem tela, 390 × 780): `t35.py`, 23 conferências (menu, caixa pelo menu com 3 flanges, giro, tubo no flange, desfazer pelo ↶ e pelo aviso, “↓ Desce”, “Saídas descem”, texto, 3D, PDF, DXF). `t34.py` (51), `t34b.py` (20), `t33.py` (21), `t26.py` (100) e `t25.py` (21) continuam passando; um levantamento antigo sai igual na v3.4 e na v3.5; bloco do modo ERP igual. Não testado no iPhone nem com a trena.

### v3.4 (15/12/2026): tubulação (altura, saídas, registros, prumadas, 3D)

Feita no chat do Claude (nuvem), em cima da v3.3 (commit a48d6d0). Mudaram o `index.html` e o `sw.js` (só o nome do cache). Segunda etapa do levantamento hidráulico de cobertura. Fica para depois: cisterna com várias células.

Como o usuário usa:

- “+ Adicionar” → **Tubulação** (ambientes sem fundo: Genérico, Depósito, Cobertura, saunas). O painel mostra o sistema, a bitola e a altura que valem para os próximos tubos; o botão do canto vira “Concluir”.
- **Altura = do piso até embaixo do tubo.** Mede uma vez e ela vale para todos os tubos desenhados em seguida, até medir outra (com a ferramenta aberta e nada selecionado, a medida da trena vira a altura dos próximos tubos). Tubo desenhado sem altura fica laranja, tracejado, e entra em “Faltam”.
- **Desenho:** arrasta o dedo pelo caminho; o traço é endireitado (`processar`). Cada traço é um tubo (T1, T2…). A ferramenta continua aberta entre um tubo e outro.
- **Saídas (barrilete):** começando ou terminando o traço em cima de outro tubo, a ponta gruda nele (`criarTubo` → `grudar`, 14 px) e o tubo novo nasce na altura do tubo de onde sai. O barrilete é o tubo principal e um traço por saída.
- **Sobe / desce:** toque no tubo, depois no nó, e meça “Segue a” (ou “Chega a”). Onde a altura muda de um trecho para o outro o app desenha a subida ou descida no nó, com a diferença escrita. Tubos ligados em alturas diferentes ganham o trecho vertical na ligação. Trecho inclinado: “Altura no fim” em Detalhes.
- **Registros:** “+ Reg.” põe o registro onde o tubo foi tocado, já alinhado com o tubo (gaveta, esfera, pressão, retenção). “Virar” troca o lado da manopla; “Do nó” é a distância medida até o nó anterior (opcional).
- **Prumada:** na ponta do tubo, botão “Prumada” (nome AF-1, AF-2… por sistema; desce ou sobe em Detalhes).
- **Posição medida (opcional):** com um trecho selecionado, “Até par. N” (da parede paralela mais próxima até o lado do tubo) move o trecho; “Compr.” vale para os trechos das pontas. As pontas de outros tubos ligadas nele acompanham.
- **Sistemas e cores:** AF azul, AQ vermelho, REC verde-azulado, EXT cinza, INC laranja, AP (água pluvial) verde, ES marrom, GÁS amarelo-escuro.
- **Saídas:** planta (PDF e imagens do ERP), DXF (camadas `TUBO_AF`, `TUBO_AQ`…, `TUBO_TXT`, `REGISTRO`), vista 3D (tubos nas alturas, verticais, registros com manopla, prumadas), texto (“Tubulação:” com comprimento por tubo, alturas, ligações, registros, total por sistema e bitola) e resumo (“Tubulação: N tubos, X m, N registros”).

Modelo de dados:

- `amb.tubos = [{ id, sis, bit, pts: [{x, y}], hs: [{h, h1, d, w, c}], regs: [{id, tipo, s, u, lado, m, obs}], pr0, pr1, obs }]`. `hs[i]` é o trecho entre `pts[i]` e `pts[i+1]`: `h` altura no começo, `h1` altura no fim (só inclinado), `d` distância medida até a parede `w`, `c` comprimento medido (pontas).
- `amb.tbp = { sis, bit, h, reg }`: o que vale para os próximos tubos e registros.
- Seleção: `{t:'tubo', k, s, u}` trecho, `{t:'tubo', k, n}` nó, `{t:'tubo', k, r}` registro, `{t:'tbp'}` altura dos próximos tubos.
- Funções principais (bloco “TUBULAÇÃO” antes das vigas): `criarTubo`, `tuboEm`, `camposTubo`, `setAlturaTubo` (vale para a corrida reta, `corridaTubo`), `juncoesTubos`, `compTubo`, `posicionarTrecho`, `posicionarComp`, `moverPontaTubo`, `acompanharTubos` (quando o contorno muda), `desenharTubos`, `simboloRegTubo`, `folhaTubo`, `linhasTubos`; o 3D está no fim de `construir3D`.

Limites conhecidos desta versão:

- Os nós do tubo não são arrastados com o dedo: para corrigir, mede-se a distância até a parede ou exclui-se o tubo e desenha de novo.
- Os tubos não aparecem nos cortes (só na planta e no 3D).
- O comprimento sai do desenho, que está na escala das paredes medidas; só é medida de trena onde foi informado “Até par.” ou “Compr.”.
- O diâmetro externo usado no desenho e no 3D é aproximado por bitola (`DE_TUBO`).
- Ligação entre tubos é reconhecida pela posição (ponta a menos de 2 cm do outro tubo).

O bloco do modo ERP e os ganchos dele não foram tocados (o trecho do bloco é igual ao da v3.3; em `window.__app` só entrou a chave `tubo`, para teste).

Testes da v3.4 (Chrome sem tela, 390 × 780, traços e toques de mouse de verdade e ganchos `window.__app`): `t34.py`, 51 conferências (altura que vale até mudar, barrilete com 3 saídas, tubo em L da caixa com descida de 0,80 m, registro por toque e “Virar”, nó e prumada por toque, distância até a parede com as saídas acompanhando, comprimento medido, outro sistema e outra altura, texto, 3D, PDF, DXF, desfazer, excluir, mudança da medida da sala, tubo sem altura e o aviso “usar nos outros”); `t34b.py`, 20 conferências (menu e botões do painel, altura digitada, “Segue a” por toque, trecho inclinado, planta geral, corte, gravar e reabrir). Telas conferidas a olho (planta, painel, folha de detalhes, 3D) e a prancha do PDF. Um levantamento antigo sai igual na v3.3 e na v3.4; `t33.py` (21), `t26.py` (100) e `t25.py` (21) continuam passando. Não testado no iPhone nem com a trena.

### v3.3 (15/12/2026): cobertura a céu aberto, caixas d’água de catálogo e bombas

Feita no chat do Claude (nuvem), em cima da v3.2 (commit afb160d). Mudaram o `index.html` e o `sw.js` (só o nome do cache). Primeira etapa do levantamento hidráulico de cobertura pedido em 15/12; a tubulação (com altura, saídas, registros e prumadas) vem na etapa seguinte e a cisterna com várias células depois.

- **Tipo de ambiente "Cobertura / barrilete"** (`TIPOS.cobertura`). Nasce a céu aberto (`ceuAberto()`: tipo cobertura sem pé-direito): as paredes do contorno são muretas (`ehMeia` passa a valer para todas), a altura é pedida uma vez só e a primeira medida vale para as muretas ainda sem altura; o pé-direito não entra em "Faltam". Corte sem teto e sem cota de pé-direito; texto "mureta h …"; 3D com a legenda "a céu aberto". Se o barrilete for coberto, informar o pé-direito faz o ambiente voltar ao comportamento normal (paredes inteiras, teto no corte).
- **Biblioteca, grupo "Hidráulica"** (`GRUPOS_MOVEIS[3]`, disponível em Genérico, Depósito / casa de máquinas e Cobertura): `cx_agua` (Caixa d’água, redonda), `bomba_scala2` (0,193 × 0,403 × 0,302 m), `bomba_twin` (Twin Scala2 com manifold e filtro, 0,40 × 0,75 × 0,354 m, do desenho TWIN_SCALA_2_COM_MANIFOLD_E_FILTRO-H01 que o usuário mandou) e `bomba` (genérica, 0,30 × 0,50 × 0,35 m, medidas editáveis). Cada peça tem símbolo de planta, vista no corte e forma no 3D; as bombas aceitam "Modelo / observação" (`o.mod`).
- **Catálogo de caixas** (`CAIXAS_AGUA`, `folhaCaixaAgua`): ao adicionar a caixa abre a lista por marca e volume; a escolha grava `vol`, `marca`, `linha`, diâmetro (`larg` = `fundo`), altura (`h`) e diâmetro da base (`dbase`). "Outra caixa" aceita volume digitado com as medidas tiradas na obra. No painel a caixa tem "Diâm." (um campo só) e "Base" (altura da base em relação ao piso). No desenho: `CX1 1.000 L`, `ø 1,52`, `h 0,97`.
- **Resumo e texto:** "Reserva: N caixas d’água, X L no total" e "Bombas: …" (`linhasHidro`, dentro de `linhasResumo`, que também alimenta o ERP).

Medidas do catálogo (em metros, com tampa; os fabricantes informam como aproximadas, conferir na obra quando a folga for pequena):

- Fortlev caixa d’água (manual técnico 06/2020): 100, 150, 250, 310, 500, 1.000, 1.500, 2.000, 3.000, 5.000, 7.500, 10.000 e 15.000 L. A de 750 L ficou de fora: as fontes divergem (0,77 × ø 1,52 e 0,86 × ø 1,37).
- Fortlev tanque (manual técnico do tanque): 310 a 30.000 L.
- Acqualimp Água Limpa / Água Protegida: 310, 500, 1.000, 1.500, 1.750 e 2.500 L. Acqualimp +Green / Básica: 1.000 e 2.000 L.
- Grundfos SCALA2: 403 × 193 × 302 mm, conexões de 1".
- As linhas de 1.500 L e de 5.000 a 15.000 L da caixa Fortlev vieram de uma fonte só.

O bloco do modo ERP e os ganchos dele não foram tocados (conferido por comparação do trecho).

Testes da v3.3 (Chrome sem tela, 390 × 780, pelos ganchos `window.__app`; roteiro `t33.py`, 21 conferências): cobertura 6 × 4 m com muretas de 1,20 (altura pedida uma vez), Fortlev 1.000 L e Acqualimp 500 L com base a 0,15, Twin Scala2, Scala2 e bomba genérica; resumo com reserva de 1.500 L e a lista de bombas; 3D, corte sem teto, PDF e DXF sem erro; com pé-direito de 2,60 o corte volta a ter teto; trocar o tipo para Genérico devolve o pedido de pé-direito. Um levantamento antigo sai igual na v3.2 e na v3.3 (texto, cálculos, pendências, DXF, PDF, desenho e painel); os roteiros antigos `t26.py` (100 conferências) e `t25.py` (21) dão o mesmo resultado nas duas. Não testado no iPhone.

### v3.2 (15/12/2026): símbolo de nível nos cortes

Feita no Claude Code (PC do Marcelo), em cima da v3.1 (commit 38c9910). Mudaram o `index.html` e o `sw.js` (só o nome do cache).

Retorno do usuário no iPhone (v3.1), com uma referência: no corte da cisterna, o nível do fundo usava o símbolo de planta (círculo com dois quartos cheios).

- **Nível em corte** (`marcaNivelCorte`): triângulo com a ponta na linha do nível e a metade direita cheia, traço vertical e o valor em cima de uma linha de chamada, como na referência (NBR 6492). Vale para os níveis de piso de todos os cortes (fundo da cisterna, da piscina, degraus e rampas). O nível do teto usa o mesmo símbolo virado, embaixo da linha, com a ponta para cima. A planta continua com o círculo (`marcaNivel`).
- **Posição:** o nível do piso fica no meio do trecho e é desenhado no fim do corte, saindo de cima da cota "total" da cisterna (`evitarX`). Antes a linha da cota cortava o texto "−2,03".

Testes da v3.2 (navegador do Claude Code, 375×812 e tela grande): corte da cisterna (triângulo no fundo, à esquerda da cota "total", sem cruzar), corte de um cômodo genérico (piso ±0,00 e teto +2,60 com o triângulo virado) e o PDF (triângulo com a metade cheia). Sem erros no console. Não testado no iPhone.

### v3.1 (15/12/2026): altura total da cisterna sem o pescoço; tampa simples ou dupla

Feita no Claude Code (PC do Marcelo), em cima da v3.0 (commit dd74925). Mudaram o `index.html` e o `sw.js` (só o nome do cache).

Retorno do usuário no iPhone (v3.0): a altura total "é da parte de cima do piso da cisterna até a parte de baixo da laje"; o pescoço não entra nela. No corte, onde o pescoço começa faltava a linha de acabamento (só havia a hachura). Pediu também tampa simples ou dupla: a dupla tem uma segunda tampa por dentro, 5 cm abaixo do topo, com vedação; a escolha fica no próprio botão da tampa.

- **Altura total** (campo `prof`, rótulo "Altura total"): do piso da cisterna até embaixo da laje, sem o pescoço. O pescoço continua da boca da tampa até embaixo da laje; a prof. útil, do piso até o extravasor; a referência ±0,00 continua na boca da tampa (níveis e tubos).
- **Contas:** volume interno total = área × altura total (não depende mais do pescoço); volume útil = área × prof. útil. O piso fica em −(pescoço + altura total) a partir da boca (`baseFundo`, só com as duas medidas), usado para a água no momento e para o volume útil pelos tubos. Avisos: útil maior que a altura total; água abaixo do piso.
- **Corte:** cota "total" do piso até embaixo da laje e "pesc." de embaixo da laje até a boca (encadeadas na margem quando o corte não pega a tampa); o nível máximo útil fica dentro da cisterna. Saiu a marca de nível do teto, porque a cota do pescoço já dá o teto. Sem as medidas, o desenho usa 0,40 de pescoço e 1,60 de altura (`provisorios`).
- **Acabamento do pescoço:** as faces de dentro do pescoço seguem pela laje até o teto, e a abertura da laje não tem mais linha atravessada.
- **Tampa simples ou dupla** (`o.dupla`): "+ Adicionar" → "Tampa simples" ou "Tampa dupla"; o aviso depois do contorno da cisterna tem os botões "Simples" e "Dupla" (o `toast` passou a aceitar mais de um botão); nos Detalhes da tampa dá para trocar. Na planta, a dupla tem um segundo contorno por dentro e "· dupla" junto do vão; no corte, a tampa interna 5 cm abaixo da boca, com vedação nas bordas; no texto, "dupla (tampa interna 5 cm abaixo da boca, com vedação)"; na seleção, "Tampa dupla TP1".
- **Texto e PDF:** "Altura total (do piso da cisterna até embaixo da laje) · profundidade útil (do piso até o extravasor)", "Pescoço (da boca da tampa até embaixo da laje) · da boca até o piso", ressalto e volumes.
- **Conversão** (marcador `cv = 3` em `normalizarAmb`): cisterna de antes da v3.0 → pescoço novo = pescoço + laje e altura total = profundidade antiga − pescoço novo (o volume fica igual). Cisterna feita na v3.0 (`cv = 2`) fica com o número digitado, agora lido como altura do piso até embaixo da laje (o usuário já digitava assim).
- Ajuda e explicação da folha de Alturas atualizadas.

Testes da v3.1 (navegador do Claude Code, 375×812 e tela grande, dados sintéticos):
- Cisterna 3,20 × 2,60 com tampa dupla: altura total 1,63, útil 1,40, pescoço 0,40, ressalto 0,05 → total 13.562 L, útil 11.648 L, piso a −2,03; nível máximo útil dentro da cisterna.
- Corte pela tampa, na tela e no PDF: acabamento do pescoço na laje, abertura limpa, tampa interna com vedação. Corte que não pega a tampa: cotas encadeadas na margem.
- "+ Adicionar" mostra Tampa simples e Tampa dupla; botões Simples e Dupla no aviso; troca nos Detalhes; planta com contorno duplo.
- Conversão: antes da 3.0 (2,10, pescoço 0,30, laje 0,12) → pescoço 0,42 e altura 1,68, 13.978 L (igual ao antigo); feita na 3.0 (1,63) fica 1,63; antes da 3.0 sem pescoço (2,00) fica 2,00 e 16.640 L (igual).
- Sem erros no console. Não testado no iPhone.

### v3.0 (14/12/2026): cisterna medida pela tampa

Feita no Claude Code (PC do Marcelo), em cima da v2.9 (commit 6f0a6e0). Mudaram o `index.html` e o `sw.js` (só o nome do cache).

Pedido do usuário: desenhar a cisterna (retângulo ou o formato que for), colocar a tampa onde quiser e medir o vão por dentro da tampa, depois da lateral da tampa até cada parede, mais profundidade total, profundidade útil, altura do pescoço e ressalto para o piso externo.

Definições adotadas (a confirmar com o usuário):
- **Referência ±0,00 = boca da tampa** (antes era a face de cima da laje). Todas as profundidades contam da boca.
- **Prof. total:** da boca até o fundo (já era assim). *Corrigido na v3.1: virou altura total, do piso da cisterna até embaixo da laje, sem o pescoço.*
- **Pescoço:** da boca até o teto da cisterna, embaixo da laje (antes era só a altura da boca acima da laje).
- **Prof. útil:** altura da água útil, do fundo até o extravasor (nível máximo útil).
- **Ressalto:** quanto a boca fica acima (ou abaixo) do piso externo; 0 = rente.
- Laje (só para o desenho) e "Até a água" (água no momento) ficaram opcionais.

O que mudou:
- **Tampa amarrada a todas as paredes:** na cisterna a tampa tem uma distância para cada parede do contorno (`amarrasTampa`), medida da borda da tampa até a parede, na perpendicular. Cada parede fica a "meio vão + distância" do centro da tampa e os cantos são os cruzamentos (`compPelaTampa`). As paredes que não foram medidas direto recebem o comprimento calculado (`pt`; na planta aparece "= 3,200", no painel "= 3,200 m pela tampa"), e a primeira dá a escala ao desenho. Parede medida direto vale a medida; se diferir mais de 2 cm do que a tampa dá, aparece um aviso (`avisosTampa`).
- **Girar a tampa** (`o.eixo`): diz ao longo de qual parede fica a largura do vão. Tampa redonda usa o diâmetro.
- **Ordem do "Faltam":** vão da tampa → distâncias até as paredes → prof. total → prof. útil → pescoço → ressalto → esquadro de um canto. Parede que a tampa calcula não é pedida. Se todas as paredes forem medidas direto, só as 2 distâncias de referência ficam obrigatórias.
- Depois de desenhar o contorno da cisterna, o aviso traz o botão **Marcar tampa**.
- **Alturas:** prof. total, prof. útil, pescoço e ressalto obrigatórios, com a escolha "acima/abaixo do piso" para o ressalto. Tubos da cisterna: profundidade a partir da boca da tampa.
- **Volumes:** volume interno total = área × (prof. total − pescoço); volume útil = área × prof. útil (sem a útil, continua o cálculo pelo extravasor e pela sucção, se tiverem profundidade). Avisos: pescoço maior que a profundidade total; útil maior que a altura interna.
- **Corte:** laje com a abertura da tampa, pescoço hachurado, tampa, piso externo com a cota, linha azul tracejada "nível máx. útil", "boca ±0,00", cotas "total" e "pesc." junto do pescoço quando o corte pega a tampa (senão na margem esquerda) e "útil" à direita.
- **Planta:** o vão escrito ao lado da tampa; as distâncias da tampa sempre desenhadas; os números das paredes e a marca de nível do fundo saem de cima das linhas da tampa.
- **Texto e PDF:** "Medidas a partir da boca da tampa: …", ressalto, volume interno total (com a altura interna), volume útil e quais paredes foram calculadas pela tampa; na lista de paredes, "(pela tampa)". Na cisterna a lista genérica de alturas saiu porque repetia as mesmas medidas. Em todos os tipos, campo opcional sem valor não aparece mais como "?" no texto.
- **Conversão das cisternas já salvas** (uma vez só, marcador `cv = 2` em `normalizarAmb`): pescoço novo = pescoço antigo + laje; cotas de registros e níveis passam a contar da boca (cota − pescoço antigo). A prof. total não muda, e o volume fica igual. Cisterna antiga sem pescoço e sem laje fica sem volume até medir o pescoço.
- Ajuda: parágrafo "Cisterna".

Testes da v3.0 (navegador do Claude Code, 375×812 e tela grande, dados sintéticos):
- Cisterna nova: retângulo, "Marcar tampa", vão 0,60 × 0,70 e distâncias 0,80 / 1,90 / 1,10 / 0,70 → paredes 3,20 × 2,60 calculadas, com a tampa no lugar certo (distâncias conferidas no desenho); fila na ordem pedida. Prof. total 2,10, útil 1,40, pescoço 0,45, ressalto 0,05 → altura interna 1,65 m, total 13.728 L, útil 11.648 L; sobra só o esquadro do canto A.
- Corte pela tampa na tela e no PDF (prancha com planta, corte e texto em 1:50).
- Conversão: pescoço 0,30 + laje 0,12 → 0,42; volume 13.978 L, igual ao da fórmula antiga; tampa com 2 amarrações passou a ter 4, com o sentido mantido.
- Parede medida direto com 5 cm de diferença → aviso nas duas paredes; corrigindo a distância, o aviso some.
- Girar a tampa (3,20 × 2,60 → 3,30 × 2,50); tampa redonda sem diâmetro (paredes esperam o diâmetro) e com 0,60; voltar para retangular; excluir a tampa (as paredes calculadas são apagadas) e desfazer.
- Ralo de fundo da piscina continua com 2 amarrações. Sem erros no console. Bloco do modo ERP intacto.
- Não testado no iPhone.

### v2.9 (14/12/2026): deslizar o dedo no desenho troca de cômodo

Feita no Claude Code (PC do Marcelo), em cima da v2.8 (commit 377ee71). Mudaram o `index.html` e o `sw.js` (só o nome do cache).

Retorno do usuário no iPhone: as setas funcionaram, mas arrastar o dedo sobre a tela não trocou de cômodo. Causa: na v2.8 o deslize valia só na faixa do nome e no painel; em cima do desenho, um dedo que anda num lugar vazio, sem zoom, não fazia nada.

- **Deslize no desenho:** troca de cômodo quando o dedo começa num lugar vazio e o gesto é rápido: até 0,5 s, pelo menos 60 px na horizontal e no mínimo o dobro do que andou na vertical (`direcaoDeslize`). Vale na planta e nos cortes. Dedo para a esquerda = próximo cômodo.
- **O que continua igual (por isso não fica ambíguo):** começando num nó ou em cima do que está selecionado, o dedo arrasta; com zoom, o dedo anda pela vista; com uma ferramenta de traçar ligada (forma por cima, região, corte, viga), o dedo desenha. Dois dedos continuam sendo zoom. Deslize lento ou inclinado não troca. A troca só usa o gesto que antes não fazia nada.
- **Cômodo vazio:** o dedo desenha o contorno, que volta ao ponto de partida. Um risco rápido, reto, deitado e de um lado ao outro nunca é contorno, e passou a trocar de cômodo (`deslizeNoTraco`, conferido antes do reconhecimento do desenho). Risco lento continua dando o aviso "Não entendi o desenho"; risco em L e contorno fechado continuam virando planta. Com um cômodo só, segue como desenho.
- **Topo também:** o deslize passou a valer no topo (≡, cliente, trena, versão), além da faixa do nome e do painel.
- **Faixa, topo e painel no iPhone:** o dedo agora é lido pelos eventos de toque (`touchstart`/`touchend`), que no iPhone chegam até o fim do gesto mesmo se o navegador ensaiar rolar a página; os eventos de ponteiro podiam ser cancelados no meio (`pointercancel`). Deslize para o lado bloqueia a rolagem da página (`preventDefault` no `touchmove`); para cima e para baixo, não. Mouse e caneta continuam pelos eventos de ponteiro. Um gesto que manda ponteiro e toque juntos troca uma vez só.
- Dica da primeira vez e item "Trocar de cômodo" da ajuda atualizados.
- **Testado no navegador do PC em tamanho de iPhone (375×812, toque emulado), com eventos sintéticos:** deslize rápido no vazio da planta troca nos dois sentidos; lento (0,8 s), inclinado, começando num nó (arrasta o nó) e com zoom (anda a vista) não trocam; no cômodo vazio o risco rápido troca, e o lento, o L e o contorno fechado não; com a ferramenta de corte o risco vira linha de corte; no painel, no topo e no nome (eventos de toque) troca, no último cômodo avisa, toque parado no botão continua apertando e mouse no painel troca. Sem erros no console. **Ainda não testado no iPhone.** Modo ERP intacto.

### v2.8 (14/12/2026): trocar de cômodo sem o menu

Feita no Claude Code (PC do Marcelo), em cima da v2.7 (commit 327299d). Mudaram o `index.html` e o `sw.js` (só o nome do cache, que estava parado em 1.7 desde a v1.7; como o `sw.js` busca na rede primeiro, isso nunca impediu atualização).

Pedido do usuário: alternar os cômodos sem passar pelo menu, com setinhas e também passando o dedo para a direita ou para a esquerda, "só se ficar sem dúvidas".

- **Faixa do cômodo** (`#ambBarra`), logo abaixo do topo e acima da linha vermelha: **‹ nome do cômodo n/N ›**. O nome do cômodo saiu do topo e veio para esta faixa: no topo ele ficava com uns 70 a 100 px num iPhone (aparecia "Sauna úm…"); agora ocupa a largura toda, com reticências se não couber. O topo ficou com ≡, o nome do cliente (agora em 14 px), a trena, a versão e o ⋯. O desenho perdeu uns 30 px de altura.
- **Setas:** ‹ cômodo anterior, › próximo, na ordem da lista do ≡. Não dá a volta: no primeiro e no último cômodo a seta do lado fica apagada. Com um cômodo só, as duas ficam apagadas e o n/N some.
- **Deslize:** na faixa do nome ou no painel de baixo, dedo para a esquerda = próximo cômodo, para a direita = anterior. Regra: pelo menos 50 px na horizontal, 1,5 vez mais horizontal que vertical, em até 1,5 s. No fim da lista avisa "Este é o último cômodo." ou "Este é o primeiro cômodo.". O desenho entra deslizando do lado certo (sem animação se o iPhone estiver com "Reduzir movimento").
- **Por que o deslize não vale em cima do desenho:** ali um dedo já desenha o contorno (cômodo vazio e modos de traço), arrasta nós, paredes e peças, e anda pelo desenho com zoom. Um deslize que às vezes troca de cômodo e às vezes desenha seria ambíguo. O 3D, a planta geral e o editor de foto cobrem a tela inteira, então lá também não troca.
- **Botão no caminho do dedo:** se o dedo andou mais de 12 px, o botão onde o deslize começou não é apertado (`engoleClique`), como o iPhone já faz. Toque parado continua apertando normalmente.
- **Nome em edição:** trocar de cômodo tira o foco do campo antes, e o nome digitado fica no cômodo certo (salvo no `change`). Com o campo em edição, arrastar em cima dele é do texto e não troca de cômodo.
- **Ao trocar:** igual a escolher pelo ≡ (`abrirAmb`): volta para a Planta baixa, sem seleção, sai do modo em andamento e fecha a folha aberta. Nada é apagado.
- Na primeira vez que alguém usa as setas aparece uma dica de que também dá para deslizar (`equiper-dica-deslize`, uma vez por aparelho). A ajuda ("Como usar") ganhou o item "Trocar de cômodo".
- Código: `renderAmbBarra`, `trocarAmb` e `deslizeTroca`, perto de `cliTopo`; `renderAmbBarra()` é chamada em `render()`. **Modo ERP intacto:** o bloco e os ganchos não foram tocados, e a barra do ERP continua abaixo da linha vermelha.

Testes da v2.8 (navegador do Claude Code, 390 e 320 px): três cômodos (sala, sauna seca, piscina); setas nos dois sentidos e apagadas nas pontas; deslize para os dois lados na faixa (inclusive começando em cima do nome) e no painel (inclusive começando em cima de "Próximo que falta", sem apertá-lo); toque normal nos botões do painel continua funcionando; arrastar na vertical, deslize curto (40 px), diagonal e deslize lento (1,7 s) não trocam; deslize em cima do desenho não troca e não mexe na forma; aviso no último cômodo; nome editado e trocado pela seta fica no cômodo certo e salvo; cliente com um cômodo só; nome longo com reticências; 320 px sem rolagem lateral. Parte dos toques foi simulada como dedo (`pointerType` touch). **Ainda não testado no iPhone.**

### v2.7 (12/12/2026): modo ERP (NÃO REMOVER)

Feita no Claude Code (PC do Marcelo), em cima da v2.6 que estava no site (commit d78b987, 12/12 21:59). **Só o `index.html` mudou.** `git pull` no clone local antes do próximo `git push`.

Pedido do usuário: fazer croquis (sauna, cisterna, piscina, edícula) pelo ERP-Equiper, no Levantamento do local e no Relatório de visita, com este app e a trena, "chamando a versão mais atualizada, sendo sempre atualizado a cada versão". No iPhone ele abre o app pelo Bluefy (`bluefy://open?url=https://projetosequiper.github.io/Trena-/`, atalho do iPhone).

**Como funciona.** O ERP abre o próprio app publicado com `?erp=<código de 64 letras>`. Sem `?erp=` o app é o de sempre, sem nenhuma diferença. Com `?erp=`:

- Barra do ERP no alto (`#erpBarra`): origem e cliente, situação ("Alterações não salvas no ERP", "Salvo no ERP em …") e o botão **✓ Salvar no ERP**.
- O app lê o croqui no banco do ERP (Supabase do ERP, função `croqui_abrir`), sem login: o código do link é a chave, vale 24 h e só para aquele croqui. Cliente, obra, endereço, data e técnico vêm do ERP.
- O croqui é um levantamento à parte (`id` = `erp-<id do croqui>`). **Não entra na lista de levantamentos do aparelho** e o menu ≡ não troca de cliente nem exclui; em vez disso: "Salvar no ERP" e "Trazer de um levantamento deste aparelho" (copia os ambientes, com as fotos).
- O que não foi salvo fica no aparelho (`equiper-erp-<id>`) e volta ao reabrir o mesmo link. Se outra pessoa salvou antes, o app avisa e oferece "Gravar o meu por cima" (o ERP guarda a versão anterior) ou guardar o seu como levantamento do aparelho.
- **Salvar no ERP** (`croqui_salvar`, depois de `croqui_foto` para cada foto ainda não enviada) grava o levantamento inteiro, um resumo por ambiente (`linhasResumo`, `textoAmbiente`) e uma imagem JPEG da planta e dos cortes de cada ambiente (`erpImagens`: o mesmo desenho do PDF, sem a escala, fundo branco). O ERP mostra essas imagens nos cartões e no PDF do levantamento ou do relatório.
- O ERP guarda versões: cada salvamento guarda o anterior. Excluir no ERP só marca (dá para restaurar) e invalida o link.

**Por que no próprio app (e não uma cópia no ERP):** o ERP está no mesmo endereço (projetosequiper.github.io) e usa sempre a versão publicada aqui. Por isso o código do modo ERP fica neste arquivo, num bloco marcado `MODO ERP (desde a v2.7…). NÃO REMOVER`, e em poucos ganchos fora dele: `var ERP` (lê o `?erp=`), `salvar()` (no modo ERP guarda só no aparelho), `abrirLevantamento` (painel do croqui), `aoImportar`, `aplicarAtualizacao` (mantém o `?erp=`), `window.__app` (`erp`, `erpSalvar`, `erpImagens`, `erpResumo`, `erpTrazer`) e a partida (`erpIniciar()` em vez de `iniciarDados()`). **Ao mexer no app, mantenha esses pontos.** Se mudar `linhasResumo`, `textoAmbiente`, `grupoInicial` ou o desenho das vistas, o ERP passa a mostrar o novo (é desejado).

Testes da v2.7 (Chrome sem interface, 390 px, banco local igual ao do ERP), em `t204_trena_modo_erp.py` do ERP: abre pelo código com os dados do ERP; não entra na lista do aparelho; desenha, mede e põe foto; salva (versão, resumo, imagem JPEG que abre, foto); outro aparelho abre o mesmo croqui com desenho e foto; alteração não salva volta ao reabrir; aviso quando outra pessoa salvou e "gravar por cima" guardando as anteriores; link inválido e link vencido avisam; **sem `?erp` o app é o de sempre (sem barra, grava na lista do aparelho)**; trazer um ambiente de um levantamento do aparelho. Pelo ERP (`t205`): botão no Levantamento e no Relatório, cartão com a imagem ao voltar, PDF, excluir e restaurar, link do Bluefy no iPhone.

Ainda não testado: o Bluefy de verdade abrindo o link `bluefy://open?url=…?erp=…` vindo do Safari.

### v2.6 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.5 que estava no site (commit 1a8c035, 12/12 20:39). **Só o `index.html` mudou.** `git pull` no clone local antes do próximo `git push`.

Pedido do usuário: "Tem que poder incluir nó (acho que já tem isto) mas no nó ele tem que poder girar para acertar. O ideal é que o programa vá empurrando o erro da tortura para a última medição (de maior número). Confirmar que podemos tirar nó também." "Erro da tortura" foi entendido como o erro de fechamento (o quanto o desenho fica torto quando as medidas não fecham); **essa leitura não foi confirmada com o usuário**.

O que os testes mostraram na 2.5, antes de mexer:

- "+ Nó" e "Apagar nó" existiam. Mas o nó novo não dobrava a parede: ele nasce presumido alinhado e os cantos vizinhos, presumidos de 90°, seguravam. Arrastar o nó de lado levava a parede inteira (ou o desenho todo, quando havia medidas), embora o aviso dissesse "Arraste-o para dar forma".
- "Apagar nó" num canto de verdade deformava a forma: os dois cantos vizinhos continuavam presumidos de 90° com a parede nova em diagonal. Retângulo 5 × 4 medido, sem o canto B, virava um triângulo torto com as medidas 5 e 4 saindo 4,977 e 4,028. O chanfro (dois nós e apagar o canto) também saía torto.
- Medidas que não fecham: o erro era dividido por todos os cantos presumidos (5,00 / 4,00 / 5,05 / 4,00 dava 0,35° em cada canto e as medidas 0,6 mm fora). Com uma diagonal que tira o retângulo 1,6° do esquadro, os cantos presumidos seguravam e a diagonal ficava 7 mm fora, aparecendo como conflito.

**1. Nó que dobra (arrasto).** Vale para nó alinhado (posto com "+ Nó") e para canto Livre:

- Durante o arrasto o canto do nó e os dois cantos vizinhos não seguram (`opt.soltos` em `ajustarBase`), menos os travados no Esquadro. Os dois nós vizinhos ficam presos onde estavam com peso `PESO.Tv` (0,5), para o resto do desenho não andar.
- A menos de 10 px da linha entre os vizinhos o nó gruda nela (`projLinha`): continua reto e só desliza ao longo da parede. Passando disso, dobra.
- Ao soltar (`cantosDaDobra`), o nó e os vizinhos passam a valer como ficaram no desenho (`redefinirCanto`, `cantoDoDesenho`): 0° ou ±90° presumido se ficaram a menos de 1°; senão Livre com o ângulo desenhado, marcado `auto: true`. Livre `auto` volta a presumido sozinho quando o desenho volta a ficar reto ou no esquadro (nó trazido de volta para a parede, nó apagado). Livre escolhido no botão continua Livre.
- Canto presumido de 90° (ou 45°) arrastado continua como era: estica a forma mantendo os ângulos. Para mexer nele solto, tocar em "Livre" antes.
- Enquanto o nó é arrastado, o aviso "os cantos cedem" não aparece.

**2. Apagar nó.** `removerNo` reavalia os dois cantos vizinhos pelo desenho quando o nó apagado não era reto (tolerância de 3°, inclusive canto travado que mudou). A forma fica como estava no desenho, com uma parede reta no lugar das duas. Nó reto apagado: como antes, a medida vira a soma dos dois trechos se os dois estavam medidos; novo: se nenhum trecho foi medido, volta a medida que a parede tinha (`cantos[v].tot`, guardada por `inserirNo`, usada só se o comprimento não mudou mais que 5 mm). Correção: meia parede dividida por um nó e juntada de novo continua meia parede (antes virava parede inteira).

**3. Ordem das medidas: o erro vai para o fim do contorno.** O ajuste de antes virou `ajustarBase(F, opt)`, com as mesmas contas e opções novas. `ajustar(F, opt)` passou a ser uma casca em etapas (só para forma fechada que não é círculo e fora do arrasto; no resto chama `ajustarBase` direto):

- Etapa 1: `ajustarBase` como sempre. Se nenhuma medida ou canto travado fica fora (5 mm / 0,3°, os limites de `conflitos`) e nenhum canto presumido sai mais que `EPS_PRES` = 0,05°, devolve esse resultado. **Enquanto as medidas fecham, a conta é a mesma da 2.5** (pontos iguais bit a bit).
- Etapa 2 (cantos presumidos fora): ajusta de novo com três cantos "dobradiça" moles (`opt.mole`, de `cantosDoFim`), os outros presumidos com peso `PESO.P2` = 3 e os pesos fracos divididos por 60 (`FRACO_FIM`). As dobradiças são três cantos não travados escolhidos do fim para trás: o A (que fecha o contorno), o último, o penúltimo… As duas primeiras têm peso `PESO.S` = 0,15 e a terceira, 0,45 (só gira o quanto precisar). Resultado: as primeiras paredes ficam com a medida exata e no ângulo presumido, e a última sai torta. 5,00 / 4,00 / 5,05 / 4,00 dá B = 90,00°, C = 89,99°, D = 89,29°, A = 90,71°, com as quatro medidas exatas.
- Escolha das dobradiças (`cantosDoFim(F, P, D)`, D = diagonal da caixa do contorno): um canto a menos de 0,2 D do primeiro escolhido é pulado, e também um que fique a menos de 0,15 D da linha dos dois primeiros. Sem isso, um dente pequeno no fim do contorno (pilastra de 10 × 30 cm) giraria uns 10° para fechar poucos centímetros. Os cantos presumidos que não são dobradiça têm o comprimento de referência com piso de 0,25 D (`opt.lmin`), para canto de dente pequeno não ficar barato de entortar.
- Orientação na tela: na etapa 2 a parede de referência (`paredeRef(F, mole)`) é procurada entre as paredes de antes da primeira dobradiça, que não giram. E quando o desenho de partida já está com canto presumido fora do ângulo, a etapa 1 usa essa mesma referência (`opt.refMole`): sem isso, corrigir a medida deixava o desenho inteiro girado (0,5° no teste).
- Etapa 3 (medidas e cantos travados que não fecham entre si, por exemplo "Todos 90°" com 5,00 e 5,05 em paredes opostas): vale a medida de menor número. As medidas são soltas uma a uma, das diagonais (da última para a primeira) e depois da parede de maior número para a de menor (`opt.soltas`: a medida solta só puxa com peso `PESO.S`). Uma soltura fica se diminui o número de itens em conflito, se a diferença dela não passa de √12 vezes o que não fechava (`K_SOLTA`) e se não entorta os cantos presumidos mais 2°. A medida solta aparece em laranja, com a diferença inteira ("Parede 3: a medida difere 5 cm…"), e as outras ficam exatas. Antes a diferença era dividida (2,5 cm em cada) e o aviso citava a parede 1. As duas guardas existem para não sacrificar uma parede que precisaria mudar muito para resolver pouco (caso testado: cantos A e B travados, C e D presumidos; soltar a parede 4 daria 71 cm, e a diferença fica na parede 3 com 5 cm). No fim, com as medidas soltas, tenta um ajuste com os pesos normais para os cantos presumidos voltarem ao ângulo exato.
- Efeito colateral bom: com cantos presumidos que precisam ceder de verdade (diagonal medida), as medidas passam a valer com 0,2 mm (antes 2 a 7 mm).
- Tempo de um ajuste no computador de teste: 1 ms no retângulo e 2 ms no L, com erro; medir um contorno inteiro de 10 paredes leva em média 16 ms.

**Dados novos** (compatíveis; versões antigas ignoram): `cantos[v].tot` (medida que a parede tinha antes de ser dividida) e `cantos[v].auto` (Livre posto pelo app). `PESO` ganhou `P2`, `S` e `Tv`. Ganchos de teste novos: `todos90`, `ajustarBase`, `estadoAjuste`, `cantosDoFim`.

**Textos:** aviso do "+ Nó" ("Puxe-o de lado para dobrar a parede") e dois parágrafos da ajuda (Cantos e Editar).

**Não mudou / limites conhecidos:**

- O erro vai para a parede de **maior número**, não para a última medida no tempo (o usuário escreveu "última medição (de maior número)").
- Com cantos travados, diferenças pequenas (menos de 5 mm em cada parede) continuam divididas sem aviso, como antes.
- Linha aberta, círculo e arrasto usam o ajuste de antes.
- Não há como digitar o ângulo de um canto; "girar" é arrastar o nó ou deixar o canto Livre e medir uma diagonal.
- Arrastar uma parede entre dois nós alinhados continua levando a parede inteira (não cria dente).
- Já acontecia na 2.5 e continua: com o croqui muito fora de proporção, um degrau pequeno ainda sem medida pode aparecer virado ao contrário até ser medido (1 ou 2 casos em 40 contornos sorteados com croqui até 25% fora).

Testes da v2.6 (Chrome sem interface, 390 px): `t26.py`, 22 roteiros, tudo certo: erro no fim em retângulo e em L com cantos presumidos; correção devolve o esquadro; "Todos 90°" antes e depois de medir; L travado (a diferença fica na parede 5, a de maior número entre as horizontais); duas diagonais (a segunda fica com a diferença); cantos travados e presumidos misturados; nó desliza, dobra, volta para a parede, é apagado; vizinhos no Esquadro seguram; canto Livre anda solto; canto de 90° continua esticando; pôr e tirar nó devolve a medida; apagar canto de verdade (triângulo 5 / 4 / 6,40); chanfro (sai 1,41 m a 45° com as medidas); meia parede; dente pequeno no fim do contorno; desenho não gira depois da correção; última parede ainda sem medida. `t26r.py`: 40 contornos sorteados de 4 a 10 paredes medidos parede a parede. Sem erro nas medidas, a forma final é a mesma da 2.5 nos 40 (34 com pontos idênticos bit a bit; nos outros 6 só muda a posição do desenho, por causa de um passo intermediário). Com erro de ±1 cm, medidas exatas (0,03 mm), cantos de antes do fim a menos de 0,05° e os três do fim até 0,7°. Com erro de ±1,5 cm e tudo travado, o conflito ficou sempre na última parede de cada sentido. `v26.py`: o mesmo com toques de verdade na tela (botão "+ Nó", arrastar com o dedo, "Apagar nó", "Todos 90°") e telas conferidas. Regressão: `reg.py` 2.5 → 2.6 tudo "igual" (texto, cálculos, pendências, DXF, PDF, SVG, painel); roteiros das versões 2.5, 2.4, 2.3, 2.2, 2.1, 2.0, 1.9, 1.8, 1.3 a 1.7 e 1.2 passam, com as mesmas três falhas de roteiro já conhecidas (texto do vaso na 1.8; duas expectativas da 1.3 desatualizadas desde a 1.7), de saída igual na 2.5. **Não testado no iPhone nem com a trena.**

### v2.5 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.4 que estava no site (commit b8d80ae, 12/12 19:37). **Só o `index.html` mudou.** `git pull` no clone local antes do próximo `git push`.

Pedido do usuário: "Podia ter a opção de mover livremente a mobília e peças do croqui."

- **Mover livremente os itens "em caixa"** (móveis da biblioteca, aquecedor, gerador de vapor): com a peça selecionada, arrastar o dedo em cima dela leva a peça para qualquer lugar do cômodo. A peça anda o que o dedo anda e **não gira**. Antes só andava ao longo da parede dela, pegando perto da parede, e o afastamento era só digitado.
- **Continua sendo item de parede.** O modelo não mudou: o item pertence a uma parede, com posição ao longo dela, afastamento e ângulo. Ao arrastar, `colocarCaixa(a, c)` escolhe a parede mais próxima que fica atrás da peça (da mesma forma), passa o item para a lista dessa parede (`paredes[j].el`), e acerta `frac`, `afastC` e `ang` para o desenho ficar igual. Por isso o texto pode passar a dizer "girado 90° em relação à parede" depois de um arrasto: a peça não girou, a parede de referência é que mudou. A seleção acompanha o item (`sel.i`, `sel.k`).
- **Posição de croqui x medida.** `frac` (ao longo da parede) já era a posição sem medida. Campo novo: **`afastC`** = afastamento do croqui, usado por `quadCaixa` quando `afast` (medido ou digitado) é nulo. O arrasto apaga `dist` só se ele não estava medido; nunca escreve em `afast`. No texto e no PDF continuam saindo só "canto" e "afast." medidos.
- **O que foi medido não é mexido:** com o "Canto" (`dist`) medido, a peça só afasta ou encosta; com o "Afast." medido, só anda ao longo da parede; com os dois, não arrasta. Em cada caso a tela explica e diz para limpar a medida.
- **A peça não sai do cômodo** (`cabeCaixa`): cantos e meios dos lados da peça dentro do contorno, e nenhuma quina do cômodo dentro da peça. O movimento vai até onde cabe (bisseção) e o resto escorrega pela parede de referência. A menos de 6 px da parede, encosta (`afastC` = 0). Se a peça já começa fora do cômodo, anda sem essa regra, para poder voltar.
- **Pegar a peça:** qualquer ponto dentro dela, e ela tem prioridade sobre os nós do cômodo (peça no canto não arrasta o canto). Continua valendo "tocar para selecionar, depois arrastar": sem selecionar, arrastar em cima da peça não move nada (com zoom, desloca a vista).
- **Não mudou:** portas, janelas e pontos de parede continuam andando só ao longo da parede (e travados quando o canto foi medido); itens de piso, fotos e notas já eram livres. Levantamento sem itens em caixa sai idêntico ao da 2.4.
- **Limites conhecidos:** não há ímã entre peças nem alinhamento automático com a parede nova (para virar, "↻ 90°"); em cômodo com reentrância a peça escorrega só nas direções da parede de referência; peça em cima de pilar ou mureta não é impedida.

Testes da v2.5 (Chrome sem interface, 390 px), em `t25.py`, `t25b.py` e `t25c.py`: sem selecionar não move; selecionada, o centro anda exatamente o que o dedo andou e o contorno não gira; passa para a parede mais próxima com o ângulo compensado (inclusive parede inclinada a 135°, ângulo guardado -135°); empurrada contra a parede encosta e para, escorrega ao longo dela e vai até o canto sem sair; peça girada 90° para nas paredes do lado; peça colada no canto move a peça e não o canto; travas de "Canto" e "Afast." medidos; Desfazer; recarregar; texto, PDF e 3D depois de mover. Regressão contra a v2.4 (levantamento sem móveis): tudo idêntico. Baterias da 2.4, da planta geral e das versões anteriores passaram. Sem erro de página. Não foi testada no iPhone.

### v2.4 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.3 que estava no site (commit 72f54d5, 12/12 19:04). **Só o `index.html` mudou.** A partir da 2.3 esta conversa publica direto no repositório (commit com autor "Claude"); `git pull` no clone local antes do próximo `git push`.

Pedidos do usuário, com a tela de uma sala em que duas cadeiras apareciam por cima da mesa: "A mesa é mais alta que a cadeira, então não está certo isto." e "Podia colocar cotas."

- **Planta por altura:** os itens "em caixa" (móveis da biblioteca, aquecedor, gerador de vapor) são desenhados do mais baixo para o mais alto, então o mais alto cobre o mais baixo (mesa de 0,75 cobre cadeira de 0,45). Antes valia a ordem em que foram colocados. A altura é a "Alt. peça" medida ou digitada (`o.h`), ou a padrão da biblioteca (`ELEM[tipo].h`); no gerador de vapor soma a altura de instalação. Empate: ordem de colocação. Funções novas: `alturaCaixa(o)`, `ordemCaixas()`, `desenharCaixas(g)`.
- **Onde entra no desenho:** `desenharCaixas(g)` é chamada em `desenharPlanta` e em `desenharGeral` antes das formas; `desenharForma` deixou de desenhar os itens em caixa. Com isso paredes, portas, janelas, pontos de parede (tomada, registro), números das paredes e alças dos cantos ficam sempre por cima dos móveis. `desenharElemParede` ganhou o parâmetro `fase` (1 = só o desenho, 2 = só rótulo e cotas): primeiro todos os desenhos, depois todos os rótulos, para o rótulo de uma peça baixa não sumir debaixo de uma alta.
- **Toque:** onde duas caixas se sobrepõem, o toque seleciona a de cima no desenho (a mais alta). A parte da cadeira que sobra para fora da mesa continua selecionando a cadeira.
- **Cotas das peças da biblioteca:** largura × profundidade e altura ("1,20 × 0,80" e "h 0,75"), com o código, escritas dentro da peça ao longo do lado maior quando cabem (três linhas; sem espaço para três, só as medidas). Peça pequena demais (cadeira com a sala inteira na tela) não leva texto; aproximando o desenho, passa a caber. Com a peça selecionada e sem caber dentro, as cotas saem ao lado ("CD2 · 0,45 × 0,45 · h 0,45"). Medida padrão, ainda não medida, em cinza; medida tirada, em preto. Saem na tela, no PDF e no DXF (camada TEXTO); na planta geral ficam de fora, como os outros textos dos cômodos.
- **Não mudou:** corte, 3D, texto, cálculos; levantamento sem itens em caixa sai idêntico ao da 2.3.
- **Limite conhecido:** no corte, móveis que se sobrepõem na vista continuam na ordem de colocação (não foi ordenado por distância).

Testes da v2.4 (Chrome sem interface, 390 px), em `t24.py`: mesa colocada antes das cadeiras, como na tela do usuário: a mesa cobre as cadeiras; toque na sobreposição pega a mesa e na sobra pega a cadeira; cadeira com 0,95 de altura passa para cima; cotas dentro da mesa, do sofá e da bancada, cinza para medida padrão e preto depois de medir; cadeira selecionada com as cotas ao lado; PDF e DXF com as cotas. Regressão contra a v2.3 (levantamento sem móveis): texto, cálculo, pendências, DXF, PDF, desenho e painel idênticos. Planta geral (`t23.py`, 4 cenários) e as baterias da 1.2, 1.8, 1.9, 2.0, 2.1 e 2.2 passaram; a da 1.3 mantém só as duas diferenças que vêm da 1.7 (forro inclinado da sauna a vapor). Sem erro de página. Não foi testada no iPhone.

### v2.3 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.2 que estava no site (commit 1ff61e0, 12/12 16:13). **Só o `index.html` mudou.** `git pull` no clone local antes do próximo `git push`.

Pedido do usuário: "Não está funcionando bem essa ferramenta de juntar a planta. Quando liga umas portas outras dão confusão. Penso que para dar certo não precisa se prender às medidas das paredes e eventualmente aumentar as paredes externas, e as internas podem precisar aumentar ou afinar para as portas darem certo." A planta geral (v1.9) foi refeita por dentro; a tela e o jeito de usar são os mesmos.

- **Causa da "confusão":** cada cômodo guardava um encaixe só (`pai`). Encaixar um cômodo que já estava encaixado em outro trocava o encaixe antigo pelo novo, e o cômodo (com tudo que dependia dele) pulava de lugar. Além disso a parede tinha espessura fixa, então um laço de portas (sala → cozinha → serviço → corredor → sala) nunca fechava com medidas de obra.
- **Dados novos:** `lev.geral = { pos: {ambId: {x, y, rot}}, elos: [{a, pa, b, pb}], usada }`. `elos` é a lista de encaixes: a porta `pa` do cômodo `a` é a mesma passagem da porta `pb` do cômodo `b`. Um cômodo pode ter vários; cada porta entra em um só. `geralDados()` converte o formato antigo (`pai`) na primeira leitura. A versão 2.2 ou anterior aberta sobre dados novos mostra os cômodos soltos, nas posições guardadas, e não apaga `elos`.
- **Cálculo (`recalcularGeral`):** os cômodos ligados formam um grupo (`gruposGeral`), resolvido de uma vez por mínimos quadrados (`resolverLinear`, sistema pequeno). Para cada encaixe: as duas portas alinhadas ao longo da parede (peso 1) e a distância entre as duas faces puxando para a espessura da parede (peso `PESO_ESP` = 0,01 com a espessura padrão `ESP_GERAL` = 15 cm; `PESO_ESP_INF` = 0,1 quando a espessura foi informada no cômodo). Resultado: sem laço, porta com porta e parede na espessura, igual a antes; com laço, as portas continuam alinhadas e quem cede é a espessura das paredes do laço (engrossa ou afina). A parede não afina além de `FOLGA_MIN` = 5 cm (prende e refaz). O giro de cada cômodo sai do primeiro do grupo e atravessa os encaixes (parede de um de costas para a do outro).
- **Quem fica parado:** o primeiro cômodo do grupo, na ordem da lista de ambientes, segura a posição guardada; os outros são recalculados. Ao encaixar, o cômodo tocado primeiro fica onde está (`manterNoLugar` leva o grupo inteiro de volta) e o grupo do segundo vem até ele. A ordem dos toques não muda o resultado.
- **Encaixe que não combina:** se o encaixe novo obriga um cômodo a girar de um jeito que um encaixe antigo não aceita, vale o último pedido: o antigo é desfeito e a tela avisa (`elosIncompativeis`). Encaixar uma porta que já estava encaixada troca o encaixe dela.
- **Avisos (`geralInfo`, não é salvo):** por encaixe, a espessura que a parede ficou (`folga`) e o desencontro das portas (`lat`). Desencontro acima de `DESENCONTRO` = 3 cm vira ponto laranja na porta e aviso com os nomes dos cômodos e os centímetros (acontece, por exemplo, com duas portas entre os mesmos cômodos cujas distâncias discordam). Cômodos um em cima do outro (3 cm ou mais) ganham contorno laranja tracejado e aviso. O aviso também sai na folha do PDF.
- **Paredes da planta geral como uma massa só (`massaGeral`):** os cômodos são medidos por dentro; a parede é o que sobra. Cada cômodo contribui com o contorno deslocado para fora pela espessura (informada ou 15 cm); os pisos são pintados por cima, então a parede entre dois cômodos fica com a espessura que existir entre eles. Entre paredes de frente uma para a outra a até `ALCANCE_GERAL` = 60 cm o miolo é preenchido. **Fachada:** paredes externas vizinhas (sem cômodo na frente), quase na mesma linha (até `TOL_FACHADA` = 12 cm de diferença), saem alinhadas pela mais de fora, isto é, a parede externa engrossa onde precisa. Parede curva entra pela corda em 12 trechos.
- **Portas e janelas na planta geral:** cada abertura do contorno atravessa a parede inteira: até o cômodo da frente (medido por um raio a partir do centro da abertura) ou a espessura da parede externa (`GER_PROF`). No encaixe aparece a porta do cômodo tocado primeiro (lado `a`); a do outro lado não é desenhada (`GER_VAO`). Porta sem encaixe encostada em outro cômodo também atravessa até ele.
- **Desenho em camadas (`desenharGeral`):** 0 traço da massa, 1 massa, 2 pisos, 3 conteúdo de cada cômodo, 4 portas e janelas do contorno, 5 nomes e marcas. O traço da camada 0 tem o dobro da largura e metade some debaixo da massa: sobra o contorno de fora do conjunto. Cada cômodo tem um grupo SVG por camada (`inf.gs`), movidos juntos ao arrastar. Em modo `GER`, `paredeTela` devolve espessura 0 para o contorno (a espessura vem da massa), `abTela` usa `GER_PROF` e `desenharForma` não desenha as aberturas do contorno (saem na camada 4).
- **Tela:** ponto preto no meio da parede = encaixe feito; ponto laranja = portas que não fecham. Tocar numa porta já encaixada mostra com quem ela está encaixada e a espessura que a parede ficou, com o botão "Desfazer este encaixe" (`desligarPortaGeral`). "Soltar" desfaz todos os encaixes do cômodo e ninguém sai do lugar. Arrastar e "Girar 90°" levam o grupo inteiro. A faixa de texto passou de 2 para 3 linhas.
- **Funções que saíram:** `encaixeGeral`, `raizGeral`, `descendeDe`. **Novas:** `portasGeral`, `gruposGeral`, `elosDe`, `eloDaPorta`, `usaPorta`, `resolverLinear`, `contornoGeral`, `sobrepoeGeral`, `manterNoLugar`, `elosIncompativeis`, `desligarPortaGeral`, `massaGeral`, `avisoGeral`, `normGraus`. Ganchos de teste novos em `window.__app.geral`: `info`, `desligar`, `grupos`, `massa`.
- **Limites conhecidos:** continua precisando da porta marcada nos dois cômodos; cômodos sobrepostos são só avisados, não afastados; parede entre cômodos com mais de 30 cm pode deixar um vazio pequeno no cruzamento de quatro paredes; não há "desfazer" na planta geral.

Testes da v2.3 (Chrome sem interface, 390 px), em `t23.py`: (1) apartamento de 6 cômodos com laço, 6 encaixes por toque em ordem embaralhada: cada encaixe entra sem desfazer os anteriores, o cômodo tocado primeiro fica parado, posições conferidas por conta (todas as paredes com 15 cm, desencontro zero); porta encaixada mostra a parede e desfaz só aquele encaixe; arrastar e girar levam o grupo; soltar o corredor desfaz os 4 encaixes dele sem mover ninguém. (2) As mesmas medidas com portas 6 cm e 5 cm fora: as 6 portas alinhadas (desencontro abaixo de 1 mm) e as paredes do laço com 12 / 18 cm e 12,5 / 17,5 cm; fora do laço, 15 cm; fachada alinhada (parede externa de 15 para 20 cm); espessura informada de 25 cm segura (23,7 cm) e a outra parede do laço cede; parede que afinaria abaixo de 5 cm fica em 5 cm; PDF com a folha da planta geral. (3) Encaixe que obriga a girar desfaz o antigo incompatível; duas portas que discordam 20 cm dão 10 cm de desencontro em cada, com aviso; quartos sobrepostos apontados; dados antigos (`pai`) convertidos. (4) Parede curva, janela em parede externa de 20 cm e porta sem encaixe encostada em outro cômodo. O teste da planta geral da 1.9 passou (trocando `pai` por `elos` na conferência). Regressão contra a v2.2 (levantamento de um cômodo): texto, cálculo, pendências, DXF, PDF, desenho e painel idênticos. As baterias da 1.2, 1.8, 2.0, 2.1 e 2.2 passaram. Sem erro de página. Não foi testada no iPhone.

### v2.2 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.1. **Só o `index.html` mudou.** Inclui a 2.1 (janela de 3 e 4 folhas), que ainda não tinha ido para o site (o site estava na 2.0, commit b36dd12, quando esta versão foi feita). `git pull` no clone local antes do próximo `git push`.

- **Meia parede** (pedido do usuário: "tem que ter meia parede perguntando a altura"): parede baixa, que não chega ao forro (mureta, bancada, guarda-corpo). Dois caminhos:
  - **Parede que já existe:** tocar na parede → Detalhes → "Altura da parede" → "Meia parede". A folha fecha e a altura fica selecionada: o próximo disparo da trena grava a altura.
  - **Desenhar por cima:** "+ Adicionar" → "Meia parede / mureta (pede a altura)" (modo `'meia'`, igual ao `'forma'`): traço aberto vira parede interna baixa, traço fechado vira mureta; a altura é pedida primeiro, depois os comprimentos.
- **Dados:** `parede.meia` (true/false) e `parede.alt` (altura em m, do piso ao topo; null enquanto não medida). No contorno (forma 0) vale parede por parede; numa forma desenhada por cima vale para a forma inteira (`marcarMeia` e o campo gravam em todos os lados; a fila pede uma vez só). Levantamento antigo não muda. Voltar para "Até o forro" guarda a altura já medida.
- **Campo de medida:** `altp` ("Altura") em `camposDe` da parede; entra em `pendencias()` como `{ t: 'parede', f, i, campo: 'altp' }`. Gravar a altura não refaz a geometria da planta (`gravarCampo` pula o `resolverForma` para `altp`).
- **Funções novas:** `ehMeia(w)`, `altMeia(w)` (usa `MEIA_PADRAO` = 1,10 m enquanto não há medida), `topoParede(w, zPiso, zTeto)` (topo da parede, nunca acima do forro), `marcarMeia(f, i, liga)`.
- **Planta:** meia parede sai com traço fino e a espessura sem preenchimento (vista de cima, não cortada); a cota da parede ganha " · h 1,10" (ou "h ?"); a mureta fechada leva "h 0,45" no meio. Camada nova no DXF: `MEIA_PAREDE`.
- **Corte:** meia parede cortada (na ponta do corte ou no meio do ambiente) é hachurada só até a altura dela, com "h 1,10" acima; tocar no topo seleciona a altura. Meia parede vista de frente ganha a linha do topo com "meia parede h 1,10". Porta ou janela numa meia parede não passa do topo dela; janela com peitoril acima do topo não é desenhada no corte nem no 3D.
- **3D:** parede do contorno, parede interna e mureta saem na altura medida. Do lado de quem olha continua valendo a regra da 2.0 (só 12 cm de parede, para mostrar o interior).
- **Texto e PDF:** "Parede 2 (B–C): 4,000 m, meia parede h 1,10 m"; "Forma 2 (meia parede, h 0,90 m):"; "Forma 3 (meia parede / mureta, h 0,45 m):".
- **Limites:** não existe em piscina e cisterna (a opção não aparece e a marca é ignorada); não muda área, perímetro nem volume; não há aviso se a altura digitada for maior que o pé-direito (o desenho corta no forro); a parede com meia parede passa a mostrar os campos "Compr." e "Altura" na linha de botões, então "+ Porta", "+ Janela" e "+ Item" dela ficam em Detalhes.

Testes da v2.2 (Chrome sem interface, 390 px): marcar pela tela de Detalhes e medir com a trena simulada; parede interna baixa e mureta desenhadas por cima; fila do que falta; planta com e sem espessura; corte atravessando e corte de frente; toque no topo no corte; texto; 3D (alturas conferidas no modelo: 1,10 / 0,90 / 0,45); PDF; DXF com a camada `MEIA_PAREDE`; voltar para parede inteira e marcar de novo; Desfazer; recarregar; piscina sem a opção. Regressão contra a v2.1 (levantamento sem meia parede): texto, cálculo, pendências, DXF, PDF, desenho e painel idênticos. As baterias da 1.2, 1.8, 1.9, 2.0 e 2.1 passaram. Sem erro de página. Não foi testada no iPhone.

### v2.1 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v2.0 que já estava no site (commit b36dd12, 12/12 15:14, enviado pelo usuário). **Só o `index.html` mudou.** `git pull` no clone local antes do próximo `git push`.

- **Janela de 3 e de 4 folhas** (pedido do usuário: "hoje só tem de 1 e 2"): em Detalhes → Folhas, a janela oferece 1, 2, 3 e 4 folhas, em qualquer tipo de abertura. O campo continua sendo `ab.nf` (1 a 4); levantamento antigo não muda.
- **Porta de correr** também vai até 4 folhas. Porta de giro, pivotante e sanfonada continuam com 1 ou 2; se uma porta de correr de 3 ou 4 folhas for trocada para outro tipo, `nf` volta para 2.
- **`nFolhas(ab)`** diz quantas folhas o desenho mostra: de correr tem pelo menos 2 (com `nf` 1 a tela avisa que o desenho mostra 2), janela até 4, porta que não é de correr até 2.
- **Planta:** janela de correr com uma folha por trilho, alternadas, com um pequeno trespasse (com 2 folhas o desenho é quase igual ao de antes); nos outros tipos, um montante entre as folhas. Porta de correr com mais de 2 folhas segue a mesma lógica.
- **Vista no corte:** linhas verticais dividindo as folhas (antes só a janela de correr tinha uma linha no meio). **3D:** o vidro da janela sai dividido nas folhas.
- **Texto e PDF:** a descrição passa a dizer ", 3 folhas" / ", 4 folhas". A área de vidro do visor (folha maciça com visor) multiplica pelo número de folhas.
- **Não mudou:** DXF (a esquadria sai com as mesmas linhas da planta, então as folhas novas entram na camada ESQUADRIA), medidas, volume teórico de janela de vidro (é largura × altura, não depende das folhas).

Testes da v2.1 (Chrome sem interface, 390 px): janela de correr de 3 e de 4 folhas, maxim-ar de 4, de abrir de 2 e de 3, porta de correr de 3 e porta de giro, em planta, corte, 3D, texto e PDF; escolha de "3 folhas" pela tela de Detalhes; porta de giro só oferece 1 e 2; trocar porta de correr de 3 folhas para giro leva a 2. Regressão contra a v2.0 (levantamento antigo, sem as folhas novas): texto, cálculo, pendências, DXF, PDF, desenho e painel idênticos. As baterias da 1.2, 1.8, 1.9 e 2.0 passaram. Sem erro de página. Não foi testada no iPhone.

### v2.0 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v1.9. **Só o `index.html` mudou.** Inclui a 1.8 e a 1.9, que ainda não tinham ido para o site (o site estava na 1.7 quando esta versão foi feita). `git pull` no clone local antes do próximo `git push`.

- **Vista 3D do ambiente** (pedido do usuário): botão "3D" ao lado das abas de planta e cortes. Levanta o ambiente a partir da planta e das alturas que o app já guarda: piso e níveis, paredes na altura do forro (inclusive forro inclinado), vãos de portas e janelas (janela com vidro, porta de giro com a folha aberta), bancos de 1 ou 2 níveis (fechado = bloco, aberto = tampo), aquecedor e gerador de vapor, peças da biblioteca (sofá, cama, mesa, cadeira, vaso, lavatório e box com forma própria; o resto como caixa), pontos de parede como plaquinhas e formas desenhadas por cima (fechada = pilar até o teto, aberta = parede interna). Piscina e cisterna saem como cava, com as paredes do piso até a borda.
- **Como desenha:** canvas 2D, sem biblioteca (`construir3D` monta os objetos, `render3D` projeta e pinta da face mais distante para a mais próxima). As paredes cuja face de dentro olha para a câmera saem inteiras; as do lado de quem olha saem com 12 cm de altura, para mostrar o interior. Camadas de pintura: piso, níveis, paredes do fundo, objetos, paredes da frente.
- **Uso:** arrastar gira e inclina, dois dedos aproximam, botões "Vista inicial", "Girar 90°" e "De cima". "Imagem" gera um PNG da vista para compartilhar.
- **Limites conhecidos:** vãos em parede curva não são recortados; porta de correr, pivotante e sanfonada saem só como vão; sem pé-direito medido usa 2,60 m (a tela avisa); a ordem de pintura é por distância do centro de cada objeto, então peças sobrepostas podem aparecer trocadas; não há 3D da planta geral nem página 3D no PDF.

Testes da v2.0 (Chrome sem interface, 390 px): sauna seca com banco de 2 níveis, aquecedor e porta; quarto com cama, armário, mesa, cadeira, sofá, porta, janela e tomada; banheiro com vaso, lavatório e box; sauna a vapor com forro inclinado; piscina de 1,40 m; giro com o dedo, pinça, vista de cima e imagem PNG; roteiro antigo comparado com a 1.9 (tudo idêntico); testes da planta geral, da biblioteca, do zoom, da porta e do banco refeitos. **Não testado no iPhone.**

### v1.9 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v1.8. **Só o `index.html` mudou.** Inclui a 1.8 (biblioteca de arquitetura). Vale o aviso de sempre: `git pull` no clone local antes do próximo `git push`.

- **Planta geral (juntar os cômodos):** ≡ → "Planta geral: juntar os cômodos" abre uma tela com todos os ambientes desenhados do cliente. Tocar na bolinha da porta de um cômodo e depois na porta do vizinho encaixa o segundo no primeiro: as portas coincidem e a parede fica no meio (espessura da parede informada ou 15 cm, `ESP_GERAL`). Arrastar move o grupo, "Girar 90°" gira o grupo, "Soltar" desfaz o encaixe, "Arrumar em fila" põe os grupos lado a lado, pinça e botões dão zoom. Mostra nome e área de cada cômodo e o total no título.
- **Dados:** `lev.geral = { pos: {ambId: {x, y, rot}}, pai: {ambId: {de, pa, pb}}, usada }`. Quem tem `pai` (encaixado pela porta `pb` na porta `pa` do cômodo `de`) tem a posição recalculada a partir do pai (`recalcularGeral`, `encaixeGeral`), então a planta geral acompanha quando uma medida do cômodo muda. Quem não tem pai fica onde foi arrastado. Só portas do contorno (forma 0) encaixam.
- **Desenho:** `desenharGeral` desenha cada cômodo com o desenho normal de planta (`desenharForma`, `desenharElemPiso`) em modo `GER`: `add()` deixa de fora as camadas de cota, texto e auxiliares (`OCULTA_GER`), `paredeTela` dá espessura padrão às paredes sem espessura e a porta do cômodo encaixado sai só como vão (`GER_VAO`), para não duplicar a folha. `T`/`Tinv` aceitam giro (`vista.c`, `vista.s`), que só existe enquanto a planta geral desenha.
- **PDF:** folha "Planta geral" depois do resumo (`folhaGeral`), na maior escala que couber, com a área de cada cômodo e o total. Só entra depois que o usuário encaixou ou moveu algo (`geral.usada`).
- **Escala mínima 1:50 para cômodos na exportação** (pedido do usuário): `pranchaAmbiente` agora escolhe a folha. Tenta A4 com a coluna de texto; depois A4 com o desenho na folha toda (o texto vai para a folha seguinte); depois A3, A2 e A1 do mesmo jeito, até a planta caber em 1:50 ou maior (`DEN_COMODO`, `PAPEIS`, `denPrancha`). `grupoInicial` separa planta e cortes antes de aceitar escala menor que 1:50. A planta geral fica fora da regra. Atenção: o id `geral` já existia (barra Desfazer/Exportar); a tela nova usa `plGeral`.

Testes da v1.9 (Chrome sem interface, 390 px): sala 5 × 4, quarto 3,5 × 4 e banheiro 2,4 × 1,6 encaixados pelas portas com toques na tela (posições conferidas por conta: 15 cm de parede, portas alinhadas), arrastar, girar, pinça, soltar, arrumar, recarregar a página, PDF de 5 folhas com a planta geral; PDF com cômodos de 2,4 × 2,0, 6 × 4,5, 9 × 7 e 16 × 10 m (todos em 1:50: A4, A3, A3 e A2) e 7,5 × 3,5 m (A4 com o desenho na folha toda); roteiro antigo comparado com a 1.8 (tudo idêntico); testes da biblioteca, zoom, porta e banco refeitos. **Não testado no iPhone.**

### v1.8 (12/12/2026)

Feita na conversa do claude.ai (celular), em cima da v1.7 publicada. **Só o `index.html` mudou** (o `sw.js` ficou o da 1.7). O usuário sobe à mão no GitHub: **`git pull` no clone local antes do próximo `git push`.**

- **Biblioteca de arquitetura** (pedido do usuário para levantar casa e apartamento): 19 peças em três grupos, com símbolo em planta e medida padrão. Banheiro: vaso sanitário, lavatório, bancada com cuba, box de chuveiro, banheira. Cozinha e serviço: pia de cozinha, bancada, fogão, geladeira, máquina de lavar roupa, tanque. Sala e quarto: mesa, mesa redonda, cadeira, sofá, poltrona, cama de casal, cama de solteiro, armário.
- **Como foi feito:** as peças entram no catálogo `ELEM` como itens de parede em caixa (`caixa: 1, movel: 1`), então herdam distância do canto, afastamento da parede, ângulo (`quadCaixa`) e a vista nos cortes. Cada uma tem `larg`, `fundo`, `h` padrão, `grupo`, `pede` (campos que entram na fila "Faltam": só a distância do canto nas louças, largura em bancadas, pia e armário, nada nos móveis soltos) e `rot` (se mostra a sigla na planta). Os outros campos são opcionais: em branco, vale a medida padrão.
- **Símbolos** (`simboloMovel`): desenhados com `poli` e `linha` na camada MOBILIARIO, em coordenadas da própria peça (u ao longo da parede, v para dentro do ambiente), então giram, escalam e saem iguais na tela, no PDF e no DXF. Cubas, bocas de fogão e almofadas têm tamanho real e não esticam com a bancada.
- **Escolha:** parede → "+ Item" mostra os grupos "Biblioteca · …" em grade de 3 com miniatura do símbolo (`miniaturaMovel`). Em piscina e cisterna a biblioteca não aparece.
- **Uso:** botão "↻ 90°" no painel gira a peça (`girarMovel`); tocar dentro de qualquer item em caixa (inclusive aquecedor e gerador) agora seleciona; no corte a peça sai como caixa na altura padrão, sem X.

Testes da v1.8 (Chrome sem interface, 390 px): as 19 peças em dois ambientes, giro, afastamento, toque dentro da peça, corte, texto, PDF, recarregar a página; roteiro antigo comparado com a v1.7 (texto, cálculos, planta, DXF e PDF idênticos); testes de zoom, porta e banco da 1.2 refeitos. **Não testado no iPhone.**

### v1.7 (12/12/2026)

- **Prancha em 1:50 quando cabe.** A escala passou a sair da medida real de cada desenho (`medirG` percorre linhas, polígonos, círculos e textos do grupo já desenhado; `medidaVista` guarda a medida por escala), no lugar das folgas estimadas da 1.5 (110 pt na planta, 50 pt no corte), que jogavam salas simples para 1:75. Agora planta e corte de uma sala de 2,40 × 2,00 m saem lado a lado em 1:50 ao lado do texto.
- **Mesma escala em todas as vistas do ambiente.** A 3ª vista só entra na prancha se não piorar a escala; senão vai para a folha seguinte, que não usa escala maior que a da prancha (`denMin`).
- **Título de cada vista logo abaixo do desenho**, com os títulos alinhados na mesma linha quando as vistas estão lado a lado (antes ficavam no pé da folha).

### v1.6 (12/12/2026)

- **Abrir outro cliente ficou à vista.** O menu ≡ virou "Cliente e ambientes" e começa por **Clientes**: "+ Novo cliente" (abre um levantamento vazio com o cursor no campo Cliente) e a lista dos outros clientes guardados no aparelho (toque abre). Antes isso ficava no fim do menu, como "Levantamentos neste aparelho → + Novo levantamento", e o usuário não achava. "Excluir este cliente e seus ambientes" foi para o fim. No código continua sendo um levantamento (`lev`); só o nome na tela mudou.
- **Nome do cliente no topo**, numa linha pequena acima do nome do ambiente (`cliTopo`): "Cliente · Obra", ou "Sem cliente" em laranja. Tocar nela abre o menu.
- **Rótulos dos campos de texto voltaram a aparecer** (Cliente, Obra, Endereço, Técnico, Nome…): a caixa ocupava a linha toda e escondia o rótulo. Agora a caixa tem 68% da largura.

### v1.5 (12/12/2026)

- **Banco aberto na planta:** traços soltos curtos, em vários sentidos, cinza claro (`tracosSoltos`, ladrilho `TRACOS` no referencial da parede, só entram traços inteiros dentro do banco). O usuário recusou ripas paralelas (alinham com o banco) e a hachura quadriculada (parece piso); escolheu esta entre 6 opções. Banco fechado continua com tampo cinza.
- **Seta do caimento do forro** desenhada por cima dos bancos e perto do centro, sem cobrir a marca ±0,00 (`desenharSetaForro`).
- **PDF: uma prancha por ambiente com planta, cortes e texto juntos** (`pranchaAmbiente`): desenhos à esquerda, na mesma escala-padrão, no arranjo que der a maior escala (lado a lado, empilhados, ou planta à esquerda e cortes à direita); à direita, sobre o carimbo, a coluna "medidas e itens" (letra de 8 pt, desce até 6,5 pt para caber). Até 3 vistas na prancha; só separa se a escala junta passar de 1:100 e do dobro da que a planta teria sozinha. O que não couber (cortes a partir do 3º, texto muito longo) segue em folhas seguintes (`folhaGrupo`, "4 a 5 · Cortes"; texto "(continuação)"). Um levantamento de 7 ambientes caiu de 16 para 9 folhas.
- **PDF: logo da Equiper no carimbo** de toda folha (`LOGO_EQ`, JPEG 280 × 257 tirado do papel de proposta do ERP, embutido em base64; entra uma vez no arquivo e é reusado em todas as folhas).
- **PDF: texto se compacta quando a última folha ficaria quase vazia** (`textoAjustado`: tenta letra 7%, 13% e 18% menor e fica com a primeira que economiza uma folha). Vale para o resumo e para a continuação do texto de um ambiente.

Testes da v1.5 (navegador do Claude Code): traços soltos num banco de 2 níveis inclinado; PDF de 7 ambientes com 9 folhas (resumo em 2, uma prancha por ambiente em 1:75 com planta, corte(s) e texto); ambiente com 4 cortes gera a prancha + uma folha "4 a 5 · Cortes"; logo conferido ampliado no visualizador de PDF. Não testado: texto tão longo que não caiba na coluna (vai para folha de continuação).

### Modelo de dados (v1.0)

`localStorage`: `equiper-lev-lista`, `equiper-lev-atual`, `equiper-lev-<id>`. Levantamento `{v:2, id, cab, ambientes:[amb], atual}`. Ambiente `{id, nome, tipo, sala:{formas, pe, temEscala}, forro, elems (itens no piso), regs (níveis), vigas, cortes, fotos, notas, prof, na, pesc, laje, agua, fat}`. Forma `{pts, paredes, fechado, cantos:[{e:'conf'|'pres'|'livre', a}], diags:[{a,b,med}], am, circ}`. Parede `{tipo, med, esp, ab:[portas/janelas], el:[itens de parede], mat, fl}`. A planta da v0.4/v0.5 (`equiper-medicao-v1`) é importada sozinha na primeira abertura (testado).

### Testes feitos na v1.0

No navegador do Claude Code (servidor local), pelos ganchos `window.__app`: retângulo e L, medidas e fila, diagonal, Todos 90°, arrasto de nó (L se ajusta como CAD), forma definida volta ao lugar, + nó / apagar nó, porta e janela, região elevada, cortes de sala, sauna, piscina e cisterna, volumes conferidos à mão (sauna com banco fechado e porta de vidro; piscina com rampa; cisterna total/útil/atual), NBR 10339, migração da v0.5, PDF (6 páginas, validado com pdftotext), DXF, botão de versão. **Nada disso foi testado com a trena nem com o dedo no iPhone.**

### Publicação

A partir da v1.0, o Claude Code publica com `git push` do clone local, quando o usuário autoriza.

### Próximos passos

1. Teste em obra da v1.0 e ajustes do que o usuário relatar.
2. Confirmar as faixas de volume marcadas com asterisco (Hot Max Extreme, Hot Dry Pro) e cadastrar as do Hot Dry Extreme; revisar os itens da conferência de obra com o usuário.
3. Conferir no Bluefy: compartilhar PDF/DXF, foto pela câmera, uso offline.
