##Sobre a Gestão de Requisitos
O propósito do processo Gerência de Requisitos é gerenciar os requisitos do produto e dos componentes do produto do projeto e identificar inconsistências entre os requisitos, os planos do projeto e os produtos de trabalho do projeto.

##1	Motivação e Propósito do Sistema 
O setor pedagógico do curso de Sistemas de Informação do IFES (Instituto Federal de Educação, Ciência e Tecnologia do Espírito Santo), assim como outros setores do Campus, utiliza o sistema acadêmico Q-Acadêmico para acompanhamento dos dados dos alunos. O setor pedagógico necessita frequentemente gerar relatórios sobre os perfis dos alunos, mas o sistema, que é desenvolvido pela empresa Qualidata, não gera esses relatórios automaticamente. O setor consegue somente exportar dados dos alunos em formato CSV (separado por virgulas). A partir desses dados, o setor prepara manipula os dados, os coloca em planilhas e gera gráficos para analise e acompanhamento pedagógico dos alunos.

Os integrantes desse projeto então perceberam que seria possível desenvolver sistema que importasse esses dados exportados do sistema Q-Acadêmico e gerasse os relatórios necessários automaticamente. Os relatórios poderiam contribuir para encontrar padrões nos dados e gerar informações que auxiliem o setor pedagógico a planejar e executar politicas de acompanhamento que podem até evitar evasão de alunos do curso.

O sistema também poderia ser utilizado pelo Coordenador do curso e setores pedagógicos de outros cursos.

##2	Personas
descrever os personas de tal forma que descreva as necessidades do usuário pelo sistema.

##3	Minimundo 
descrição breve sobre o sistema 

##4	Requisitos de Usuários
###4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | EU, COMO  **QUEM**, QUERO/GOSTARIA/DEVO/POSSO **O QUE**, PARA QUE/DE/PARA **PORQUE/RESULTADO**. | Must | 2 |
| RF02 | EU, COMO cliente, POSSO acessar o acerto da locadora PARA QUE consiga ver os filmes disponíveis antes de sair de casa. | Should | 3 |

###4.2	Requisitos Não Funcionais
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | A entrada de dados de efetuar locação pelo atendente deverá ser realizada em no máximo 30 segundos | Must | 2 | Facilidade de Operação | Funcionalidade |
| RNF02 | O tempo de resposta de efetuar locação dever ser de no máximo 2 segundos a partir da entrada correta de dados | Should | 3 | Eficincia de Tempo | Funcionalidade |

###4.3	Regras de Negócio
| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente. | Must |
| RN02 | Clientes em atraso não podem efetuar nem locações nem reservas. | Should |