## Lista de Processos de Negócio

Tipo de Processo | Descrição
-- | --
Negócio | - Cadastro de livros pelas editoras e escritores   independentes;<br> - Cadastro de   perfil (editoras, escritores independentes);<br>- Login;   <br>- Criar citação e comentário;<br>   - Criar resenha;<br>   - Editar   citação ou comentário;<br>   - Editar   resenha;
Apoio | - Atualizar   cadastro de livros pelas editoras e escritores independentes;
Gestão | - Visualizar   relatórios de engajamento pelas editoras e escritores independentes;<br>   - Visualizar   estatísticas de leitura pelos leitores</br>

## Modelagem dos Processos de Negócio
* Cadastro de livros pelas editoras e escritores independentes

<img width="820" height="731" alt="image" src="https://github.com/user-attachments/assets/9b4fba1f-c649-44cf-a04b-c2d4df18e388" />

* Criar citação e comentário

<img width="900" height="638" alt="image" src="https://github.com/user-attachments/assets/34b79b2c-13bb-4244-8d0b-02a7a867ec83" />

* Criar resenha

<img width="663" height="797" alt="image" src="https://github.com/user-attachments/assets/ae5a9a41-fbaa-41b9-8883-76001113e38a" />

## Processos de Negócio vs Casos de Uso
Processo | Casos de Uso
-- | --
Cadastro de livros pelas editoras e escritores   independentes; | CU-02 –   Cadastro de livros
Cadastro de   perfil (editoras, escritores independentes); | CU-07 –   Cadastro de Leitor   CU-08 –   Cadastro Publicador
Login; | CU-06 – Fazer   login
Criar citação e comentário; | CU-05 –   Gerenciar comentários e citações
Criar resenha; | CU-04 –   Gerenciar resenha
Editar   citação ou comentário; | CU-05 –   Gerenciar comentários e citações
Editar   resenha; |  
Atualizar   cadastro de livros pelas editoras e escritores independentes; | CU-04-Gerenciar   resenha
Visualizar   relatórios de engajamento pelas editoras e escritores independentes; | CU-10 –   Visualizar Relatórios de Engajamento
Visualizar   estatísticas de leitura pelos leitores | CU-09-   Visualizar estatísticas de leitura

## Processo Vs Regras de Negócio

Processo | Regras de Negócio
-- | --
Cadastro de livros pelas editoras e escritores   independentes; | RN1.0 –   Unicidade do Livro
Cadastro de   perfil (editoras, escritores independentes); | RN6.0 –   Restrição de Perfil
Login; |  
Criar citação e comentário; | RN2.0 –   Relacionamento entre Citações e Livros
Criar resenha; | RN5.0 –   Integridade dos dados de leitura
Editar   citação ou comentário; | RN2.0 –   Relacionamento entre Citações e Livros   RN4.0 –   Visibilidade de Conteúdo
Editar   resenha; | RN5.0 – Integridade   dos dados de leitura   RN3.0 -   Status de Leitura   RN4.0 –   Visibilidade de Conteúdo
Atualizar   cadastro de livros pelas editoras e escritores independentes; | RN1.0 –   Unicidade do Livro
Visualizar   relatórios de engajamento pelas editoras e escritores independentes; |  
Visualizar   estatísticas de leitura pelos leitores |  



