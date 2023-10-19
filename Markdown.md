# A sintaxe Markdown

Acima está um título de nível 1 (criado utilizando `# A sintaxe Markdown`).

Atenção que o espaço depois do `#` é obrigatório.

## Parágrafos

Um título de nível 2 é criado utilizando `##`

Parágrafos são criados através de uma linhas em branco
entre cada paragrafo.

## Criando Listas

### Listas não ordenadas

Um título de nível 3 é criado utilizando `###`, e assim sucessivamente, até ao nível 6, criado com `######`.

Listas não ordenadas são criadas utilizando um `*`, `+`, ou `-` no início da linha, seguindo de um espaço, e depois o texto.

* item 1
* item 2
* item 3

Apesar de poderem ser misturados no mesmo nível, é mais comum serem utilizados em níveis diferentes. Para criar níveis diferentes, utilizam-se dois espaços em branco por cada subnivel

* item 1
  + subitem 1.1
  + subitem 1.2
    - subsubitem 1.2.1
    - subsubitem 1.2.2
  + subitem 1.3
* item 2

### Listas ordenadas

Listas ordenadas são criadas utilizando o número inicial (normalmente 1) seguindo de um ponto (`.`), um espaço e depois o texto pretendido.

1. item 1
2. item 2

Para criar listas com subitens, deve-se recomeçar cada sublista com o número `1.`

1. item 1
   1. item 1.1
   1. item 1.2
2. item 2

## Realces

Existem diversas formas de realçar o texto:

* _itálico_, escrevendo o texto entre dois `_` (`_itálico_`)
* **negrito**, escrevendo o texto entre dois `*` (`**negrito**`)
* ``fonte de espaçamento fixo``, escrevendo o texto entre dois `` ` `` (` ``fonte de espaçamento fixo`` `)
* ~~riscado~~, escrevendo o texto entre dois `~` (`~~riscado~~`)

## Links

Links são criados indicando o texto do link entre parenteses retos `[texto]` e imediatamente de seguida indica-se o link entre parenteses `(link)`. Por exemplo, aqui está o link para o [github](https://github.com), e foi criado com o código `[github](https://github.com)`.

Links relativos podem ser criados indicando não o URL, mas sim o caminho relativo (a partir da página que se está a criar a ligação) para o ficheiro que se quer ligar. No caso de se querer links para outras páginas da wiki, basta meter o nome de página no url, por exemplo, o código `[página 2](pagina2)` cria um link com o texto `página 2` para a página da wiki de nome `pagina-2`, e resulta na ligação para a [página 2](pagina-2). No caso de se querer ligar para um ficheiro no repositório principal, é necessário ir à diretoria anterior, e depois a ligação do ficheiro. Por exemplo, `[LICENÇA](../blob/main/LICENSE)` cria um link para o ficheiro com a [LICENÇA](../blob/master/LICENSE) deste repositório.

Outra forma de criar links é através de links de referência, como por exemplo:

```
* [Google][Google search]
* [Github][1]
* [Markdown Guide]

[Google search]: https://google.com
[1]: https://github.com
[Markdown Guide]: https://www.markdownguide.org/
```

cujo resultado é

* [Google][Google search]
* [Github][1]
* [Markdown Guide]

[Google search]: https://google.com
[1]: https://github.com
[Markdown Guide]: https://www.markdownguide.org/

Finalmente, podem-se criar links para as seções de um documento, com por exemplo, o link [voltar acima](#a-sintaxe-markdown) volta à seção "A sintaxe Markdown, no início da página.

## Imagens

Imagens são inseridas no texto de forma semelhante aos links, mas acrescentando um ponto de exclamação `!` imediatamente antes dos parenteses retos. No caso de imagens, o texto entre parenteses retos é opcional, mas é sempre aconselhável usar, caso a imagem não possa ser renderizada, será substituida pelo texto. Por exemplo, a imagem da linha abaixo foi inserida através do código `![markdown](https://seekicon.com/free-icon-download/markdown_4.png)` 

![markdown](https://seekicon.com/free-icon-download/markdown_4.png)

## Código

Pode-se escrever código na linha escrevendo o código entre dois `` ` ``, como por exemplo, o comando `print("Hello World!")` foi obtido pelo código `` `print("Hello World!)"` ``

No caso de ser necessário escrever uma listagem de código, deve-se escrever a listagem entre dois blocos que iniciam com `` ``` ``, como por exemplo

~~~
```python
if __name__ == '__main__':
    print("Hello World!")
```
~~~

```python
if __name__ == '__main__':
    print("Hello World!")
```

## Citação de texto

Escrever citações de algum texto pode ser obtido começando a(s) linha(s) com o sinal `>`, como as linhas abaixo

> The Markdown Guide is a free and open-source reference guide that
> explains how to use Markdown, the simple and easy-to-use markup
> language you can use to format virtually any document.

## Tabelas

Tabelas são criadas da seguinte forma:

```
Número | Nome    | Código Postal | Morada
-----: | ------- | :-----------: | :-----
1234   | António | 8000          | Faro 
56789  | João    | 8100          | Loulé
```

Número | Nome    | Código Postal | Morada
-----: | ------- | :-----------: | :-----
1234   | António | 8000          | Faro 
56789  | João    | 8100          | Loulé

## Emojis

Pode-se utilizar emojis indicando o seu nome entre dois `:`, por exemplo :thumbsup: (`:thumbsup:`), :smile: (`:smile:`) ou :balloon: (`:balloon:`)

---

A linha acima foi criada utilizando `---`, o que cria um separador horizontal.

## Github

No github pode-se utilizar alertas, como por exemplo

```
> [!NOTE]
> Uma nota

> [!IMPORTANT]
> Uma nota importante

> [!WARNING]
> Uma nota de aviso
```
 vai crias as seguintes notas

> [!NOTE]
> Uma nota

> [!IMPORTANT]
> Uma nota importante

> [!WARNING]
> Uma nota de aviso

---

![icon](https://github.githubassets.com/images/modules/dashboard/onboarding/gh-desktop.png)
