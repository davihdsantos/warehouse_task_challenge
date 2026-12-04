# Prova 04 — Planejamento de tarefas no AWS RoboMaker Small Warehouse

Pacote ROS 2 Humble / Gazebo Classic 11 (`ament_python`) que usa o mundo original `aws_robomaker_small_warehouse_world` e acrescenta avaliador, missão logística, serviços, placas visuais das estações e marcador circular colorido do próximo objetivo no piso do Gazebo e três obstáculos móveis com colisão física, perceptíveis por LiDAR 2D. Com o evento logístico habilitado, os critérios e pesos somam 30 pontos. Ao desabilitá-lo para depuração, os componentes exclusivos da fase dinâmica não são aplicáveis; essa limitação está documentada abaixo.

## 1. Dependências e instalação

O mundo é uma dependência externa. Recomenda-se compilar a branch `ros2` a partir do código-fonte para que os modelos e caminhos `GAZEBO_MODEL_PATH` sejam exportados corretamente.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone --depth 1 --branch ros2 https://github.com/aws-robotics/aws-robomaker-small-warehouse-world.git
# Extraia este ZIP em ~/ros2_ws/src/ (ele cria warehouse_task_challenge/)
unzip warehouse_task_challenge_aws_warehouse_humble_gazebo11_objective_visual_fix_dynamic_event_readme_v046.zip -d .
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-up-to warehouse_task_challenge
source install/setup.bash
```

## 2. Iniciar o mundo e os recursos da prova

```bash
ros2 launch warehouse_task_challenge arena.launch.py robot_name:=student_robot
```

Para habilitar o diagnóstico detalhado do avaliador no terminal principal:

```bash
ros2 launch warehouse_task_challenge arena.launch.py \
    robot_name:=student_robot verbose:=true verbose_state_period_sec:=2.0
```

### Configuração inicial do desafio

Os parâmetros padrão são carregados de `config/challenge.yaml`. O arquivo concentra os parâmetros do avaliador, simulação, marcadores visuais, arquivos da missão e obstáculos dinâmicos. Assim, para alterar o comportamento inicial, edite esse YAML em vez de modificar o launch.

As seções principais são:

- `challenge`: `robot_name`, `arrival_tolerance`, `max_time_sec`, `verbose`, `verbose_state_period_sec`, `color_logs`, `visual_debug` e `require_plan_submission`.
- `simulation`: `headless`, `start_rviz` e `warehouse_world`.
- `mission`: caminhos de `stations.json` e `mission.json`.
- `visual`: placas das estações, círculo do objetivo ativo e dimensões/altura/segmentação do círculo.
- `dynamic_obstacles`: habilitação, arquivo de configuração e serviço Gazebo.
- `dynamic_event`: habilitação e atraso do evento logístico (bloqueio de PACK_A, redirecionamentos e tarefas T6/T7).

É possível usar outro YAML com `config_file:=/caminho/para/meu_challenge.yaml`. Os argumentos de `ros2 launch` continuam disponíveis e, quando informados, sobrescrevem os valores do arquivo. `color_logs: true` usa ciano para `[AVALIADOR]`, magenta para `[DEBUG VISUAL]` e amarelo para `[OBSTACULOS]`; mensagens externas (Gazebo, Nav2 e nós das equipes) mantêm a identificação padrão do ROS. Para desligar cores: `color_logs: false`. Exemplos:

```bash
ros2 launch warehouse_task_challenge arena.launch.py verbose:=true visual_debug:=true
ros2 launch warehouse_task_challenge arena.launch.py require_plan_submission:=false enable_dynamic_obstacles:=false
ros2 launch warehouse_task_challenge arena.launch.py verbose:=true color_logs:=false
```

Os três obstáculos móveis são configurados em `config/dynamic_obstacles.json`; por padrão, movem-se a 0,31–0,38 m/s e iniciam com `/challenge04/start`. Eles são independentes do evento logístico: `dynamic_event.enabled: false` desativa a mudança aleatória da missão, mas não desativa os obstáculos móveis. Para desligar ambos, use também `dynamic_obstacles.enabled: false`.

O launch cria uma cópia temporária do SDF original e acrescenta `libgazebo_ros_state.so`, sem modificar os arquivos instalados. O `gzserver.launch.py` do pacote `gazebo_ros` é iniciado diretamente com o caminho explícito do mundo preparado e `factory:=true`; isso carrega `libgazebo_ros_factory.so` e disponibiliza `/spawn_entity` e `/delete_entity`. O avaliador usa `/gazebo/model_states` para medir a pose verdadeira do robô. Essa chamada direta também evita depender do wrapper upstream do AWS, que declara `world`, mas não repassa o argumento ao include do `gzserver`.

O robô da equipe continua sendo carregado pelo launch/bringup da própria equipe. Inicie-o no ponto livre próximo de `HOME=(0,0)` ou altere o ponto inicial no seu launch. O avaliador não publica `cmd_vel` e não controla a navegação.

## 3. Serviços

Todos os serviços usam `std_srvs/srv/Trigger`; o JSON é retornado no campo `response.message`.

```bash
# Obter tarefas pendentes, tarefas liberadas, estações, fase e bloqueios
ros2 service call /challenge04/get_task std_srvs/srv/Trigger "{}"

# Obter a missão completa
ros2 service call /challenge04/get_mission std_srvs/srv/Trigger "{}"

# Iniciar prova e cronômetro
ros2 service call /challenge04/start std_srvs/srv/Trigger "{}"

# Consultar pontuação atual
ros2 service call /challenge04/get_score std_srvs/srv/Trigger "{}"

# Reiniciar avaliador (não reinicia o Gazebo nem teletransporta o robô)
ros2 service call /challenge04/reset std_srvs/srv/Trigger "{}"
```

`/challenge04/get_task` retorna o catálogo pendente e `ready_tasks`. Com `require_plan_submission:=true`, o grupo escolhe e envia a sequência. Com `false`, o avaliador também inclui `automatic_reference_order` e gerencia o próximo destino.

## 4. Tópicos e protocolo de comando

- `/challenge04/mission` (`std_msgs/msg/String`, JSON, QoS transient-local): missão atual e coordenadas.
- `/challenge04/commands` (`std_msgs/msg/String`, JSON): comandos do planejador.
- `/challenge04/events` (`std_msgs/msg/String`): chegada, validação de tarefas, bloqueios e término.
- `/challenge04/score` (`std_msgs/msg/String`): pontuação parcial/final.
- `/challenge04/visual_objective` (`std_msgs/msg/String`, QoS transient-local): estação e tipo da próxima operação, usados pelo marcador no piso do Gazebo.

### Solicitar deslocamento para uma estação

O nó de planejamento envia o destino lógico; a equipe deve integrar esse evento à sua própria navegação (por exemplo, convertendo a coordenada da estação em objetivo Nav2 ou no serviço de navegação próprio).

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String "{data: '{"action":"navigate","station":"RACK_A"}'}"
```

O avaliador publica `ARRIVED` quando a pose real no Gazebo estiver dentro da tolerância. Só então a operação pode ser concluída:

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String "{data: '{"action":"complete","task_id":"T1"}'}"
```

### Enviar o plano elaborado pelo grupo (somente no modo manual)

Esta etapa existe quando `require_plan_submission:=true`. O plano é a lista ordenada das tarefas pendentes. Dependências já concluídas podem ser omitidas. No modo `require_plan_submission:=false`, não envie `submit_plan`: o avaliador seleciona e gerencia a sequência automaticamente.

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String "{data: '{"action":"submit_plan","task_order":["T1","T3","T5","T2","T4"]}'}"
```

No modo manual, após receber a atualização dinâmica, enviar a nova ordem com as tarefas ainda pendentes mais `T6` e `T7`, depois confirmar:

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String "{data: '{"action":"replan_ack","reason":"plano atualizado para PACK_B"}'}"
```


### Desativar o evento logístico aleatório

O evento automático que bloqueia `PACK_A`, redireciona entregas e adiciona `T6/T7` é controlado em `config/challenge.yaml`:

```yaml
dynamic_event:
  enabled: false   # false: executa somente T1-T5; true: evento após delay_sec
  delay_sec: 45.0
```

O mesmo ajuste pode ser feito sem editar o arquivo:

```bash
ros2 launch warehouse_task_challenge arena.launch.py enable_dynamic_event:=false
```

Com o evento desativado, o avaliador não bloqueia `PACK_A`, não redireciona tarefas e não cria `T6/T7`; a prova termina quando T1-T5 forem concluídas. Os obstáculos móveis são controlados separadamente por `dynamic_obstacles.enabled`. Nesta configuração de teste, os 6 pontos de replanejamento dinâmico e os 3 pontos da etapa de rota dinâmica não são aplicáveis. A parcela de execução é normalizada pelas cinco tarefas presentes; assim, a pontuação máxima informada no campo `maximum` do tópico `/challenge04/score` passa a ser 21 pontos. Use esse modo para depurar a execução da missão inicial, não para comparar diretamente com uma prova completa de 30 pontos.


### Exemplo completo de publicação/assinatura (modo manual)

Neste exemplo, o grupo envia a sequência `T1, T3, T5, T2, T4`. A ordem respeita as dependências: `T2` depois de `T1`, e `T4` depois de `T3`.

Em terminais separados, acompanhe o estado da missão, eventos e pontuação:

```bash
# Missao atual e coordenadas das estacoes (publicacao latched)
ros2 topic echo /challenge04/mission

# Eventos: STARTED, NAVIGATION_REQUESTED, ARRIVED, TASK_COMPLETED, etc.
ros2 topic echo /challenge04/events

# Pontuacao parcial/final
ros2 topic echo /challenge04/score

# Objetivo atual (JSON: task_id, type, station, x, y, lines)
ros2 topic echo /challenge04/visual_objective
```

Inicie a prova e submeta o plano:

```bash
ros2 service call /challenge04/start std_srvs/srv/Trigger "{}"
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"submit_plan\",\"task_order\":[\"T1\",\"T3\",\"T5\",\"T2\",\"T4\"]}'}"
```

Para cada tarefa, publique `navigate` com a estação. O avaliador publica `NAVIGATION_REQUESTED` contendo `station`, `x` e `y`; o nó de integração da equipe deve converter essas coordenadas em um objetivo do seu sistema de navegação (Nav2, action server próprio etc.). **A publicação `navigate` não move o robô por si só.** Depois de deslocar fisicamente o robô, aguarde `ARRIVED` em `/challenge04/events` e envie `complete` para registrar a operação:

```bash
# T1 — PICK SKU-A em RACK_A
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"navigate\",\"station\":\"RACK_A\"}'}"
# Aguarde o robô chegar; em seguida confirme o PICK:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T1\"}'}"

# T3 — PICK SKU-B em RACK_B
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"navigate\",\"station\":\"RACK_B\"}'}"
# Após ARRIVED:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T3\"}'}"

# T5 — INSPECT em AUDIT
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"navigate\",\"station\":\"AUDIT\"}'}"
# Após ARRIVED:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T5\"}'}"

# T2 e T4 — DELIVER SKU-A e SKU-B em PACK_A
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"navigate\",\"station\":\"PACK_A\"}'}"
# Após ARRIVED, entregue SKU-A:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T2\"}'}"
# T4 também é em PACK_A; se o marcador continuar na mesma estação, não é necessário navegar de novo:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T4\"}'}"
```

O protocolo **não possui ações separadas chamadas `pick`, `deliver` ou `inspect`**. A operação é determinada pelo tipo da tarefa no arquivo `config/mission.json`; o grupo usa `complete` com o `task_id` correspondente. O avaliador só aceita `complete` depois que: (1) a pose verdadeira do Gazebo está dentro da tolerância da estação; (2) a tarefa está liberada pelas dependências; e (3) no caso de `DELIVER`, o item foi previamente coletado.

**Atenção: o ID da tarefa não é a posição dela na sequência.** Na missão inicial, `T1` é sempre `PICK SKU-A` em `RACK_A`, enquanto `T5` é `INSPECT` em `AUDIT`. No modo automático, uma sequência de referência comum é `T1 → T5 → T3 → T2 → T4`. Portanto, depois de concluir `T1` em `RACK_A`, ao chegar em `AUDIT` envie `task_id` `T5` — não `T1` novamente:

```bash
# Depois de o avaliador publicar ARRIVED em AUDIT:
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T5\"}'}"
```

No modo automático, também é possível usar `task_id: "CURRENT"`; o avaliador resolve esse alias para o ID real da tarefa ativa. Isso evita confundir a ordem da rota com os IDs permanentes da missão. Exemplo:

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"CURRENT\"}'}"
```

Se for enviado um ID que pertence a outra estação, o avaliador rejeita a operação e publica `expected_task_id`, `expected_station` e `reason` em `/challenge04/events`; com `verbose: true`, o terminal informa o ID e a estação esperados.

### Modo automático (sem submissão de plano)

Com `require_plan_submission: false`, o avaliador gera uma ordem de referência no início. Consulte `/challenge04/get_task` ou `/challenge04/mission`; `automatic_reference_order` mostra a ordem escolhida. O marcador visual e `/challenge04/visual_objective` mostram o próximo `task_id`, tipo, estação e coordenadas. Não publique `submit_plan` nem `replan_ack` nesse modo. `navigate` continua opcional, mas, se publicado, `station` deve ser igual à estação indicada pelo objetivo automático atual. Após o robô chegar, use o mesmo comando `complete` acima com o ID da tarefa ativa.



## Legenda de mensagens no terminal

Com `verbose: true` e `color_logs: true`, as mensagens dos componentes deste pacote são identificadas por prefixo e cor:

- **Ciano — `[AVALIADOR]`**: início/fim, pose verdadeira do robô, aceitação/rejeição de comandos, chegada, tarefas, dependências e pontuação.
- **Magenta — `[DEBUG VISUAL]`**: atualização do objetivo visual, criação/remoção e confirmação de círculos/placas no Gazebo.
- **Amarelo — `[OBSTACULOS]`**: ativação, pausa e movimentação dos obstáculos dinâmicos.
- **Mensagens sem esses prefixos**: Gazebo, ROS 2, Nav2 ou nós externos/equipes. Os níveis INFO/WARN/ERROR continuam usando a cor padrão do ROS.

## 5. Missão logística

### Missão inicial

| ID | Operação | Item | Estação | Dependência |
|---|---|---|---|---|
| T1 | PICK | SKU-A | RACK_A | — |
| T2 | DELIVER | SKU-A | PACK_A | T1 |
| T3 | PICK | SKU-B | RACK_B | — |
| T4 | DELIVER | SKU-B | PACK_A | T3 |
| T5 | INSPECT | — | AUDIT | — |

### Evento dinâmico

45 s após `/challenge04/start` (configurável):

1. `PACK_A` é interditada pelo avaliador; no modo manual, o marcador de debug pode apontar para esse bloqueio em vermelho.
2. Entregas pendentes `T2` e `T4` são redirecionadas para `PACK_B`.
3. Novas tarefas são adicionadas: `T6` coleta `SKU-C` em `RACK_D`; `T7` entrega `SKU-C` em `PACK_B`, dependendo de `T6`.
4. No modo de planejamento da equipe (`require_plan_submission:=true`), o grupo consulta a missão atualizada, submete o novo plano e envia `replan_ack`. No modo de análise do avaliador (`false`), o avaliador calcula automaticamente a sequência de referência e reconhece o replanejamento.

Se T2 ou T4 já tiver sido concluída em PACK_A antes do evento, ela permanece concluída; somente tarefas ainda pendentes são redirecionadas.

## 6. Estações e marcadores

O arquivo `config/stations.json` define as coordenadas no frame `world`. Elas foram posicionadas em relação às coordenadas declaradas no SDF do warehouse: a ShelfF está centrada em aproximadamente `(-5.795, -0.957)` e a linha ShelfD/ShelfE em `x=4.732`, com centros distribuídos ao longo de `y`.

- `RACK_A`: ponto de aproximação da ShelfF.
- `RACK_B`, `RACK_C`, `RACK_D`: pontos de aproximação das estantes do corredor direito.
- `PACK_A`, `PACK_B`: áreas de entrega propostas em piso livre.
- `AUDIT`: ponto proposto para inspeção.
- `HOME`: referência de largada.

Os pontos são coordenadas de aproximação, não centros das estantes. Como pequenas variações na versão local do SDF, posição do robô, footprint e mapa de navegação podem exigir ajuste, confira as marcas na primeira execução e edite `config/stations.json` se necessário.

O `marker_spawner` cria um poste e uma placa colorida de identificação em cada estação, sem discos no piso. Somente a estação correspondente à próxima tarefa ativa recebe um círculo segmentado no chão, além do painel/seta de debug da tarefa. O anel é azul para `PICK`, verde para `DELIVER` e amarelo para `INSPECT`. Ao concluir a tarefa, ele é removido da estação anterior e recriado na estação da próxima tarefa. Antes do início, enquanto se aguarda um plano, durante replanejamento sem plano válido e após o encerramento, não há círculo de objetivo. Os marcadores são elementos `<visual>` sem `<collision>`, portanto não interferem no LiDAR ou na navegação.

### Obstáculos dinâmicos detectáveis por LiDAR 2D

O mundo temporário também recebe três modelos Gazebo com geometria de colisão real: dois carrinhos/caixas retangulares e um tambor cilíndrico. As dimensões horizontais variam de aproximadamente 0,76 a 0,92 m e a altura é de 0,92 a 1,02 m. As colisões atravessam a faixa vertical habitual de um LiDAR 2D instalado em um robô móvel (aprox. 0,10–0,90 m); portanto, os retornos vêm do sensor simulado e não de marcadores RViz.

O nó `dynamic_obstacle_manager` move os modelos em trajetórias de ida e volta pelos corredores, usando `gazebo_msgs/srv/SetEntityState` fornecido pelo plugin `libgazebo_ros_state.so`, sob o serviço `/gazebo/set_entity_state`. As velocidades nominais configuradas são 0,31, 0,34 e 0,38 m/s. O movimento começa no evento `STARTED` publicado pelo avaliador e é interrompido/reposicionado quando ocorre `RESET`.

O tópico de diagnóstico `/challenge04/dynamic_obstacles/state` (`std_msgs/msg/String`, JSON) informa poses e velocidades para o operador/instrutor; ele não é necessário para a navegação e não deve ser usado pelos grupos como substituto do LiDAR. Os grupos devem detectar os obstáculos pelo tópico `sensor_msgs/msg/LaserScan` do próprio robô.

As trajetórias e dimensões podem ser alteradas em `config/dynamic_obstacles.json`; os modelos físicos são definidos em `config/dynamic_obstacles.sdf`. Se a altura do LiDAR da plataforma for diferente, ajuste a altura dos corpos para que a faixa do scanner intercepte a geometria.


## 7. Critérios de avaliação — 30 pontos

| Critério | Pontos | Regra |
|---|---:|---|
| Planejamento e dependências | 8 | Cobertura das tarefas da missão inicial e precedências respeitadas no plano submetido; no modo automático, usa-se a sequência de referência gerada pelo avaliador. |
| Eficiência de sequência | 5 | Comparação do comprimento da sequência avaliada com o menor percurso que respeita as dependências, usando distância euclidiana entre estações. |
| Execução das operações | 8 | 8/7 por tarefa concluída corretamente: posição validada, dependências respeitadas e fluxo PICK/DELIVER consistente. |
| Replanejamento dinâmico | 6 | Plano atualizado válido, reconhecimento do evento e nenhuma tentativa de navegação para a estação bloqueada; no modo automático, o avaliador atualiza sua sequência e reconhece o evento. |
| Eficiência temporal | 3 | Decaimento linear: `3 * max(0, 1 - tempo_decorrido/tempo_limite)`. |
| **Total** | **30** | |

A distância ótima é calculada enumerando ordens topologicamente válidas para o conjunto de tarefas pendentes. O percurso começa na pose real do robô no instante da submissão/geração automática; se ela ainda não estiver disponível, usa `HOME`.

O avaliador registra operações logicamente. Ele não move caixas/paletes físicos nem simula braço manipulador: esta prova mede o planejamento de tarefas de alto nível, seleção/ordenação de objetivos e replanejamento. A navegação física é delegada à pilha da equipe. No modo `require_plan_submission:=false`, o avaliador também seleciona automaticamente a próxima estação e detecta a chegada, dispensando o comando `navigate` se o grupo preferir acompanhar apenas o marcador e enviar `complete` ao executar cada operação.

## 8. Diagnóstico

### Modo verbose do avaliador

Com `verbose:=true`, o nó `challenge04_evaluator` escreve diretamente no terminal (`output='screen'`) um resumo periódico do estado interno: aguardando início, executando ou finalizado; fase inicial/dinâmica; quantidade de tarefas concluídas; estação-alvo; confirmação de chegada; e tempo decorrido.

O bloco `[VERBOSE][ROBOT_STATE]` informa explicitamente se o avaliador está lendo a pose verdadeira do modelo em `/gazebo/model_states`:

- `OK: LENDO pose de 'student_robot'`: tópico atualizado e modelo encontrado; mostra `x`, `y`, quantidade de mensagens e idade da última amostra.
- `AINDA NAO RECEBEU /gazebo/model_states`: nenhuma mensagem chegou ao avaliador. Verifique o plugin `libgazebo_ros_state.so`, o nome do tópico e o namespace publicado.
- `RECEBENDO ModelStates, mas robot_name=... NAO foi encontrado`: o tópico funciona, mas o modelo configurado em `robot_name` não aparece na lista `msg.name`. Use o nome do modelo no Gazebo, não o namespace ROS.
- `/gazebo/model_states sem atualizacao`: as mensagens pararam ou estão chegando com atraso.

Exemplo de leitura normal:

```text
[VERBOSE][EVALUATOR] estado=EXECUTANDO fase=INICIAL tarefas=1/5 alvo=RACK_B chegada=nao tempo=18.0/600.0 s.
[VERBOSE][ROBOT_STATE] OK: LENDO pose de 'student_robot': x=-1.245 m, y=0.870 m | mensagens=542, idade=0.03 s.
```

O status da leitura é atualizado periodicamente mesmo antes de `/challenge04/start`, o que permite validar o fluxo de estado antes de iniciar a contagem da prova. O verbose não altera decisões, critérios nem pesos de pontuação.

```bash
ros2 topic echo /challenge04/events
ros2 topic echo /challenge04/score
ros2 topic echo /challenge04/dynamic_obstacles/state
ros2 topic echo /gazebo/model_states
ros2 service list | grep challenge04
```

Se `/gazebo/model_states` não existir, confirme que `libgazebo_ros_state.so` está instalado no `gazebo_ros_pkgs`. Para o marcador, confirme `/spawn_entity` e `/delete_entity` (carregados por `libgazebo_ros_factory.so`). O `marker_spawner` tenta novamente se o serviço ainda não estiver pronto. O círculo é uma entidade Gazebo separada do painel, formada por um disco translúcido e um contorno colorido espesso, sem colisão. Há três níveis de diagnóstico: `Objetivo visual` significa que o avaliador publicou a tarefa; `Spawn ACEITO` significa que `/spawn_entity` aceitou o SDF; somente `CIRCULO CONFIRMADO em /gazebo/model_states` comprova que a entidade existe no mundo Gazebo. Essa confirmação também imprime a pose real do modelo e o erro em relação à estação esperada. Se houver `Spawn ACEITO` sem confirmação, verifique o serviço `/spawn_entity`, o `gzserver` e `libgazebo_ros_state.so`. Se houver confirmação com erro de posição zero e ainda assim o círculo não estiver visível na janela, confira a câmera/GUI do Gazebo e se o `gzclient` está conectado ao mesmo `gzserver`. Também confirme que há um objetivo ativo (prova iniciada e plano válido quando a submissão é obrigatória). O nó do avaliador usa `robot_name` igual ao nome do modelo no Gazebo, não o namespace ROS.

## 9. Verificação desta entrega

Nesta revisão foram verificadas a sintaxe dos módulos Python/launch, leitura do YAML, XML do pacote e SDFs, JSONs de configuração e construção do modelo visual do objetivo (disco translúcido + 64 segmentos de contorno, sem colisões). A validação estática também verifica a separação entre o painel e o círculo e as coordenadas previstas para a confirmação por `/gazebo/model_states`. O evento logístico opcional segue controlado por `dynamic_event.enabled`; desativado, a missão inicial possui cinco tarefas e os componentes exclusivos da fase dinâmica não são aplicáveis. Não foi possível executar `colcon build` nem abrir uma simulação Gazebo 11 neste ambiente.

## 10. Debug visual: placas das estações e círculo da tarefa ativa

O parâmetro `visual_debug` (habilitado por padrão) ativa as placas das estações e a sinalização da tarefa ativa. Cada estação possui somente poste e placa de identificação; não há círculos estáticos no piso. Um único modelo circular aparece exclusivamente na estação da próxima tarefa ativa. Ele combina um disco translúcido e um contorno segmentado espesso, usando a cor da operação:

- **Azul:** `PICK` — coletar item.
- **Verde:** `DELIVER` — entregar item.
- **Amarelo:** `INSPECT` — realizar inspeção.

A placa/painel do objetivo também informa a ação, o item e a estação. Ao validar uma operação, o avaliador publica o próximo objetivo e o círculo anterior é removido antes da criação do novo. Se a prova ainda não começou, não houver plano válido, for necessário replanejar ou a missão terminar, o marcador de objetivo é removido; a placa vermelha da estação bloqueada continua indicando o bloqueio.

```bash
ros2 launch warehouse_task_challenge arena.launch.py \
    robot_name:=student_robot visual_debug:=true
```

Para desativar a sinalização visual:

```bash
visual_debug:=false
```

Os elementos do objetivo e as placas são modelos com `<visual>` e sem `<collision>`. O avaliador publica a descrição da tarefa em `/challenge04/visual_objective` (`std_msgs/msg/String`, QoS transient-local); o `marker_spawner` usa `/spawn_entity` para criar a visualização e `/delete_entity` para remover a visualização anterior.

## 11. Modo de analise do avaliador (sem envio do plano)

Para dispensar a submissao de planos pelos grupos e testar o fluxo do avaliador, use `require_plan_submission:=false`:

```bash
ros2 launch warehouse_task_challenge arena.launch.py \
    robot_name:=student_robot \
    visual_debug:=true \
    verbose:=true \
    require_plan_submission:=false
```

Nesse modo:

1. O avaliador calcula uma sequencia de referencia com menor distancia euclidiana entre as estacoes, respeitando as dependencias das tarefas.
2. O proximo destino e atribuido automaticamente; o marcador no piso indica a estacao e a cor da operacao esperada.
3. A equipe nao precisa enviar `submit_plan` nem `replan_ack`. Os comandos `navigate` sao opcionais, mas, quando enviados, devem corresponder ao destino automatico atual.
4. Se `dynamic_event.enabled: true`, quando o atraso configurado vencer, o avaliador recalcula automaticamente a sequencia com `PACK_A` bloqueada, redireciona as entregas pendentes para `PACK_B` e inclui `T6/T7`. Com `dynamic_event.enabled: false`, esse evento não ocorre e a prova se encerra após as cinco tarefas iniciais.
5. A equipe continua responsavel por levar o robo ate as estacoes e enviar `complete` depois de executar a operacao. Assim, continuam sendo avaliados a leitura da pose verdadeira, a chegada, as dependencias, o fluxo PICK/DELIVER e a conclusao das tarefas.

Com o evento habilitado, os criterios mantem o total de 30 pontos. Com o evento desabilitado, os componentes exclusivos da fase dinamica nao podem ser obtidos e o avaliador informa `maximum: 21` no topico `/challenge04/score`. Nesse modo, os criterios de planejamento e replanejamento usam a sequencia automatica de referencia do avaliador, e nao medem a qualidade de um planejador desenvolvido pela equipe. O modo padrao `require_plan_submission:=true` preserva a avaliacao de planejamento dos grupos.



### Geometria e altura do círculo ativo

A superfície superior do mesh `GroundB_01` fica aproximadamente em `z=0,0344 m` no frame `world`. O modelo visual separado do painel combina um disco translúcido de raio interno e um contorno de 64 segmentos, sem elementos `<collision>`. O centro do contorno é `z=0,055 m`, com espessura vertical de `0,022 m`; o disco fica ligeiramente mais baixo, próximo à superfície do piso. Isso reduz a distância visual entre o marcador e o chão sem colocá-lo abaixo da superfície. `circle_radius`, `circle_height`, `circle_segments`, `circle_strip_width` e `circle_strip_height` podem ser ajustados na seção `visual` de `config/challenge.yaml`. As placas de estação não criam discos no chão; portanto, existe no máximo um círculo de objetivo no ambiente.

## 12. Correção de concorrência dos marcadores (0.4.6)

O `marker_spawner` agora trata `SpawnEntity` e `DeleteEntity` como operações assíncronas. A resposta `Entity [nome] already exists` não é mais tratada como falha que dispara novas chamadas de spawn em loop: o nó registra a entidade como existente, associa-a ao objetivo atual e aguarda sua confirmação em `/gazebo/model_states`. Isso evita o ciclo de repetição que produzia mensagens como:

```text
Spawn do sign challenge04_objective_sign_<sessao>_0003 recusado pelo Gazebo: Entity [...] already exists.; nova tentativa sera feita
```

Ao trocar de objetivo, a exclusão anterior agora é acompanhada até o Gazebo confirmar a resposta do serviço e a ausência da entidade em `/gazebo/model_states`. O mesmo nome não pode ser reutilizado enquanto a exclusão estiver pendente. Respostas de spawn com erro transitório recebem intervalo de 1 s antes da nova tentativa; exclusões recebem intervalo de 0,75 s quando não são confirmadas. As requisições antigas permanecem rastreadas até seus futures terminarem, evitando perder o estado de operações em trânsito.

Para diagnosticar a atualização, observe:

```bash
ros2 topic echo /challenge04/visual_objective
ros2 topic echo /gazebo/model_states
ros2 service call /spawn_entity gazebo_msgs/srv/SpawnEntity \
  "{name: 'test_marker', xml: '<sdf version=\"1.6\"><model name=\"test_marker\"><static>true</static><link name=\"link\"><visual name=\"v\"><geometry><sphere><radius>0.1</radius></sphere></geometry></visual></link></model></sdf>'}"
```

Não execute o comando de teste manual acima enquanto a prova estiver em andamento, pois ele cria uma entidade adicional. Para conferir os nomes dos modelos atuais:

```bash
ros2 topic echo /gazebo/model_states --once
```

Se o terminal indicar `ENTIDADE EXISTENTE REUTILIZADA`, o Gazebo já tinha criado o modelo e o nó adotou essa entidade, em vez de tentar criá-la novamente. A confirmação final do círculo continua sendo `CIRCULO CONFIRMADO em /gazebo/model_states`, com a posição observada e o erro em relação à estação.

A revisão foi submetida a verificações estáticas de sintaxe Python, XML, YAML, JSON e construção do SDF. Não foi possível executar ROS 2 Humble, `colcon build` ou Gazebo 11 neste ambiente.


## 13. Diagnóstico de conclusão no ponto AUDIT e logs coloridos (0.4.7)

Na missão padrão, os IDs são fixos: `T1` é `PICK SKU-A` em `RACK_A`; `T5` é `INSPECT` em `AUDIT`. No modo automático, a sequência de referência normalmente inicia `T1 → T5`, pois a inspeção em `AUDIT` é o próximo objetivo após a coleta em `RACK_A`. Concluir `T1` novamente ao chegar em `AUDIT` não deve avançar a missão: `T1` já está concluída. Agora, quando uma tarefa concluída é reenviada, o avaliador informa no terminal e em `/challenge04/events` qual é o `expected_task_id` e a estação atual. Também foi adicionado o alias `CURRENT` para o comando `complete`, que resolve para o ID da tarefa ativa no objetivo atual.

Exemplo após o robô chegar em `AUDIT` e o avaliador publicar `ARRIVED`:

```bash
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"T5\"}'}"
# Alternativa no modo automático: task_id CURRENT
ros2 topic pub --once /challenge04/commands std_msgs/msg/String \
  "{data: '{\"action\":\"complete\",\"task_id\":\"CURRENT\"}'}"
```

A próxima estação só avança após o avaliador confirmar a conclusão da tarefa correspondente. A validação de pose verdadeira, tolerância de chegada, dependências e itens coletados permanece ativa.

A opção `challenge.color_logs` (ou `color_logs:=false` no launch) controla as cores ANSI. Prefixos: ciano `[AVALIADOR]`, magenta `[DEBUG VISUAL]` e amarelo `[OBSTACULOS]`. Mensagens do Gazebo, ROS 2, Nav2 e nós das equipes permanecem com o formato padrão dos respectivos componentes.


## Solução de problemas: erro de severidade do logger no ROS 2 Humble

A versão 0.4.8 corrige o erro `ValueError: Logger severity cannot be changed between calls`. O rclpy associa a severidade ao local de chamada do logger. Por isso, cada método (`log_info`, `log_warning`, `log_error` e `log_debug`) agora chama diretamente o método de severidade correspondente, em vez de selecionar `info`/`warning` dinamicamente em uma única linha. A mesma correção foi aplicada ao `marker_spawner` e ao `dynamic_obstacle_manager`.

Depois de atualizar, remova os artefatos antigos do pacote antes de compilar, para evitar executar código da versão anterior:

```bash
cd ~/robotica_ws
rm -rf build/warehouse_task_challenge install/warehouse_task_challenge log
colcon build --packages-select warehouse_task_challenge --symlink-install
source install/setup.bash
```

Para conferir qual versão foi instalada:

```bash
ros2 pkg prefix warehouse_task_challenge
grep -n "version=" src/warehouse_task_challenge/setup.py
```

