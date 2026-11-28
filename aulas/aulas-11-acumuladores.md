Aula 11 — Acumuladores: somando valores com while
Até agora, usamos o contador para controlar quantas vezes o programa repete. Hoje vamos aprender a usar uma variável para guardar e acumular valores.
1. O que é um acumulador?
Imagine que você quer somar os números de 1 até 5:

\(1+2+3+4+5=15\)

Em vez de fazer essa conta manualmente, podemos ensinar o Python a guardar cada resultado parcial, atualizando uma variável chamada soma.

A diferença é:
- contador → controla em qual repetição estamos.
- soma → guarda o resultado acumulado das somas.
2. Conhecendo o código
Veja este exemplo:
contador = 1soma = 0while contador <= 5:    soma = soma + contador    contador = contador + 1print(soma)



O resultado será:
15


Como a soma vai crescendo?
Repetição	Número	Soma acumulada
1	1	1
2	2	3
3	3	6
4	4	10
5	5	15

Resultado final: 15

3. Entendendo cada linha
contador = 1

Define o número inicial que será somado.

soma = 0

Cria o acumulador. Ele começa em zero porque ainda não somamos nada.

while contador <= 5:

Determina que o programa repetirá até chegar ao número 5.

soma = soma + contador

Esta é a linha mais importante da aula!

Ela pega o valor que já está guardado em soma e adiciona o valor atual do contador.

Por exemplo, se soma vale 3 e contador vale 3:

soma = 3 + 3 → a nova soma passa a valer 6.

contador = contador + 1

Avança para o próximo número.

print(soma)

Está fora do while, então só mostra o resultado final, quando a repetição termina.

4. Seu exercício 
Agora quero que você faça sozinho, usando o que acabamos de aprender.

Crie um programa que:
1. Comece com contador = 1.
2. Crie uma variável soma = 0.
3. Use while enquanto contador <= 10.
4. Adicione o contador à variável soma a cada repetição.
5. Aumente o contador de 1 em 1.
6. Ao final, mostre o resultado da soma.
Dica: A linha mais importante será soma = soma + contador. Tente montar o restante sozinho, sem copiar o exemplo anterior.

Pode mandar seu código quando terminar. Vamos corrigir linha por linha, como sempre!
