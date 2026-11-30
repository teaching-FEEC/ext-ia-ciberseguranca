# LEXIS — Inteligência Artificial na Profissão Docente: possibilidades, limites e cuidados no Ensino Fundamental I

> **LEXIS — Laboratório de Extensão em Inteligência Artificial e Sociedade**

---

## Equipe

| Nome | RA | Curso |
| --- | --- | --- |
| Yann Sigrist Moreira | 187545 | Engenharia Mecânica |
| Gabriel Del Vecchio Nunes do Amaral | 278067 | Engenharia Mecânica |
| Johatan dos Reis Lima | 250502 | Engenharia de Computação |
| Elisa Silva de Lima | 206474 | Engenharia Elétrica |
| Ackson Fernando Cardoso de Almeida Pires | 193316 | Estatística |

---

## Proposta

O projeto consiste na realização de uma oficina formativa teórico-prática, com duração de 40 minutos, destinada a professores do 1º ao 5º ano do Ensino Fundamental da rede pública. A atividade apresenta, de maneira introdutória, acessível e aplicada, possibilidades de utilização da inteligência artificial generativa na profissão docente — com foco no planejamento de aulas, elaboração e adaptação de atividades e organização do trabalho pedagógico.

Por meio de uma dinâmica comparativa ("antes e depois") utilizando a estrutura de engenharia de prompt **COSTAR-A** (*Contexto, Objetivo, Estilo, Tom, Audiência e Resposta*), os docentes experimentam na prática como a contextualização melhora a resposta da ferramenta. Paralelamente, a oficina trabalha limitações críticas e cuidados legais: ocorrência de alucinações e erros conceituais, necessidade de revisão pedagógica humana, diretrizes do Ministério da Educação (MEC) e proteção de dados pessoais de alunos conforme a Lei Geral de Proteção de Dados (LGPD).

---

## Problema e Contexto

A rápida popularização das ferramentas de inteligência artificial generativa permite produzir textos, planos de aula e avaliações em segundos. Contudo, a facilidade de acesso não garante que os professores compreendam o funcionamento probabilístico dessas ferramentas, suas limitações ou os riscos legais de seu uso no ambiente escolar.

No Ensino Fundamental I, esse cenário exige atenção redobrada: as atividades demandam adequação rigorosa à faixa etária, ao nível de alfabetização e à realidade material da escola. Além disso, observou-se na prática escolar uma disparidade significativa entre os docentes: enquanto professores mais jovens ou familiarizados com tecnologia já utilizam a IA no cotidiano — porém muitas vezes de forma apressada, com *prompts* vagos ou inserindo nomes e relatórios reais de alunos —, docentes mais velhos ou com menor letramento digital ainda desconhecem o funcionamento básico da ferramenta e sentem insegurança para utilizá-la.

Nesse contexto, o problema central do projeto é: **Como capacitar professores com diferentes níveis de familiaridade digital para que utilizem a inteligência artificial como ferramenta auxiliar de planejamento, preservando o julgamento pedagógico humano e a privacidade dos estudantes?**

---

## Público-Alvo e Escolas Parceiras

Professores do 1º ao 5º ano do Ensino Fundamental da rede pública estadual, atendidos presencialmente durante horários coletivos de formação docente (ATPC). A atividade foi estruturada para **não exigir conhecimentos prévios** em computação ou IA.

### Escolas Parceiras (Contatos Institucionais para Continuidade)
- **Aplicação 1:** Escola Estadual Celestino de Campos — Rede Pública Estadual (Contato institucional: telefone público da secretaria da escola: (19) 3227-3088 / (19) 99253-7824 e e-mail institucional: E018600A@EDUCACAO.SP.GOV.BR)
- **Aplicação 2:** E.E. Professora Maria Colevati Rodrigues — Rede Pública Estadual (Contato institucional: telefone público da secretaria da escola: (19) 3289-4373 / (19) 99539-8155 e e-mail institucional: E907364A@EDUCACAO.SP.GOV.BR)

---

## Objetivos

### Objetivo Geral
Capacitar professores do Ensino Fundamental I para o uso crítico, prático, seguro e pedagogicamente responsável da inteligência artificial generativa no planejamento escolar.

### Objetivos Específicos
- Apresentar o conceito de IA generativa de forma acessível a docentes com diferentes níveis de familiaridade tecnológica.
- Ensinar a estrutura **COSTAR-A** (*Contexto, Objetivo, Estilo, Tom, Audiência e Resposta*) para formulação eficaz de solicitações (*prompts*).
- Demonstrar, por meio de comparação prática, a diferença entre um *prompt* genérico e um *prompt* contextualizado.
- Alertar sobre alucinações, erros científicos/conceituais, vieses e a necessidade indispensável de revisão humana.
- Orientar sobre privacidade, LGPD (anonimização de dados de alunos), desativação do compartilhamento de dados para treinamento nos ajustes da IA e diretrizes do MEC.

---

## Experiência e Roteiro para Reaplicação (Versão Final)

A versão final consolidada da oficina foi estruturada para ser aplicada em **40 minutos**, dividindo os docentes em pequenos grupos (4 a 6 professores por mesa) acompanhados por 1 a 2 facilitadores da equipe com notebooks conectados ao Google Gemini.

### Preparação e Alternativas Técnicas
- **Equipamentos necessários:** Projetor/telão para slides; 1 notebook por grupo (levados pelos facilitadores) com acesso ao Google Gemini e internet móvel roteada pela equipe (para não depender do Wi-Fi escolar).
- **Materiais impressos:** Fichas da *Atividade 1*, *Atividade 2 (COSTAR-A)*, *Ficha do Facilitador* (disponíveis em [LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630074/LEXIS_materiais_oficina_17-11-2026.pdf)) e cartilhas educativas impressas do CERT.br.
- **Alternativa sem Internet:** Slides em PDF offline e realização das fichas de construção de *prompts* de forma manuscrita em grupo, analisando exemplos pré-impressos de respostas da IA.

### Roteiro Detalhado da Oficina (40 Minutos)

| Horário / Tempo | Etapa | Condução e Instruções para o Facilitador |
| :--- | :---: | :--- |
| **3 min** | **1. Acolhida e Regras de Segurança** | Apresentação da equipe LEXIS, objetivo da oficina e regra essencial de segurança: usar apenas dados fictícios/anonimizados durante toda a prática. |
| **8 min** | **2. Atividade 1 — Desafio Inicial (Prompt Livre)** | **Dinâmica:** Propor aos grupos o desafio de criar um planejamento de aula de Ciências sobre o *ciclo da água* (5º ano, 50 min, com participação ativa e avaliação) usando o Gemini livremente, sem instruções prévias. **Papel do facilitador:** Não interferir na escrita do *prompt*; apenas observar e preencher a *Ficha do Facilitador* (10 indicadores). |
| **4 min** | **3. Debriefing Inicial** | Discussão rápida com a sala: *O que foi difícil? O que faltou especificar para a IA entender a realidade da turma?* |
| **6 min** | **4. Exposição: Estrutura COSTAR-A** | Explicação objetiva dos 6 elementos do modelo **COSTAR-A** (*Contexto, Objetivo, Estilo, Tom, Audiência, Resposta*) aplicados ao planejamento escolar. |
| **10 min** | **5. Atividade 2 — Aprimorando com COSTAR-A** | **Dinâmica:** Os grupos preenchem a tabela COSTAR-A na ficha impressa e refazem o mesmo planejamento de Ciências no Gemini. **Papel do facilitador:** Atuar como mediador, fazendo perguntas que ajudem o grupo a explicitar contexto escolar, recursos reais e diversidade de ritmos de aprendizagem, sem escrever o *prompt* por eles. |
| **5 min** | **6. Comparação Crítica ("Antes e Depois")** | Os grupos comparam a 1ª e a 2ª resposta do Gemini, identificando o que melhorou (clareza, adequação ao 5º ano, sequência temporal) e o que ainda exige revisão humana (erros conceituais ou atividades inviáveis). |
| **4 min** | **7. LGPD, Diretrizes MEC e Encerramento** | Orientações práticas sobre anonimização de dados de alunos (LGPD), diretrizes do MEC, entrega das cartilhas impressas do CERT.br e aplicação do formulário/coleta de feedback. *(Nota: Caso o tempo aperte, priorizar a conclusão da Etapa 2, a comparação e as orientações de LGPD).* |

---

## Materiais para Reutilização

Todos os instrumentos desenvolvidos para a execução e replicação da oficina estão organizados abaixo:

| Material | Finalidade e modo de uso | Arquivo ou link | Preparação / dependências |
| --- | --- | --- | --- |
| **Caderno de Materiais da Oficina (Fichas + Guia)** | Contém as 4 peças operacionais da oficina: **Atividade 1** (Desafio Inicial), **Atividade 2** (Tabela COSTAR-A), **Ficha do Facilitador** (rubrica de observação de 10 itens) e **Guia Rápido de Condução** (roteiro minuto a minuto). | [LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630095/LEXIS_materiais_oficina_17-11-2026.pdf)
 *(nesta pasta)* | Imprimir 1 cópia das Atividades 1 e 2 por grupo de professores e 1 Ficha do Facilitador por membro da equipe. |
| **Slides da Apresentação Final** | Apoio visual com conceitos de IA, esquema visual do COSTAR-A, exemplos de anonimização e dicas de configuração de privacidade. |[LEXIS – Oficina com professores IA e planejamento de aula (COSTAR-A).pdf](https://github.com/user-attachments/files/35629957/LEXIS.Oficina.com.professores.IA.e.planejamento.de.aula.COSTAR-A.pdf) | Projetor/telão e computador. Salvar versão em PDF para uso offline. |
| **Cartilhas Educativas CERT.br** | Material de apoio impresso distribuído aos docentes no encerramento para consulta e uso pedagógico em sala de aula. | [Cartilhas CERT.br](https://cartilhas.cert.br/) *(Fascículos: Inteligência Artificial; Vazamento de Dados; Golpes)* | Imprimir cópias físicas previamente ou disponibilizar o link aos professores. |
| **Formulários de Diagnóstico e Avaliação** | Questionários pré e pós-oficina para mapear familiaridade inicial, percepção de riscos e intenção de uso. | [Formulário Inicial](https://docs.google.com/forms/d/e/1FAIpQLSfVxa5vaCESgtoOpHu1qVy7ppFUPwYMAPYR74qyj-NAXzg3Sw/viewform) / [Formulário Final](https://docs.google.com/forms/d/e/1FAIpQLSdOLP4RHm1jl69yq5PMJLT6RHlmJQW_xLo-HCWvjSAGRpXa1w/viewform) | Duplicar os formulários antes da aplicação; recomenda-se reservar 5 minutos dedicados ao final para garantir o preenchimento. |
| **Documentação Base do Projeto** | Relatório técnico complementar da atividade extensionista. | [LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630104/LEXIS_materiais_oficina_17-11-2026.pdf)
 *(nesta pasta)* | Leitura de referência para futuras equipes. |

### Entrega e Detalhamento dos Materiais Impressos (CERT.br e Caderno LEXIS)

Para garantir autonomia aos docentes durante a dinâmica e continuidade do aprendizado após o término da oficina, a equipe preparou e entregou presencialmente dois conjuntos de materiais físicos:

#### 1. Cartilhas Educativas do CERT.br / NIC.br
Foram entregues cópias físicas dos fascículos oficiais sobre segurança digital para apoiar os professores tanto no uso pessoal quanto na orientação cidadã dos estudantes em sala de aula:
- ***Inteligência Artificial:*** Explica o funcionamento básico, vieses e cuidados no uso cotidiano de ferramentas generativas.
- ***Vazamento de Dados (em parceria com a ANPD):*** Orienta sobre proteção de dados pessoais, riscos de exposição e boas práticas alinhadas à LGPD.
- ***Golpes: Caiu? Veja o que Fazer:*** Guia rápido de prevenção e reação a fraudes digitais no ambiente escolar e pessoal.

<img width="3893" height="4503" alt="IMG_5676" src="https://github.com/user-attachments/assets/e2a28a35-4965-4263-bb6e-63923e32d65f" />


#### 2. Caderno de Atividades e Roteiro Autoavaliativo (Material Próprio LEXIS)
Além das cartilhas institucionais, cada grupo recebeu o caderno impresso elaborado pela equipe ([LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630127/LEXIS_materiais_oficina_17-11-2026.pdf)
), projetado para servir simultaneamente como **guia/roteiro passo a passo** da oficina e como **instrumento de reflexão e autoavaliação** da prática docente:

- **Atividade 1 — Desafio Inicial (Guia da Etapa 1):** Apresenta a missão (*planejamento de aula de Ciências sobre o ciclo da água para o 5º ano*), os requisitos obrigatórios (50 minutos, participação ativa e avaliação) e um roteiro de 5 passos para construção livre do *prompt*, encerrando com **perguntas norteadoras para discussão** (*"O que foi mais difícil ao solicitar o planejamento?"*, *"A resposta do Gemini atendeu às necessidades da turma?"*, *"O que vocês precisaram ajustar ou complementar?"*).

<img width="3193" height="4775" alt="IMG_5675" src="https://github.com/user-attachments/assets/f34fc29b-79e4-4097-90f7-4c48ba7cd8c4" />


- **Atividade 2 — Aprimorando o Prompt com COSTAR-A:** Introduz os 6 elementos estruturantes (*Contexto, Objetivo, Estilo, Tom, Audiência e Resposta*), dicas complementares de restrições e o passo a passo para reconstruir o plano de aula de forma contextualizada.

<img width="2841" height="3901" alt="IMG_5677" src="https://github.com/user-attachments/assets/e339e759-0aa7-45f4-91aa-de4b5a36845a" />


- **Checklist de Qualidade e Perguntas Autoavaliativas:** Ao final da atividade prática, o material oferece um **checklist reflexivo com 8 critérios** para que os próprios professores auditem criticamente a resposta gerada pela IA (verificando adequação ao 5º ano, disponibilidade real de materiais na escola, diversidade de ritmos de aprendizagem, correção científica e revisão humana), seguido de **perguntas autoavaliativas comparativas** (*"O segundo planejamento ficou mais adequado? O que melhorou? O que ainda precisaria ser corrigido ou adaptado pelo professor?"*).

<img width="2852" height="4092" alt="IMG_5678" src="https://github.com/user-attachments/assets/55f98542-fd8a-4f76-bbf8-f6d0134d12dd" />


- **Ficha de Avaliação e Observação (Para a Equipe Facilitadora):** Instrumento padronizado com 10 indicadores comparativos (Etapa 1 vs. Etapa 2) e campos de anotações qualitativas para registrar a evolução dos grupos sem transformar a dinâmica em prova.

<img width="2921" height="4084" alt="IMG_5679" src="https://github.com/user-attachments/assets/1b8be232-fd5c-4ac5-81a4-080c5a2794b0" />


---

## Matriz de Riscos e Contingências

| Risco Detectado | Impacto | Estratégia de Mitigação Aplicada |
| :--- | --- | --- |
| **Instabilidade de Internet na escola** | Alto | Uso de internet móvel (roteamento via smartphone) pelos integrantes da equipe nos notebooks dos grupos e slides salvos localmente em PDF. |
| **Estouro do tempo (40 min)** | Alto | Guia rápido com cronometragem rígida por etapa e regra de contingência para encurtar a plenária final caso a dinâmica prática se estenda. |
| **Heterogeneidade digital entre docentes** | Médio | Formação de grupos mistos com mediação próxima de 1 a 2 integrantes da equipe por grupo para apoiar quem nunca usou a ferramenta. |
| **Exposição inadvertida de dados** | Alto | Aviso expresso nas fichas impressas e uso exclusivo de cenários fictícios (aula sobre ciclo da água) durante a prática. |

---

## Primeira Aplicação — Registro Resumido (Referência E4)

- **Data:** 20/10/2026
- **Local:** Escola Estadual Celestino de Campos (horário de ATPC)
- **Público e Participação:** 32 professores do Ensino Fundamental I, divididos em 2 sessões sequenciais de 30 minutos (aproximadamente 16 professores por turma), conduzidas pelos 5 integrantes da equipe.
- **Síntese do ocorrido:** Formato expositivo com 21 slides e formulários aplicados no início e no fim (29 respostas válidas). A primeira turma engajou bastante, revelando o hábito de usar IA para redigir relatórios de alunos inserindo nomes reais — o que destacou a importância das orientações sobre LGPD. A segunda turma mostrou-se mais apática e pouco participativa, evidenciando que o formato puramente expositivo limitava a troca horizontal de experiências.

---

## Segunda Aplicação — Registro e Resultados

- **Data:** 17/11/2026
- **Local/contexto:** E.E. Professora Maria Colevati Rodrigues / Oficina teórico-prática presencial (horário de formação docente)
- **Público atendido:** Professores do 1º ao 5º ano do Ensino Fundamental I da rede pública estadual
- **Número de participantes e proporção da equipe:** **12 professores presentes**, organizados em **3 grupos de 4 docentes**, acompanhados pelos **5 integrantes do grupo** (1 a 2 facilitadores mediando cada mesa).
- **Duração efetiva:** 40 minutos (das 12h20 às 13h00).

### O que Aconteceu, Perfil do Público e Feedback Coletado

A segunda aplicação colocou em prática o formato redesenhado com base nas fichas impressas ([LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630149/LEXIS_materiais_oficina_17-11-2026.pdf)
) e notebooks da equipe com Google Gemini.

**1. Diferença Geracional e de Letramento Digital:**
Durante a condução nos 3 grupos, ficou nítida a diferença de idade e familiaridade tecnológica entre as professoras:
- **Docentes mais velhas / sem contato prévio:** Algumas professoras nunca haviam utilizado inteligência artificial e apresentaram dificuldade inicial até para compreender o que a ferramenta fazia e como interagir com o chat, exigindo acolhimento e explicação passo a passo pelos facilitadores.
- **Docentes mais jovens / familiarizadas:** Outras professoras já utilizavam ferramentas de IA no cotidiano e executaram a tarefa rapidamente, porém **sem a devida atenção crítica e de segurança** — montando *prompts* muito curtos/genéricos na Etapa 1 e demonstrando o hábito recorrente de inserir dados reais ou identificáveis de alunos e turmas em suas rotinas, sem revisar criticamente as saídas.

**2. Evolução entre a Atividade 1 (Prompt Livre) e a Atividade 2 (COSTAR-A):**
Por meio das **Fichas do Facilitador**, observou-se que na Etapa 1 os grupos tenderam a digitar pedidos diretos e pouco contextualizados (omitindo limitações materiais da escola pública e diferentes ritmos de aprendizagem da turma) e aceitaram a primeira resposta sem questionamento profundo. Na Etapa 2, com o preenchimento estruturado da tabela **COSTAR-A**, todos os 3 grupos conseguiram enriquecer significativamente a solicitação, gerando planos de aula de 50 minutos mais detalhados, lúdicos e realistas para o 5º ano.

**3. Síntese do Feedback Verbal (Limitação do Formulário Escrito):**
Devido ao tempo estrito de 40 minutos (12h20 às 13h00) e ao intenso engajamento dos grupos durante a comparação dos planos de aula, **não houve tempo hábil para aplicar o formulário digital/escrito ao final**, configurando uma limitação na coleta de dados quantitativos desta segunda aplicação. Contudo, realizou-se uma roda de **feedback verbal** nos minutos finais, na qual os relatos convergiram em três pontos principais:
- **Desmistificação da ferramenta:** As professoras que nunca haviam usado IA relataram alívio e entusiasmo ao perceberem que a ferramenta responde em português claro e pode ajudar a estruturar ideias do zero.
- **Percepção imediata da melhoria com COSTAR-A:** As docentes que já usavam IA destacaram que não conheciam a técnica de estruturar contexto, público e formato, afirmando que a diferença entre o primeiro e o segundo plano gerado foi "visível na hora".
- **Alerta sobre privacidade (LGPD):** O lembrete sobre não inserir nomes ou dificuldades reais de alunos gerou forte identificação entre as participantes, que reconheceram a necessidade de anonimizar informações antes de usar qualquer IA.

---

## Caracterização dos Participantes e Análise de Escalabilidade

| Informação | Primeira aplicação | Segunda aplicação |
| --- | ---: | ---: |
| Inscritos (se houve inscrição) | Não aplicável (horário de ATPC) | Não aplicável (horário de formação) |
| Participantes presentes | 32 (2 turmas de ~16) | 12 (3 grupos de 4 docentes) |
| Integrantes da equipe atuando | 5 | 5 |
| Respostas válidas ao formulário escrito | 29 | 0 *(coletado apenas feedback verbal por limite de tempo)* |
| Perfil e diversidade do público | Professores do EF I (rede pública) | Professores do EF I (rede pública), com marcada diversidade etária e de letramento digital |

### Análise de Proporção e Escalabilidade (Professores × Membros do Grupo)
- **Compatibilidade na Aplicação 2 (12 professores para 5 integrantes):** A proporção de aproximadamente **1 a 2 facilitadores para cada grupo de 4 professores** mostrou-se **ideal** para o formato mão na massa. Como havia professoras sem nenhuma experiência prévia com IA e outras com dúvidas específicas de formulação, essa proximidade permitiu atendimento personalizado sem deixar nenhum grupo ocioso.
- **Escalabilidade para turmas maiores:** Caso a oficina seja aplicada para turmas maiores (ex.: 25 a 30 professores simultaneamente, como na Aplicação 1), uma equipe de 5 integrantes precisará formar grupos maiores (5 a 6 docentes por integrante, conforme previsto no *Guia Rápido*), o que reduz a mediação individual. Para manter a qualidade com grupos maiores, recomenda-se que os docentes mais familiarizados com tecnologia atuem como "pilotos" do computador em cada mesa, apoiando os colegas com menos experiência sob supervisão do facilitador.

---

## Evidências e Resultados Consolidados

| Objetivo / aspecto avaliado | Instrumento ou evidência | Resultado observado | Limitação da evidência |
| --- | --- | --- | --- |
| **Diagnóstico de preparo e diversidade de perfil** | Formulário inicial (App 1: n=29) e observação nos grupos (App 2: n=12) | Na App 1, 48,2% declararam preparo intermediário (níveis 5 e 7). Na App 2, constatou-se forte polarização etária entre docentes sem contato prévio com IA e docentes familiarizadas que a usam sem técnica. | Na App 2, a caracterização baseou-se na observação qualitativa dos facilitadores, sem questionário prévio. |
| **Aplicação da estrutura COSTAR-A** | Fichas de Atividade 1 e 2 e Ficha do Facilitador (App 2: 3 grupos) | Os 3 grupos evoluíram de *prompts* genéricos (Etapa 1) para solicitações contextualizadas com objetivos, público e formato definidos (Etapa 2), melhorando a adequação dos planos de aula. | Avaliação qualitativa feita pelos mediadores durante a dinâmica; ausência de rubrica numérica pós-oficina. |
| **Conscientização sobre LGPD e revisão crítica** | Formulário final (App 1: n=29) e debate/feedback verbal (App 2: n=12) | Na App 1, 58,6% apontaram privacidade de dados e 51,7% dependência tecnológica como principais preocupações. Na App 2, o debate verbal confirmou que docentes inseriam dados reais por desconhecimento dos riscos. | Mede conscientização imediata ao fim da oficina, sem acompanhamento posterior em sala de aula. |
| **Receptividade e intenção de uso** | Formulário final (App 1: n=29) e feedback verbal (App 2: n=12) | Na App 1, 82,8% indicaram intenção de uso semanal (48,3%) ou diário (34,5%). Na App 2, o feedback verbal foi amplamente positivo, especialmente pela utilidade prática imediata. | Ausência de dados quantitativos escritos na App 2 devido ao encerramento no limite do horário (13h00). |

### Observação Estruturada dos Facilitadores (Comparação Etapa 1 vs. Etapa 2 — Aplicação 2)

Durante a dinâmica nos 3 grupos (12 professores acompanhados pelos 5 facilitadores), a equipe observou a evolução dos *prompts* e da postura crítica dos docentes entre a tentativa livre (Etapa 1) e a tentativa guiada pelo modelo COSTAR-A (Etapa 2):

| Aspecto observado (Ficha do Facilitador) | Etapa 1 (Prompt Livre) | Etapa 2 (Com COSTAR-A) | Síntese do que foi observado nos 3 grupos |
| --- | :---: | :---: | --- |
| **Contexto da turma/escola foi informado?** | Não / Parcial | Sim | Na Etapa 1, os grupos pediram apenas um plano genérico; na Etapa 2, incluíram a realidade da escola pública. |
| **Ano escolar, idade ou público foram especificados?** | Parcial | Sim | Passaram a detalhar o perfil e a faixa etária do 5º ano do Ensino Fundamental I. |
| **Objetivo de aprendizagem ficou claro?** | Parcial | Sim | Explicitaram o que os alunos deveriam compreender sobre o ciclo da água ao final da aula. |
| **Duração e sequência/tempo das etapas foram definidos?** | Não / Parcial | Sim | Estruturaram a divisão dos 50 minutos entre introdução, atividade prática e fechamento. |
| **Recursos e limitações reais da escola foram considerados?** | Não | Sim | Adaptaram as sugestões para materiais acessíveis na escola pública, evitando recursos inviáveis. |
| **Diferentes ritmos/necessidades de aprendizagem foram considerados?** | Não | Parcial / Sim | Com a mediação dos facilitadores, passaram a pedir adaptações para alunos com diferentes ritmos. |
| **Participação ativa dos alunos foi prevista?** | Parcial | Sim | Incluíram dinâmicas práticas e experimentais em vez de apenas aula expositiva. |
| **Houve estratégia de avaliação da aprendizagem?** | Não / Parcial | Sim | Solicitaram formas concretas de verificar se a turma compreendeu o conteúdo. |
| **O grupo revisou/verificou a resposta da IA?** | Não | Sim | Na Etapa 2, leram o plano criticamente para checar se as atividades eram viáveis na prática. |
| **O grupo aceitou a primeira resposta sem questionar?** | Sim | Não / Em parte | Na Etapa 1 aceitaram a primeira saída; na Etapa 2 discutiram ajustes e refinaram o resultado. |

#### Síntese das Anotações Qualitativas dos Facilitadores
- **Dificuldade ou dúvida mais frequente:** Docentes sem contato prévio tiveram dificuldade inicial para entender como formular perguntas à IA; docentes já familiarizadas tendiam a escrever *prompts* curtos demais ou inserir detalhes reais de suas turmas sem anonimização.
- **Estratégia interessante utilizada pelos grupos:** Troca de experiências entre professoras mais jovens (que operavam a interface com facilidade) e professoras mais experientes (que traziam o olhar pedagógico sobre o que funciona em sala de aula).
- **Mudança mais perceptível entre os dois planejamentos:** O salto de um roteiro genérico e superficial (Etapa 1) para um plano de aula de 50 minutos estruturado, contextualizado e aplicável à realidade do 5º ano (Etapa 2).
- **Ponto que ainda exige revisão humana:** Verificação rigorosa dos conceitos científicos sugeridos pela IA e adequação final da linguagem às especificidades de cada turma.

*(Nota: Os gráficos detalhados da primeira aplicação encontram-se arquivados no histórico da E4, e os instrumentos completos da segunda aplicação estão reunidos em `LEXIS_materiais_oficina_17-11-2026.pdf`.)*

---

## Análise Comparativa das Duas Aplicações

| Aspecto | Primeira aplicação (20/10) | Mudança realizada | Segunda aplicação (17/11) | Aprendizado |
| --- | --- | --- | --- | --- |
| **Metodologia e Engajamento** | Palestra expositiva de 30 min com 21 slides. Turma 1 participou bem, mas Turma 2 ficou apática. | Substituição do formato expositivo por oficina prática em grupos de 4 docentes com notebooks e desafio real de planejamento (Atividades 1 e 2). | Engajamento uniforme e ativo nos 3 grupos, inclusive entre professoras mais velhas que nunca haviam usado IA. | A aprendizagem ativa ("mão na massa") sobre um problema real do professor supera a exposição teórica e vence a apatia. |
| **Ensino de Engenharia de Prompt** | Apresentação teórica dos conceitos de bom *prompt*. | Introdução da ficha impressa **COSTAR-A** e exercício comparativo ("antes e depois") no Google Gemini. | Os grupos visualizaram na prática o salto de qualidade entre o plano gerado na Etapa 1 e na Etapa 2. | Comparar o resultado antes e depois da estruturação consolida o aprendizado técnico e evidencia a necessidade de contextualização. |
| **Organização da Equipe** | Trocas de fala durante slides geraram pequenas repetições de conteúdo. | Criação do *Guia Rápido de Condução* minuto a minuto e divisão da equipe como mediadores fixos por mesa (5 alunos para 3 grupos). | Condução fluida, sem repetições e com suporte próximo às dificuldades individuais de cada docente. | Definir papéis claros de mediação e um roteiro cronometrado melhora a entrega da equipe. |
| **Coleta de Avaliação** | 29 respostas escritas coletadas de 32 presentes. | Mantida a previsão de formulário nos 4 minutos finais do roteiro. | 0 respostas escritas (coletado apenas feedback verbal) devido ao tempo gasto na comparação final. | Em oficinas práticas de 40 min, a discussão tende a se estender; é necessário reservar 5 minutos intocáveis para o formulário. |

---

## Factibilidade, Acertos, Dificuldades e Continuidade

### É factível realizar esta atividade no próximo semestre?
**Sim, é altamente factível e recomendada.** A oficina possui baixo custo operacional (exige apenas impressão de fichas simples e uso de notebooks da própria equipe com internet móvel), demanda apenas 40 minutos — encaixando-se perfeitamente nas reuniões pedagógicas semanais (ATPC) das escolas públicas — e responde a uma demanda urgente e real dos docentes do Ensino Fundamental I.

### Principais Acertos e Dificuldades
- **Principais Acertos:**
  1. **Dinâmica comparativa ("Antes e Depois" com COSTAR-A):** Fazer o professor testar primeiro sem técnica e depois com estrutura comprovou o valor da engenharia de prompt sem precisar de jargões complexos.
  2. **Mediação próxima em pequenos grupos:** Essencial para acolher docentes mais velhos com insegurança digital e, simultaneamente, frear o uso apressado e sem revisão dos mais jovens.
  3. **Foco em casos reais da rotina escolar (LGPD):** Abordar a anonimização de relatórios de alunos conectou a legislação diretamente à prática diária da escola.
- **Principais Dificuldades:**
  1. **Gestão do tempo final (40 min):** O envolvimento dos grupos na comparação dos planejamentos consumiu os minutos finais destinados ao formulário escrito de avaliação.
  2. **Assimetria de conhecimento prévio:** Equilibrar o ritmo da explicação entre quem nunca abriu uma IA e quem já a usa diariamente exige flexibilidade constante dos mediadores.

### Plano de Evolução para Futuras Equipes

| Evidência ou dificuldade identificada | Melhoria futura sugerida | Prioridade / condição necessária | Como verificar se funcionou |
| --- | --- | --- | --- |
| **Falta de tempo para o formulário final na Aplicação 2** | Aplicar um **formulário único ultracurto (3 a 4 perguntas)** via QR Code ou folha impressa de meia página nos últimos 5 minutos rigorosos da oficina. | Alta / Depende apenas de disciplina no cronograma pelo cronometrista da equipe. | Taxa de resposta escrita superior a 80% dos participantes presentes. |
| **Disparidade geracional e de letramento digital** | Formar propositalmente **duplas ou trios mistos** (um docente familiarizado com computador junto a um iniciante) e incluir 1 slide visual rápido mostrando "onde clicar" na interface da IA antes da Etapa 1. | Alta / Realizável na organização inicial da sala (primeiros 3 minutos). | Redução de travamentos iniciais na Etapa 1 registrada na *Ficha do Facilitador*. |
| **Tempo curto (40 min) para aprofundar revisão crítica e inclusão** | Propor à coordenação da escola **dois encontros de 40 minutos** em semanas seguidas (Encontro 1: Planejamento e COSTAR-A; Encontro 2: Adaptação de atividades inclusivas e LGPD na prática). | Média / Depende de disponibilidade no calendário de ATPC da escola parceira. | Realização do segundo encontro e análise dos materiais adaptados produzidos pelos docentes. |
| **Ausência de verificação de impacto a longo prazo** | Enviar um questionário rápido de *follow-up* (via e-mail da coordenação escolar) 30 dias após a oficina. | Baixa / Exige contato ativo com a coordenação pedagógica. | Percentual de docentes que relatam manter a anonimização de dados e o uso do COSTAR-A após 1 mês. |

---

## Referências

- **CERT.br / NIC.br.** *Cartilhas de Segurança para a Internet* (Fascículos: Inteligência Artificial; Vazamento de Dados — em parceria com a ANPD; Golpes: Caiu? Veja o que Fazer). Disponível em: <https://cartilhas.cert.br/>.
- **BRASIL.** *Lei nº 13.709, de 14 de agosto de 2018 (Lei Geral de Proteção de Dados Pessoais — LGPD)*. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm>.
- **BRASIL. Ministério da Educação (MEC).** Diretrizes e orientações sobre o uso ético e pedagógico da Inteligência Artificial na Educação Básica.
- **Referência de Engenharia de Prompt (COSTAR):** Artigo científico disponível em arXiv: <https://arxiv.org/abs/2510.12637>.
- **Materiais Produzidos pela Equipe:**
  - [LEXIS_materiais_oficina_17-11-2026.pdf](https://github.com/user-attachments/files/35630220/LEXIS_materiais_oficina_17-11-2026.pdf)
 — Caderno com Atividades 1 e 2, Ficha do Facilitador e Guia Rápido de Condução (neste diretório).
  - `IA na Prática Docente - EX071.pdf` — Documentação complementar do projeto (neste diretório).
  - Slides utilizadas na segunda oficina: [LEXIS.Oficina.com.professores.IA.e.planejamento.de.aula.COSTAR-A.pdf](https://github.com/user-attachments/files/35630200/LEXIS.Oficina.com.professores.IA.e.planejamento.de.aula.COSTAR-A.pdf)

