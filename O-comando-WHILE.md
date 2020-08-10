# O comando WHILE

O comando **while** (que em português significa enquanto) permite que um bloco de comandos seja executado enquanto uma determinada condição for **verdadeira**. Um bloco while possui a seguinte sintaxe:

```C
while ( condição )
{
    // comandos que serão executados quando a condição fo verdadeira.
}
```

No exemplo acima, o bloco de código entre chave é executado enquanto a `condição` for verdadeira (isto é, diferente de 0). Quando a `condição` é falsa o bloco de código entre chaves não é executado.

Para expressarmos uma condição podemos utilizar operadores relacionais (que comparam dois valores) e lógicos. 

Com este comando, podemos reescrever nosso exemplo que imprime 10 números em poucas linhas! Veja o código abaixo:

```c
#include<stdio.h>

int main(){

    int i = 1;
    while(i <= 10){
        printf("%d\n", i);
        i = i + 1; 
    }
    return 0;
}
```
No exemplo acima é criada uma variável do tipo inteiro chamada `i`, atribuído o valor 1 a ela e, enquanto seu valor é menor ou igual a 10 ela é impressa na tela. Note, neste exemplo, que caso o valor de `i` não fosse alterado dentro do bloco que se repete, então este bloco seria executado eternamente (costumamos chamar esses casos de **loops infinitos**). Sempre que escrevemos códigos que possuem comandos de repetição precisamos ficar antentos ao ponto de **parada deles**!

# Operadores de incremento e decremento

Nos exemplos acima, para alteramos o valor da variável i, utilizamos a operação `i = i + 1`. Outra forma de somar ou subtrair uma unidade no valor de uma variável é utilizarmos os operadores de incremento ou decremento. Veja na tabela abaixo quais são esses operadores e seus significados.

Operador      | Significado
------------- | ------
`numero++ `   | Soma 1 unidade na variável numero. Equivalente a: `numero = numero + 1`
`numero-- `   | Subtrai 1 unidade da variável numero. Equivalente a: `numero = numero - 1`
`numero+=k `  | Soma k unidades na variável numero. Equivalente a: `numero = numero + k`
`numero /= k` | Divide a variável numero por k. Equivalente a: `numero = numero / k`
`numero *= k` | Multiplica a variável numero por k. Equivalente a: `numero = numero * k`