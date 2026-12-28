# Referência do CAD — Escorpião v3

Use os dados abaixo como cache do arquivo [RoboEscorpiao_v3.FCStd](../cad/RoboEscorpiao_v3.FCStd). Consulte apenas as chaves necessárias à tarefa. Reabra o FCStd se a versão ou o hash mudar, ou se faltar uma medida ou relação para a resposta. Para atualização parcial, leia a árvore em Document.xml para encontrar os objetos e carregue apenas a geometria relevante no FreeCAD. Os comportamentos em partida e a lista consolidada de tarefas estão em [docs/robot.md](robot.md).

```yaml
modelo:
  arquivo: cad/RoboEscorpiao_v3.FCStd
  tamanho_bytes: 110710413
  sha256: b634a13bf8f7c763468ad17d9e1fce5834af2a4179ea73b38a04d0ff171851ef
  leitor: FreeCAD 26.3
  evidencia: arvore_do_documento + formas_solidas + visibilidade_salva
  fase: CAD; montagem física e disponibilidade de componentes pendentes
  tipos:
    total: 337
    'Part::Feature': 174
    'App::Link': 43
    'App::Part': 13
    'App::DocumentObjectGroup': 3
    'App::Origin': 13
    'App::Point': 13
    'App::Plane': 39
    'App::Line': 39
    'Sketcher::SketchObject': 0
  juntas_modeladas: []
  biblioteca:
    id: Biblioteca_STEP
    formas_fonte: 23
    uso: links reusam formas; um link pode representar um conjunto importado
  envelope:
    tipo: AABB das formas visíveis na posição salva
    unidade: mm
    eixos: coordenadas globais X,Y,Z do CAD
    dimensoes: [454.5, 437.1, 452.4]
    minimo: [-211.5, -218.9, -11.2]
    maximo: [243.0, 218.2, 441.2]
    extremos_por_eixo: {X: 'chassi / intake', Y: 'eletrônica / eletrônica', Z: 'chassi / webcam'}
    exclui: [Biblioteca_STEP, referencias_ocultas]
    inclui: [prancha_na_pose_salva, webcam_na_pose_salva]

conjuntos_cad: # caixas em mm, X/Y/Z globais, posição salva
  chassi:
    id: Chassi_Mecanum
    grupo: '01_Chassi_Mecanum_REV-45-1877'
    caixa: [423.0, 428.4, 97.3]
    partes: 'REV-45-1877; quatro coroas 15T; duas correntes #25, uma por lado'
  estrutura:
    id: Deck
    grupo: '02_Deck_e_Postes_da_Torre'
    caixa: [110.0, 420.0, 208.0]
    partes: 'duas extrusões 420; uma travessa 336; quatro postes 193'
  intake:
    id: Intake
    grupo: '03_Intake_flap_wheels'
    caixa: [153.0, 352.6, 270.7]
    partes: 'motor UltraPlanetary; seis rolos TPU R63; eixo hexagonal; coroas 15T; corrente #25; mancais; dois montantes C-channel; funil de piso e laterais; servo e apoios da prancha'
  puxador:
    id: Esteira
    grupo: '04_Puxador_escada_de_rolos'
    caixa: [253.4, 140.4, 204.0]
    partes: 'três eixos; três rolos TPU R44 por eixo; mancais; coroas 15T; três trechos de corrente #25; suportes laterais'
  rampa:
    id: Rampa
    grupo: '05_Rampa_26graus_e_Cotovelo'
    caixa: [209.7, 108.0, 166.8]
    partes: 'piso corrugado de 4 mm para corte; guias; fundo curvo; apoio'
    angulo_nominal_rotulo_graus: 26
  tubo_portao:
    id: Tubo_Elevador
    grupo: '06_Tubo_vertical_e_portao'
    caixa: [127.7, 147.9, 163.3]
    partes: 'tubo rotulado D100; quatro abraçadeiras; servo e suporte do portão'
    diametro_interno_livre_mm: null
    dedo:
      id: Portao_movel
      grupo: '06b_Portao_dedo'
      caixa: [64.0, 16.0, 4.0]
  torre_fixa:
    id: Torre_Fixa
    grupo: '07_Torre_parte_fixa'
    caixa: [274.0, 315.5, 231.0]
    partes: 'REV HD Hex 40:1; pinhão 15T; corrente #25; anel fixo; batente; guia de cabos'
  torre_giratoria:
    id: Torre_Giratoria
    grupo: '08_Torre_giratoria_+-170'
    caixa_com_capo_e_webcam: [295.2, 237.8, 171.2]
    faixa_nominal_rotulo_graus: [-170, 170]
    faixa_operacional_medida_graus: null
    partes: 'coroa 96T; placa pentagonal; quatro roletes radiais em V; seis roletes de carga; placas laterais; guia móvel de cabo'
    lancador:
      rodas: 'três grip de 90 mm no mesmo eixo hexagonal'
      aneis_rotulados_peso: 2
      motores: 'dois goBILDA Yellow Jacket 5203'
      transmissoes: 'duas por corrente #25 e coroas 15T'
      relacao_observada: 'ambos os motores aparecem associados ao mesmo eixo de lançamento'
    capo:
      id: Capo_movel
      grupo: '08b_Capo_deslizante'
      caixa: [45.0, 116.7, 108.6]
      partes: 'guia impressa móvel; dois eixos-guia; quatro buchas; servo, manivela e biela na torre'
    webcam:
      id: Webcam
      grupo: '08c_Webcam_Logitech_C925e'
      caixa: [66.0, 126.0, 84.2]
      partes: 'Logitech C925e; lente; parafuso 1/4; base inclinável; ponte na torre'
      pitch_base_na_pose_salva_graus: -25
      classificada_fora_do_kit: [webcam, parafuso]
      montagem: gira_com_a_torre
  eletronica:
    id: Eletronica
    grupo: '09_Eletronica_e_Bateria'
    caixa: [315.5, 437.1, 203.2]
    partes: 'Control Hub; Expansion Hub; bateria slim 12 V; chave; suporte de bateria; duas placas #39590 e espaçadores'
  prancha:
    id: Prancha
    grupo: '10_Prancha_FLOWER'
    caixa: [130.7, 314.0, 225.3]
    partes: 'duas metades impressas e emenda; duas pontas em TPU; braços; eixos de pivô; servo no grupo intake'
  referencias:
    Bolas_referencia: vazio
    Referencia_FLOWER_e_bolas:
      visibilidade: oculta
      objetos_FLOWER: 2
      esferas: ['PÓLEN Ø71 no FLOWER', 'NÉCTAR Ø91 no tubo', 'PÓLEN Ø71 no lançador', 'NÉCTAR Ø91 no lançador']

inferencias:
  fluxo_provavel: [intake, puxador, rampa, cotovelo, tubo, dedo_do_portao, lancador]
  canais_motor_se_base_com_quatro_motores: {base: 4, intake: 1, torre: 1, lancador: 2, total: 8}
  servos_modelados: [prancha, portao, capo]
  mira_relativa: C925e gira com a torre; o erro da imagem é relativo à câmera
  pose_chassi_pela_camera: requer calibração câmera-torre e ângulo relativo da torre no instante do quadro

contexto_equipe:
  confirmado_em_conversa: [Control Hub, Driver Hub]
  informado_por_Marcos: 'sem sensores adicionais e sem odometria dedicada'
  capacidade_motor_por_hub_REV: 4
  disponibilidade_Expansion_Hub: null
  disponibilidade_encoders_e_cabos: null

pendencias:
  hardware: 'conferir itens físicos, portas e nomes de hardware; modelo CAD é evidência de desenho'
  coleta: 'confirmar acoplamento entre estágios, efeito da reversão e passagem real dos dois tamanhos'
  portao: 'posições, cadência, seleção de uma peça e evidência de passagem'
  torre: 'leitura de ângulo, zero, folga da corrente, curso efetivo e percurso do USB'
  lancador: 'relação e sentido dos motores acoplados, feedback de velocidade, alcance do capô e comportamento por tipo de peça'
  mecanica: 'folgas, interferências, volumes varridos, cabos e acesso de manutenção'
  CAD: 'AABB descreve só a posição salva; rótulos de diâmetro e faixa são nominais; simulação e teste físico ausentes'
```
