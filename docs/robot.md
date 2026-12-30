# Tarefas do robô Escorpião

## Controle 1 — Piloto

### Direção Mecanum

**Responsável:** A definir

**Complexidade:** Média

- Usar o analógico direito para translação e o esquerdo para giro. Combinar os comandos nas quatro rodas, preservando a proporção entre deslocamento e giro quando for preciso limitar as potências.
- Suavizar a resposta perto do centro dos analógicos e preservar o comando máximo nas extremidades.

### Field-Centric e Robot-Centric

**Responsável:** A definir

**Complexidade:** Média

- Usar Field-Centric como padrão, com a orientação da IMU do Control Hub. Em Robot-Centric, usar os eixos do chassi.
- Alternar o modo uma única vez após segurar **Triângulo por 2 segundos**. Ignorar toques mais curtos e exigir que o piloto solte o botão antes de alternar de novo.
- Se a referência do Field-Centric ficar indisponível, avisar o piloto, interromper o deslocamento e aguardar que ele selecione Robot-Centric.
- Permitir que o piloto redefina a frente do campo com o robô parado usando **[Botão de recalibração a definir]**.

### Modo de precisão

**Responsável:** A definir

**Complexidade:** Baixa

- Reduzir deslocamento e giro enquanto o piloto segura **R1**, com escalas independentes para os dois movimentos. Ao soltar, restaurar a resposta normal e manter o modo de direção selecionado.

### Giro assistido do chassi

**Responsável:** A definir

**Complexidade:** Alta

- Permitir que o piloto solicite auxílio com **[Botão de assistência a definir]** quando a torreta alcançar o limite com o alvo ainda visível.
- Avaliar se a visão consegue indicar o sentido de giro que recoloca o alvo ao alcance da torre. Usar essa orientação para auxiliar o giro quando a condição estiver clara.
- Encerrar a assistência ao recuperar o alcance, perder o alvo, soltar o botão ou receber comando manual do piloto. Devolver o movimento ao piloto imediatamente e sinalizar o fim da assistência no Controle 1.

### Perfis por aliança

**Responsável:** A definir

**Complexidade:** Média

- Selecionar a aliança e carregar as referências de campo que mudam entre os lados, compartilhando o restante do TeleOp.

## Controle 2 — Operador

### Coletor e transferência

**Responsável:** A definir

**Complexidade:** Média

- Coletar enquanto o operador segura **R1** e expelir enquanto segura **L1**. Parar o coletor ao soltar ou apertar os dois ao mesmo tempo.
- Representar coleta e transporte conforme o acoplamento dos rolos. Se compartilharem um motor, usar o mesmo comando para os dois estágios.

### Portão e alimentação de uma peça por vez

**Responsável:** A definir

**Complexidade:** Média

- Manter o portão como atuador separado. Liberar uma bolinha por pedido de alimentação e reter a próxima.
- **[Em aberto — mecanismo de liberação]** Definir como o portão separa as peças, se a abertura pode ser temporizada e como confirmar a passagem, caso a equipe decida incluir essa confirmação.

### Identificação da peça pela cor

**Responsável:** A definir

**Complexidade:** Média

- **[Em aberto — adoção do TCS34725]** Decidir se será usado um sensor antes do portão para distinguir PÓLEN de NÉCTAR enquanto a primeira bolinha aguarda. Se adotado, usar a classificação para sugerir o ajuste correspondente do capô e manter a seleção manual quando a leitura estiver indisponível ou indefinida.

### Lançamento por pedido e em sequência

**Responsável:** A definir

**Complexidade:** Alta

- Usar **R2** para solicitar lançamento e manter a sequência solicitada enquanto o operador segura o gatilho.
- Liberar cada peça só quando a roda estiver na faixa de RPM escolhida pelo intervalo definido e o capô estiver pronto. Após liberar uma peça, exigir prontidão novamente para a próxima.
- Se a velocidade demorar a recuperar, manter o pedido em espera enquanto **R2** estiver pressionado. Ao soltar, cancelar o pedido de novas liberações.
- Indicar no LED do Controle 2 quando o lançador estiver pronto e vibrar quando o operador pedir lançamento sem prontidão. Distinguir esse aviso da vibração dupla da mira.

### Ajuste e prontidão do capô

**Responsável:** A definir

**Complexidade:** Média

- Definir e calibrar as posições do capô deslizante para acomodar PÓLEN e NÉCTAR. Permitir a escolha manual com **[Botão de ajuste do capô a definir]**.
- Aguardar o capô chegar à posição apropriada antes de liberar a bolinha. Usar o tempo de assentamento medido ou feedback físico, caso esteja disponível.

### Presets e ajuste da velocidade de lançamento

**Responsável:** A definir

**Complexidade:** Média

- Permitir escolher um RPM predefinido com **[Botão de seleção do preset a definir]** e ajustar o RPM manualmente com **[Botão de ajuste da velocidade a definir]**.
- Usar a distância da webcam para sugerir o RPM pela tabela de presets quando a referência do alvo for confiável. Interpolar dentro da faixa calibrada quando os dados justificarem. Voltar à seleção manual sem uma referência válida ou fora da faixa da tabela.
- Avaliar correção de RPM por ângulo lateral somente se a calibração mostrar uma diferença repetível na mesma distância. Usar o tipo de bolinha para o ajuste do capô.

## Torreta e visão

### Controle manual, ângulo e limites

**Responsável:** A definir

**Complexidade:** Média

- Girar a torre com o eixo horizontal do analógico direito do Controle 2. Ao soltar, manter o ângulo atingido.
- Configurar o encoder da torreta, definir a referência de zero e converter a leitura para ângulo da torre considerando a transmissão e a folga da corrente.
- Definir os limites operacionais a partir da montagem e do percurso do cabo USB. Ao atingir o limite, parar a torre, avisar o operador e permitir retorno para dentro da faixa.

### Mira automática pela webcam

**Responsável:** A definir

**Complexidade:** Alta

- Enquanto o operador segura **[Botão de mira a definir]**, orientar a torre pelo erro horizontal observado pela C925e. Atualizar a direção do alvo à medida que o chassi gira ou se desloca, usando a imagem como referência principal e a orientação da IMU para compensar o giro quando útil.
- Avaliar a idade e a confiança das detecções. Ao perder o alvo ou ao terminar a assistência, devolver a mira ao operador e dar uma vibração dupla curta no Controle 2.

### Calibração e diagnóstico da webcam

**Responsável:** A definir

**Complexidade:** Média

- Registrar a posição da C925e na torre e calibrar a câmera na resolução de uso. Exibir no diagnóstico de desenvolvimento a imagem, a referência detectada e o erro horizontal.
- Registrar eixos, sinais e unidades da câmera, da torreta, do chassi e do campo. Concentrar as conversões nas interfaces que usam esses referenciais.

## Lançador e calibração

### Controle de velocidade da roda

**Responsável:** A definir

**Complexidade:** Alta

- Configurar a leitura dos encoders e o acionamento dos dois motores que compartilham o eixo. Usar o controle de velocidade do SDK com RPM-alvo fixo como referência para comparar as outras estratégias.
- Calibrar a faixa de prontidão, o tempo mínimo na faixa e a recuperação entre peças a partir da velocidade medida.

### Pré-aceleração do lançador

**Responsável:** A definir

**Complexidade:** Média

- Proposta para validação da equipe. No primeiro TeleOp, iniciar a aceleração ao pressionar R2. A alimentação continua condicionada à prontidão da roda e do capô. Ao soltar R2, cancelar novas liberações.
- Depois de validar a visão, avaliar a pré-aceleração com a assistência armada e a tag da CELL alvo detectada de forma estável. A tag pode iniciar a rotação da roda. O comando de alimentação continua no R2.
- Medir o tempo do pedido até a primeira peça, conferir o cancelamento ao soltar R2 e observar a resposta a perdas breves da tag. Definir com a equipe quanto tempo manter o RPM após soltar R2 ou perder a tag.

### Modo de calibração e gráficos do lançador

**Responsável:** A definir

**Complexidade:** Média

- Criar um modo para ajustar o RPM de referência sem recompilar e acompanhar velocidade medida, potência aplicada, posição comandada do capô e distância, quando disponível.
- Registrar o instante do comando ao portão, a queda de RPM, o tempo de recuperação e o resultado do lançamento para comparar ajustes e consolidar os presets.

### Aceleração e recuperação da roda

**Responsável:** A definir

**Complexidade:** Média

- Comparar a referência de RPM fixo com uma subida de potência de até **100%**, dentro dos limites definidos para o conjunto, seguida de redução rápida da potência perto do RPM ideal e transição para o controle de velocidade.
- Comparar, em separado, elevar brevemente o RPM-alvo antes da liberação e retornar ao alvo nominal. Preservar a condição de prontidão antes de cada peça.
- Escolher a estratégia pelo tempo até estabilizar, pelo excesso de RPM, pela recuperação, pela cadência e pela consistência dos lançamentos.

### Filtro de Kalman para RPM

**Responsável:** A definir

**Complexidade:** Alta

- Comparar a velocidade medida diretamente pelos encoders com uma estimativa usando filtro de Kalman. Medir o ruído e o atraso, especialmente na queda e na recuperação de RPM após cada bolinha.
- Conservar a leitura bruta no diagnóstico. Usar o filtro na prontidão somente se melhorar a decisão sem esconder uma queda real de velocidade.

## Localização e autônomo

### Navegação com Pedro Pathing

**Responsável:** A definir

**Complexidade:** Alta

- Integrar Pedro Pathing à base Mecanum e configurar os parâmetros de avanço, deslocamento lateral e giro. Avaliar a estimativa de posição com os encoders da tração e comparar com o deslocamento real.
- Fazer o seguimento básico de trajetórias funcionar. Organizar os passos de forma clara e reutilizar ações quando houver repetição. Usar controle por estados onde a sequência depender do resultado de uma ação.

### Rotas espelhadas por aliança

**Responsável:** A definir

**Complexidade:** Média

- Espelhar posições e rumos para reutilizar trajetórias entre alianças quando a geometria e a tarefa forem equivalentes. Preparar rotas próprias quando houver diferenças.

### Pose entre autônomo e TeleOp

**Responsável:** A definir

**Complexidade:** Média

- Disponibilizar a última posição e orientação do autônomo ao TeleOp quando a pose ainda for válida para o referencial e a aliança selecionados.

### Fusão de pose e mira pela pose

**Responsável:** A definir

**Complexidade:** Alta

- Depois de estabelecer a mira direta pela webcam, comparar a pose dos encoders da base com as observações da visão. Medir quanto o deslizamento Mecanum afeta a estimativa.
- Usar o ângulo da torreta no momento da captura para relacionar a câmera giratória ao chassi. Avaliar fusão com filtro de Kalman quando houver referências úteis e atraso conhecido.
- Avaliar a mira pelo rumo calculado no campo depois de obter uma pose suficientemente confiável. Manter a mira direta pela webcam disponível quando a estimativa de pose perder qualidade.

### Mapa no Dashboard

**Responsável:** A definir

**Complexidade:** Média

- Exibir no painel de desenvolvimento a posição estimada, o rumo do chassi e a direção da torre. Indicar quando a pose estiver indisponível ou desatualizada.

### Velocidade no ponto de saída

**Responsável:** A definir

**Complexidade:** Alta

- Estimar para diagnóstico a velocidade do ponto de saída considerando a translação, o giro do chassi e o giro da torre. Usar essa informação quando houver estimativas confiáveis de posição, velocidade e ângulo.

## Integração e ferramentas

### Configuração compartilhada dos subsistemas

**Responsável:** A definir

**Complexidade:** Média

- Mapear portas, dispositivos e nomes de configuração do Control Hub e do Expansion Hub, incluindo encoders, servos e a C925e. Registrar os nomes usados no Driver Hub e no código. [Referência do CAD](cad.md)
- Compartilhar a configuração de cada mecanismo entre os OpModes que o usam. Centralizar as posições de servo por mecanismo e reutilizar o mesmo código de controle em partida, autônomo e calibração.

### Dashboard, telemetria e logs

**Responsável:** A definir

**Complexidade:** Média

- Agrupar dados de direção, lançador, portão, torreta e visão no diagnóstico de desenvolvimento. Usar a telemetria da Driver Station em partida, conforme a regra R704-D. [Manual BIOBUZZ TU15, seção 12.7, p. 141](https://ftc-resources.firstinspires.org/ftc/game/manual/#page=141)

### Compilação e testes automatizados

**Responsável:** A definir

**Complexidade:** Média

- Documentar as versões e os comandos para os dois notebooks compilarem o projeto e rodarem os testes.
- Configurar as verificações no GitHub e cobrir regras de controle verificáveis sem o robô, como a alternância única de modo e a prontidão antes de alimentar.

### Registro de experimentos

**Responsável:** A definir

**Complexidade:** Baixa

- Registrar a hipótese, a versão do código, o comportamento observado e a escolha técnica quando a equipe comparar alternativas.

## Se der tempo

### Lançamento em deslocamento

**Responsável:** A definir

**Complexidade:** Alta

- Depois de obter lançamentos repetíveis com o chassi parado, usar a velocidade estimada no ponto de saída para avaliar a compensação do lançamento durante o deslocamento.
