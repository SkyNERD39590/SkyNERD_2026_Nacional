# Funcionalidades do robô

A complexidade é uma estimativa inicial (baixa, média ou alta) para implementar, integrar e testar cada funcionalidade. Ela pode mudar conforme o hardware e os mecanismos forem definidos.

## Controle 1 — Piloto

### Direção omnidirecional

**Responsável:** A definir

**Complexidade:** Média

- **Translação.** Deslocar o robô para frente, para trás, para os lados e na diagonal.
- **Rotação.** Girar o robô em torno do próprio eixo vertical.
- **Analógicos.** Direito: translação; Esquerdo: rotação

### Field-Centric e Robot-Centric

**Responsável:** A definir

**Complexidade:** Média

- **Field-Centric — padrão.** A direção comandada pelo piloto segue os eixos do campo. O comando para frente mantém a mesma direção no campo mesmo depois de girar o robô.
- **Robot-Centric.** A direção comandada pelo piloto segue a orientação do robô. O comando para frente aponta na direção da frente do chassi.
- **Alternar modo.** Segurar **Triângulo** pelo tempo mínimo de **2 segundos** alterna uma vez entre Field-Centric e Robot-Centric. Toques rápidos são ignorados. Solte o botão antes de alternar de novo.

### Modo de precisão

**Responsável:** A definir

**Complexidade:** Baixa

- **Ativar.** Enquanto o piloto segura **R1**, o robô responde mais devagar aos comandos de deslocamento e rotação para facilitar ajustes finos de posição.
- **Desativar.** Ao soltar o botão, a direção volta à resposta normal e mantém o modo Field-Centric ou Robot-Centric selecionado.

### Recalibrar a frente do campo

**Responsável:** A definir

**Complexidade:** Média

- **Ajustar a referência.** Com o robô parado e apontado para a direção que deve ser considerada a frente do campo, o piloto aciona **[Comando a definir]**. O Field-Centric passa a usar a orientação atual como referência para o comando de ir para frente.
- **Exemplo.** Se o piloto apontar o robô para a parede oposta e recalibrar, empurrar o analógico direito para cima vai levar o robô em direção a essa parede, mesmo depois de girar o chassi.

## Controle 2 — Operador

### Coletor

**Responsável:** A definir

**Complexidade:** Média

- **Coletar com R1.** Enquanto o operador segura R1, o coletor puxa os elementos de jogo para dentro do robô.
- **Expelir com L1.** Enquanto o operador segura L1, o coletor gira no sentido inverso para expelir os elementos ou liberar uma obstrução.

### Torreta manual

**Responsável:** A definir

**Complexidade:** Média

- **Girar a torreta.** Mover o analógico direito do Controle 2 para os lados gira a torreta horizontalmente, sem comandar a movimentação do chassi.
- **Soltar o analógico.** A torreta mantém o ângulo atual.

### Torreta automática

**Responsável:** A definir

**Complexidade:** Alta

- **Alinhar com a webcam.** Enquanto o operador segura **[Botão a definir]**, a webcam fornece uma referência para alinhar a torreta ao alvo. O piloto continua controlando o chassi.
- **Estabilizar a mira com o chassi em movimento.** Durante a mira automática, a torreta compensa o giro do chassi para continuar apontando para o alvo. Por exemplo, se o chassi girar para a direita, a torreta corrige para a esquerda em relação ao chassi. Quando o robô se desloca, a webcam atualiza a direção do alvo enquanto ele estiver visível.
- **Soltar o botão ou perder o alvo.** Encerrar a correção automática e devolver o controle ao operador, avisando-o com uma vibração dupla curta.
- **Alternativa para avaliar.** Se houver AprilTag adequado como referência para o alvo, usar o ângulo horizontal detectado pela webcam. Uma segunda opção é usar a posição estimada do robô e da torreta para manter a referência entre detecções, caso a equipe adote sensores para isso. Começar pela webcam e comparar em testes com o robô parado e em movimento. [Referência da FIRST sobre pose de AprilTags](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/apriltag_pose/apriltag-pose.html)

### Lançador

**Responsável:** A definir

**Complexidade:** Alta

- **Lançar com R2.** Pressionar R2 comanda o lançamento das bolinhas. Manter R2 pressionado solicita uma sequência.
- **Esperar a velocidade ideal.** O alimentador só libera uma bolinha quando a velocidade medida da roda estiver na faixa validada para o lançamento. Após cada bolinha, confira a velocidade de novo e espere a roda se recuperar se ela sair dessa faixa. Priorize acerto e consistência, mesmo que a sequência leve mais tempo.
- **Rapid fire.** A ideia é lançar várias bolinhas seguidas usando uma roda com alto momento de inércia e um sistema que transfira e alimente as peças com rapidez. A equipe ainda precisa definir a cadência desejada e quanto a velocidade da roda pode variar ao longo de uma sequência.
- **Alimentar a roda.** Escolher como separar e empurrar uma bolinha por vez até a roda. Um empurrador, roletes ou uma correia são opções para avaliar conforme o espaço e o protótipo.
- **Recuperar a velocidade — hipótese de controle.** Testar primeiro com uma velocidade-alvo fixa e registrar a queda e o tempo de recuperação a cada bolinha. Depois, comparar com a ideia de elevar temporariamente a velocidade-alvo antes do lançamento e voltar ao valor nominal em seguida. Comparar cadência e consistência dos lançamentos.
- **Medir a velocidade — hipótese de controle.** Usar `getVelocity()` como referência inicial. Se os registros mostrarem ruído ou atraso relevante, comparar a medição direta com um estimador, como um filtro de Kalman. Avaliar intervalos menores do loop a partir do tempo de atualização das leituras e do efeito observado nos testes.

### Seleção assistida da velocidade-alvo do lançador

**Responsável:** A definir

**Complexidade:** Alta

**Quando desenvolver:** Depois de validar a alimentação de uma bolinha por vez e a espera pela velocidade-alvo no lançador básico. A seleção pela webcam também depende de uma detecção confiável do alvo.

**Referência do robô antigo.** O operador ajustava a velocidade pelo direcional (D-pad). A roda acelerava até o valor escolhido, e então o alimentador empurrava a bolinha. O relato da equipe foi de cerca de três acertos a cada quatro tentativas na posição frontal testada. Faltavam valores de referência para posições laterais, e a assistência pela webcam estava indisponível.

- **Ajustar manualmente.** Permitir que o operador selecione um preset validado ou faça um ajuste fino. O D-pad do Controle 2 é uma opção. Os comandos e valores ficam a definir.
- **Sugerir pela webcam.** Usar a posição relativa ao alvo para consultar velocidades calibradas no robô. A torreta corrige a direção horizontal. A câmera estima a posição ou distância relativa e o encoder mede a velocidade da roda. Se houver AprilTag adequado, considerar a posição do marcador em relação à cesta e a posição da câmera em relação à saída do lançador. [Referência da FIRST sobre pose de AprilTags](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/apriltag_pose/apriltag-pose.html)
- **Manter a espera em cada lançamento.** R2 solicita o lançamento. O alimentador só libera a próxima bolinha quando a roda estiver na faixa validada para a velocidade-alvo ativa, inclusive em sequência.
- **Manter opção manual** Se a detecção estiver indisponível ou a posição estiver fora da região calibrada, suspender a sugestão automática e indicar que o operador pode escolher um preset validado.

#### Opções para avaliar

| Opção | Vantagem | Limitação |
| --- | --- | --- |
| Ajuste fino pelo D-pad | Permite calibrar e ajustar no campo mesmo sem webcam. | Exige que o operador conheça uma velocidade adequada para a posição. |
| Presets por distância ou posição | Seleção rápida e repetível, inclusive sem webcam. | Depende de reconhecer a posição e funciona melhor nos pontos já testados. |
| Webcam com tabela por distância | Sugere uma velocidade para posições intermediárias usando valores medidos. | Depende de detecção confiável e vale dentro da faixa calibrada. |
| Tabela com correção por ângulo de aproximação | Pode melhorar os lançamentos laterais se os testes mostrarem diferença de acerto após alinhar a torreta. | Exige mais pontos de teste e manutenção dos valores. Uma segunda dimensão só vale se a diferença for repetível. |

#### Ordem recomendada para testar

1. **Começar com o robô parado e ajuste manual.** Medir acertos e tentativas em posições frontais e laterais, com a torreta já alinhada. Incluir posições frontais e laterais à mesma distância para descobrir se a distância sozinha explica os resultados.
2. **Salvar os valores mais consistentes como presets.** Registrar posição, velocidade-alvo, velocidade medida quando a bolinha foi liberada e resultado. Usar a proporção de acertos e a repetibilidade para escolher os valores.
3. **Usar a webcam primeiro para sugerir um preset.** Conferir no Driver Hub a distância estimada, a velocidade sugerida e a velocidade medida. Quando as estimativas forem consistentes, avaliar a interpolação entre pontos medidos e testar também em posições intermediárias que ficaram fora da calibração.
4. **Validar a sequência.** Testar bolinhas isoladas e em sequência. Comparar o acerto e o tempo de recuperação da roda. Avaliar lançamento com o robô em movimento depois de obter resultados repetíveis com o robô parado.
