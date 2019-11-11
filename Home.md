# Explicação das Marcações
### Esta wiki foi criada com intuito de passar o conhecimento de como esta landing page foi feita, para que assim, possamos criar projetos semelhantes em um futuro próximo.

## Head
![imagem do header em marcação HTML](https://i.imgur.com/UiNw3Y8.png )

É um container que colocamos as informações iniciais do site.

 - `<meta charset = "utf-8>"` O charset mostra para a página que tipo de encoding usaremos no arquivo html. No caso, usaremos o Unicode, que possue a notação "utf-8".
 - `<meta  name="viewport"  content="width=device-width">` O viewport nos ajuda na responsividade do site. com o `width=device-width` estamos dizendo que a largura da página irá seguir a largura da tela do aparelho.
 - `<meta  name="description"  content="">` Aqui colocamos a descrição do site. É útil pois é o que vai aparecer quando o site for procurado em alguma search engine. Fazendo um SEO.
 - `<meta  name="author"  content="">` Aqui colocamos o autor.
 - `<title> Texto <title>` Este é o nomezinho que aparece na guia do navegador. Além do nome do site que aparece nos resultados de uma search engine. 
 - `<link  rel="stylesheet"  href="./css/style.css">` Aqui eu coloquei onde está localizada a `stylesheet` que é o arquivo `style.css` que é o que faz o css da página.

## Body
É o corpo do documento. Basicamente, tudo tá dentro dele. (Eu até ia tirar print, mas é muito grande mesmo). Todas as próximas divisões vão estar dentro dele.

## Header
![Image do header em marcação HTML](https://i.imgur.com/Rns1eh1.png)

É um container com informações inciais do documento além de um set de links para navegação interna do site.

 - `<div class="container">` Essa é uma divisão genérica que eu usei para organizar melhor cada parte do site. Facilita também quando estiver fazendo a stylesheet no css.
 - `<div id="logo">` Outra divisão, mas essa é mais específica, só a utilizarei **uma** vez no documento inteiro, por isso usei a keyword `id=""`. A keyword `class=""` geralmente é usada quando aquela divisão for usada mais de uma vez, uma divisão genérica.
Aqui dentro eu coloquei o que seria o logo. Repare que eu o fiz como um texto com a tag `<h1>` mas pode ser uma imagem também. Repare também que eu utilizei uma tag `<span class="">` dentro do `<h1>` ela serve par eu criar divisões dentro do `<h1>`. Nesse caso eu usei isso para poder deixar cada palavra de uma cor no documento`style.css`.
- `<nav>` Essa é uma divisão que representa uma sequência de links. Que nesse caso são os `<li>` dentro do `<ul>`, que possuem links para as outras telas do site. Repare que existe um `class="current"` em um dos `<li>` ela é uma class que eu criei, e me ajuda a fazer uma estilização específica de quem possue essa classe no `style.css`. No caso ela dá um efeito de highlight.
Esse `label for="hamburger"` foi um checkbox que eu criei para poder criar o menu hamburger no `style.css`. Lá eu defini que a partir de um certo tamanho de tela ele aparece e "guarda" os links de navegação. `&#9776;` é o código Unicode do símbolo &#9776;.

## Showcase

![Imagem o showcase em marcação HTML](https://i.imgur.com/Z8qvBTG.png)

É o container com a imagem, um texto impactante e um botão.

 - `<section id="showcase">` Aqui crio o container showcase, que é um id por ser algo mais específico. Faço essa separação para me ajudar na estilização do `style.css`.
 - `<div class="container">` Novamente uso um container genérico para facilitar na estilização no `style.css`.
 - `<h1>` e `<p>` São os textos que estão em cima da imagem. A imagem no caso vai ser o background desse container, então eu faço a referência a ela no documento `style.css`.
 - `<form>` É um container que simboliza o começo de um formulário HTML, que receberá um input. Nesse caso, o formulário é um botão. Esse botão será um link para outra tela do site.
 - `<a  href="sobre.html">` Esse código mostra para onde o link levará o usuário.
 - `<button  type="button"  class="button_round">` Aqui especifico que o botão é do tipo botão, e que sua classe é "button_round" uma classe que eu criei para me ajudar na estilização do botão no `style.css`.

## Newsletter
![Imagem do newsletter em marcação HTML](https://i.imgur.com/t8ulV6e.png)

É o container com a área onde o usuário poderá entrar um input de texto do tipo email, o qual, futuramente armazenaremos em algum tipo de banco de dados, com PHP ou Node.js.

 - `<section id="">` Aqui crio o container newsletter, que é um id por ser algo mais específico. Faço essa separação para me ajudar na estilização no `style.css`.
 - `<div class="container">` Novamente uso um container genérico para facilitar na estilização no `style.css`.
 - `<h1>` Texto do newsletter.
 - `<form>` Simboliza o começo do formulário de input.
 - `<input type="email" placeholder="">` Aqui específico que o tipo de input é um email, isso significa que se o usuário digitar um texto que não seja um endereço de email, o input não será aceito. Dentro de placeholder coloquei um textinho que aparecerá na caixa de input enquanto o usuário não digitar nada.
 - `<button  type="submit"  class="button_1">` Aqui especifico que o botão é um botão de submissão (ou seja, que irá mandar esse texto para algum lugar, no caso, lugar nenhum já que não especificamos ainda) e que sua classe é `button_1` uma classe que eu criei para ajudar na estilização dos botões que possuem essa classe no `style.css`.

## Infos

![Imagem das infos em marcação HTML](https://i.imgur.com/3kO2ky0.png)

É um container com imagens (no caso 3) com um pequeno texto que podem mostrar algumas informações sobre o produto/serviço de nosso cliente.

 - `<section  id="infos">` Aqui crio o container Infos, que é um id por ser algo mais específico. Faço essa separação para me ajudar na estilização no `style.css`.
 -   `<div class="container">` Novamente uso um container genérico para facilitar na estilização no `style.css`.
 -  `<div class="info">` Crio um container que será o utilizado para guardar as imagens e seus textos. Repare que já que utilizarei esse container várias vezes (um para cada imagem e texto) ele é uma classe, não um id.
 - `<img src="" alt="">` Aqui específico o endereço da imagem que será utilizada, o parâmetro `alt=""` serve para que caso as imagens não carreguem, esse texto seja mostrado, ele também ajuda com engines de acessibilidade, já que leem o que a imagem é. Também ajuda com os termos de busca de search engines, fazendo uma SEO.

##  Planos

![Imagem dos planos em marcação HTML](https://i.imgur.com/RXGx6qN.png)

É um container com os planos em formato de tabelas. Aqui colocamos o preço e a explicação de cada plano do serviço oferecido por nosso cliente.

 -  `<section  id="planos">` Aqui crio o container planos, que é um id por ser algo mais específico. Faço essa separação para me ajudar na estilização no `style.css`.
 - `<h2>` Breve título
 - `<div class="container">` Novamente uso um container genérico para facilitar na estilização no `style.css`.
 - `<div class="plano">` Crio um container que será o utilizado para guardar cada tabela. Repare que já que utilizarei esse container várias vezes (um para cada tabela) ele é uma classe, não um id.
 - `<ul calss="caixa-preço">` Crio uma lista sem ordem com uma classe de `caixa-preço`, crio essa classe para facilitar na estilização dessa lista no documento `style.css`
 - `<li class="">` Cada `<li>` representa um item da lista, repare que eu especifico alguns itens com classes, criei essas classes para atribuir estilizações específicas de cada classe no documento `style.css`.

## Feeds
 ***obs: essa parte ainda está sendo feita.***
![Imagem dos feeds em marcação HTML](https://i.imgur.com/KwVieHg.png)

É um container que mostrará o feed das redes sociais de nosso cliente.

 -  `<section  id="feeds` Aqui crio o container feeds, é um id por ser algo mais específico. Faço essa separação para me ajudar na estilização no `style.css`.
 - `<h2>` Breve título
 - `<div class="container">` Novamente uso um container genérico para facilitar na estilização no `style.css`.
 -  `<div class="feed">` Crio um container que será o utilizado para guardar cada feed. Repare que já que utilizarei esse container várias vezes (um para cada feed) ele é uma classe, não um id.
 -  `<iframe src="link-enorme">` iframe é uma tag que utilizamos para embutir outro documento no documento HTML. No caso, o documento que estou embutindo é a página do Facebook do nosso cliente. Consegui esse link através de um plugin do próprio Facebook, no caso, [esse aqui](https://developers.facebook.com/docs/plugins/page-plugin/).

## Footer

![Imagem do footer em marcação HTML](https://i.imgur.com/R4RTkSG.png)

No footer colocamos geralmente informações legais do site, tipo a empresa que e seu copyright, pode-se colocar outras coisas, tais como links para redes sociais ou um formulário de contato.

 - `<footer>` Tag que representa o começo do footer.
 - `<p>` Textinho com a empresa que fez o site e o nosso copyright, `&copy` é o código do símbolo &#169;.
 - `<section id ="direitos">` Aqui coloco as informações legais das imagens utilizadas.
 - `<a href="link">` link das ditas imagens.

## Por enquanto é isso
Pretendo colocar ainda a parte que explica o `style.css` (que vai ser bem mais divertido!)

Qualquer dúvida sobre essa wiki ou sobre o código pode perguntar para mim (Nelson Alves Yamashita). Se eu não estiver mais na EACH ou na Síntese Jr. pode me mandar um email (nelsonayamashita@gmail.com) ou vir de ***ZAP!*** caso você conheça alguém que tiver meu número.

#
