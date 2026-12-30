# Como gerar rotas com Pedro Pathing

Use este guia para gerar a rota do drivetrain do Escorpião. O [modelo local do Visualizer](pedro-pathing-modelo.pp.json) veio de uma exportação BIOBUZZ no formato `2.0.0`. Ele contém a geometria de referência do campo exportada em `shapes` e um trecho de exemplo. Abra esse modelo para gerar uma nova rota, mesmo quando a equipe mandar só a sequência em palavras. Peça outro export se houver incompatibilidade de formato ou se a tarefa usar outro campo e faltar a geometria.

Consulte o [plano do robô](robot.md), o [CAD](cad.md) e as regras de trabalho do [AGENTS.md](../AGENTS.md). Trate as poses do exemplo e os parâmetros de simulação do modelo como valores editáveis da prévia.

## Converter o pedido em movimento

> **Partida obrigatória no BIOBUZZ.** O robô deve começar encostado na parede perimetral do campo. Em `startPoint`, posicione o centro do robô de modo que seu envelope inicial toque a parede e fique inteiramente dentro do campo. Confira o contato na prévia e ajuste a pose quando as dimensões físicas forem medidas. [Manual BIOBUZZ TU12, §11.3, regra G304.C, p. 102](https://ftc-resources.firstinspires.org/ftc/game/manual?fid=71b3f40c-229b-4af1-a51a-08adafb29597#page=102)

1. Leia a sequência solicitada e identifique a aliança, a pose inicial, as poses de ação, os obstáculos, o corredor do parceiro e a pose de estacionamento. Resolva pontos intermediários e controles de curva com os dados disponíveis. Quando uma escolha mudar a estratégia ou impedir uma rota plausível, pergunte só por essa escolha.
2. Separe a geometria do caminho da orientação do chassi. Em Mecanum, o chassi pode andar de lado ou de ré mantendo a frente apontada para o alvo. Prefira transições suaves nos corredores livres. Ao unir trechos que devem fluir, aproxime as tangentes de saída e entrada e preserve a continuidade do rumo. Use os critérios de localização abaixo ao escolher entre rotas que cumprem a mesma tarefa.
3. No primeiro trecho do AUTO, desencoste em linha reta só o necessário para ganhar folga da parede. Estime a folga com o envelope e marque a posição como provisória até medir. Para tiros frontais, coloque a pose no eixo da abertura da CELL alvo quando houver espaço e aponte a frente para ela. Se a CELL levantada mudar, recalcule a pose com base no novo alvo.
4. Nas Flowers, proponha alinhamento prévio, aproximação reta e recuo reto com orientação fixa. Inicie o giro depois que os cantos e o coletor tiverem folga. Durante o deslocamento livre, gire enquanto anda quando isso suavizar a chegada.
5. Planeje a chegada ao PARK e reserve a passagem e a pose final do parceiro. Use as orientações e a referência de vaga abaixo.
6. Configure pausas apenas onde o pedido exigir tempo de ação. As pausas são para revisar o deslocamento na prévia. A lógica dos mecanismos e os tempos físicos são definidos em tarefas próprias.

### Contexto informado para propostas BIOBUZZ

Quando a equipe pedir uma rota com pontuação na HIVE, leve em conta o cenário que ela descreveu: o robô começa com quatro PÓLENS, cada Flower do roteiro fornece quatro e a CELL inicial tem três NÉCTARES. Nesse cenário, a equipe espera virar a CELL inicial com a carga de quatro. Para a outra CELL, considere dois lotes de quatro antes da próxima virada se nenhum outro elemento entrar. Assim, os dois lotes de coleta podem usar o mesmo lado de tiro enquanto a CELL continuar para cima. Considere a contribuição do parceiro e disparos perdidos ao avaliar a sequência. Confira o manual oficial vigente antes de tratar a premissa como regra ou afirmar a pontuação.

Os rascunhos anteriores usaram **2.400 ms** para um lote de quatro disparos e **1.000 ms** para coleta. Use esses tempos como referência provisória só se o pedido precisar dessas pausas e a equipe ainda não tiver informado valores. Em deslocamento contínuo, comece com pausa zero.

## Desenhar para Mecanum sem odometria dedicada

O plano do Escorpião prevê avaliar a localização pelos encoders da tração. A disponibilidade dos encoders e cabos ainda precisa ser confirmada. Rodas Mecanum podem patinar e indicar nos encoders um deslocamento diferente do real, especialmente em manobras laterais e mudanças bruscas de velocidade. A IMU pode ajudar a estimar o rumo. O erro de translação ainda pode se acumular em `X` e `Y`, e o seguidor pode considerar que chegou mesmo com o chassi fora da pose real desejada. [Plano de localização](robot.md#navegação-com-pedro-pathing) · [Hardware do Escorpião](cad.md#referência-do-cad--escorpião-v3) · [Localização no Pedro Pathing](https://pedropathing.com/docs/pathing/tuning/localization)

- **Priorize chegadas tolerantes ao erro.** Em percursos longos, favoreça avanço ou ré quando houver espaço. Use deslocamento lateral quando ele simplificar a manobra ou melhorar o alinhamento, de preferência em trechos curtos perto de uma pose de ação. Faça curvas e giros combinados em espaço livre. Evite inversões bruscas e aproximações que dependam de frenagem precisa junto à parede, à HIVE ou à Flower.
- **Compare o strafe no referencial do chassi.** Ao comparar duas rotas que cumprem a mesma tarefa, amostre as curvas e projete cada pequeno deslocamento no eixo lateral do chassi usando o rumo daquele ponto. Some os módulos dessas projeções para o percurso todo e para cada trecho crítico. Priorize a rota que concentra menos strafe junto aos obstáculos e nas chegadas. Nas idas e voltas, avalie reutilizar o mesmo arco em avanço e em ré para reduzir o deslocamento lateral.
- **Distribua o giro ao longo do deslocamento.** Na prévia, compare quanto o chassi gira com a distância disponível para o giro. Um trecho quase lateral que muda o rumo em 180° ao longo de poucas polegadas exige atenção. Comece a mudar o rumo antes, num arco em espaço livre, ou separe o alinhamento num ponto com folga. Quando o sentido do giro importar, marque um rumo intermediário explícito e confira os dois trechos na prévia. Perto da Flower e do PARK, termine o giro antes da aproximação final e mantenha o rumo durante a chegada. Os limites de giro e aceleração ficam para medir com o robô montado.
- **Some margem de localização ao envelope.** Parta das dimensões modeladas ou medidas e confira o espaço varrido pelos cantos e pelo coletor na posição prevista. Considere como erros de posição e rumo deslocariam esses extremos em todo o trecho crítico, inclusive no recuo. Na pose de PARK, confira se o robô ainda fica parcialmente na zona quando o erro o afasta dela e se mantém espaço para o parceiro quando o erro aproxima os dois. Deixe margens numéricas pendentes até medir no robô.
- **Confira a chegada depois do percurso completo.** Com o robô montado, compare a pose estimada e a pose observada em referências do campo. Repita avanço e ré, lateral nos dois sentidos e giros. Depois repita a rota desde a pose inicial até cada ação crítica e o park, incluindo os ciclos anteriores. Registre o erro lateral, longitudinal e angular, e a variação entre repetições. Use os desvios observados para ajustar geometria, margens e velocidade de aproximação.
- **Use visão como correção de pose só depois de validá-la.** No CAD, a C925e gira com a torre. Para obter a pose do chassi, a estimativa precisa da calibração da câmera em relação à torre e do ângulo relativo da torre no instante da captura. Até essa referência ser calibrada e testada, planeje a rota com a localização disponível e trate qualquer ganho de precisão por visão como pendente. [Montagem no CAD](cad.md#referência-do-cad--escorpião-v3) · [Plano de fusão de pose](robot.md#fusão-de-pose-e-mira-pela-pose)

**Exemplo de comparação geométrica.** Em dois rascunhos da mesma estratégia, a distância caiu de 291,5 para 288,4 pol., e a componente lateral acumulada caiu de 89,5 para 43,9 pol. Essa métrica descreve o movimento planejado. Meça o erro acumulado do localizador no robô para saber se a mudança aumentou a repetibilidade.

## Estacionar e deixar passagem

- Chegue pelo corredor livre, complete os giros antes de entrar na vaga e prefira uma aproximação final curta e previsível, em avanço ou ré quando a geometria permitir.
- Posicione o Escorpião numa extremidade da LOADING ZONE com sobreposição suficiente para cumprir o PARK mesmo com erro de parada. Confira a entrada e a pose final dos dois robôs juntas. Se o trajeto do parceiro estiver pendente, indique a faixa reservada e marque o encaixe como pendente.
- **Referência provisória da aliança vermelha:** `X ≈ 13`, `Y ≈ 121`, `heading ≈ 90°`. A pose foi estimada pelo print do Visualizer enviado pela equipe. Ela usa a extremidade superior da vaga e reserva a parte inferior para o parceiro. Use como ponto de partida e confira no campo a sobreposição com a zona e a folga para os dois robôs.

## Adaptar a rota para a outra aliança

Cada arquivo do Visualizer representa uma aliança no referencial do campo. Quando as posições correspondentes forem simétricas por rotação de 180°, gire o traçado em torno do centro do campo `(cx, cy)`. Para cada posição use `x' = 2cx - x` e `y' = 2cy - y`. Some 180° aos rumos e normalize em `[0, 360)`.

Aplique a transformação à partida, aos extremos e controles das curvas, às poses de ação e ao PARK. Preserve a geometria do campo no arquivo e confira a rota transformada contra a HIVE, as Flowers e a LOADING ZONE da aliança de destino. Confirme também o contato inicial com a parede, qual CELL começa levantada e o acesso do parceiro. Quando os alvos ou acessos diferirem, ajuste os trechos afetados. [Plano de rotas por aliança](robot.md#rotas-espelhadas-por-aliança)

## Preencher o arquivo

Copie o modelo e mantenha sua estrutura. Preserve `shapes` para o mesmo campo e use os parâmetros de `robot` como ponto de partida. Se houver medidas atualizadas no CAD ou fornecidas pela equipe, use-as para revisar `robot.rLength` e `robot.rWidth` em polegadas. Velocidades, aceleração, frenagem e margem do modelo são parâmetros da prévia. Valide as folgas da rota separadamente quando houver medidas de erro de localização.

| Campo | Como usar |
| --- | --- |
| `startPoint` | Pose inicial com `x`, `y` e `headingDeg`. No Visualizer, as posições são em polegadas a partir do canto inferior esquerdo. O rumo é em graus, com `0°` à direita, `90°` para cima, `180°` à esquerda e `270°` para baixo. |
| `lines` | Crie um objeto por trecho copiando o objeto de exemplo. Use `kind: "atomic"`, um `id` único, `name` descritivo e `endPoint: {x, y}`. Cada trecho começa no fim do anterior. |
| `controlPoints` | Use `[]` para uma reta ou pontos `{x, y}` para modelar a curva de Bézier. Os pontos de controle moldam a curva. Para garantir a passagem por uma posição, use-a como extremo de um trecho. |
| `heading` | Em `constant`, preencha `degrees` com o rumo fixo. Em `linear`, preencha `startDeg` e `endDeg` para girar ao longo do trecho. Preserve os campos do modelo e mantenha `reverse` falso para esses usos. |
| `waitAfterMs`, `waitAfterName` | Pausa em milissegundos depois do trecho e nome da ação. Use zero e nome vazio para transições contínuas. |
| `sequence` | Refaça a lista na ordem de execução com uma entrada `{ "kind": "path", "lineId": "..." }` para cada trecho. Cada `lineId` deve corresponder ao `id` em `lines`. |

Use **Tangential** quando a frente tiver de acompanhar a direção da curva. Use **Piecewise** quando o rumo precisar mudar de comportamento dentro do trecho. Para gerar esses casos sem um exemplo do formato ativo, pode-se dividir o movimento em trechos `constant` e `linear`, sem pausas entre eles. Confira na prévia o sentido de giros de 180° e de giros que atravessam 0°.

Para calcular o rumo de uma pose até o alvo no mapa, use `atan2(yAlvo - yPose, xAlvo - xPose)`, converta para graus e normalize em `[0, 360)`. Ajuste a pose primeiro quando a prioridade for atirar de frente para a abertura.

## Conferir e entregar

- Salve um novo `.pp.json` em UTF-8. Releia o JSON e verifique IDs, ordem, quantidade de trechos, pontos de controle, continuidade do rumo e pausas.
- Quando tiver acesso à prévia, importe o arquivo e percorra toda a linha do tempo. Confira o envelope durante curvas e giros, o acesso do parceiro, o estacionamento e o tempo estimado com as pausas. Nas aproximações das Flowers e nas poses de tiro, verifique também quanto desvio de posição ou orientação tiraria o robô da faixa útil. Compare essa tolerância com os desvios do robô quando houver medições.
- Entregue o arquivo com um resumo das hipóteses que afetam a rota. Informe quais verificações foram feitas no arquivo, na prévia e no robô. A compatibilidade do esquema de exportação com uma versão específica do Visualizer deve ser conferida na importação.

## Notas para quando o robô estiver montado

Anote os dados abaixo quando vocês puderem medir o Escorpião. Use polegadas para posições e distâncias no campo, graus para rumos e segundos para tempos. Identifique a versão da rota, a configuração do robô e o piso em cada sessão. Preencha primeiro o que for possível medir com a base montada e complete as poses de ação à medida que os mecanismos estiverem disponíveis.

| O que enviar | Medição ou informação |
| --- | --- |
| Envelope e referência do chassi | Comprimento e largura na configuração inicial e com a coleta em posição de uso. Meça do ponto de referência da pose até cada borda se ele estiver fora do centro. Inclua o que sobressai durante o giro. |
| Configuração da localização | Encoders da tração disponíveis, roda associada a cada leitura, sentido, conversão de ticks em distância e orientação da IMU, se usada. Registre a configuração calibrada de avanço, lateral e giro. |
| Deslocamento e frenagem | Velocidades repetíveis de avanço, ré, lateral e giro. Anote aceleração e frenagem calibradas, se disponíveis, ou a distância percorrida até parar a partir da velocidade de aproximação. Repita nos dois sentidos. |
| Erro de pose e repetibilidade | Para uma reta, um lateral, um giro e a rota completa, anote a pose estimada e a pose real em marcas medidas no campo. Registre os erros longitudinal, lateral e angular de cada tentativa. Inclua as chegadas às Flowers, à posição de tiro e ao PARK depois dos ciclos anteriores. |
| Janela útil de cada ação | Pose e folga que funcionaram na saída da parede, nas Flowers, no tiro e no PARK. Anote quanto erro de posição e rumo ainda permitiu concluir cada ação. No PARK, registre a pose e o acesso do parceiro junto com os nossos. |
| Tempo observado | Tempo até estar pronto para cada coleta ou disparo, duração da ação e tempo de deslocamento até o PARK, incluindo a parada. Use várias repetições para definir a reserva de tempo do estacionamento. |

Se você só puder mandar uma coisa depois do primeiro teste, envie a **pose real e a estimada nos pontos críticos de duas ou mais execuções da mesma rota**. Esses dados permitem identificar se o erro cresce após o strafe, após giros ou ao longo do percurso e ajustar as folgas onde a rota precisa delas.

[Coordenadas](https://pedropathing.com/docs/pathing/reference/coordinates) · [Criação de caminhos](https://pedropathing.com/docs/pathing/reference/api) · [Interpolação](https://pedropathing.com/docs/pathing/reference/interpolation)
