## Diagrama
<img width="940" height="919" alt="image" src="https://github.com/user-attachments/assets/0f62370b-1273-4826-9548-6ed627d82124" />

## Rastreabilidade das Classes Conceituais

Classe | Atributos | Requisitos Funcionais | Casos de Uso
-- | -- | -- | --
Anotação | Frase, número   de páginas | RF8 | UC05
Estatística | Quantidade de   livros lidos, lendo, para ler, anotações, resenhas, número de páginas lidas | RF5 | UC09
Relatório | Livros,   quantidade de livros lidos, lendo, para ler, anotações, resenhas e média das   resenhas | RF3 | UC10
Resenha | Frase, número   de páginas, avaliação | RF7 | UC04
Leitor | Nome,   sobrenome, idade, e-mail, descrição, senha | RF4 | UC07
Publicador | Nome, e-mail,   CNPJ, senha | RF2 | UC08
Livro | Nome, ano,   autor, edição, editora, idioma, número de páginas | RF1 | UC02

## Relacionamento entre Classes e Regras de Negócio

Relacionamento | Multiplicidade | Regra de Negócio
-- | -- | --
Leitor - Anotação | Um leitor   pode fazer várias anotações | RN2
Leitor -   Estatística | Um leitor   pode acessar uma estatística | RN5
Leitor –   Resenha | Um leitor   pode fazer várias resenhas | RN5
Leitor -   Livro | Um leitor   pode ler vários livros | RN3
Estatística -   Anotação | Uma   estatística pode ter várias anotações | RN5
Estatística -   Resenha | Uma   estatística pode ter várias resenhas | RN5
Relatório -   Anotação | Um relatório   pode ter várias anotações | RN2
Relatório -   Resenha | Um relatório   pode ter várias resenhas | RN5
Publicador -   Relatório | Um publicador   pode acessar vários relatórios | RN6
Publicador -   Livro | Um publicador   pode publicar vários livros | RN6
Livro -   Resenha | Um livro pode   ter várias resenhas | RN5
