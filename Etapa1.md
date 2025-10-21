# Plataforma de Pet Sitting Comunitário

## Visão do Produto

**Para:** donos de animais de estimação  
**Cujo:** problema é a dificuldade de encontrar alguém de confiança e disponível para cuidar de seus pets durante viagens, compromissos ou longas jornadas de trabalho  
**É um:** software web de comunidade colaborativa para pet sitting  
**Que:** conecta donos de pets a cuidadores voluntários ou remunerados da própria vizinhança, oferecendo praticidade, segurança e confiança no cuidado dos animais  
**Diferente do:** uso de hotéis para animais, aplicativos de pet shop ou deixar o pet sozinho em casa  
**O nosso produto:** cria uma rede comunitária de confiança, com avaliações entre os membros, foco em proximidade geográfica e acessibilidade de custos

## É / Não É / Faz / Não Faz

| Categoria | Descrição |
|------------|------------|
| **É** | Uma plataforma web colaborativa que conecta donos de pets a cuidadores da vizinhança. |
| **Não É** | Um hotel para animais ou serviço tradicional de pet shop. |
| **Faz** | - Permite que donos encontrem cuidadores disponíveis próximos;<br>- Possibilita avaliações mútuas entre usuários;<br>- Facilita acordos voluntários ou pagos;<br>- Cria uma rede de confiança local;
| **Não Faz** | - Não presta serviço de transporte ou hospedagem própria;<br>- Não substitui atendimento veterinário;<br>- Não define preços fixos ou intermedia pagamentos diretamente;<br>- Não garante seguro de responsabilidade civil. |

## Personas

### Persona 1: Mariana Souza — A Dona do Pet

**Idade:** 32 anos  
**Profissão:** Analista de Marketing Digital  
**Formação:** Publicidade e Propaganda  
**Localização:** São Paulo - SP  
**Comportamento:** Amigável, responsável, organizada, adora animais e busca praticidade no dia a dia. Costuma usar aplicativos para resolver tarefas cotidianas.  
**Rotina:** Trabalha em modelo híbrido, costuma viajar a trabalho e passar muitas horas fora de casa.  
**Necessidades relacionadas ao produto:**  

- Ter **alguém de confiança** para cuidar de seu cachorro quando viaja ou trabalha até tarde;  
- Garantir que o pet seja **bem tratado e acompanhado**;  
- Encontrar cuidadores **próximos e bem avaliados**;  
- Sentir **segurança** ao deixar seu animal com outra pessoa;  
- Usar uma plataforma **fácil, rápida e transparente**.

---

### Persona 2: Lucas Almeida — O Cuidador

**Idade:** 25 anos  
**Profissão:** Estudante de Medicina Veterinária e freelancer em pet care  
**Formação:** Ensino superior em andamento  
**Localização:** Belo Horizonte - MG  
**Comportamento:** Carismático, empático, paciente com animais, proativo e prestativo. Gosta de estar em contato com pets e vê nisso uma forma de renda extra e aprendizado.  
**Rotina:** Estuda no período da manhã e tem tardes e fins de semana livres para cuidar de animais.  
**Necessidades relacionadas ao produto:**  

- Ter uma forma **segura e confiável** de oferecer seus serviços;  
- Ser **avaliado e reconhecido** pelo bom trabalho;  
- Ter **visibilidade** para novos clientes na sua região;  
- Facilitar a **comunicação e acordos** com os donos dos pets;  

---

## Funcionalidades Essenciais do MVP

1. **Cadastro de Usuário (Dono ou Cuidador)**  
   Permite que novos usuários criem uma conta e escolham o tipo de perfil.  
   - Sem isso, não há base de usuários nem interação possível.

2. **Criação e Edição de Perfil**  
   Usuários podem inserir informações básicas (nome, localização, breve descrição).  
   - Constrói confiança e identidade dentro da comunidade.

3. **Cadastro de Pet (para Donos)**  
   Permite que donos registrem informações essenciais sobre seus animais (nome, tipo, idade, observações).  
   - Fundamental para cuidadores saberem com quem estão lidando.

4. **Busca de Cuidadores por Localização**  
   Donos podem procurar cuidadores próximos com filtros simples (raio de distância, tipo de animal).  
   - Valida o conceito central de conectar pessoas da mesma região.

5. **Chat Interno entre Dono e Cuidador**  
   Canal de comunicação direta para negociar horários e combinar detalhes.  
   - Cria engajamento e confiança entre as partes.

6. **Criação de Solicitação de Cuidado**  
   Donos podem enviar um pedido de cuidado com data, hora e observações.  
   - Permite testar a funcionalidade principal do serviço.

7. **Aceitar ou Recusar Solicitação (para Cuidador)**  
   Cuidador confirma disponibilidade e aceite do pedido.  
   - Completa o ciclo de serviço e valida a interação entre os papéis.

8. **Avaliação após o Serviço**  
   Donos podem avaliar cuidadores (nota e comentário).  
   - Gera feedback, confiança e reputação — pilar da proposta comunitária.

---

## Revisão técnica, de negócios e de UX

| # | Funcionalidade | Nível de Confiança | Esforço (1–3) | Valor de UX (1–3) | Valor de Negócio (1–3) | Observações |
|---|----------------|--------------------|----------------|-------------------|-------------------------|--------------|
| 1 | **Cadastro de Usuário (Dono ou Cuidador)** | 🟢 Alto | 1 | 3 | 3 | Funcionalidade base; pode ser feita com autenticação simples (e-mail/senha). |
| 2 | **Criação e Edição de Perfil** | 🟢 Alto | 1 | 3 | 3 | Interface simples com foto, nome e localização; essencial para gerar confiança. |
| 3 | **Cadastro de Pet** | 🟡 Médio | 2 | 2 | 2 | Requer modelagem extra (entidade Pet), mas de fácil implementação. |
| 4 | **Busca de Cuidadores por Localização** | 🟡 Médio | 3 | 3 | 3 | Pode usar filtro por CEP/bairro inicialmente; integração com mapa pode vir depois. |
| 5 | **Chat Interno (Dono ↔ Cuidador)** | 🔴 Baixo | 3 | 3 | 3 | Importante para confiança, mas tecnicamente mais complexo (tempo real, backend). |
| 6 | **Solicitação de Cuidado (com data e observações)** | 🟡 Médio | 2 | 3 | 3 | Depende de CRUD entre dono/cuidador e controle de status (pendente, aceito). |
| 7 | **Aceitar ou Recusar Solicitação (para Cuidador)** | 🟢 Alto | 1 | 2 | 3 | Simples atualização de status; funcionalidade essencial do fluxo. |
| 8 | **Avaliação após o Serviço** | 🟡 Médio | 2 | 2 | 3 | Importante para feedback e reputação; pode começar só com nota + comentário. |

---

## Jornada dos Usuários – PetShare

### Jornada 1 – Dono do Pet: Ana

**Objetivo:** Encontrar alguém confiável para cuidar do seu pet enquanto trabalha.

1. Acorda às **7h** para se preparar para o trabalho.  
2. Alimenta seu cachorro, **Thor**, e percebe que vai ter uma reunião longa à tarde.  
3. Sai de casa e sente culpa por deixar o pet sozinho.  
4. No horário de almoço, lembra do **Site** e decide procurar um cuidador próximo.  
5. Abre pelo celular.  
6. Cria uma **busca por cuidadores** disponíveis perto do seu endereço.  
7. Filtra por “disponível à tarde” e “tem experiência com cachorros grandes”.  
8. Lê as avaliações e escolhe um cuidador com boa reputação.  
9. Envia mensagem e combina a visita para as **14h**.  
10. Recebe notificação de confirmação e sente alívio por saber que o Thor será bem cuidado.  
11. Volta ao trabalho tranquila.  
12. No fim do dia, recebe uma **foto do Thor feliz** com o cuidador.  
13. Avalia o serviço positivamente.

---

### Jornada 2 – Cuidador: Lucas

**Objetivo:** Encontrar pets próximos para cuidar e ganhar uma renda extra.

1. Acorda às **8h** e toma café da manhã com calma.  
2. Verifica o celular e abre o **Site** para ver novas oportunidades.  
3. Atualiza sua **disponibilidade** no app (livre à tarde e à noite).  
4. Recebe uma **notificação de correspondência**: “Ana procura cuidador próximo para hoje à tarde.”  
5. Lê a descrição e **aceita o pedido**.  
6. Troca mensagens com Ana para confirmar horário e endereço.  
7. Organiza sua rotina para estar disponível às **14h**.  
8. Chega à casa, **cuida do cachorro, brinca e tira fotos** para enviar à dona.  
9. Marca no site que o serviço foi concluído.  
10. Recebe **avaliação positiva** e bônus de reputação.  
11. Sente-se bem a aceitar novos pets.

## Jornadas dos Usuários versus Funcionalidades

| Persona / Etapa da Jornada | Funcionalidades Utilizadas |
|-----------------------------|----------------------------|
| **Ana (Dona do Pet)** acorda e lembra que precisará de alguém para cuidar do Thor | — |
| Acessa o **site** pelo navegador | **Cadastro/Login de usuário** |
| Cria o **perfil de dona de pet** | **Criação e gerenciamento de perfil** |
| Adiciona informações sobre o Thor | **Cadastro de pet** |
| Faz uma **busca por cuidadores próximos** | **Busca e filtro de cuidadores** |
| Analisa perfis e **lê avaliações** | **Sistema de avaliações e reputação** |
| Envia **mensagem e solicitação de cuidado** | **Solicitação direta de cuidado** + **Chat interno** |
| Recebe **confirmação de disponibilidade** | **Notificações e controle de status da solicitação** |
| No fim do dia, **avalia o cuidador** | **Sistema de avaliações e reputação** |

---

| Persona / Etapa da Jornada | Funcionalidades Utilizadas |
|-----------------------------|----------------------------|
| **Lucas (Cuidador)** acessa o site pela manhã | **Cadastro/Login de usuário** |
| Atualiza sua **disponibilidade** | **Criação e gerenciamento de perfil** |
| Recebe **notificação de novo pedido de cuidado** | **Notificações e controle de status da solicitação** |
| Lê a descrição e **aceita o pedido** | **Solicitação direta de cuidado** |
| Troca **mensagens com a dona do pet** | **Chat interno** |
| Realiza o serviço e envia **foto pelo chat** | **Chat interno** |
| Finaliza o atendimento e marca como concluído | **Notificações e controle de status da solicitação** |
| Recebe **avaliação positiva** e reputação aumenta | **Sistema de avaliações e reputação** |
| Se motiva a aceitar novos pedidos | — |

---

## Sequenciador de Funcionalidades

| Funcionalidade | Onda | MVP |
|----------------|:----:|:---:|
| Cadastro/Login de usuário | 1 | 1 |
| Criação e gerenciamento de perfil | 1 | 1 |
| Cadastro de pet | 1 | 1 |
| Busca e filtro de cuidadores | 2 | 2 |
| Solicitação direta de cuidado | 2 | 2 |
| Chat interno entre usuários | 2 | 2 |
| Notificações e controle de status | 3 | 3 |
| Sistema de avaliações e reputação | 3 | 3 |

---

## Canvas do MVP

![Alt text](canvasMVP.jpg)

### PERSONAS SEGMENTADAS

• **Ana**, a tutora (dona de pet que precisa de ajuda durante o dia)  
• **Lucas**, o cuidador (cuidador disposto a cuidar de pets próximos)  

---

### PROPOSTA DO MVP

Validar se donos de animais estariam dispostos a **usar uma plataforma web comunitária** para **encontrar cuidadores próximos**, e se cuidadores aceitariam **oferecer ajuda voluntária ou remunerada** por meio do sistema.

---

### JORNADAS

• **Ana** acessa o site, busca cuidadores próximos, envia solicitação e avalia o serviço.  
• **Lucas** acessa o site, aceita o pedido, realiza o cuidado e recebe avaliação.

---

### FUNCIONALIDADES DO MVP

• Cadastro/Login de usuário  
• Criação e gerenciamento de perfil  
• Cadastro de pet  
• Busca e filtro de cuidadores  
• Solicitação direta de cuidado  
• Chat interno entre usuários  
• Notificações e controle de status  
• Sistema de avaliações e reputação

---

### CUSTO E CRONOGRAMA

• **Duração:** 4 semanas (1 sprint Scrum)  
• **Equipe:** 3 desenvolvedores + 1 designer UX/UI + 1 PO  
• **Infraestrutura inicial:** hospedagem web, domínio e banco de dados  
• **Marketing:** R$ 8.000,00 em anúncios online segmentados (Facebook, Instagram e grupos de bairro)  
• **Custo total estimado:** R$ 25.000,00  

---

### RESULTADO ESPERADO

• 300 usuários cadastrados em até **1 mês**  
• 100 conexões (solicitações de cuidado) registradas  
• 80% de satisfação nas primeiras avaliações  
• 10 cuidadores ativos em cada bairro que teve grande cadastro de animais

---

### MÉTRICAS PARA VALIDAR AS HIPÓTESES DE NEGÓCIO

• Número de usuários cadastrados no banco de dados  
• Número de pets cadastrados  
• Número de solicitações de cuidado realizadas  
• Taxa de aceitação de pedidos pelos cuidadores  
• Número de avaliações registradas  
• Engajamento médio por usuário (mensagens trocadas, acessos diários)

---
