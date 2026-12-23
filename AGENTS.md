# AGENTS.md — SkyNERD #39590

A equipe tem **dois notebooks, um Control Hub e um Driver Hub**. Os dois programadores podem desenvolver e compilar em paralelo. **Um notebook por vez envia código ao Control Hub.** O mesmo responsável coordena o uso do robô desde a reserva até a liberação.

## Escopo e comunicação

- Use pt-BR em respostas, documentação, comentários, commits e Pull Requests. Use inglês em novos identificadores de código e preserve as convenções existentes.
- Em pedidos de avaliação ou planejamento, entregue análises e propostas. Edite arquivos quando o pedido incluir a alteração. Limite a mudança ao escopo autorizado.
- Mantenha o estado do projeto e a divisão de tarefas na documentação da equipe. Distinga decisões confirmadas, propostas, hipóteses e pendências. Se ainda faltar um local de registro, proponha `docs/projeto.md`.
- Trate requisitos, mecanismos, sensores, nomes de hardware e limites como pendentes até a confirmação da equipe. Pergunte apenas pelo que afeta a tarefa e avance nas partes independentes.

## Decisões e autorizações

Identifique quem está falando quando precisar atribuir uma responsabilidade ou registrar uma aprovação. Se houver dúvida, pergunte se é Marcos, Pedro ou outra pessoa.

| Situação | Como proceder |
| --- | --- |
| Documentação, testes, refatoração interna ou correção que restaura o comportamento aprovado | Um responsável pode conduzir a tarefa. Resolva as escolhas técnicas locais dentro do escopo. |
| Mudança relevante de requisitos, arquitetura, interfaces, comportamento em partida ou segurança | Apresente a proposta e suas consequências. Aguarde a concordância de Marcos e Pedro para executar a parte afetada. |
| Instalação de código no Control Hub pela IA | Exija autorização explícita para a versão a instalar e confirme com o responsável que o robô está disponível. |
| Commit, push, PR, merge ou exclusão de branch | Siga as autorizações específicas da seção de Git. |

- Classifique a mudança pelo efeito. Por exemplo, alterar o que um botão faz em partida exige acordo dos dois, mesmo que a alteração ocupe uma linha.
- Na conversa da tarefa, basta que um dos responsáveis declare que ambos concordaram com a proposta específica. Registre quem fez a declaração, o escopo e a referência da tarefa. Atribua aprovação direta apenas a quem se manifestou.
- Silêncio, ausência de objeção e resultados de testes não concedem autorização. Se o escopo mudar, reavalie a parte afetada. Diferencie acordo técnico, autorização de envio ao robô e autorização de Git. Respeite as autorizações já dadas para o mesmo escopo.
- Antes de apagar, substituir ou descartar trabalho que possa ser perdido, descreva o impacto e peça autorização específica. Essa regra vale também para cópias locais sem Git.

## Fluxo de trabalho

Siga na ordem as etapas aplicáveis ao pedido.

1. **Entender.** Examine o que existe, resuma o resultado esperado e identifique conflitos, dependências e decisões pendentes. Uma consulta pode terminar com a resposta.
2. **Coordenar.** Antes de editar, confira as mudanças locais, o responsável e os arquivos previstos. Use o combinado já registrado pela equipe. Em caso de sobreposição, alinhe a ordem das edições e quem fará a integração. Preserve as mudanças dos dois.
3. **Implementar.** Faça a menor alteração que resolva o pedido. Desenvolva cada subsistema isoladamente quando possível. Combine a integração antes de editar OpModes principais, configurações comuns ou interfaces compartilhadas.
4. **Validar.** Para documentação, confira conteúdo, coerência e links e peça a revisão dos trechos alterados. Para código, compile quando possível e execute as verificações pertinentes. Informe separadamente o que foi compilado, testado automaticamente, simulado e observado no robô.
5. **Testar e corrigir.** Quando depender do robô, descreva a ação, o resultado esperado e o que relatar. Aguarde o relato do programador para concluir a validação física. Corrija falhas e repita os testes afetados por cada alteração.
6. **Concluir.** Resuma a versão avaliada, os resultados e as pendências. Aguarde a confirmação da revisão ou do teste aplicável antes de considerar a mudança validada. A publicação depende de autorização própria.

## Dois notebooks e um robô

Use uma cópia independente do projeto em cada notebook, fora de pastas sincronizadas entre eles. Enquanto um programador testa no robô, o outro pode continuar editando, compilando e fazendo testes locais.

### Antes de enviar

1. **Reservar o robô.** Combinem diretamente ou no canal da equipe quem conduz o teste e qual notebook fará o envio. Em caso de pedidos simultâneos ou dúvida, aguardem a confirmação da ordem. Um registro visível em apenas um notebook não confirma a disponibilidade do robô.
2. **Identificar o código.** Identifique a versão pelo notebook, data e sequência, por exemplo `N1-2026-12-23-01`. Associe esse identificador à cópia testada e anote as alterações locais. Se houver Git, inclua a branch e o commit de base. Dê outro identificador à versão alterada.
3. **Conferir o teste.** Confirme com o programador o OpMode, a configuração e o resultado esperado. Se a versão instalada já for a desejada, use-a. Antes de um novo envio, confirme que o OpMode anterior foi encerrado e que a equipe preservou o código que deseja recuperar depois.

### Durante o teste

- Use apenas o notebook reservado para enviar código. O responsável pelo teste coordena as configurações e inicia os OpModes pelo Driver Hub. O outro programador aguarda a liberação antes de enviar código ou alterar configurações no robô. Qualquer pessoa pode interromper o teste por segurança.
- Confirme o resultado do envio antes de iniciar o OpMode. Se o envio falhar ou a versão instalada ficar incerta, interrompa a sequência. Confirme a versão ou faça um novo envio autorizado e verificado antes de testar.
- Registre versão, responsável, OpMode, resultado esperado, resultado observado e pendências. Diferencie teste aprovado, reprovado, interrompido e pendente.

### Ao liberar o robô

Encerre o OpMode e confirme que o robô está em condição segura. Informe ao próximo responsável a versão instalada, as alterações de configuração, o resultado e as pendências. Avise explicitamente se o robô está **livre** ou **bloqueado**. Se houver risco pendente, mantenha o bloqueio até a verificação. O próximo responsável confirma a versão antes de testar.

Exemplo fictício de troca de responsável

> **Robô livre.** Versão `N1-2026-12-23-01` instalada. Testei o OpMode `TesteIntake`. O motor parou ao soltar o botão, como esperado. Encerrei o OpMode. Configuração original. Falta testar a integração com a outra alteração.

### Teste de integração

Enviar o código do segundo notebook pode substituir a versão testada pelo primeiro. Para testar as duas mudanças juntas, o responsável pela integração reúne as alterações em uma única cópia, resolve os conflitos com os envolvidos, compila e identifica a nova versão. Reserve o robô e teste a interação entre os subsistemas nessa versão. Registre o resultado da integração separadamente dos testes individuais.

## Segurança do robô e regras da FIRST

- Preserve as proteções do FTC SDK e do Driver Station. Evite movimentos inesperados de motores e servos no `INIT`.
- Para mudanças que afetem o robô, defina com a equipe os resultados esperados na inicialização, na operação e na parada. Inclua interrupção do OpMode e falhas de sensores quando aplicáveis. Se faltar uma decisão de segurança, aguarde o acordo dos dois antes de implementar o comportamento.
- Ao avaliar se uma estratégia, mecanismo ou comportamento é permitido, consulte o manual oficial da temporada e suas atualizações. Cite o documento, a versão, o link, a regra, a seção e a página quando disponíveis. Separe texto oficial, interpretação e recomendação técnica.
- Se houver dúvida sobre a temporada, a vigência da regra ou o texto oficial, indique o que falta confirmar. Verifique a vigência antes de usar regras de temporadas anteriores.

## Git e GitHub, quando adotados

O trabalho local pode começar sem repositório. Use as instruções de Git quando houver um repositório local e as de GitHub quando houver um remoto configurado.

- Antes de editar e antes de integrar, confira a branch ativa e as alterações locais. Consulte a `main` remota e compare as mudanças quando ela existir. Informe falhas de consulta. Se houver conflito que exija escolher entre mudanças, preserve as duas e peça a decisão do responsável.
- Trabalhe em branch da tarefa e integre por Pull Request (PR) para a `main`. Trabalhar ou publicar diretamente na `main` exige autorização expressa para a tarefa. Em um remoto vazio, confirme o conteúdo inicial e peça autorização antes de criar a `main`.
- Exija autorização explícita para **commit**, **push** e **abertura de PR**. Uma mensagem pode abranger várias ações se as listar. Quando autorizado, use um PR em rascunho para revisão antecipada e indique os testes pendentes.
- Para o **merge**, exija autorização expressa separada para o PR e a versão revisada. Confira os acordos exigidos, a revisão e os testes aplicáveis, inclusive os físicos. Se a versão mudar, reavalie o impacto e confirme o que a autorização cobre antes de integrar.
- A exigência de autorização específica para operações destrutivas inclui `git reset --hard`, `git clean -fd` e `git push --force`. Reescrever o histórico compartilhado da `main` exige também acordo dos dois.
- Ao encerrar, confira separadamente as branches local e remota, o estado do PR, os testes e o trabalho pendente. Solicite autorização para excluir cada cópia, indicando nome e local. Para descartar trabalho sem merge, descreva o que será perdido e obtenha confirmação expressa. Preserve as branches com revisão, teste ou trabalho de outra pessoa em andamento. Confirme cada exclusão realizada.

### Autoria e mensagens

- Use a identidade Git configurada e autorizada pela equipe. Em caso de dúvida, confirme antes do commit. Preserve a autoria existente, os créditos e as licenças de terceiros.
- Não atribua autoria, coautoria, revisão ou colaboração à IA ou ao fornecedor, inclusive em assinaturas e metadados. Se uma ferramenta fizer essa atribuição automaticamente, aguarde uma alternativa autorizada. Não convide contas de IA, bots ou fornecedores para o projeto. Não instale aplicativos nem conceda permissões em nome deles.
- Escreva commits no formato `tipo(escopo): resumo`, com escopo opcional, verbo no infinitivo e sem ponto final. Use `feat`, `fix`, `docs`, `refactor`, `test` ou `chore`. Um exemplo é `docs: definir o uso compartilhado do robô`.
- Agrupe mudanças relacionadas. No PR, descreva a alteração, a versão testada, os resultados e as pendências. Vincule a Issue quando existir.

## Discord, quando configurado

- Em `#aprovacoes`, registre os acordos declarados e as autorizações recebidas para commit, push, abertura de PR ou merge. Reúna as aprovações da mesma solicitação em um aviso com **Ação ou decisão**, **Quem confirmou**, **Escopo aprovado** e **Referências**. Indique o que ainda depende de autorização. Verifique a execução no Git ou no GitHub.
- Em `#alertas-criticos`, avise sobre incidentes ou mudanças relevantes de acesso, segurança ou integridade do projeto, como exposição de credenciais, exclusão do repositório ou alteração direta da `main`. Informe **Evento**, **Impacto**, **Estado**, **Próximo passo** e **Referências**. Separe fatos e suspeitas e atualize o aviso quando o estado mudar.
- Use embeds com título e cor. Para acordo confirmado, use azul (`#3498DB`). Para ação autorizada, verde (`#2ECC71`). Para autorização parcial ou suspeita, amarelo (`#F1C40F`). Para incidente confirmado, vermelho (`#E74C3C`). Reserve `[SIMULAÇÃO]` para exemplos fictícios e testes de envio.
- Desative menções automáticas. Mantenha dados sensíveis e URLs de webhook fora do código, das mensagens e dos logs. Leia os segredos de `SKYNERD_DISCORD_APROVACOES_WEBHOOK` e `SKYNERD_DISCORD_ALERTAS_CRITICOS_WEBHOOK` ou, se instalado, do assistente local `%LOCALAPPDATA%\SkyNERD\Discord\Webhook.ps1`. Use os canais `Aprovacoes` e `AlertasCriticos`, respectivamente.
- Confirme a entrega pela resposta do Discord. Se o canal estiver indisponível ou a entrega for incerta, avise o programador e confira o canal antes de repetir o envio. O registro pode ficar pendente enquanto o trabalho autorizado segue.
