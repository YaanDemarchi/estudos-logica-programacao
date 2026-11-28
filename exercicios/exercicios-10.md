Agora quero que você faça sozinho, sem copiar o exemplo:

Crie um programa que:
1. Comece com contador = 20.
2. Use while para repetir enquanto o contador for maior ou igual a 0.
3. Mostre o contador na tela.
4. Diminua o contador de 1 em 1.
Dica: você já sabe fazer tudo isso. Só precisa trocar o incremento pelo decremento e ajustar a condição do while.

Pode mandar seu código aqui e vamos corrigir juntos, como nas aulas anteriores! 😊



contador=20
while contador>=0:
  print(contador)
  contador=contador-1



Perfeito!! 🎉👏 100% correto! Você acertou novamente!

Seu código:
contador = 20while contador >= 0:    print(contador)    contador = contador - 1



Vamos conferir seu raciocínio:
Código	Função
contador = 20	Começa em 20
while contador >= 0:	Repete enquanto for maior ou igual a zero
print(contador)	Mostra o número
contador = contador - 1	Diminui 1 a cada repetição

Resultado correto
O programa mostrará os números de 20 até 0.
🧠 Agora quero testar seu entendimento!
Uma pergunta:

Se trocarmos esta linha:
contador = contador - 1



por:
contador = contador - 2



E mantivermos o restante do código igual, o que acontecerá?

A) O programa mostrará todos os números de 20 até 0.

B) O programa mostrará apenas os números pares, de 20 até 0.

C) O programa entrará em loop infinito.

D) O programa apresentará um erro.

Qual é sua resposta? 😊

R: B

Resposta correta! Alternativa B. 🎉
Muito bem! Você entendeu o decremento.

Veja o que acontece:

Começamos com contador = 20 e diminuímos 2 a cada repetição.
contador = 20while contador >= 0:    print(contador)    contador = contador - 2



Resultado:
20
18
16
14
12
10
8
6
4
2
0


Percebeu? Como começamos em 20 e diminuímos de 2 em 2, todos os números exibidos são pares.

Agora quero que você tente algo um pouquinho diferente:

Crie um programa que:
1. Comece com contador = 1.
2. Repita enquanto contador <= 15.
3. Mostre apenas os números ímpares.
4. Aumente o contador de 1 em 1.
Dica: lembra da nossa primeira aula sobre números pares? Vamos aproveitar aquele conhecimento!

Pode tentar!

contador=1
while contador<=15:
  if contador%2==1:
   print(contador)
  contador=contador+1
