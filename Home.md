# Caderno Python

Este é o exemplo de cogigo em python:

`print("ola mundo")`

***

# NovoTec 24/04/2023

"CMD" para entrar no windons (uma tela preta)
escrever o codigo:

`python --version`

e para sair `exit()`
identaçao:
`if 5>2:`
(tecla tab) `print("cinco e maior que dois")`
`dir` exibir as pastas
`cd` entrar nas pastas
`cd..` sair das pastas


`str()` (palavra ou frase)
`int()` (inteiro)
`float()` (real)
`input()` (ele recebe os dados dos usuarios)

## somador.py

`num1=input("digite um numero:")`
`num2=input("digite outro numero:")`
`x=float(num1)`
`y=float(num2)`
`resultado=x*y`
`print(resultado)`

# NovoTec 25/04/2023

##  multiplicador.py

`num1=input("digite um numero:")`
`num2=input("digite outro numero:")`
`x=int(num1)`
`y=int(num2)`
`resultado=x*y`
`print(resultado)`

## progama.py

`print ("Qual e a dua idade?")`
`idade= input()`
`x= int (idade)`
`if x>= 18:`
        `print ("voce e maior de idade")`
`if x<= 18:`
        `print ("voce e menor de idade")`

## Amandagame
pega o arquivo e inserir no script e dps vai para
`script.rpy`

va em Downloads e clica em renpy,dps  arrata para baixo clicando renpy-8.0.3-sdk

clicando va em `renpy.exe`

# Novotec 26/04/2023
colocamos imagens no jogo
entramos no renpy e fomos na area de documentos e entramos no https://www.renpy.org/doc/html/quickstart.html

para colocar o cenario usamos o codigo `scene` + o nome
para o personagem usamos png e colocamos o codigo `show` + o nome da foto
para mudar a imagem(personagem) vamos na fala e colocamos `hide` e `show`

foi oq fizemos hj

# Novotec 27/04/23

### 1 - O que é RENPY?

R: o renpy é uma visual novel.

### 2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para um pasta vazia em seguida, entramos na pasta renpy.exe e passamos pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta ( no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game.

### 3 - Qual o comando para criar um novo personagem?

R: `define i = Character('nome')`
 `define s = Character('nome')`

### 4 - Como exibir a fala do personagem?

R: é preciso anunciar qual personagem vai falar usando comando:

`show`  nome do personagem
em seguida digitar o `"Character"` que define o personagem e na mesma linha escrever dentro de aspas a fala

# Novotec 28/04/23

### 4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R: A menu declaração permite apresentar uma escolha ao jogador:

s "Sure, but what's a "visual novel?""

menu:

`"It's a videogame.":`
    `jump game`

`"It's an interactive book.":`
    `jump book`
label game:

`m "It's a kind of videogame you can play on your computer or a console."`

`jump marry`
label book:

`m "It's like an interactive book that you can read on a computer or a console."`

`jump marry`
label marry:

`"And so, we become a visual novel creating` duo."

# Novotec 08/05/2023
### 5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

https://github.com/amanda2363/cadpython/commit/8e0fbcf7ba8dd7cf1966b60b24b62f6f59acff6e#diff-92f3a81b1a7986a103e6d62b7c665fdae9e0c94252a46feeba11e66bd70cec0b

`nome=input("Qual seu nome?")`
`print("Seja bem vindo",nome)`

### 5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

`f=input("Qual a temperatura em graus fahrenheit?")`
`x=float(f)`
`print (x)`
`c = 5 * ((f-32) / 9)`
`print(c)`

# Novotec 09/05/23

### 5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante

https://github.com/amanda2363/cadpython/blob/main/GAYbriel/seravogal.py

`#Faça um programa que peça para o usuario digitar uma letra `
`#e verifique se a letra é vogal ou consoante`

`letrinha=input("Digite uma letra:\n")`
`print("voce digitou", letrinha)`
`if letrinha=="a":`
    `print("voce digitou uma vogal a")`
`elif letrinha=="e":`
    `print("voce digitou uma vogal e")`
`elif letrinha=="i":`
    `print("voce digitou uma vogal i")`
`elif letrinha=="o":`
    `print("voce digitou uma vogal o")`
`elif letrinha=="u":`
    `print ("voce digitou uma vogal")`
`elif letrinha=="aeiou":`
    `print("voce digitou uma vogal")`
`else:`
    `print("Voce digitou uma cosoante")`

6 - Listas em Python
Para criar uma lista em python declare vários itens usando colchetes como no exemplo:

`vogais=["a","e","i","o","u"]`
