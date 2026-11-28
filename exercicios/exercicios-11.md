EXERCÍCIO 11 - ACUMULADORES

Agora quero que você faça sozinho, usando o que acabamos de aprender.

Crie um programa que:
1. Comece com contador = 1.
2. Crie uma variável soma = 0.
3. Use while enquanto contador <= 10.
4. Adicione o contador à variável soma a cada repetição.
5. Aumente o contador de 1 em 1.
6. Ao final, mostre o resultado da soma.

7. 


contador=1
soma=0
while contador<=10:
  soma=contador+soma
  contador=contador+1

print(soma)


EXCELENTE!! 🎉👏 Você acertou tudo! Seu primeiro acumulador está funcionando perfeitamente.

1. Vamos entender o que aconteceu
Seu programa somou automaticamente todos os números de 1 até 10.

Veja como a variável soma foi mudando:
Contador	Soma anterior	Nova soma
1	0	1
2	1	3
3	3	6
4	6	10
5	10	15
6	15	21
7	21	28
8	28	36
9	36	45
10	45	55

RESULTADO FINAL
55
A soma de todos os números de 1 até 10.
