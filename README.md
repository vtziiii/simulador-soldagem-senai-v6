# WeldForAll — Simulador de Soldagem SENAI · v9.7

**WeldForAll** junta o inglês *weld* (solda) com *for all* (para todos): "solda para todos", uma referência à acessibilidade.


Simulador 3D interativo (Three.js) da oficina de soldagem do SENAI, em um único arquivo HTML.

**Abrir no navegador:** https://simulador-soldagem-senai-v6.vercel.app/

No Android, abra o link no Chrome e use **⋮ → Adicionar à tela inicial** para criar um atalho (funciona como aplicativo).

## Processos

- **MIG**: arame tubular E71T-1C, com escória (solde puxando e remova a escória).
- **MAG**: arame maciço ER70S-6, sem escória (gás ativo, solde empurrando).
- **TIG** e **Eletrodo revestido**.
- **Eletrodo de carvão** (novo na v9.5), com dois modos: **Soldagem** (arco com eletrodo de carvão/grafite, CAW) e **Goivagem (arc-air)** (remoção de metal com eletrodo de carvão e ar comprimido, CAC-A).
- **Oxicorte** (posições 1G a 4G): regulagem de oxigênio e acetileno (acetileno nunca acima de 1 bar), tipo de chama pela mistura, bico pela espessura da chapa, ordem de acender e apagar, preaquecimento até o vermelho-cereja, alavanca do oxigênio de corte e avaliação própria dos defeitos de corte (ISO 9013) com dicas "Foque nisto".

## Novo na v9.7

- **Tocha de goivagem com carvão usando o modelo enviado por você**: a tocha da Goivagem (arc-air, CAC-A) agora é o modelo 3D (STL) que você mandou, com o cabeçote de mandíbulas, a alavanca com mola, a empunhadura e os cabos. O modelo foi simplificado para rodar leve no celular e recebeu acabamento de cobre no cabeçote, isolador preto e borracha na empunhadura e nos cabos. O eletrodo de grafite cobreado (com a ponta cinza que fica incandescente) continua o mesmo e fica preso nas mandíbulas, no mesmo lugar e ângulo de antes, e os 4 jatos de ar continuam saindo sob o eletrodo (botão **Ar da tocha**, tecla J). O eletrodo de carvão que vinha junto no arquivo foi retirado para não duplicar o eletrodo do simulador.
- **Câmera da goivagem mais afastada**: a vista mostra a tocha inteira, inclusive no celular.
- A **Soldagem** com eletrodo de carvão continua com o porta-grafite simples, e os demais processos não mudaram.
- **Porosidade com cara de furo de verdade**: os poros abertos na superfície do cordão agora aparecem como pequenos furos, com interior escuro e rebaixado e borda um pouco mais clara/oxidada, tamanhos variados de cerca de 0,5 a 2 mm e distribuição em grupos aleatórios quando a porosidade acontece (por exemplo, sem gás ou com contaminação). O desenho usa um disco rente ao cordão com sombreado de cavidade (normal inclinada) e escurecimento, leve o bastante para o celular. Poros internos, como os cobertos pela escória, continuam invisíveis na superfície. As notas e as regras que geram a porosidade não mudaram.
- **Acabamento com 3 a 5 cordões lado a lado**: em **Cordões de acabamento** dá para escolher 3, 4 ou 5 cordões (5 é o recomendado), tanto na soldagem completa do **chanfro em V** quanto no **topo reto**. A opção **1 cordão largo** mantém o acabamento de antes, e é a que vem marcada, para a soldagem completa continuar igual. No chanfro em V, os cordões de acabamento vêm depois da raiz e do enchimento. No topo reto, vem primeiro o passe de base e depois os cordões de acabamento. Cada cordão tem uma guia verde, no mesmo verde do anel de ritmo: um anel que anda com o ritmo e uma linha ao longo da junta na posição daquele cordão. Os cordões vizinhos devem se sobrepor de 30 a 50% e cobrir toda a largura, com uma pequena margem além de cada borda. A nota do acabamento premia de 3 a 5 cordões com sobreposição uniforme e cobertura completa, e desconta falhas entre cordões, bordas descobertas, mordedura nas bordas, sobreposição fora da faixa ou desigual e menos de 3 cordões numa junta larga. A orientação aparece na tela e é falada com a voz do Antonio (botão 🔊 ao lado do seletor, e durante o passe quando a voz está ligada).

## Novo na v9.6

- **Tocha de goivagem a ar remodelada (CAC-A)**: a goivagem agora usa uma tocha inspirada nas Arcair K3000/K4000 — empunhadura de borracha serrilhada, isolador frontal preto resistente ao calor, cabeçote de liga de cobre inclinado ~15° com cabeça giratória, mandíbula inferior com 4 furos de ar (jato sob o eletrodo, ao longo dele), alavanca de aperto com mola, alavanca da válvula de ar e cabo concêntrico (corrente + ar) com conexão giratória. Texturas procedurais novas: serrilhado da empunhadura, cobre com desgaste e manchas de calor, eletrodo de grafite cobreado cuja ponta fica cinza (cobre descascado) e incandescente durante o arco, esfriando depois. O comprimento visível do eletrodo segue a sobra (stickout) regulada. A soldagem com eletrodo de carvão mantém o porta-grafite simples.
- **Início e fim da goivagem revisados**: botão **Ar da tocha** (tecla J) abre/fecha a válvula de ar, que começa aberta; o chiado do ar soa com a válvula aberta. O canal entra em rampa suave no início e sai em rampa limpa quando o arco é cortado levantando o eletrodo. Abrir o arco com o ar fechado gera o defeito *Arco aberto com o ar fechado* (reprova); espetar o eletrodo (arco ~0) gera *Eletrodo espetado ao abrir o arco* com um buraco no início; cortar o arco com o ar fechado ou finalizar o passe com o arco aberto gera *Borra no fim do canal*, sem rampa limpa. As rampas corretas não contam como canal raso.
- **Canal sem borrões por cima**: o metal soprado pelo ar cai à frente e dos lados, longe do canal, que fica visível do início ao fim.

## Novo na v9.5

- **Canal em U 3D nítido e progressivo na goivagem (CAC-A)**: corrigido o uniforme de textura do shader da chapa (`uGvT`), a fórmula de recorte do fundo do canal e a malha da calha (seção em U com 7 pontos por bin, fundo escuro sombreado e paredes metálicas brilhantes), sobre chapa sólida sem carepa nem pontos de solda. O sulco abre progressivamente atrás do eletrodo, permanece visível na câmera padrão em celular (390 px) após encerrar o passe e funciona tanto no toque 1:1 quanto por `__sim.input`.
- **Pontuação consistente em Soldagem (CAW) e Goivagem (CAC-A)**: calibrada a penetração base de CAW (`p0`), os parâmetros de 4F, o peso de regulagem (20%), a penalização de polaridade invertida, corrente/ar/velocidade/ângulo/arco fora da EPS e o impacto de defeitos. Defeitos críticos reprovam e somente técnica próxima da perfeita atinge 99–100.
- **Voz 100% Microsoft Antonio Neural (`pt-BR-AntonioNeural`) em arquivos Opus estáticos (`audio/`)**: todos os textos fixos e dinâmicos do simulador — Como usar, Mais, Posição (1F–4F), EPS (todos os processos e posições), Avaliação, Dicas, Detalhes, Melhor nota, Histórico, Observações vazias e respostas do Ditado — são narrados pela voz masculina neural Antonio, montada a partir de 285 clipes distribuídos em 5 arquivos Opus (`audio/howto.js`, `more.js`, `pos.js`, `eps.js`, `bank.js`), reduzindo o `index.html` de 1,47 MB para 624 KB. Somente texto livre digitado ou ditado pelo usuário em Observações recorre ao `speechSynthesis` do aparelho, priorizando voz masculina `pt-BR`.

## Novo na v9.4

- **Novo processo "Carvão"** no seletor de processos, ao lado de MIG, MAG, TIG, Eletrodo e Oxicorte. Ao escolher **Carvão**, aparece o seletor **Soldagem / Goivagem (arc-air)**.
- **Soldagem com eletrodo de carvão (CAW):** eletrodo de grafite em CC− (eletrodo negativo) e vareta de aço de adição. EPS: grafite Ø 6,4 mm, 60–85 A, arco de 6 a 9,5 mm, avanço de 2,5 a 3,5 mm/s, puxando, chapa de aço carbono de 4 mm em topo reto. O cordão é mais largo, mais plano e menos regular que o do TIG. Funciona nas posições 1G a 4G e 1F a 4F, no chanfro em V e no multipasse.
- **Goivagem (arc-air, CAC-A):** eletrodo de grafite cobreado em CC+ (eletrodo positivo), com jato de ar comprimido que sopra o metal fundido. EPS para aço carbono com eletrodo Ø 6,4 mm: 300–400 A em CC+, ar de 5,5 a 6,9 bar (80–100 psi), eletrodo saindo de 50 a 150 mm da tocha, ângulo de 30° a 45° puxando e avanço de 6 a 10 mm/s. A goivagem abre um **canal em U** na chapa, com o metal fundido e a escória soprados para a frente em um jato de fagulhas. A avaliação mede profundidade, largura, continuidade e desvio do canal e aponta canal raso, fundo irregular, canal largo, borra e depósito de carbono. As dicas "Foque nisto" lembram os EPIs: protetor auricular, máscara, avental e luvas de raspa, além de ventilação. A goivagem vale para chapa plana nas posições 1G a 4G.
- A ficha EPS, a avaliação e as dicas dos dois modos são lidas em voz alta pelos ícones 🔊. No ditado, **"processo carvão"** escolhe a soldagem com carvão e **"processo goivagem"** escolhe a goivagem. O controle pelo Arduino também funciona nos dois modos.
- **Como soldar** ganhou um item sobre o eletrodo de carvão, e o áudio gravado desse texto foi refeito com a mesma voz.
- Os demais recursos continuam iguais.

## Novo na v9.3

- **Ícone de alto-falante ao lado dos textos:** um pequeno botão 🔊 fica ao lado de **Ficha EPS completa**, ao lado da **nota e do resultado** da avaliação, ao lado do título das dicas **Foque nisto** e ao lado de **Observações**. Toque no ícone para ouvir aquele texto. Toque de novo enquanto ele lê para parar; durante a leitura o ícone fica laranja e mostra um quadrado de parar.
- Os ícones aparecem sempre, mesmo com a opção **Voz** desligada. Em navegadores que não leem em voz alta, eles ficam ocultos.
- Em **Mais opções**, a caixa **Voz** continua com **🎤 Ditar**, **⏹ Parar**, a leitura automática da avaliação no fim do passe e o campo **Observações**. Os botões "Ler EPS" e "Ler avaliação" dessa caixa foram retirados, porque os ícones ao lado dos textos fazem o mesmo.
- Os demais recursos continuam iguais.

## Novo na v9.2

- **Novo nome: WeldForAll.** O simulador agora se chama **WeldForAll — Simulador de Soldagem SENAI**. O nome aparece no título da página e no topo da tela, com "Simulador de Soldagem SENAI" como subtítulo e o selo SENAI. O atalho da tela inicial passa a se chamar **WeldForAll**; no Android, se você já tinha o atalho, remova-o e adicione de novo (Chrome → ⋮ → Adicionar à tela inicial) para ver o nome novo.
- **Voz:** em **Mais opções**, marque **Voz: ler a EPS e a avaliação em voz alta**. Aparecem os botões **🔊 Ler EPS** (processo, posição, junta, ficha EPS e regulagem atual da máquina), **🔊 Ler avaliação** (nota, situação, notas por critério, dicas "Foque nisto" e descontinuidades), **🎤 Ditar** e **⏹ Parar**. Também há um botão **🔊 ouvir** ao lado de "Ficha EPS completa" e **🔊 Ouvir avaliação** na avaliação.
- **Leitura automática:** com a voz ligada, a avaliação é lida em voz alta ao fim de cada passe.
- **Ditado:** toque em **🎤 Ditar** e fale em português. Comandos: "ler EPS", "ler avaliação", "parar", "processo TIG" (MIG, MAG, eletrodo, oxicorte), "posição 2G" (1G a 4G e 1F a 4F), "corrente 120", "tensão 18", "arame 5", "vazão 12", "ângulo 10", "iniciar passe" e "finalizar passe". Comece com "observação …" para anotar uma observação; qualquer outra frase também é guardada em **Observações**. As observações aparecem na tela e são incluídas quando a EPS ou a avaliação é lida. "Apagar observações" limpa o campo.
- **Requisitos da voz:** o Chrome do Android lê em voz alta e reconhece a fala. O ditado pede permissão para usar o microfone e precisa de conexão com a internet. Em navegadores sem ditado, o botão do microfone fica desativado com um aviso. A voz em português do Brasil depende das vozes instaladas no aparelho; se não houver, o navegador usa a voz padrão.
- Os demais recursos continuam iguais.

## Novo na v9.1

- **Novo nome: WelUnio.** O simulador agora se chama **WelUnio — Simulador de Soldagem SENAI**. O nome aparece no título da página e no topo da tela, com "Simulador de Soldagem SENAI" como subtítulo. O selo SENAI continua igual.
- **Atalho da tela inicial com o novo nome:** o atalho passa a se chamar **WelUnio**. No Android, se você já tinha o atalho, remova-o e adicione de novo (Chrome → ⋮ → Adicionar à tela inicial) para ver o nome novo.
- Os demais recursos continuam iguais.

## Novo na v9.0

- **Conectar Arduino:** em **Mais opções** há o botão **Conectar Arduino**. Ele lê, pelo cabo USB, as linhas JSON (115200 baud) enviadas pelo Arduino do kit portátil e move a tocha do simulador: posição, lateral, distância, ângulos e gatilho. O estado da conexão aparece ao lado do botão; o mesmo botão desconecta. Se o cabo for removido, o simulador avisa e apaga o arco. Linhas incompletas ou inválidas são ignoradas.
- **Navegador:** a conexão usa a Web Serial, disponível no Chrome ou no Edge de um computador. Em navegadores sem esse recurso (incluindo o Chrome do celular Android), o botão fica desativado e mostra um aviso.
- Os demais recursos continuam iguais.

## Novo na v8.9

- **Poça seguindo a trajetória do cordão:** a poça acompanha o caminho que o cordão está fazendo, inclusive no zigue-zague e nas curvas feitos à mão, e fica orientada pela trajetória recente. Ela continua presa à ponta do cordão, sem a faixa escura entre a poça e o cordão recém-solidificado.
- **Resfriamento mais curto atrás da poça:** logo atrás da poça o cordão está mais incandescente (branco-amarelado junto à poça, depois laranja vivo e vermelho) e esfria rápido até o cinza/prateado do metal sólido, a poucos milímetros da poça, em vez de ficar laranja por um trecho longo.
- **Poça reagindo ao calor, ao chicote e à parada do arco:** a poça muda de tamanho e de brilho conforme o calor; no chicote ela esfria e apaga um pouco; ao apagar o arco ela encolhe enquanto esfria.
- **Resfriamento da chapa:** ao levar a chapa para a água, as tochas e as ferramentas ficam paradas fora da água.

## Novo na v8.8

- **Movimento da tocha feito pelo aluno:** o zigue-zague, a meia-lua e o chicote agora são feitos à mão (dedo, mouse, teclado ou Arduino). A tocha não oscila nem avança sozinha. O movimento automático continua só como opção de demonstração ("Movimento automático"), desligada por padrão. O cordão responde ao movimento real: o zigue-zague à mão alarga o cordão.
- **Arrasto 1:1 no celular:** o dedo arrasta a tocha a partir de onde ela está, sem ela pular para baixo do dedo.
- **Escamas mais finas:** os cordões não têm mais o aspecto de mola com anéis grossos e altos; as escamas ficam finas e rasas em todas as posições. Continuam com mais relevo no TIG que no MAG, e no MAG que no MIG.
- **Poça rente ao cordão:** a poça fica na altura do cordão que ela continua, na ponta dele, seguindo a junta; cor menos saturada, com centro amarelo-claro.
- **Sem escória sobre o metal líquido:** a escória não cobre a ponta do cordão que ainda está sob a poça.
- O anel de ritmo verde e os demais recursos continuam iguais.

## Novo na v8.7

- **Filetes (1F a 4F):** cordão distribuído por igual entre as duas chapas, com pernas iguais e perfil mais liso quando a técnica está correta; mirar fora do canto ou mudar o ângulo de trabalho ainda deixa as pernas desiguais, e a nota cobra isso.
- **Pausa ou avanço lento no filete:** o metal em excesso se espalha ao longo da junta e o volume satura, então a elevação fica moderada, sem as escamas enormes de antes. O desenho limita a elevação, mas a avaliação usa a altura física, então pausas longas continuam perdendo nota.
- **Chanfro em V:** o depósito fica centrado no chanfro e o reforço tem limite moderado nos passes de enchimento e acabamento.
- **Poça de fusão:** nos filetes ela fica no canto da junta e segue o cordão, não a ponta do eletrodo quando a tocha está deslocada; no filete a superfície líquida enche o canto até os pés. Na chapa, a poça tem a largura do cordão e forma de gota alongada, com ondulação mais suave.
- O restante (interface, selo SENAI, API window.__sim, Arduino, posições, oxicorte, esmerilhadeira, multipasse, chapa limpa e anel de ritmo verde) continua igual.

## Novo na v8.6

- **Cordão com textura por processo**: TIG com escamas marcadas, nítidas e regulares, e acabamento polido e brilhante; MIG (arame tubular), depois de remover a escória, com superfície mais lisa e escamas suaves; MAG (arame maciço) com marcas em anel, menos nítidas que as do TIG, e cordão mais alto. O eletrodo revestido continua igual.
- **Anel-guia de ritmo verde vivo**: o anel que marca o ritmo do avanço ficou verde vibrante, mais visível através da lente e do clarão do arco, e continua aparecendo mesmo quando o soldador está no ritmo.
- A poça fluida, o movimento da tocha e os demais recursos da v8.5 continuam iguais.

## Novo na v8.5

- **Poça fluida que segue a tocha**: a poça acompanha a tocha com um pequeno atraso (inércia), estica no sentido do avanço quando a tocha anda rápido, alarga quando a tocha para e incha do lado em que ela demora no tecimento. O ponto do arco é pequeno e branco, o líquido é amarelo-alaranjado com reflexos, e a borda desce em menisco até as chapas.
- **Cordão formado pelo movimento**: a largura, a altura, o caminho e a posição das escamas seguem a velocidade, as pausas e o tecimento da tocha (chicote, círculos/E, triângulos/zigue-zague, reto puxando ou empurrando). No tecimento vertical, as escamas formam o V.
- **Acabamento da v8.4 mantido**: o cordão pronto usa os mesmos materiais, cores e escamas em relevo da v8.4 (TIG inox dourado, MIG com escória, MAG com silicato, eletrodo), agora com a forma dada pelo movimento.
- **Brilho de resfriamento**: com o arco aberto, o cordão recém-solidificado logo atrás da poça fica laranja-amarelado e esfria para laranja, vermelho e apagado ao longo de uns 18 mm.
- Vale para MIG, MAG, TIG (poça mais calma) e eletrodo, em todas as posições e no multipasse. O oxicorte não muda.

## Novo na v8.4

- **Cordão se formando ao vivo com relevo de verdade**: cada escama agora sobe e desce na própria geometria do cordão (não é só textura), com sombra funda entre uma e outra e o perfil visível de lado. A mão instável (velocidade que oscila, distância ou ângulo fora da faixa) deixa escamas desiguais e mais altas; a mão firme deixa escamas regulares. No multipasse, a raiz e os enchimentos já depositados mantêm o mesmo relevo.
- **Poça e lente da máscara**: o metal recém-solidificado fica laranja/vermelho e esfria para cinza ao longo de alguns centímetros atrás da poça. Com o arco aberto a cena escurece e só a poça e o entorno ficam visíveis, como pela lente da máscara; a tonalidade vai de 9 a 13 (ou sem lente) com − e + no topo da cena e fica guardada.
- **Medidores de técnica ao vivo**: barra compacta embaixo da cena com faixas vermelho/amarelo/verde e marcador para avanço (mm/s), bico-peça ou arco (mm), mira (desvio lateral da junta, mm), ângulo de avanço (empurrando/puxando) e, nos filetes, ângulo de trabalho. As faixas são as mesmas da avaliação do processo, posição e passe. No topo aparece a precisão de trajetória (%). No celular em pé a barra fica em uma coluna, sem tampar a poça.
- **Câmera**: a visão Frente continua acompanhando a poça; o botão ⌖ re-centraliza a câmera a qualquer momento.

## Novo na v8.3

- **Cordões no estilo do modelo 3D de referência, mais fiéis à solda real**: cada escama agora é a borda de trás da poça solidificada (centro atrasado e pontas abertas para o sentido do avanço), com perfil "dente de serra" (sobe rápido depois do vinco e desce devagar), vinco fino e escuro entre escamas, altura diferente de uma escama para outra e irregularidade própria de cada processo. Os cordões refletem uma luz neutra de estúdio, então o metal se lê como aço/inox, sem o laranja das cortinas.
- **TIG em inox (padrão do processo)**: "moedas empilhadas" nítidas, prata clara com película fina de óxido (palha/dourado) que vai a violeta e azul nas bordas e quando o calor sobe; ZTA do inox em faixas graduais (azul junto ao pé → violeta → bronze → dourado → palha); pés estreitos e sem respingos; autógeno mais liso. Vale na horizontal, na vertical e nos filetes.
- **MAG**: escamas cheias e contínuas, aço cinza com manchas azuladas, "casca de laranja" fina, ilhas de silicato vítreo escuro menores e ZTA com óxido azul-escuro junto ao pé e faixa marrom.
- **MIG (tubular)**: escória escura, fosca e craquelada antes da picagem; depois, metal claro com escamas regulares e restos de escória presos nos vincos e nas bordas; ZTA com fuligem.
- **Eletrodo revestido**: escamas grossas, espaçadas e irregulares, manchas azuladas de óxido, vincos e bordas marrons com restos de escória, escória marrom pesada antes de picar, ZTA com fuligem.
- **Vertical (3G/3F)**: com tecimento, as escamas viram "V/triângulo" bem aberto e marcado, como na referência; no passe reto continuam em meia-lua.

## Novo na v8.2

- **Cordões com textura mais real**: escamas com relevo tridimensional (cristas e vales com sombra própria), micro-rugosidade metálica e brilho especular de contraste, variação natural de uma escama para a outra (espaçamento, curvatura e altura), pés do cordão molhando a chapa, ZTA com cores de revenido graduais (palha, dourado, roxo e azul, do cordão para fora) e escória do MIG e do eletrodo escura, áspera e fosca, bem diferente do metal limpo que aparece depois da picagem. Vale para MIG, MAG, TIG e eletrodo, em 1G–4G e 1F–4F, junta reta ou em V, passe único ou multipasse, inclusive filetes e as "moedinhas" do TIG.
- **Suporte das chapas fora da frente**: na sobrecabeça (4G, 4F e oxicorte 4G) o braço e a garra agora seguram a chapa pela ponta e pelo lado, e não atrás da junta. Poça, junta e cordão ficam livres nas visões Frente, Lateral e Livre durante todo o passe, sem tampar a câmera.
- **Regulagem requerida por passe** (raiz, enchimento e acabamento): ao lado de cada comando da máquina aparecem a faixa da EPS do passe atual e um indicador (✓ dentro, ↑ ↓ fora, com faixa verde sob o controle); um cartão no topo lista o que ajustar antes de iniciar e o que vale durante o passe; ao avançar para o próximo passe, o cartão destaca o que mudar na máquina; a ficha EPS ganhou uma tabela com os três passes. As faixas são as mesmas usadas na avaliação. Funciona no celular.

## Novo na v8.1

- **Escamas na vertical (3G)**: as escamas do cordão agora têm forma de "V/meia-lua" apontando no sentido do avanço, com relevo e sombra, iguais às da posição plana (1G/2G), em todos os processos e nos dois tipos de junta. Revisão de todas as posições (1G–4G e 1F–4F) e processos, com ajustes de consistência.
- **Esmerilhadeira remasterizada**: disco de lamelas com rótulo e desfoque de movimento, proteção, corpo com rótulo e cabo lateral; faíscas tangentes ao disco que esfriam de amarelo a vermelho, deixam rastro, estouram e quicam na bancada; som com partida, zumbido do motor, desaceleração e ruído de contato que varia com a pressão; a chapa perde a carepa e as manchas de óleo e revela metal brilhante com riscos finos na direção da passada. Ocupa menos da tela. A opção **Chapa já limpa** agora mostra metal recém-esmerilhado e brilhante.
- **Oxicorte em várias posições**: plana (1G), horizontal em chapa vertical (2G), vertical (3G, descendo ou subindo) e sobrecabeça (4G). Cada posição muda a pose do maçarico, a câmera, o sentido das faíscas e da escória (que caem pela gravidade), o som e a avaliação (tolerância de velocidade e de ângulo, esquadro, estrias, borra presa embaixo). Na sobrecabeça há aviso de segurança e penalidade por causa da escória caindo sobre o operador.

## Novo na v8

- **Visão de frente durante o passe**: a câmera fica por cima, à frente da tocha, olhando para dentro do chanfro em V (raiz, enchimento e acabamento à vista) e acompanha o avanço; a tocha fica translúcida quando tampa a poça. Botão **Visão** (ou tecla **V**) alterna entre **Frente**, **Lateral** e **Livre**. Iluminação da chapa na 3G corrigida.
- **Cordões em filete com textura nova**: escamas de solidificação que seguem a velocidade e o tecimento, pés do cordão fundindo nas duas chapas, brilho metálico, faixas de revenido na mesa e na alma, respingos no MAG, ilhas de silício e escória escura no MIG e no eletrodo.
- **TIG remasterizado**: escamas "de moedas empilhadas" marcadas pelos toques da vareta, acabamento prateado com leve cor palha/dourada nas bordas, pés estreitos e sem respingos; o autógeno tem escamas mais finas e lisas.
- **Esmerilhadeira (Preparar chapa)**: a chapa vem com carepa e óleo; arraste a esmerilhadeira 3D (disco girando, faíscas e som) para deixar o metal brilhante ~15 mm de cada lado da junta, com a porcentagem limpa na tela. Só limpa a superfície, não remove material. Soldar sem limpar gera poros e o defeito **Chapa sem limpeza** (vale para topo, acabamento do V e filetes; oxicorte não muda). Opção **Chapa já limpa** (ao lado de **Chapa suja (esmerilhar)**): a chapa já vem limpa, a esmerilhadeira é dispensada e não há penalidade. A escolha fica guardada.
- **Resfriar peça**: ao terminar, a tenaz leva a peça até a cuba d'água, com vapor e chiado; o brilho some e a cor de revenido fica. Pode ser pulado.

## Novo na v7

- **Chapa chanfrada em V** (60°, 10 mm; 6 mm no TIG, com fresta e nariz) nas posições 1G, 2G, 3G e 4G, além do topo reto.
- **Soldagem completa**: raiz → enchimento(s) → acabamento, um passe sobre o outro, com EPS própria de cada passe, remoção de escória entre passes (MIG e eletrodo), defeitos entre passes (falta de penetração na raiz, falta de fusão lateral, inclusão de escória, bordas sem cobertura) e nota da junta com macrografia em camadas. Ou **passe único** (só a raiz). Filetes continuam em passe único.
- Texturas do bisel e da bancada e oficina mais completa (cortinas de solda, painel de ferramentas, luminária, faixas no piso), simplificadas no modo leve.

Inclui ficha EPS, inspeção do cordão/corte, quizzes e suporte a controle por Arduino (mapa de teclas).

## Arquivos

- `index.html`: o simulador completo.
- `manifest.webmanifest` e `icon.svg`: instalação como atalho na tela inicial do Android (Chrome → ⋮ → Adicionar à tela inicial).
