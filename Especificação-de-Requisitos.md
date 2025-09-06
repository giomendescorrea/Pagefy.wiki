# Stakeholders

* Escritor Independente - Cadastrar seus livros independentes para serem lidos
* Leitor - Cadastrar as leituras realizadas com estatísticas de leitura
* Editoras - Cadastrar os livros da editora

# Requisitos Funcionais (RF)

* RF1.0 - Cadastro e Gestão de Livros 
> O sistema deve permitir que os escritores independentes e editoras cadastrem livros, indicando o título, autor, editora, gênero, e número de páginas.
* RF2.0 - Perfil para Stakeholders
> O sistema deve permitir que escritores independentes e editoras visualizem avaliações dos livros cadastrados
* RF3.0 – Relatórios de Engajamento
> O sistema deve permitir que escritores independentes e editoras visualizem relatórios de engajamento.
* RF4.0 - Perfil de leitor 
> O sistema deve permitir que o usuário crie e edite um perfil, com informações básicas (nome, e-mail, idade e uma breve descrição).
* RF5.0 – Estatística de Leitura
> O sistema deve permitir que o leitor visualize suas estatísticas de leitura.
* RF6.0 - Registro de Leitura
> O sistema deve permitir que o leitor registre o progresso da leitura de um livro, como data de início e término, status de leitura (lido, lendo, para ler).
* RF7.0 - Comentários e Resenhas
> O sistema deve permitir que o leitor escreva comentários e resenhas detalhadas para cada livro, atribuindo também uma avaliação com uma nota de 0 à 5.
* RF8.0 - Registro de Citações
> O sistema deve permitir que o leitor adicione, visualize e gerencie citações de livros de forma separada dos comentários e resenhas. Cada citação deve ter o texto da citação e o número da página (ou equivalente).
* RF9.0 - Organização de Conteúdo
> O sistema deve fornecer um espaço para o leitor organizar e pesquisar suas leituras, comentários, resenhas e citações, permitindo filtrar por título, autor ou status de leitura.
* RF10.0 - Cadastro de Usuários
> O sistema deve permitir o cadastro de usuários.
* RF11.0 - Login de Usuários
> O sistema deve permitir o login de usuários com autenticação segura.


# 6. Requisitos Não Funcionais (RNF)
* RNF1.0 – Usabilidade
> 1. A interface deve destacar de forma visível e organizada as principais funcionalidades — cadastrar leitura, adicionar citação e buscar livros — para que o usuário as encontre facilmente.
> 2. As telas devem exibir apenas os elementos necessários para o cumprimento da tarefa principal do usuário, limitando o número de botões visíveis a no máximo 5 por tela e evitando textos ou gráficos que não contribuam diretamente para a funcionalidade." .
> 3. Cada ação principal deve ser concluída em no máximo três cliques.
> 4. A navegação deve ser adaptada aos perfis de usuários definidos neste documentos (leitor, escritor, editora), garantindo acessibilidade e usabilidade adequada.
* RNF2.0 – Desempenho
> 1. A página inicial deve carregar em até dois segundos em uma conexão padrão de 10 Mbps.
> 2. Listagens de livros e citações, bem como buscas, devem ser concluídas em até três segundos, mesmo com 10.000 registros cadastrados.
> 3. O sistema deve suportar até 100 usuários conectados simultaneamente sem lentidão perceptível.
* RNF3.0 – Segurança
> 1. O acesso deve ser controlado por login e senha.
> 2. As sessões devem expirar automaticamente após 30 minutos de inatividade.
> 3. O usuário pode errar no máximo cinco vezes ao tentar logar antes de ter a conta bloqueada temporariamente.
> 4. Cada usuário só poderá acessar e modificar seus próprios dados.
* RNF4.0 – Confiabilidade
> 1. O sistema deve estar disponível pelo menos 99% do tempo no mês.
> 2. Backups automáticos devem ser realizados diariamente e mantidos por 30 dias.
> 3. Em caso de falha, os dados devem ser recuperados em até uma hora.
> 4. Todas as ações críticas (login, alteração e exclusão de dados) devem ser registradas em logs de auditoria.
* RNF5.0 – Portabilidade
> 1. A aplicação deve ser compatível com os navegadores Chrome (90+), Firefox (80+), Safari (13+) e Edge (90+).
> 2. A interface deve ser responsiva, funcionando corretamente em telas de smartphones e desktops.
> 3. O sistema deve apresentar experiência de uso consistente em Windows, macOS, Android e iOS.
* RNF6.0 – Manutenibilidade
> 1. O código deve seguir uma arquitetura modular em camadas, como o padrão MVC, garantindo baixo acoplamento entre os módulos.
> 2. A documentação técnica deve incluir descrição das APIs, diagramas de arquitetura e instruções de implantação.
> 3. Atualizações do sistema devem ser aplicadas em no máximo 15 minutos de indisponibilidade.

# 7. Restrições Técnicas 
* RT1.0 – Linguagem e Framework
> O desenvolvimento do frontend será feito em JavaScript utilizando o framework React, garantindo uma interface dinâmica, responsiva e de fácil manutenção.
* RT2.0 – Backend
> A aplicação utilizará os serviços do Firebase (Authentication, Firestore, Functions e Hosting) para autenticação, persistência de dados, regras de segurança e lógica de negócios no servidor, garantindo escalabilidade e simplicidade na integração com o frontend.
* RT3.0 – Banco de Dados
> O banco de dados utilizado será o Cloud Firestore do Firebase, que oferece armazenamento em nuvem NoSQL, escalabilidade automática e sincronização em tempo real entre usuários e dispositivos.
* RT4.0 – Hospedagem e Cloud
> O sistema será hospedado diretamente no Firebase Hosting, que fornece deploy rápido, HTTPS automático e integração nativa com React e Firestore. Caso necessário, poderá ser integrado a outros serviços do Google Cloud para armazenamento de imagens ou processamento adicional.
# 8. Regras de Negócio
* RN1.0 – Unicidade do Livro
> Cada livro cadastrado no sistema deve ser único. O sistema deve verificar e impedir o registro de um livro que possua o mesmo título e autor de outro já existente, exceto quando se tratar de uma edição diferente do mesmo livro. (Relacionado a RF1.0)
* RN2.0 – Relacionamento entre Citações e Livros
> Toda citação deve estar associada a um único livro. Não será permitido cadastrar ou salvar uma citação sem que haja uma referência válida ao livro correspondente. (Relacionado a RF6.0)
* RN3.0 – Status de Leitura
> Cada usuário pode atribuir apenas um status de leitura a cada livro (lido, lendo ou para ler). A mudança de status deve seguir uma lógica definida: por exemplo, um livro não pode passar diretamente de “para ler” para “lido” sem antes estar marcado como “lendo”. (Relacionado a RF4.0)
* RN4.0 – Visibilidade de Conteúdo
> Por padrão, todos os conteúdos criados pelo usuário — como comentários, resenhas e citações — devem ser privados. O usuário poderá optar por tornar essas informações públicas, mas apenas mediante ação explícita. (Relacionado a RF5.0 e RF6.0)
* RN5.0 – Integridade dos Dados de Leitura
> O sistema deve garantir que uma resenha só possa ser escrita para livros que tenham o status de “lido”. Nenhuma resenha poderá ser associada a livros ainda não concluídos. (Relacionado a RF5.0)
* RN6.0 – Restrições de Perfil
> Os perfis de “Escritor Independente” e “Editora” só poderão ser atribuídos mediante processo de verificação ou solicitação formal. Esses perfis não poderão ser selecionados livremente durante o cadastro do usuário. (Relacionado a RF2.0)