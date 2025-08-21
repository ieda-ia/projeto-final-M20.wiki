

***

# Registro de Defeitos

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

***

## DF0001 - Parâmetro obrigatório faltando no JSON do payload

| **ID**                 | DF0001                                              |
|------------------------|-----------------------------------------------------|
| **Título**             | Parâmetro obrigatório faltando no JSON do payload   |
| **Testador**           | Ieda Flock                                          |
| **Data e Hora**        | 16/08/2025 15:45                                    |
| **Resultado Esperado** | Para gerar o treino personalizado devem ser enviados os parâmetros: nome do usuário, objetivo, nível e duração do treino. |
| **Resultado Atual**    | No JSON do payload para envio da requisição está faltando o parâmetro duração do treino. |
| **Evidências**         | ![alt](url)<img width="308" height="224" alt="image" src="https://github.com/user-attachments/assets/54d798f6-0c6a-41fc-a517-04924abe6edf" />                   |
| **Prioridade**         | Alta                                                |
| **Severidade**         | Alta                                                |
| **Informações sobre o Software** | Sistema completo com API REST para geração de treinos personalizados e frontend SPA integrado |
| **Rastreabilidade**    | C002                                                |
| **Status**             | Corrigido                                           |
|                        | Commit: 059947dfecec26bac89194d71d0f88622e988916    |

***

## DF0002 - Corrigindo comportamento da API

| **ID**                 | DF0002                                                              |
|------------------------|---------------------------------------------------------------------|
| **Título**             | Corrigindo comportamento da API                                     |
| **Testador**           | Ieda Flock                                                          |
| **Data e Hora**        | 15/08/2025 15:45                                                    |
| **Resultado Esperado** | Não deveria exigir nome do usuário ao somente calcular o IMC        |
| **Resultado Atual**    | Ao informar o peso, altura e idade deveria realizar o cálculo do IMC, porém está exigindo que seja preenchido o campo nomeUsuario |
| **Evidências**         |  ![alt](url)<img width="397" height="780" alt="image" src="https://github.com/user-attachments/assets/598e69fc-08e2-43a9-b836-e8fc0458a8db" />  |
| **Prioridade**         | Média                                                               |
| **Severidade**         | Média                                                               |
| **Informações sobre o Software** | Sistema completo com API REST para geração de treinos personalizados e frontend SPA integrado |
| **Rastreabilidade**    | C005                                                                |
| **Status**             | Corrigido                                                           |
|                        | Commit: 49c80c32981f2e136a224752e463269d39579efd                   |

***

## DF0003 - Status Error incorreto para erro no retorno da requisição

| **ID**                 | DF0003                                                                                        |
|------------------------|-----------------------------------------------------------------------------------------------|
| **Título**             | Status Error incorreto para erro no retorno da requisição                                     |
| **Testador**           | Ieda Flock                                                                                    |
| **Data e Hora**        | 16/08/2025 15:45                                                                              |
| **Resultado Esperado** | Quando não for informado parâmetros obrigatórios (peso, altura, idade) e não for solicitado treino personalizado, deve retornar o Status error 400 -- Dados inválidos |
| **Resultado Atual**    | Quando não é informado um dos campos obrigatórios citados, no envio do payload da requisição e não for informado TRUE para gerar o treino personalizado, está retornando o Status Error 500, quando deveria retornar 400. |
| **Evidências**         |  ![alt](url)<img width="372" height="337" alt="image" src="https://github.com/user-attachments/assets/cda60941-0c49-4c4b-83d4-f224d85f9db9" /> <img width="393" height="292" alt="image" src="https://github.com/user-attachments/assets/708292ac-a32d-4f57-a54b-7efd5d33e8b2" />                      |
| **Prioridade**         | Média                                                                                         |
| **Severidade**         | Média                                                                                         |
| **Informações sobre o Software** | Sistema completo com API REST para geração de treinos personalizados e frontend SPA integrado |
| **Rastreabilidade**    | C006                                                                                          |
| **Status**             | Corrigido                                                                                     |
|                        | Commit: 166339f04eefb8f30336f323fcea47488e65a12a                                             |
|                        | OBS: Para retornar o status code correto (400), quando preencher o teste no swagger deve-se colocar null no campo que não será enviado, assim o JSON é analisado da forma correta. |

***

## DF0004 - Propriedade duracaoTotal com valor null mesmo informando a duração do treino

| **ID**                 | DF0004                                              |
|------------------------|-----------------------------------------------------|
| **Título**             | Propriedade duracaoTotal com valor null mesmo informando a duração do treino |
| **Testador**           | Ieda Flock                                          |
| **Data e Hora**        | 19/08/2025 15:45                                    |
| **Resultado Esperado** | Para gerar o treino personalizado devem ser apresentado a duração total do treino no JSON do response body |
| **Resultado Atual**    | O valor da propriedade duracaoTotal está como null  |
| **Evidências**         | ![alt](url)<img width="305" height="355" alt="image" src="https://github.com/user-attachments/assets/319ef509-f8b1-42bd-8ad0-8cbc31e9737d" />                   |
| **Prioridade**         | Baixa                                               |
| **Severidade**         | Baixa                                               |
| **Informações sobre o Software** | Sistema completo com API REST para geração de treinos personalizados e frontend SPA integrado |
| **Rastreabilidade**    | C003                                                |
| **Status**             | Não Corrigido                                       |
|                        | Commit:                                             |

***



