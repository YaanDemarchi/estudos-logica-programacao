O desafio de hoje é somar todos os números de 1 até 10 usando while e um acumulador.
O que seu programa precisa fazer
- contador = 1 → começa no número 1.
- soma = 0 → começa sem nenhum valor acumulado.
- while contador <= 10 → repete até chegar ao 10.
- soma = soma + contador → adiciona o número atual ao total.
- contador = contador + 1 → avança para o próximo número.
- print(soma) → mostra o resultado final.

contador=1
soma=0
while contador<=10:
  soma=soma+contador
  contador=contador+1

print(soma)
