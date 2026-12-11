# Resumo Aprofundado para Prova: Governança, Segurança da Informação, Processos e Legislação de TIC

**Cargo:** Analista de Tecnologia da Informação – Área Infraestrutura de Redes e Serviços (IF Sudeste MG)

---

## 1. COBIT 2019 e ISO/IEC 38500 (Governança de TI)

### Diferença Central: Governança vs. Gestão (COBIT 2019)

As bancas adoram inverter as responsabilidades da Governança e da Gestão:

* **Governança (Alta Direção / Conselho):**
  * **Avalia** necessidades, condições e opções das partes interessadas para determinar objetivos corporativos equilibrados a serem alcançados.
  * **Define a direção** por meio de priorização e tomada de decisão.
  * **Monitora** o desempenho e a conformidade em relação à direção e aos objetivos estabelecidos.
  * **Domínio único de Governança (5 objetivos):** **EDM** (*Evaluate, Direct and Monitor* — Avaliar, Dirigir e Monitorar):
    * *EDM01:* Garantir a definição e manutenção do framework de governança.
    * *EDM02:* Garantir a entrega de benefícios.
    * *EDM03:* Garantir a otimização de riscos.
    * *EDM04:* Garantir a otimização de recursos.
    * *EDM05:* Garantir o engajamento das partes interessadas.

* **Gestão (Diretoria Executiva / Gestores de TI):**
  * **Planeja, constrói, executa e monitora** atividades alinhadas à direção definida pelo corpo de governança para atingir os objetivos corporativos.
  * **4 Domínios de Gestão (35 objetivos ao todo):**
    1. **APO** (*Align, Plan and Organize* — Alinhar, Planejar e Organizar): estratégia, arquitetura corporativa, inovação, portfólio, orçamento, recursos humanos, relacionamentos, acordos de serviço, fornecedores, qualidade, riscos, segurança e dados.
    2. **BAI** (*Build, Acquire and Implement* — Construir, Adquirir e Implementar): programas/projetos, definição de requisitos, identificação/construção de soluções, disponibilidade/capacidade, mudança organizacional, gerenciamento de mudanças de TI, aceite/transição, conhecimento, ativos e configuração.
    3. **DSS** (*Deliver, Service and Support* — Entregar, Servir e Suportar): operações, requisições de serviço e incidentes, problemas, continuidade, serviços de segurança e controles de processos de negócio.
    4. **MEA** (*Monitor, Evaluate and Assess* — Monitorar, Avaliar e Analisar): monitoramento de desempenho e conformidade, sistema de controle interno, conformidade com requisitos externos e garantia (assurance).

* **Conceitos-Chave do COBIT 2019:**
  * **Cascata de Objetivos:** Direcionadores e necessidades das partes interessadas $\rightarrow$ Objetivos corporativos $\rightarrow$ Objetivos de alinhamento $\rightarrow$ Objetivos de governança e gestão.
  * **7 Componentes de um Sistema de Governança:** (1) Processos; (2) Estruturas organizacionais; (3) Princípios, políticas e frameworks; (4) Informação; (5) Cultura, ética e comportamento; (6) Pessoas, habilidades e competências; (7) Serviços, infraestrutura e aplicativos.
  * **Fatores de Desenho (*Design Factors*):** Parâmetros que adaptam o sistema de governança à realidade da organização (estratégia corporativa, perfil de risco, problemas relacionados à TI, cenário de ameaças, requisitos de conformidade, papel da TI, modelo de terceirização, métodos de implementação, estratégia de adoção de tecnologia e porte da organização).

### ISO/IEC 38500 (Governança Corporativa de TI)

* **Público-alvo:** Dirigentes (conselheiros, diretores, gestores de topo), não técnicos operacionais.
* **Modelo de 3 tarefas principais:** **Avaliar** (*Evaluate*), **Dirigir** (*Direct*) e **Monitorar** (*Monitor*).
* **6 Princípios:**
  1. **Responsabilidade:** Indivíduos e grupos dentro da organização compreendem e aceitam suas responsabilidades relativas tanto ao fornecimento quanto à demanda de TI. Quem tem responsabilidade também deve ter autoridade para exercê-la.
  2. **Estratégia:** A estratégia de negócios da organização leva em conta as capacidades atuais e futuras de TI; os planos estratégicos de TI satisfazem as necessidades atuais e contínuas da estratégia de negócios.
  3. **Aquisição:** Aquisições de TI são feitas por razões válidas, com base em análise apropriada e contínua, com tomada de decisão clara e transparente, havendo equilíbrio adequado entre benefícios, oportunidades, custos e riscos.
  4. **Desempenho:** TI é adequada para dar suporte à organização, fornecendo serviços, níveis de serviço e qualidade necessários para atender aos requisitos atuais e futuros do negócio.
  5. **Conformidade:** TI cumpre todas as legislações e regulamentos obrigatórios; políticas e práticas são claramente definidas, implementadas e aplicadas.
  6. **Comportamento Humano:** Políticas, práticas e decisões de TI demonstram respeito ao comportamento humano, incluindo necessidades atuais e em evolução de todas as pessoas envolvidas no processo.

---

## 2. Segurança da Informação e Continuidade (ISO 27001, 27002, 22301, NIST CSF e PPSI 2.0)

### Propriedades da Segurança da Informação

* **Confidencialidade:** Propriedade de que a informação não esteja disponível ou revelada a indivíduos, entidades ou processos não autorizados (protegida por controle de acesso e criptografia).
* **Integridade:** Propriedade de salvaguarda da exatidão e completeza de ativos (protegida por funções hash, assinaturas digitais e controles de alteração).
* **Disponibilidade:** Propriedade de estar acessível e utilizável sob demanda por uma entidade autorizada (protegida por redundância, alta disponibilidade, backup e proteção anti-DDoS).
* **Autenticidade:** Garantia de que a identidade de um sujeito ou recurso é a declarada.
* **Não Repúdio (Irretratabilidade):** Capacidade de provar a ocorrência de um evento ou ação (como o envio ou assinatura de um documento) de forma que as entidades envolvidas não possam negar posteriormente.
* **Confiabilidade:** Propriedade de comportamento e resultados consistentes pretendidos.

### ISO/IEC 27001 vs. ISO/IEC 27002

* **ISO/IEC 27001 (Requisitos do SGSI):**
  * Norma **auditável e certificável** que especifica os requisitos para estabelecer, implementar, manter e melhorar continuamente um **Sistema de Gestão de Segurança da Informação (SGSI)**.
  * Segue a estrutura de alto nível das normas ISO (Anexo SL — cláusulas 4 a 10: Contexto da organização, Liderança, Planejamento, Apoio, Operação, Avaliação de desempenho e Melhoria), baseada no ciclo **PDCA**.
  * Exige análise e tratamento de riscos de segurança da informação, definição da **Declaração de Aplicabilidade (SoA)** (que lista os controles selecionados e justifica exclusões) e auditorias internas periódicas.

* **ISO/IEC 27002 (Controles de Segurança da Informação):**
  * **Não é certificável**; funciona como um **código de prática** (guia de referência) que detalha controles para apoiar o SGSI.
  * Na atualização de **2022**, os controles foram reorganizados de 14 seções para **4 temas** (totalizando 93 controles):
    1. **Controles Organizacionais (37 controles):** políticas, papéis, segregação de funções, gestão de ativos, classificação da informação, relacionamento com fornecedores, gestão de incidentes e continuidade.
    2. **Controles de Pessoas (8 controles):** seleção prévia à contratação, termos de responsabilidade, conscientização, treinamento e processo disciplinar.
    3. **Controles Físicos (14 controles):** perímetros físicos de segurança, controle de acesso físico, proteção contra ameaças ambientais, segurança de cabos e descarte seguro de mídias/equipamentos.
    4. **Controles Tecnológicos (34 controles):** segurança de endpoints, gestão de identidades e acessos privilegiados, autenticação segura, criptografia, proteção contra malware, gestão de vulnerabilidades técnicas, logs/monitoramento, segurança de redes e filtragem web.

### ISO/IEC 22301 (Sistema de Gestão de Continuidade de Negócios – SGCN)

* Especifica requisitos para implementar, manter e melhorar um sistema de gestão destinado a **proteger contra incidentes disruptivos, reduzir a probabilidade de sua ocorrência, preparar-se, responder e se recuperar** quando ocorrerem.
* **BIA (*Business Impact Analysis* — Análise de Impacto no Negócio):**
  * Atividade crítica que identifica processos prioritários, dependências (sistemas, infraestrutura, fornecedores, pessoas) e quantifica os impactos operacionais e financeiros ao longo do tempo.
  * **Métricas essenciais para Infraestrutura e Backup:**
    * **RTO (*Recovery Time Objective*):** Tempo máximo tolerável para restaurar um produto, serviço ou atividade após uma interrupção (define o tempo de indisponibilidade aceitável).
    * **RPO (*Recovery Point Objective*):** Ponto no tempo ao qual as informações utilizadas por uma atividade devem ser restauradas para permitir que a atividade volte a operar (define a **perda máxima tolerável de dados**, orientando a frequência de backups/replicação).
    * **MTPD (*Maximum Tolerable Period of Disruption*):** Período máximo de interrupção tolerável antes que os impactos se tornem irreversíveis ou inaceitáveis para a sobrevivência da organização. *Regra:* $\text{RTO} < \text{MTPD}$.
    * **MBCO (*Minimum Business Continuity Objective*):** Nível mínimo de serviços e/ou produtos aceitável pela organização para alcançar seus objetivos durante uma interrupção.

### NIST Cybersecurity Framework (CSF 2.0)

* Amplamente utilizado no setor público e alinhado ao PPSI 2.0. Na **versão 2.0**, passou de 5 para **6 funções centrais** (com a inclusão de *Governar*):
  1. **Governar (*Govern*):** Estabelece, comunica e monitora a estratégia, expectativas e políticas de gerenciamento de riscos de cibersegurança (função transversal que orienta todas as outras 5).
  2. **Identificar (*Identify*):** Compreende os ativos atuais da organização (hardware, software, dados, redes), fornecedores e riscos cibernéticos associados.
  3. **Proteger (*Protect*):** Implementa salvaguardas para gerenciar riscos cibernéticos (gestão de identidade/acesso, conscientização, segurança de dados, segurança de plataforma e resiliência tecnológica).
  4. **Detectar (*Detect*):** Desenvolve e executa atividades para identificar tempestivamente a ocorrência de eventos anômalos e incidentes cibernéticos (monitoramento contínuo, análise de eventos).
  5. **Responder (*Respond*):** Age diante de um incidente cibernético detectado (gerenciamento, análise, comunicação, mitigação e erradicação).
  6. **Recuperar (*Recover*):** Restaura ativos e operações afetados por um incidente cibernético (execução de planos de recuperação e comunicação).

### PPSI 2.0 (Programa de Privacidade e Segurança da Informação)

* Instituído pela Secretaria de Governo Digital (**SGD/MGI**) e atualizado pela **Portaria SGD/MGI nº 9.511/2025** para órgãos e entidades do **SISP**.
* Integra **segurança cibernética** e **privacidade (LGPD)** em um único framework estruturado em **5 frentes**:
  1. **Governança** (instituição de comitês, Gestor de SI e Encarregado/DPO).
  2. **Maturidade** (avaliação periódica por indicadores como iSeg e iPriv).
  3. **Metodologia** (framework de controles e medidas inspirados na ISO/IEC 27002, CIS Controls e NIST CSF).
  4. **Pessoas** (capacitação e cultura organizacional).
  5. **Tecnologia** (ferramentas e controles técnicos).

---

## 3. Planejamento Estratégico e Gestão de Processos (PETI, PDTIC, BSC, BPMN e PDCA)

### PETI vs. PDTIC

* **PETI (Plano Estratégico de TI):** Instrumento de horizonte mais amplo (longo prazo) que estabelece diretrizes, objetivos e metas estratégicas de TI alinhados ao Planejamento Estratégico Institucional (PEI) do órgão.
* **PDTIC (Plano Diretor de TIC):** Instrumento de diagnóstico, planejamento e gestão dos recursos e processos de TIC (geralmente com vigência de **2 a 4 anos**, revisado anualmente) que **operacionaliza** o planejamento estratégico de TIC.
  * *Pegadinha frequente:* O PDTIC contém inventário de necessidades, plano de metas/ações, plano de gestão de pessoas, plano orçamentário e **plano de gestão de riscos de TIC**, sendo requisito para fundamentar contratações de TIC.

### BSC (*Balanced Scorecard*)

* Ferramenta de gestão estratégica criada por Kaplan e Norton que traduz a visão e a estratégia em objetivos, indicadores (KPIs), metas e iniciativas sob **4 perspectivas** (equilibrando indicadores financeiros e não financeiros):
  1. **Financeira:** Como a organização deve parecer para seus mantenedores/acionistas (no setor público: eficiência orçamentária, otimização de recursos públicos).
  2. **Clientes:** Como devemos parecer para nossos clientes (no setor público: cidadãos e sociedade atendidos pelos serviços públicos).
  3. **Processos Internos:** Em quais processos de negócio devemos alcançar a excelência para satisfazer clientes e atingir objetivos financeiros.
  4. **Aprendizado e Crescimento:** Como sustentaremos nossa capacidade de mudar e melhorar (pessoas, cultura, capacitação e infraestrutura de sistemas).

### BPMN (*Business Process Model and Notation*)

* Notação padrão internacional (mantida pela OMG) para diagramação de processos de negócio.
* **Elementos mais cobrados:**
  * **Objetos de Fluxo:**
    * **Eventos:** algo que acontece durante o processo:
      * *Início:* círculo com borda simples fina.
      * *Intermediário:* círculo com borda dupla (pode ser de captura ou lançamento, ex.: mensagem, temporizador, erro).
      * *Fim:* círculo com borda simples grossa.
    * **Atividades:** trabalho executado no processo (retângulos de cantos arredondados):
      * *Tarefa (Task):* atividade atômica (não subdividida no diagrama).
      * *Subprocesso:* atividade composta cujo detalhamento interno pode ser expandido (indicado pelo sinal `+` na base).
    * **Gateways:** controlam a divergência (ramificação) e convergência (junção) dos fluxos de sequência (losangos):
      * *Exclusivo (`X` ou vazio):* apenas **um** caminho alternativo é escolhido conforme uma condição (XOR).
      * *Paralelo (`+`):* divide ou sincroniza fluxos executados **simultaneamente** sem avaliar condições (AND).
      * *Inclusivo (`O`):* **um ou mais** caminhos podem ser ativados simultaneamente, conforme condições avaliadas (OR).
      * *Baseado em Eventos (pentágono dentro do losango):* o caminho escolhido depende de qual evento ocorrer primeiro (ex.: recebimento de resposta vs. timeout).
  * **Objetos de Conexão:**
    * *Fluxo de Sequência:* linha contínua com seta cheia (mostra a ordem das atividades dentro da mesma piscina).
    * *Fluxo de Mensagem:* linha tracejada com círculo na origem e seta vazia no destino (mostra troca de mensagens **entre piscinas diferentes**; nunca usado dentro da mesma piscina).
    * *Associação:* linha pontilhada (vincula artefatos/anotações a elementos do fluxo).
  * **Swimlanes:**
    * *Piscina (Pool):* representa um participante ou organização externa/processo independente.
    * *Raia (Lane):* subdivisão interna de uma piscina para organizar atividades por setor, cargo ou sistema.
  * **Artefatos:** Objetos de dados, grupos e anotações de texto (não alteram o fluxo de execução).

### Ciclo PDCA (Ciclo de Deming / Shewhart)

* Método iterativo de controle e melhoria contínua de processos em 4 etapas:
  1. **Plan (Planejar):** Identificar o problema/oportunidade, analisar causas, definir metas e elaborar o plano de ação.
  2. **Do (Executar/Fazer):** Capacitar os envolvidos e executar o plano conforme definido, coletando dados.
  3. **Check (Verificar/Checar):** Comparar os resultados obtidos com as metas planejadas, identificando desvios.
  4. **Act (Agir):** Se a meta foi atingida, **padronizar** a prática; se houve desvios, **atuar corretivamente** nas causas raiz e iniciar novo ciclo.

---

## 4. Contratações de TIC e Legislação Digital

### IN SGD/ME nº 94/2022 (Contratações de Soluções de TIC no SISP)

* Aplica-se aos órgãos e entidades integrantes do **SISP** para contratação de bens e serviços de TIC (hardware, software, nuvem, desenvolvimento, suporte, segurança etc.).
* **Princípios e Vedações Importantes:**
  * Contratação deve estar alinhada ao **PDTIC** e ao **Plano de Contratações Anual (PCA)**.
  * É **vedado** adotar a métrica de **Homem-Hora** (salvo justificativa excepcional prevista na norma), exigir marca específica sem justificativa técnica formal ou incluir serviços distintos que comprometam a competitividade sem justificativa de parcelamento/não parcelamento.
* **3 Fases Obrigatórias da Contratação:**
  1. **Fase 1 — Planejamento da Contratação:**
     * **DOD (*Documento de Oficialização da Demanda*):** elaborado pela Área Requisitante; dá início ao processo.
     * **Equipe de Planejamento da Contratação (EPC):** instituída formalmente e composta por 3 papéis obrigatórios:
       * **Integrante Requisitante:** representante da área demandante.
       * **Integrante Técnico:** servidor da área de TIC.
       * **Integrante Administrativo:** representante da área de licitações/contratos.
     * **ETP (*Estudo Técnico Preliminar* da contratação):** elaborado conjuntamente pelos Integrantes Técnico e Requisitante (análise de viabilidade, levantamento de soluções de mercado, justificativa da escolha, estimativa de preços, parcelamento, requisitos técnicos e de segurança).
     * **Mapa de Gerenciamento de Riscos (MGR):** elaborado pela EPC durante o planejamento e **atualizado durante toda a gestão do contrato**.
     * **Termo de Referência (TR) ou Projeto Básico:** elaborado pela EPC com base no ETP aprovado.
  2. **Fase 2 — Seleção do Fornecedor:**
     * Conduzida pela área de licitações com apoio técnico da EPC (análise de propostas, provas de conceito/amostras quando previstas, habilitação e adjudicação conforme Lei nº 14.133/2021).
  3. **Fase 3 — Gestão do Contrato:**
     * Equipe de fiscalização designada: **Gestor do Contrato** + **Fiscal Técnico** + **Fiscal Requisitante** + **Fiscal Administrativo**.
     * Etapas operacionais: reunião inicial, emissão de **Ordem de Serviço ou de Fornecimento de Bens (OS/OFB)**, monitoramento da execução e dos níveis de serviço (ANS/SLA), **Termo de Recebimento Provisório** (em regra pelo Fiscal Técnico) e **Termo de Recebimento Definitivo** (em regra pelo Gestor e Fiscal Requisitante).

### Lei nº 14.133/2021 (Nova Lei de Licitações e Contratos Administrativos)

* **5 Modalidades de Licitação:**
  1. **Pregão:** obrigatória para aquisição de bens e serviços **comuns** (inclusive bens e serviços comuns de TIC), com critério de julgamento pelo **menor preço** ou **maior desconto**.
  2. **Concorrência:** contratação de bens e serviços especiais e de obras e serviços comuns e especiais de engenharia (admite *menor preço, melhor técnica ou conteúdo artístico, técnica e preço, maior retorno econômico ou maior desconto*).
  3. **Concurso:** escolha de trabalho técnico, científico ou artístico.
  4. **Leilão:** alienação de bens imóveis ou de bens móveis inservíveis/legalmente apreendidos.
  5. **Diálogo Competitivo:** modalidade para contratações que envolvam **inovação tecnológica ou técnica**, impossibilidade de o órgão ter sua necessidade satisfeita sem adaptação de soluções disponíveis no mercado ou impossibilidade de definir especificações técnicas com precisão suficiente antes do diálogo com licitantes.
  * *Atenção:* Foram **extintas** as modalidades *Tomada de Preços* e *Convite*.

* **Fases do Processo Licitatório (Regra Geral — Art. 17):**
  1. Preparatória $\rightarrow$ 2. Divulgação do edital $\rightarrow$ 3. Apresentação de propostas e lances $\rightarrow$ 4. Julgamento $\rightarrow$ 5. Habilitação (inversão de fases agora é a regra geral!) $\rightarrow$ 6. Recursal $\rightarrow$ 7. Homologação.

### Lei nº 13.709/2018 (LGPD — Lei Geral de Proteção de Dados Pessoais)

* **Conceitos Fundamentais (Art. 5º):**
  * **Dado pessoal:** informação relacionada a pessoa natural identificada ou identificável.
  * **Dado pessoal sensível:** origem racial ou étnica, convicção religiosa, opinião política, filiação a sindicato ou organização de caráter religioso, filosófico ou político, dado referente à saúde ou à vida sexual, dado genético ou biométrico, quando vinculado a uma pessoa natural.
  * **Dado anonimizado:** dado relativo a titular que não possa ser identificado, considerando a utilização de meios técnicos razoáveis e disponíveis na ocasião de seu tratamento (*não é considerado dado pessoal pela LGPD, salvo quando o processo de anonimização for revertido*).
  * **Pseudoanonimização (Art. 13, § 4º):** tratamento por meio do qual um dado perde a possibilidade de associação, direta ou indireta, a um indivíduo, senão pelo uso de informação adicional mantida separadamente pelo controlador em ambiente controlado e seguro (*continua sendo dado pessoal*).
* **Agentes de Tratamento e Encarregado:**
  * **Controlador:** pessoa natural ou jurídica (de direito público ou privado) a quem competem as **decisões** referentes ao tratamento de dados pessoais.
  * **Operador:** pessoa natural ou jurídica que realiza o tratamento de dados pessoais **em nome do controlador**.
  * **Encarregado (DPO):** pessoa indicada pelo controlador e operador para atuar como canal de comunicação entre o controlador, os titulares dos dados e a **ANPD**.
* **Tratamento pelo Poder Público (Arts. 23 a 30):**
  * Dispensa consentimento quando necessário para execução de políticas públicas previstas em leis/regulamentos ou respaldadas em contratos/convênios, exigindo **publicidade da hipótese de exercício** (aviso de privacidade), uso de formato **interoperável e estruturado** e indicação de **Encarregado**.
* **Incidentes de Segurança (Art. 48):**
  * Comunicação obrigatória à **ANPD** e ao **titular** quando o incidente puder acarretar **risco ou dano relevante** aos titulares (prazo regulamentado pela ANPD: **3 dias úteis** como regra geral).

### Lei nº 12.527/2011 (LAI — Lei de Acesso à Informação)

* **Regra Geral:** **Publicidade é o preceito geral; sigilo é a exceção.**
* **Transparência Ativa vs. Transparência Passiva:**
  * *Ativa:* divulgação espontânea de informações de interesse coletivo na internet, independentemente de requerimento.
  * *Passiva:* fornecimento de informações mediante pedido do cidadão (prazo de resposta: **imediato** se disponível; não sendo possível, em até **20 dias**, prorrogável por mais **10 dias** mediante justificativa expressa).
* **Prazos Máximos de Restrição de Acesso (Informação Classificada — Art. 24):**
  * **Ultrassecreta:** **25 anos** (renovável uma única vez por igual período pela Comissão Mista de Reavaliação de Informações — CMRI).
  * **Secreta:** **15 anos** (não renovável).
  * **Reservada:** **5 anos** (não renovável).
* **Informações Pessoais (Art. 31):** Relativas à intimidade, vida privada, honra e imagem têm acesso restrito, independentemente de classificação de sigilo, pelo prazo máximo de **100 anos** a contar da sua data de produção.

### Lei nº 14.129/2021 (Lei do Governo Digital)

* Estabelece princípios, regras e instrumentos para o Governo Digital e aumento da eficiência pública:
  * **Prestação digital dos serviços públicos** e **autoatendimento** prioritário.
  * **Plataforma de Governo Digital** e **Base Nacional de Serviços Públicos** (com avaliação de satisfação dos usuários).
  * **Número único de identificação:** uso do **CPF** como número suficiente para identificação do cidadão nos bancos de dados de serviços públicos.
  * **Interoperabilidade e Vedação de Exigência Documental:** órgãos públicos devem compartilhar dados entre si, sendo **vedado exigir do cidadão certidões ou documentos já existentes em bases de dados oficiais da própria Administração Pública Federal**.
  * **Dados Abertos:** bases de dados governamentais devem ser disponibilizadas em formato aberto como regra geral, respeitadas a LGPD e a LAI.
  * **Assinaturas Eletrônicas (Lei nº 14.063/2020 integrada ao ecossistema digital):** simples, avançada (ex.: conta Gov.br prata/ouro) e qualificada (certificado digital ICP-Brasil).