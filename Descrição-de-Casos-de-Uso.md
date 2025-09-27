Identificação | CU-01
-- | --
Função | Permite   o usuário editar   informações do perfil
Atores | Leitor,   Escritor Independente, Editora
Pré-condição | O usuário   está logado no sistema.
Pós-condição | O perfil do   usuário é atualizado com as novas informações.
Fluxo   principal | 1. O usuário acessa a área de perfil.    2. O sistema exibe as informações atuais do perfil.    3. O usuário edita as informações (nome, e-mail, idade,   descrição).    4. O usuário salva as alterações.   5. O sistema valida os dados e atualiza o perfil.    6. O sistema exibe uma mensagem de sucesso.
Fluxo   Alternativo | 5a. Dados   inválidos: O sistema identifica dados incorretos e exibe uma mensagem de   erro, solicitando a correção.
Fluxo   Exceção | 5b. Falha na   conexão: O sistema não consegue salvar os dados devido a uma falha de   conexão e exibe uma mensagem de erro.

<br>

Identificação | CU-02
-- | --
Função | Permite que o usuário cadastre livro
Atores | Escritor Independente, Editora
Pré-condição | O ator (Escritor Independente ou Editora) está logado no sistema.
Pós-condição | Um novo livro é cadastrado no sistema.
Fluxo principal | 1. O ator acessa a funcionalidade de cadastro de livros. 2. O sistema exibe o formulário de cadastro. 3. O ator preenche os dados do livro (título, autor, editora, gênero, nº de páginas). 4. O ator envia o formulário. 5. O sistema verifica a unicidade do livro (título e autor). 6. O sistema cadastra o livro com as informações fornecidas. 7. O sistema exibe uma mensagem de sucesso.
Fluxo Alternativo | 5a. Livro duplicado: O sistema detecta um livro com o mesmo título e autor e exibe uma mensagem informando que o livro já existe.
Fluxo Exceção | 5b. Falha no cadastro: O sistema não consegue cadastrar o livro por um erro interno e exibe uma mensagem de erro.

<br>

Identificação | CU-03
-- | --
Função | Permite que os usuários criem Registros de Leitura
Atores | Leitor
Pré-condição | O leitor está logado no sistema e tem um livro selecionado.
Pós-condição | O progresso de leitura do livro é registrado.
Fluxo principal | 1. O leitor seleciona um livro. 2. O leitor escolhe registrar o progresso de leitura. 3. O sistema exibe opções para definir o status de leitura (lido, lendo, para ler) e as datas de início/término. 4. O leitor seleciona um status e preenche as datas. 5. O leitor salva o registro. 6. O sistema atualiza o status de leitura do livro para o leitor.
Fluxo Alternativo | 4a. Mudança de status: O leitor tenta mudar o status de "para ler" para "lido". O sistema impede a ação e solicita que o status seja alterado para "lendo" primeiro.
Fluxo Exceção | 5a. Falha ao salvar: O sistema não consegue salvar o registro de leitura e exibe uma mensagem de erro.

<br>

Identificação | CU-04
-- | --
Função | Permite que o usuário publique resenhas
Atores | Leitor
Pré-condição | O leitor está logado e tem um livro selecionado.
Pós-condição | O comentário ou a resenha é adicionado ao livro.
Fluxo principal | 1. O leitor seleciona um livro. 2. O leitor acessa a área de resenhas. 3. O sistema exibe a opção de adicionar um novo comentário ou resenha. 4. O leitor escreve o texto e atribui uma avaliação. 5. O leitor salva. 6. O sistema associa o resenha ao livro e ao perfil do leitor.
Fluxo Alternativo | 4a. Resenha de livro não lido: O leitor tenta escrever uma resenha para um livro com status diferente de "lido". O sistema impede a ação e exibe uma mensagem informando que apenas livros lidos podem ter resenhas.
Fluxo Exceção | 5a. Falha ao salvar: O sistema não consegue salvar o comentário ou resenha e exibe uma mensagem de erro.

<br>

Identificação | CU-05
-- | --
Função | Permite que o usuário escreva citações e comentários
Atores | Leitor
Pré-condição | O leitor está logado e tem um livro selecionado.
Pós-condição | A citação/comentário é adicionada ao livro e ao perfil do leitor.
Fluxo principal | 1. O leitor seleciona um livro. 2. O leitor acessa a área de citações/comentários. 3. O sistema exibe a opção de adicionar uma nova citação/comentário. 4. O leitor escreve o texto da citação/comentário e informa o número da página. 5. O leitor salva. 6. O sistema associa a citação/comentário ao livro e ao perfil do leitor.
Fluxo Alternativo | 4a. Citação/comentário sem livro: O leitor tenta salvar uma citação/comentário sem que ela esteja associada a um livro válido. O sistema impede a ação e solicita a referência ao livro.
Fluxo Exceção | 5a. Falha ao salvar: O sistema não consegue salvar a citação/comentário e exibe uma mensagem de erro.

<br>

Identificação | CU-06
-- | --
Função | Permite que o usuário faça login com e-mail e senha
Atores | Leitor, Escritor Independente, Editora
Pré-condição | O usuário não está logado no sistema.
Pós-condição | O usuário é autenticado e tem acesso ao sistema.
Fluxo principal | 1. O usuário acessa a página de login. 2. O usuário insere suas credenciais de login (e-mail e senha). 3. O sistema verifica as credenciais. 4. A autenticação é bem-sucedida. 5. O usuário é redirecionado para a página inicial logado.
Fluxo Alternativo | 3a. Credenciais inválidas: O sistema exibe uma mensagem de erro indicando credenciais incorretas. 3b. Tentativas excedidas: Após 5 tentativas de login sem sucesso, a conta é temporariamente bloqueada.
Fluxo Exceção | 5a. Falha na conexão: O sistema não consegue se conectar com o serviço de autenticação e exibe uma mensagem de erro.

<br>

Identificação | CU-07
-- | --
Função | Permite que o usuário (leitor) crie seu perfil
Atores | Leitor
Pré-condição | O usuário não está cadastrado no sistema.
Pós-condição | O usuário é autenticado e tem acesso ao sistema.
Fluxo principal | 1. O usuário acessa a página de cadastro. 2. O usuário insere suas informações pessoais para cadastro (Nome, Data de Nascimento, E-mail e Senha). 3. O administrador verifica as credenciais. 4. A autenticação é bem-sucedida. 5. O usuário é redirecionado para a página inicial logado.
Fluxo Alternativo | 3a. Credenciais inválidas: O sistema exibe uma mensagem de erro indicando credenciais incorretas.
Fluxo Exceção | 5a. Falha na conexão: O sistema não consegue se conectar com o serviço de autenticação e exibe uma mensagem de erro.

<br>

Identificação | CU-08
-- | --
Função | Permite que o usuário (publicador) crie seu perfil
Atores | Escritor Independente, Editora
Pré-condição | O usuário não está cadastrado no sistema.
Pós-condição | O usuário é autenticado e tem acesso ao sistema.
Fluxo principal | 1. O usuário acessa a página de cadastro. 2. O usuário insere suas informações corporativas para cadastro (Nome, CNPJ, E-mail corporativo e Senha). 3. O administrador verifica as credenciais. 4. A autenticação é bem-sucedida. 5. O usuário é redirecionado para a página inicial logado.
Fluxo Alternativo | 3a. Credenciais inválidas: O sistema exibe uma mensagem de erro indicando credenciais incorretas.
Fluxo Exceção | 5a. Falha na conexão: O sistema não consegue se conectar com o serviço de autenticação e exibe uma mensagem de erro.

<br>

Identificação | CU-09
-- | --
Função | Permite que o usuário (leitor) veja suas estatísticas de leitura
Atores | Leitor
Pré-condição | O ator está logado no sistema e existem dados de leitura para serem exibidos.
Pós-condição | As estatísticas de leitura dos livros são exibidas.
Fluxo principal | 1. O ator acessa a área de estatísticas. 2. O sistema busca os dados relevantes de leitura. 3. O sistema exibe as informações de forma visual (gráficos, tabelas).
Fluxo Alternativo | 2a. Dados não encontrados: Se não houver dados de leitura, o sistema exibe uma mensagem informativa, como "Nenhum dado disponível ainda".
Fluxo Exceção | 3a. Falha na busca dos dados: O sistema não consegue buscar os dados e exibe uma mensagem de erro.

<br>

Identificação | CU-10
-- | --
Função | Permite que o usuário (publicador) veja seus relatórios de engajamento
Atores | Escritor Independente, Editora
Pré-condição | O ator está logado no sistema e existem dados de engajamento para serem exibidos.
Pós-condição | Os relatórios de engajamento dos livros são exibidos.
Fluxo principal | 1. O ator acessa a área de relatórios. 2. O sistema busca os dados relevantes de engajamento. 3. O sistema exibe as informações de forma visual (gráficos, tabelas).
Fluxo Alternativo | 2a. Dados não encontrados: Se não houver dados de leitura/engajamento, o sistema exibe uma mensagem informativa, como "Nenhum dado disponível ainda".
Fluxo Exceção | 3a. Falha na busca dos dados: O sistema não consegue buscar os dados e exibe uma mensagem de erro.

<br>

Identificação | CU-11
-- | --
Função | Permite que usuário (leitor) organize seu perfil
Atores | Leitor
Pré-condição | O leitor está logado e possui leituras, comentários, resenhas ou citações cadastradas.
Pós-condição | O conteúdo do leitor é exibido de forma organizada de acordo com os critérios de busca ou filtro.
Fluxo principal | 1. O leitor acessa a área de organização. 2. O leitor insere um termo de pesquisa ou seleciona um filtro (por título, autor ou status de leitura). 3. O sistema aplica o critério de busca/filtro e exibe a lista de resultados.
Fluxo Alternativo | 3a. Nenhuma correspondência: O sistema não encontra resultados para a busca/filtro e exibe uma mensagem "Nenhum resultado encontrado".
Fluxo Exceção | 3b. Falha na busca: O sistema não consegue realizar a pesquisa e exibe uma mensagem de erro.

<br>

Identificação | CU-12
-- | --
Função | Administrador do Sistema atribui cargos a novos perfis
Atores | Administrador do sistema
Pré-condição | O administrador tem acesso à área de gestão de perfis.
Pós-condição | O perfil do usuário é verificado como Editora ou Escritor Independente
Fluxo principal | 1. O administrador acessa a lista de solicitações de perfis. 2. O administrador seleciona o perfil do usuário. 3. O administrador verifica a documentação ou informações fornecidas. 4. O administrador aprova e atribui o novo perfil ao usuário. 5. O sistema atualiza o perfil do usuário e envia uma notificação de sucesso.
Fluxo Alternativo | 4a. Rejeição da solicitação: O administrador rejeita a solicitação e o sistema envia uma notificação ao usuário explicando o motivo.
Fluxo Exceção | 4b. Falha na atribuição: O sistema não consegue alterar o perfil do usuário devido a um erro e exibe uma mensagem de falha.


