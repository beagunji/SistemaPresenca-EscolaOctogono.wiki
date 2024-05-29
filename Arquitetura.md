## Definição da Arquitetura
A definição da arquitetura em um projeto de software é de extrema importância, pois estabelece as bases para o desenvolvimento de um sistema que seja escalável, flexível e de fácil manutenção. Uma arquitetura bem definida proporciona uma estrutura clara para o desenvolvimento de novos recursos.

## Arquitetura de Microserviços
A arquitetura de Microserviços é uma abordagem de desenvolvimento de software na qual um aplicativo é composto por vários serviços independentes e autônomos, cada um executando uma função específica e comunicando-se entre si por meio de APIs.

A escolha da arquitetura de Microserviços para o sistema de controle de presenças da Escola foi feita por cada funcionalidade do sistema, como registro de faltas, geração de relatórios e notificações, pode ser desenvolvida, implantada e escalada de forma independente.

## Componentes Principais
Para o sistema de controle de presença da Escola Octógono, os principais componentes incluem:
* Serviços de Registro de Faltas: Encarregado de receber as solicitações de registro de faltas dos professores, validando e processando essas informações atualizando o banco de dados com os registros de presença dos alunos.
* Serviço de Geração de Relatórios: Responsável por receber as solicitações de geração de relatórios de faltas.
* Serviço de Notificações: Encarregado de monitorar o banco de dados em busca de alunos com faltas excessivas, gerar e enviar notificações por e-mail para os pais ou responsáveis.

## Diagrama de Microserviços


![image](https://github.com/beagunji/SistemaPresenca-EscolaOctogono/assets/110856820/09f1aa64-267e-4171-bf49-a2a8ed906e43)
