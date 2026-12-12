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

**Versão publicada:** v1.0 (12/12/2026). Para conferir: o botão redondo no alto, ao lado do `⋯`, mostra o número da versão. Tocar nele busca uma versão nova no site e oferece "Atualizar agora" (os dados ficam no aparelho). Também aparece no rodapé do menu `⋯`.

### Como se publica (importante)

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
- **Cisterna:** tampa (retangular ou redonda, amarrada às paredes), profundidade da boca ao fundo, pescoço, laje, nível da água, entrada, extravasor, saída, dreno. Volume total, útil e atual em litros.
- **Piscina:** ralos de fundo, retorno, hidro, aspiração, ladrão, coadeira, refletor, nivelador, cascata, escada. Profundidade, nível d'água (ou o ladrão mais alto), níveis/rampas, volume em litros. Conferência com a NBR 10339 (ralo único, 1,5 m entre ralos, coadeiras e retornos por área/volume, profundidade de retornos e aspiração), escrita com palavras próprias.
- **Outros:** pilares/muretas amarrados por medida às paredes, vigas, parede curva (corda + flecha), círculo (diâmetro), fotos presas a um ponto da planta (guardadas no IndexedDB), notas.
- **Levantamento (≡):** cliente, obra, endereço, data, técnico, observações; vários ambientes; vários levantamentos guardados no aparelho.
- **Exportar:** resumo, PDF (gerador próprio: capa/resumo, planta e cortes em escala-padrão com carimbo Equiper, dados, fotos), DXF R12 em metros com camadas, texto, backup .json (com fotos) e importação.
- **Uso sem internet:** `sw.js` (segundo arquivo do site). Pode não funcionar no Bluefy; no Safari/Chrome funciona.
- **Botão de versão:** redondo, no alto; busca atualização no site.

### v1.1 (12/12/2026)

"Novo desenho" virou **"Apagar desenho"**: apaga na hora (planta, cortes, itens) e mostra um aviso com o botão **Desfazer** por 8 segundos. O botão Desfazer de baixo também traz de volta.

### Modelo de dados (v1.0)

`localStorage`: `equiper-lev-lista`, `equiper-lev-atual`, `equiper-lev-<id>`. Levantamento `{v:2, id, cab, ambientes:[amb], atual}`. Ambiente `{id, nome, tipo, sala:{formas, pe, temEscala}, forro, elems (itens no piso), regs (níveis), vigas, cortes, fotos, notas, prof, na, pesc, laje, agua, fat}`. Forma `{pts, paredes, fechado, cantos:[{e:'conf'|'pres'|'livre', a}], diags:[{a,b,med}], am, circ}`. Parede `{tipo, med, esp, ab:[portas/janelas], el:[itens de parede], mat, fl}`. A planta da v0.4/v0.5 (`equiper-medicao-v1`) é importada sozinha na primeira abertura (testado).

### Testes feitos na v1.0

No navegador do Claude Code (servidor local), pelos ganchos `window.__app`: retângulo e L, medidas e fila, diagonal, Todos 90°, arrasto de nó (L se ajusta como CAD), forma definida volta ao lugar, + nó / apagar nó, porta e janela, região elevada, cortes de sala, sauna, piscina e cisterna, volumes conferidos à mão (sauna com banco fechado e porta de vidro; piscina com rampa; cisterna total/útil/atual), NBR 10339, migração da v0.5, PDF (6 páginas, validado com pdftotext), DXF, botão de versão. **Nada disso foi testado com a trena nem com o dedo no iPhone.**

### Publicação

A partir da v1.0, o Claude Code publica com `git push` do clone local, quando o usuário autoriza.

### Próximos passos

1. Teste em obra da v1.0 e ajustes do que o usuário relatar.
2. Confirmar o fator de vidro da sauna com o catálogo do fabricante usado pela Equiper.
3. Conferir no Bluefy: compartilhar PDF/DXF, foto pela câmera, uso offline.
