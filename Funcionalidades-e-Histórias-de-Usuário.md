Abaixo estão listadas algumas funcionalidades iniciais, pensadas para a versão 1.0.0 do MedicApp. Caso elas mudem com o tempo, serão prontamente atualizadas para atender às novas expectativas.

# Cadastro de Usuários

> Como usuário, quero poder me cadastrar no MedicApp, a fim de ter acesso à sua base de dados de medicamentos e informações.

- Permitir que o usuário consiga se cadastrar com o mínimo de informações. Apenas e-mail e senha são requeridos.
- Um usuário deve conseguir se cadastrar com menos de 4 "cliques".
- A senha deve ser validada como "segura", isto é:
    - Possui mais de 8 caracteres
    - Possui letras maiúsculas
    - Possui letras minúsculas
    - Possui caracteres especiais (!, @, #, $, %, &, *, -, _, +, =, ?, <, >, .)


# Cadastro de Medicamentos Por Parte do Usuário

> Como usuário, quero conseguir adicionar medicamentos no MedicApp manualmente, caso esse medicamento não esteja disponível automaticamente.

- Permitir que um usuário consiga adicionar um medicamento em menos de 2 minutos (em média)
- Pedir apenas:
    - Nome do medicamento
    - Princípio ativo
    - Concentração

# Pesquisa de Medicamentos

> Como usuário, quero conseguir pesquisar por medicamentos e por fármacos no MedicApp, para facilitar a busca de informações dos medicamentos que utilizo no dia-a-dia.

- Permitir que o usuário pesquise medicamentos pelo nome ou substância ativa
- Exibir informações completas, como nome, concentração e princípio ativo


# Alertas de Interações Medicamentosas

> Como usuário, quero ser alertado sobre possíveis interações medicamentosas que possam ocorrer entre dois ou mais fármacos para minha segurança.

- Informar automaticamente o usuário sobre possíveis interações medicamentosas entre os 2 fármacos escolhidos, incluindo orientações básicas de segurança
- Esse alerta deve ser disparado no momento que o usuário clicar no botão de verificar possível interação, retornando se há uma interação, e em caso de ter, informações detalhadas dessa interação, contendo possível gravidade, efeito e possível tempo até o início da interação ocorrer.

# Esse foi o essencial do nosso app até o momento, onde desenvolvemos a nossa base, futuramente pretendemos adicionar novas funcionalidades também, como por exemplo :

# Consulta de Bula dos Medicamentos

> Como usuário, quero ter acesso às bulas dos medicamentos que utilizo diretamente pelo MedicApp, para facilitar meu acesso à informação.

- Apresentar o conteúdo completo e atualizado da bula em formato PDF para o usuário

# Gestão de Consumo de Medicamentos

> Como usuário, quero poder registrar as doses e a posologia dos medicamentos que utilizo, para melhor acompanhar meus tratamentos

> Como usuário, quero receber notificações em horários pré-agendados por mim, para lembrar de tomar os medicamentos

- Mesmo que o medicamento não esteja disponível na nossa base de dados, devemos deixar o usuário cadastrar as notificações
- As notificações podem ser agendadas para qualquer horário

# Listagem de Genéricos

> Como usuário, quero visualizar possíveis alternativas para remédios que eu pesquisar, para entender qual melhor se encaixa no meu quadro/orçamento

- Apresentar medicamentos genéricos disponíveis para substituição, com comparações de preços e composição

# Personalização e Acessibilidade

> Como usuário com perda parcial da visão, desejo conseguir ampliar as fontes do aplicativo, para melhor visualizar as informações.

- Devemos dar a possibilidade de ampliação em 1.5x ou 2x para os usuários

> Como usuário com perda parcial de visão, desejo conseguir utilizar o aplicativo com o leitor de tela do dispositivo.

- Devemos possibilitar a utilização de leitores de tela em 90% das interações do aplicativo. Elevando para 100% em momentos de input do usuário.