Baseado na ISO-29119-3. 

## **1. Épico e Estimativa Geral de Esforço em Testes**

Validar o fluxo completo de reservas de mesas (API), verificando se está de acordo com as regras de negócio, restrições, mensagens e disponibilidade.

- Testar a API de reservas, incluindo todos os endpoints e regras de validação.
- Testar a aplicação web que consome a API, cobrindo campos obrigatórios, mensagens, seletor de datas e fluxo de confirmação.
- Validar integração da API com Aplicação Web.


## **2. User Stories** 

|**Código**|**Descrição**|**Esforço**|
| :-: | :-: | :-: |
|US01|Usuário - Cadastrar uma reserva|Médio|
|US02|Admin - Acessar painel logado para visualizar reservas cadastradas|Médio|


## **3. Condições de Teste e Camadas**

**US01 – Cadastro de reserva**

|**ID**|**Condição**|**Resultado Esperado**|**Camada**|
| :-: | :-: | :-: | :-: |
|CT01|Realizar reserva para o dia atual com dados válidos|Reserva criada com status 201, mensagem de confirmação exibida e dados retornados|WEB, API|
|CT02|Realizar reserva para data futura com dados válidos|Reserva criada com status 201, mensagem de confirmação exibida e dados retornados|WEB, API|
|CT03|Tentar criar reserva com CPF que já possui reserva ativa|Reserva não criada com status 409 e mensagem informando que já tem reserva ativa|WEB, API|
|CT04|Criar reserva para uma data já preenchida com 5 reservas|Reserva não criada com status 422, data bloqueada no seletor e mensagem de indisponibilidade|WEB, API|
|CT05|Informar CPF inválido no cadastro|Reserva não criada com status 400 e mensagem de erro exibida|WEB, API|
|CT06|Deixar campo Nome completo vazio|Reserva não criada com status 400 e mensagem de erro exibida|WEB, API|
|CT07|Deixar campo Celular vazio|Reserva não criada com status 400 e mensagem de erro exibida|WEB, API|
|CT08|Informar quantidade de pessoas inferior a 1 ou superior a 4|Reserva não criada com status 400 e mensagem de valor inválido exibida|WEB, API|
|CT09|Deixar campo Data da reserva vazio|Reserva não criada com status 400 e mensagem de campo obrigatório exibida|WEB, API|
|CT10|Seletor de datas deve exibir mesas disponíveis para a data escolhida|Quantidade de mesas restantes exibida corretamente|WEB|
|CT11|Datas sem mesas disponíveis devem estar desabilitadas no seletor|Datas bloqueadas e marcadas como indisponíveis|WEB|


**US02 – Gerenciar reservas (Administrador)**

|**ID**|**Condição**|**Resultado Esperado**|**Camada**|
| :-: | :-: | :-: | :-: |
|CT01|Fazer login com credenciais válidas|Acesso concedido com status 200 ao painel administrativo e token JWT retornado|WEB, API|
|CT02|Fazer login com credenciais inválidas|Acesso negado com status 401 e  mensagem de erro exibida|WEB, API|
|CT03|Consultar relatório de reservas do dia |Lista exibida contendo data, nome, CPF e quantidade de pessoas com reservas para data = hoje|WEB, API|
|CT04|Consultar relatório de todas reservas|Lista exibida contendo data, nome, CPF e quantidade de pessoas com reservas ativas e reservas expiradas|WEB, API|
|CT05|Consultar relatório de reservas ativas|Lista exibida contendo data, nome, CPF e quantidade de pessoas com reservas para para datas >= hoje|WEB, API|
|CT06|Consultar relatório de reservas expiradas|Lista exibida contendo data, nome, CPF e quantidade de pessoas com reservas para para datas < hoje|WEB, API|
|CT07|Box de destaques no Admin (Reservas Hoje, Total Reservas, Top 3 datas com mais reservas)|*Reservas Hoje*: Deve mostrar a quantidade de reservas do dia<br>*Total Reservas*: Deve mostrar a quantidade todas de reservas cadastradas<br>*Top 3*: Deve mostrar as 3 datas com mais reservas|WEB, API|


## **4. Missões de Teste Exploratório**

- **Missão 1:** \
  **Explore** o fluxo de cadastro de reserva na Web\
  **Com** combinações variadas de datas, CPFs e limites de mesas\
  **Para** identificar falhas no comportamento do sistema diante de entradas inválidas
- **Missão 2:** \
  **Explore** os endpoints da API de reservas\
  **Com** envio de dados inválidos, formatos inesperados e campos ausentes\
  **Para** validação do backend e o tratamento de erros
- **Missão 3:** \
  **Explore** o fluxo de login e navegação no painel administrativo\
  **Com** uso de credenciais válidas e inválidas\
  **Para** verificar controle de acesso, mensagens de erro e consistência na apresentação dos dados


## **5. Testes Não-Funcionais**


|**Tipo**|**Teste**|**Resultado Esperado**|
| :- | :- | :- |
||||

## **6. Automação de Testes**

**US01 – Cadastro de reserva**
|**ID**|**Condição**|**Resultado Esperado**|**Camada**|
| :- | :- | :- | :- |
|AT01|Criar reserva com data de hoje e dados válidos|Reserva realizada com sucesso|API, Web|
|AT02|Criar reserva com data futura e dados válidos|Reserva realizada com sucesso|API, Web|
|AT03|Tentar criar reserva com CPF que já possui reserva ativa|Erro|API, Web|
|AT04|Tentar criar reserva para uma data que já preenchida com 5 reservas|Erro|API, Web|
|AT05|Tentar criar reserva com CPF inválido|Erro|API, Web|
|AT06|Tentar criar reserva sem nome|Erro|API, Web|
|AT07|Tentar criar reserva sem cpf|Erro|API, Web|
|AT08|Tentar criar reserva sem celular|Erro|API, Web|
|AT09|Tentar criar reserva sem passar quantidade de pessoas|Erro|API, Web|
|AT10|Tentar criar reserva com quantidade de pessoas < 1 ou > 4 |Erro|API, Web|
|AT11|Tentar criar reserva sem data|Erro|API, Web|

**US02 – Gerenciar reservas (Administrador)**
|**ID**|**Condição**|**Resultado Esperado**|**Camada**|
| :- | :- | :- | :- |
|AT01|Fazer login com credenciais válidas|Sucesso|API, Web|
|AT02|Fazer login com credenciais inválidas|Erro|API, Web|
|AT03|Ao entrar no painel com credenciais válidas, deve mostrar a lista de reservas do dia|Sucesso, com listagem de reservas do dia atual|API, WEB|


## **7. Mapeamento dos Dados de Teste**

|**Dado**|**Tipo**|**Responsável**|**Status**|
| :- | :- | :- | :- |
|||||

## **8. Defeitos Conhecidos**

**US01 – Cadastro de reserva**

|**ID**|**Defeito**|**Camada**|
| :- | :- | :- |
|DC01|Seletor de datas não está exibindo mesas disponíveis para a data escolhida|Web|

**US02 – Gerenciar reservas (Administrador)**

|**ID**|**Defeito**|**Camada**|
| :- | :- | :- |
|DC01(CT04)|Destaque “Total Reservas” - Deve ser Total Reservas Ativas e mostrar o total de reservas ativas (hoje está retornando total geral - Ativas + Expiradas)|Web|
|DC02(CT07)|Destaque “ Top 3 datas com Mais Reservas” não está apresentando as datas|Web|




