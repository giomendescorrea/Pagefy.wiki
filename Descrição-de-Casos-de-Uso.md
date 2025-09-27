Identificação | CU-01
-- | --
Função | Permite   o usuário editar   informações do perfil
Atores | Leitor,   Escritor Independente, Editora
Pré-condição | O usuário   está logado no sistema.
Pós-condição | O perfil do   usuário é atualizado com as novas informações.
Fluxo   principal | 1. O usuário acessa a área de perfil.    2. O sistema exibe as informações atuais do perfil.    3. O usuário edita as informações (nome, e-mail, idade,   descrição).    4. O usuário salva as alterações.   5. O sistema valida os dados e atualiza o perfil.    6. O sistema exibe uma mensagem de sucesso.
Fluxo   Alternativo | 5a. Dados   inválidos: O sistema identifica dados incorretos e exibe uma mensagem de   erro, solicitando a correção.
Fluxo   Exceção | 5b. Falha na   conexão: O sistema não consegue salvar os dados devido a uma falha de   conexão e exibe uma mensagem de erro.




