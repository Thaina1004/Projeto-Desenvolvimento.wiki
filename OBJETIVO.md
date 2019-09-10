Arquitetura inicial para o desenvolvimento do software.

Caso de uso - Cliente e ECOR.
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/clienteeEcor.jfif)

Caso de uso - Cliente e Transportadora
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/clienteetransportadora.jpg)

Caso de uso - Produção
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/producao.jpg)

Caso de uso -  Parcerias e Investimentos
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/parcerias.jpg)

Descrição de cenário – Solicitar Coleta (Cliente e ECOR)

|Elemento de Formulário   |Descrição   |
|---|---|
|Ator(es) | Primário: Pessoa Física e/ou pessoa jurídica (sistema de uma indústria).  <br />Secundário: Empresa ECOR |
|Prioridade  |Alta   |
|Risco  |Médio (se a pessoa informar o endereço errado a coleta não ocorre).   |
|Acionador  |Um cliente deseja agendar uma coleta.   |
|Pré-condições   |O cliente deve ter um endereço físico.  |
|Pós-condições   |Uma coleta foi agendada para o dia e horário especificado pelo cliente no endereço informado.   |
|Requisitos não funcionais   |- Horários simultâneos no mesmo dia. <br /> - Segurança da Web. <br /> - Tempo máximo de busca por horários e dias disponíveis.|

Descrição do Cenário - Solicitar Coleta  

|Fluxo Principal <br />de eventos   |1: O caso de uso começa quando o cliente solicita uma coleta. <br/>2: O cliente insere o seu endereço. <br/>2.1: O sistema confere se aquele é um endereço real pelo CEP.<br/> 2.2: O sistema registra o endereço e cria uma conta para aquele cliente. <br/>3: O cliente insere o dia que ele prefere para ser realizado a coleta. <br/>3.1: O sistema confere se aquele dia tem horários disponíveis e apresenta os horários. <br/>3.2: O cliente escolhe um horário disponível. <br/>3.3: O sistema notifica o cliente dos detalhes da coleta. <br/>3.4: O cliente confirma os dados. <br/>4: O caso de uso termina.|
|---|---|

DIAGRAMA DE CLASSE
![](https://github.com/Thaina1004/Projeto-Desenvolvimento/blob/master/diagramadeclasses.jfif)
