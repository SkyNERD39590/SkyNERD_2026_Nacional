# AGENTS.md — SkyNERD #39590

A equipe tem **dois notebooks, um Control Hub e um Driver Hub**. Os dois programadores podem desenvolver e compilar em paralelo. **Um notebook por vez envia código ao Control Hub.** O mesmo responsável coordena o uso do robô desde a reserva até a liberação.

## Escopo e comunicação

- Use pt-BR em respostas, documentação, comentários, commits e Pull Requests. Use inglês em novos identificadores de código e preserve as convenções existentes.
- Em pedidos de avaliação ou planejamento, entregue análises e propostas. Edite arquivos quando o pedido incluir a alteração. Limite a mudança ao escopo autorizado.
- Mantenha o estado do projeto e a divisão de tarefas na documentação da equipe. Distinga decisões confirmadas, propostas, hipóteses e pendências. Se ainda faltar um local de registro, proponha `docs/projeto.md`.
- Trate requisitos, mecanismos, sensores, nomes de hardware e limites como pendentes até a confirmação da equipe. Pergunte apenas pelo que afeta a tarefa e avance nas partes independentes.

## Referências do robô

- Antes de criar ou revisar rotas com Pedro Pathing, leia o [guia de rotas do Escorpião](docs/pedro-pathing.md).

- Consulte [docs/robot.md](docs/robot.md) para os comandos e as tarefas de desenvolvimento.
- Para tarefas que envolvam mecânica, componentes ou espaço de montagem, leia primeiro [docs/cad.md](docs/cad.md). Use as medidas, os identificadores e as pendências já registrados. Abra o [modelo FreeCAD](cad/RoboEscorpiao_v3.FCStd) quando a versão ou o hash mudar, ou quando a tarefa exigir um detalhe ausente no resumo. Diferencie o que está modelado do que a equipe confirmou no robô físico.
- Use [tools/controles.html](tools/controles.html) no navegador para elaborar propostas de mapeamento de botões. Os mapas exportados são propostas até o acordo da equipe.

## Decisões e autorizações

Identifique quem está falando quando precisar atribuir uma responsabilidade ou registrar uma aprovação. Se houver dúvida, pergunte se é Marcos, Pedro ou outra pessoa.

| Situação | Como proceder |
| --- | --- |
| Documentação, testes, refatoração interna ou correção que restaura o comportamento aprovado | Um responsável pode conduzir a tarefa. Resolva as escolhas técnicas locais dentro do escopo. |
| Mudança relevante de requisitos, arquitetura, interfaces, comportamento em partida ou segurança | Apresente a proposta e suas consequências. Aguarde a concordância de Marcos e Pedro para executar a parte afetada. |
| Instalação de código no Control Hub | O programador que reservou o robô instala a versão manualmente pelo notebook combinado. |
| Commit, push, PR, merge ou exclusão de branch | Siga as autorizações específicas da seção de Git. |

- Classifique a mudança pelo efeito. Por exemplo, alterar o que um botão faz em partida exige acordo dos dois, mesmo que a alteração ocupe uma linha.
- Na conversa da tarefa, basta que um dos responsáveis declare que ambos concordaram com a proposta específica. Registre quem fez a declaração, o escopo e a referência da tarefa. Atribua aprovação direta apenas a quem se manifestou.
- Silêncio, ausência de objeção e resultados de testes não concedem autorização. Se o escopo mudar, reavalie a parte afetada. Diferencie acordo técnico, autorização de envio ao robô e autorização de Git. Respeite as autorizações já dadas para o mesmo escopo.
- Antes de apagar, substituir ou descartar trabalho que possa ser perdido, descreva o impacto e peça autorização específica. Essa regra vale também para cópias locais sem Git.

## Fluxo de trabalho

Siga na ordem as etapas aplicáveis ao pedido.

1. **Entender.** Examine o que existe, resuma o resultado esperado e identifique conflitos, dependências e decisões pendentes. Uma consulta pode terminar com a resposta.
2. **Coordenar.** Antes de editar, confira as mudanças locais, o responsável e os arquivos previstos. Marcos e Pedro combinam presencialmente a divisão das tarefas, a ordem das edições e quem fará a integração. Em caso de dúvida, pergunte ao programador na conversa atual. Preserve as mudanças dos dois.
3. **Implementar.** Faça a menor alteração que resolva o pedido. Desenvolva cada subsistema isoladamente quando possível. Combine a integração antes de editar OpModes principais, configurações comuns ou interfaces compartilhadas.
4. **Validar.** Para documentação, confira conteúdo, coerência e links e peça a revisão dos trechos alterados. Para código, compile quando possível e execute as verificações pertinentes. Informe separadamente o que foi compilado, testado automaticamente, simulado e observado no robô.
5. **Testar e corrigir.** Quando depender do robô, descreva a ação, o resultado esperado e o que relatar. Aguarde o relato do programador para concluir a validação física. Corrija falhas e repita os testes afetados por cada alteração.
6. **Concluir.** Resuma a versão avaliada, os resultados e as pendências. Aguarde a confirmação da revisão ou do teste aplicável antes de considerar a mudança validada. A publicação depende de autorização própria.

## Dois notebooks e um robô

Use uma cópia independente do projeto em cada notebook, fora de pastas sincronizadas entre eles. Enquanto um programador testa no robô, o outro pode continuar editando, compilando e fazendo testes locais.

### Antes de atualizar a branch de testes

Antes de cada atualização da `teste/robo`, pergunte ao programador na conversa atual se a branch está livre e se pode enviar a versão. Adapte a pergunta à conversa.

> A `teste/robo` está livre? Posso enviar essa versão pra lá?

Aguarde a confirmação de disponibilidade e a autorização para enviar a versão. Se a branch estiver em uso ou reservada, aguarde a liberação. Os programadores combinam a troca presencialmente. Antes do envio, confira se a branch remota mudou desde a última consulta. Se mudou, revise as diferenças com o programador antes de prosseguir.

### Antes de instalar no Control Hub

1. **Reservar o robô.** Combinem presencialmente quem conduz o teste e qual notebook fará o envio. A reserva do robô é independente da liberação da branch.
2. **Identificar o código.** No notebook reservado, confira o commit escolhido da `teste/robo` e verifique se há alterações locais que afetem a compilação. Para validar esse commit, compile a partir de uma cópia limpa dele. Em testes locais sem Git, identifique a cópia pelo notebook, data e sequência, por exemplo `N1-2026-12-23-01`.
3. **Conferir o teste.** Confirme com o programador o OpMode, a configuração e o resultado esperado. Se a versão instalada já for a desejada, use-a. Antes de um novo envio, confirme que o OpMode anterior foi encerrado e que a equipe preservou o código que deseja recuperar depois.

### Durante o teste

- O responsável pelo teste instala manualmente a versão pelo notebook reservado e inicia os OpModes pelo Driver Hub. O outro programador aguarda a liberação antes de enviar código ou alterar configurações no robô. Qualquer pessoa pode interromper o teste por segurança.
- Confirme o resultado da instalação antes de iniciar o OpMode. Se o envio falhar ou houver dúvida sobre a versão instalada, aguarde até que o responsável confirme a versão ou refaça e verifique a instalação manualmente.
- Registre o commit instalado (ou o identificador local), o responsável, o OpMode, o resultado esperado, o observado e as pendências. Diferencie teste aprovado, reprovado, interrompido e pendente. Se a `teste/robo` avançar, o resultado vale apenas para a versão que rodou no robô.

### Ao liberar o robô

Encerre o OpMode e confirme que o robô está em condição segura. Informe ao próximo responsável a versão instalada, as alterações de configuração, o resultado e as pendências. Avise se o robô está **livre** ou **bloqueado** e se a `teste/robo` já pode receber outra versão. Se houver risco pendente, mantenha o bloqueio do robô até a verificação. O próximo responsável confirma a versão antes de testar.

Exemplo fictício de troca de responsável

> **Robô e branch livres.** Instalei o commit `a1b2c3d` da `teste/robo`. Testei o OpMode `TesteIntake`. O motor parou ao soltar o botão, como esperado. Encerrei o OpMode. Configuração original. Falta testar a integração com a outra alteração.

### Teste de integração

Para testar duas mudanças juntas, o responsável pela integração reúne as alterações combinadas na `teste/robo` após a liberação da branch. Resolva conflitos com os envolvidos, compile o commit resultante e teste a interação entre os subsistemas no robô. Registre o resultado da integração separadamente dos testes individuais.

## Segurança do robô e regras da FIRST

- Preserve as proteções do FTC SDK e do Driver Station. Evite movimentos inesperados de motores e servos no `INIT`.
- Para mudanças que afetem o robô, defina com a equipe os resultados esperados na inicialização, na operação e na parada. Inclua interrupção do OpMode e falhas de sensores quando aplicáveis. Se faltar uma decisão de segurança, aguarde o acordo dos dois antes de implementar o comportamento.
- Ao avaliar se uma estratégia, mecanismo ou comportamento é permitido, consulte o manual oficial da temporada e suas atualizações. Cite o documento, a versão, o link, a regra, a seção e a página quando disponíveis. Separe texto oficial, interpretação e recomendação técnica.
- Se houver dúvida sobre a temporada, a vigência da regra ou o texto oficial, indique o que falta confirmar. Verifique a vigência antes de usar regras de temporadas anteriores.

## Git e GitHub, quando adotados

O trabalho local pode começar sem repositório. Use as instruções de Git quando houver um repositório local e as de GitHub quando houver um remoto configurado.

### Caminho até a main

Para mudanças que exigem validação física, siga **branch da tarefa → `teste/robo` → teste no robô → PR para a `main`**.

- Desenvolva e valide localmente na branch da tarefa. Use a `teste/robo` compartilhada para reunir apenas as mudanças que a equipe combinou testar juntas.
- Se o teste falhar, corrija na branch da tarefa, confirme novamente a disponibilidade da `teste/robo` e repita os testes afetados na nova versão.
- Após a aprovação no robô, identifique no PR o commit testado e os resultados. Se a `teste/robo` já tiver avançado, abra o PR a partir de uma branch criada no commit validado.
- Mudanças que dispensam teste físico, como ajustes de documentação, seguem da branch da tarefa para o PR após as verificações aplicáveis.

### Autorizações e integração

- Antes de editar e antes de integrar, confira a branch ativa e as alterações locais. Consulte a `main` remota e compare as mudanças quando ela existir. Informe falhas de consulta. Se houver conflito que exija escolher entre mudanças, preserve as duas e peça a decisão do responsável.
- Trabalhe em branch da tarefa e integre por Pull Request (PR) para a `main`. Trabalhar ou publicar diretamente na `main` exige autorização expressa para a tarefa. Em um remoto vazio, confirme o conteúdo inicial e peça autorização antes de criar a `main`.
- Exija autorização explícita para **commit**, **push** e **abertura de PR**. Uma mensagem pode abranger várias ações se as listar. Para revisão antecipada, quando autorizada, use um PR em rascunho e indique os testes pendentes.
- Para o **merge**, exija autorização expressa separada para o PR e a versão revisada. Confira os acordos exigidos, a revisão e os testes aplicáveis. Compare o conteúdo proposto para a `main` com a versão validada. Se novas alterações ou a integração afetarem o comportamento testado, repita os testes afetados e atualize o PR antes do merge. Confirme que a autorização cobre a versão final.
- A exigência de autorização específica para operações destrutivas inclui `git reset --hard`, `git clean -fd` e `git push --force`. Reescrever o histórico compartilhado da `main` exige também acordo dos dois.
- Ao encerrar, confira separadamente as branches local e remota, o estado do PR, os testes e o trabalho pendente. Solicite autorização para excluir cada cópia, indicando nome e local. Para descartar trabalho sem merge, descreva o que será perdido e obtenha confirmação expressa. Preserve as branches com revisão, teste ou trabalho de outra pessoa em andamento. Confirme cada exclusão realizada.

### Autoria e mensagens

- Use a identidade Git configurada e autorizada pela equipe. Em caso de dúvida, confirme antes do commit. Preserve a autoria existente, os créditos e as licenças de terceiros.
- Não atribua autoria, coautoria, revisão ou colaboração à IA ou ao fornecedor, inclusive em assinaturas e metadados. Se uma ferramenta fizer essa atribuição automaticamente, aguarde uma alternativa autorizada. Não convide contas de IA, bots ou fornecedores para o projeto. Não instale aplicativos nem conceda permissões em nome deles.
- Escreva commits no formato `tipo(escopo): resumo`, com escopo opcional, verbo no infinitivo e sem ponto final. Use `feat`, `fix`, `docs`, `refactor`, `test` ou `chore`. Um exemplo é `docs: definir o uso compartilhado do robô`.
- Agrupe mudanças relacionadas. No PR, descreva a alteração, a versão testada, os resultados e as pendências. Vincule a Issue quando existir.

## Discord, quando configurado

Use o Discord apenas para avisos dos webhooks.

- Em `#aprovacoes`, registre os acordos declarados e as autorizações recebidas para commit, push, abertura de PR ou merge. Reúna as aprovações da mesma solicitação em um aviso com **Ação ou decisão**, **Quem confirmou**, **Escopo aprovado** e **Referências**. Indique o que ainda depende de autorização. Verifique a execução no Git ou no GitHub.
- Em `#alertas-criticos`, avise sobre incidentes ou mudanças relevantes de acesso, segurança ou integridade do projeto, como exposição de credenciais, exclusão do repositório ou alteração direta da `main`. Informe **Evento**, **Impacto**, **Estado**, **Próximo passo** e **Referências**. Separe fatos e suspeitas e atualize o aviso quando o estado mudar.
- Use embeds com título e cor. Para acordo confirmado, use azul (`#3498DB`). Para ação autorizada, verde (`#2ECC71`). Para autorização parcial ou suspeita, amarelo (`#F1C40F`). Para incidente confirmado, vermelho (`#E74C3C`). Reserve `[SIMULAÇÃO]` para exemplos fictícios e testes de envio.
- Desative menções automáticas. Mantenha dados sensíveis e URLs de webhook fora do código, das mensagens e dos logs. Leia os segredos de `SKYNERD_DISCORD_APROVACOES_WEBHOOK` e `SKYNERD_DISCORD_ALERTAS_CRITICOS_WEBHOOK` ou, se instalado, do assistente local `%LOCALAPPDATA%\SkyNERD\Discord\Webhook.ps1`. Use os canais `Aprovacoes` e `AlertasCriticos`, respectivamente.
- Confirme a entrega pela resposta do Discord. Se o canal estiver indisponível ou a entrega for incerta, avise o programador e confira o canal antes de repetir o envio. O registro pode ficar pendente enquanto o trabalho autorizado segue.
