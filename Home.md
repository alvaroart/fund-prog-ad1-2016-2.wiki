
### 1 a Questão (1,5 pontos)

A conversão de números inteiros para diferentes bases é uma operação realizada
frequentemente em computação. 
<center>Por exemplo, no dia a dia estamos habituados a trabalhar com
números na base decimal. Entretanto, o computador opera na base binária. Enquanto,
eventualmente, a inspeção visual do conteúdo da memória do computador é feita na base octal
ou hexadecimal.</center>

### Faça um programa que, dados valores inteiros na base decimal, escreva na saída padrão cada valor convertido para as bases 2 a 9.

Seu programa deve conter um subprograma que respeite o seguinte protótipo (stub):

   `def converte(numDecimal, base):`

   `...`

   `return numConvertido`

## Entrada
A entrada é composta por várias linhas, cada uma contando um valor inteiro 0 ≤ X ≤ 100,
representado na base decimal. A última linha contém o valor −1, que não deve ser processado.

## Saída
Uma linha deve ser emitida na saída padrão para cada valor decimal dado como entrada. 
Essa linha deve conter as oito representações do número, uma para cada base, separados por um
espaço em branco. As conversões devem ser apresentadas em ordem crescente de base.