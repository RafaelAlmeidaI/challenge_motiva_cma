# challenge_motiva_cma
# Centro Inteligente de Monitoramento de Ativos Rodoviários —  FIAP, Enterprise Challenge Sprint 1 Motiva 2026
Curso: Ciência da Computação

Etapa: Sprint 1 — Pesquisa e Documentação

## Integrantes

Rafael de Almeida Irineu, RM 574613

1- Introdução

A Motiva é uma empresa de infraestrutura de mobilidade que atua na operação de rodovias, aeroportos, trens e metrôs. De acordo com a apresentação oficial do Challenge 2026.2, a empresa possui mais de cinco mil quilômetros de rodovias sob sua operação.
Para garantir a segurança dos usuários e a continuidade dos serviços, são utilizados diversos equipamentos tecnológicos que auxiliam no monitoramento do tráfego, na comunicação com os motoristas, na identificação de acidentes e no acompanhamento das condições climáticas.
Esses equipamentos geram informações constantemente, como alarmes, registros de funcionamento e históricos de manutenção. Entretanto, a distribuição desses dados em diferentes sistemas e planilhas dificulta a identificação de problemas e a definição das prioridades de atendimento.

## 2- Objetivo do projeto

O projeto tem como objetivo propor o desenvolvimento de um Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), capaz de centralizar informações, identificar anomalias, calcular indicadores de saúde dos equipamentos e recomendar ações de manutenção de acordo com o risco e o impacto operacional.
A proposta busca auxiliar os gestores na tomada de decisões, contribuindo para a redução de falhas inesperadas e para a continuidade dos serviços rodoviários.

## 3- Frente 1 — Contexto e problema

### 3.1- Equipamentos tecnológicos rodoviários

Os Sistemas Inteligentes de Transporte (ITS) são utilizados nas operações rodoviárias para melhorar a segurança, o monitoramento e a fluidez do tráfego.
Com base na apresentação oficial da Motiva e nos materiais da Agência Nacional de Transportes Terrestres (ANTT), foram identificados cinco equipamentos relevantes para o desenvolvimento do CMA:
- CFTV — Circuito Fechado de Televisão;
- PMV — Painel de Mensagens Variáveis;
- SAT — Sistema de Análise de Tráfego;
- SCA — Sistema de Monitoramento Ambiental;
- Callbox — Dispositivo de comunicação de emergência.
Esses equipamentos possuem funções diferentes, mas contribuem diretamente para o funcionamento das rodovias e para a segurança dos usuários.

### 3.2- Aprofundamento — Opção A: Análise de equipamentos rodoviários

A tabela abaixo apresenta as funções dos equipamentos, possíveis falhas, informações que podem ser monitoradas e consequências de sua indisponibilidade.

| Equipamento | Função | Possíveis falhas | Dados monitorados | Impacto operacional |
|---|---|---|---|---|
| CFTV | Monitoramento da rodovia por câmeras | Perda de imagem, superaquecimento e falha de conexão | Temperatura interna, disponibilidade, conexão e qualidade da imagem | Dificuldade na identificação de acidentes e ocorrências |
| PMV | Exibição de informações e alertas aos motoristas | Falhas elétricas, LEDs defeituosos e perda de comunicação | Tensão, temperatura, alarmes e funcionamento dos LEDs | Interrupção da comunicação de alertas aos motoristas |
| SAT | Coleta de informações sobre o tráfego | Falha de sensores, descalibração e erros de leitura | Velocidade, volume de veículos, disponibilidade e erros de medição | Informações incorretas sobre o fluxo de veículos |
| SCA | Monitoramento das condições climáticas | Sensores defeituosos e falhas de transmissão | Temperatura, umidade, precipitação e consistência das medições | Dificuldade na identificação de condições climáticas perigosas |
| Callbox | Comunicação de emergência com o centro de controle | Falha de áudio, alimentação elétrica ou comunicação | Tensão, conexão, alarmes e testes de áudio | Dificuldade na solicitação de atendimento emergencial |

As possíveis falhas e variáveis de monitoramento apresentadas são propostas técnicas para o desenvolvimento do sistema, não representando registros reais de ocorrências da Motiva.
A disponibilidade dessas informações dependerá dos sensores e sistemas existentes em cada equipamento.

### 3.3- Tipos de manutenção

Existem diferentes estratégias de manutenção que podem ser aplicadas aos equipamentos rodoviários.

#### Manutenção corretiva
É realizada para corrigir um defeito ou recuperar o funcionamento de um equipamento após uma falha.
Exemplo: substituir uma câmera que deixou de transmitir imagens ao centro de controle.

#### Manutenção preventiva
É realizada de forma planejada, considerando períodos de utilização, inspeções ou cronogramas estabelecidos.
Exemplo: realizar inspeções periódicas nas conexões elétricas de um painel de mensagens.

#### Manutenção preditiva
Utiliza dados e históricos de funcionamento para identificar sinais de degradação e antecipar possíveis falhas.
Exemplo: identificar um aumento progressivo na temperatura interna de uma câmera e recomendar uma inspeção antes que ela pare de funcionar.

### 3.4- Comparação entre as estratégias de manutenção

| Característica | Corretiva | Preventiva | Preditiva |
|---|---|---|---|
| Momento da intervenção | Após a identificação de um defeito | Conforme planejamento | Antes de uma possível falha |
| Base da decisão | Defeito identificado | Tempo ou utilização | Dados e tendências |
| Vantagem | Recuperação do funcionamento | Redução da ocorrência de falhas | Antecipação de problemas |
| Limitação | Indisponibilidade inesperada | Possibilidade de intervenções desnecessárias | Dependência da qualidade dos dados |

A manutenção preditiva é especialmente relevante para a proposta do CMA, pois permite acompanhar continuamente a condição dos equipamentos e identificar alterações em seu comportamento.

### 3.5- Análise do problema

A quantidade de alarmes de um equipamento não deve ser utilizada como único critério para determinar sua prioridade de manutenção.
Por exemplo, uma câmera pode apresentar diversos alarmes de comunicação sem perder completamente sua funcionalidade, enquanto um Callbox pode apresentar apenas uma falha e ficar impossibilitado de realizar chamadas de emergência.
Nesse cenário, considerar somente a quantidade de alarmes poderia resultar em uma decisão inadequada.
Por esse motivo, a proposta inicial do CMA considera três fatores principais:

- Condição do equipamento: representa seu estado atual de funcionamento.
- Risco de falha: representa os sinais que indicam a possibilidade de falhas futuras.
- Criticidade operacional: representa a importância do equipamento para a segurança dos usuários e a continuidade dos serviços.

A combinação desses fatores permitirá estabelecer prioridades de manutenção mais coerentes com as necessidades da operação.

### 3.6- Conclusão da Frente 1

A análise dos equipamentos demonstra a importância de acompanhar não apenas as falhas existentes, mas também os sinais de degradação que podem comprometer seu funcionamento.
A centralização dos dados em uma única plataforma poderá facilitar a identificação de problemas, melhorar o planejamento das intervenções e apoiar a tomada de decisões.
A partir dessa análise, será desenvolvido um modelo de indicadores que permita representar numericamente a condição dos equipamentos e auxiliar na classificação das prioridades de manutenção.

## Referências

- MOTIVA; FIAP. Inovação Aberta FIAP — Challenge 2026.2: Ciência da Computação. Apresentação oficial, 2026. Slides 2 a 4, 7 e 12 a 16.
- ANTT. Resolução nº 6.000, de 1º de dezembro de 2022. Disponível em: https://anttlegis.antt.gov.br/action/TematicaAction.php?acao=abrirVinculos&cod_menu=7220&cod_modulo=392&cotematica=20166333
- IBM. O que é manutenção preditiva? Disponível em: https://www.ibm.com/br-pt/think/topics/predictive-maintenance
- IBM. Manutenção preventiva versus manutenção preditiva. Disponível em: https://www.ibm.com/br-pt/think/topics/predictive-vs-preventive-maintenance
