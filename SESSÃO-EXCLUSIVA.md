### CASOS DE USO
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/casoDeUso_1.jpeg)

![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/casoDeUso_2.jpeg)


Descrição de cenário – Solicitar Coleta

|Elemento de Formulário   |Descrição   |
|---|---|
|Ator(es) | Primário: Pessoa Física e/ou pessoa jurídica |
|Prioridade  |Alta   |
|Risco  |Médio (se a pessoa informar o endereço errado a coleta não ocorre).   |
|Acionador  |Um cliente deseja agendar uma coleta.   |
|Pré-condições   |O cliente deve ter um endereço físico e material disponível para coleta.  |
|Pós-condições   |Uma coleta foi agendada para o dia e horário especificado pelo cliente no endereço informado.   |
|Requisitos não funcionais   |- Horários simultâneos no mesmo dia. <br /> - Segurança da Web. <br /> - Tempo máximo de busca por horários e dias disponíveis.|

Descrição do Cenário - Estimar tempo

|Elemento de Formulário   |Descrição   |
|---|---|
|Ator(es) | Ator(es)	Primário: Transportadora<br/> Secundário: Caçambeiro|
|Prioridade  |Alta   |
|Risco  |Alto (se for estimado o tempo errado pode haver atraso nas demais coletas).   |
|Acionador  |Data e horário para realizar a solicitação da coleta agendada. |
|Pré-condições   |Deve ter uma coleta agendada e caçamba disponível para o horário.  |
|Pós-condições   |Realiza o cálculo de trajeto km/h e rota; disponibiliza essa estimativa para o cliente e transportadora e realiza a coleta.  |
|Requisitos não funcionais   |- Comunicação entre as plataformas (Caçambeiro e Transportadora). <br/> - Segurança da Web.|

Diagrama de Classe de Domínio

![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/diagrama.jpeg)