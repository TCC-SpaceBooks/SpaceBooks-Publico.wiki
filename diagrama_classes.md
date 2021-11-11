# Diagrama de Classes - SpaceBooks

[[imagens/Diagrama de Classes.png]]

## Classe Usuario
Esta classe representa um usuário do sistema, com seus atributos como o nome, o email, data de nascimento, entre outros dados. 

## Classe Livro
Representa cada livro adicionado ao sistema, com os atributos título, sinopse, ano de publicação, link, gênero, autores e capa.

## Classe Genero
A classe Genero representa o gênero de um livro e se relaciona apenas com a classe Livro. Para identificá-la é preciso do atributo nome. 

## Classe Autor
Utilizamos a classe Autor para representar um autor de um livro. Um Livro pode ser escrito por diversos Autores, e um autor pode escrever diversos livros.

## Classe Tag
A classe Tag representa as tags de um livro. Para identificá-la é preciso do atributo nome. É usada para relacionar livros com temas parecidos, mesmos autores, tema semelhante, entre outros.

## Classe Meta
A classe Meta representa uma meta de leitura adicionada pelo usuário. Ela se relaciona apenas com a classe Usuario.

## Classe Lista
Essa classe representa uma Lista, que é uma maneira que o Usuário têm de organizar suas leituras no sistema. O atributo tipo é utilizado para diferenciar qual é a lista (“Favoritos”, “Quero Ler”, “Lendo” e “Lidos”), e o atributo usuário identifica a qual usuário essa Lista pertence.

## Classe Postagem
A classe Postagem representa uma postagem feita por um usuário no sistema. Ela se relaciona com a classe Usuário.

## Classe Comentario
A classe Comentário representa um comentário deixado por um Usuario em uma Postagem. Ela é uma subclasse de postagem.

## Classe Avaliacao
A classe Avaliacao herda os mesmos atributos da classe Postagem, entretanto, se diferencia pelo atributo nota - dada pelo usuário de acordo com sua experiência durante a leitura.