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


## Exemplo de execução do comando while

A figura a seguir apresenta um exemplo de execução de um programa que imprime os números de 1 até 4.

![exemplo de execução do comando while](https://github.com/vibonadia/LP1-IFSP/blob/master/figuras/while.gif)

# Operadores de incremento e decremento

No nosso primeiro exemplo de uso do comando while, para alteramos o valor da variável i, utilizamos a operação `i = i + 1`. Outra forma de somar ou subtrair uma unidade no valor de uma variável é utilizarmos os operadores de incremento ou decremento. Veja na tabela abaixo quais são esses operadores e seus significados.

Operador      | Significado
------------- | ------
`numero++ `   | Soma 1 unidade na variável numero. Equivalente a: `numero = numero + 1`
`numero-- `   | Subtrai 1 unidade da variável numero. Equivalente a: `numero = numero - 1`
`numero+=k `  | Soma k unidades na variável numero. Equivalente a: `numero = numero + k`
`numero /= k` | Divide a variável numero por k. Equivalente a: `numero = numero / k`
`numero *= k` | Multiplica a variável numero por k. Equivalente a: `numero = numero * k`

# O comando BREAK

O comando **break** (pausa) é uma forma de terminar imediatamente a execução de um bloco controlado por uma estrutura de repetição (ele pode ser usado junto com os comandos `while`, `do...while` e `for`), sem a necessidade de esperar a próxima avaliação da condição. Este comando é útil quando fica evidente que as demais repetições não produzirão novos resultados.

## Exemplo de uso do comando BREAK

O programa abaixo imprime os números de 1 até 10, porém antes de imprimir um número ele pergunta ao usuário se ele deseja imprimir o próximo número. Caso o usuário informe que deseja, então o número é impresso. Caso contrário, o programa o bloco `while` é encerrado.

```c
#include<stdio.h>

int main(){

    int i = 1;
    int opcao;

    while(i <= 10){
        printf("Você deseja imprimir o próximo número (1 - sim / 0 - não)? ");
        scanf("%d", &opcao);

        if(opcao == 0)
            break;

        printf("%d\n", i);
        i++;
    }

    printf("Fim do programa!\n");

    return 0;
}	
```

# O comando CONTINUE

O comando **continue** (continuar) reinicia imediatamente a execução do bloco de uma estrutura de repetição. Ao ser executado, o comando continue não espera o término da execução do restante do bloco. Ao invés disso retorna imediatamente para avaliar a condição de parada do comando de repetição. Caso a condição seja verdadeira então o bloco será executado novamente, caso contrário, o bloco é finalizado.

## Exemplo de uso do comando CONTINUE

O programa abaixo imprime os números de 1 até 10, porém antes de imprimir um número ele pergunta ao usuário se ele deseja imprimir o próximo número. Caso o usuário informe que deseja, então o número é impresso. Caso contrário, o programa "pula" para o próximo número.

```c
#include<stdio.h>

int main(){

    int i = 0;
    int opcao;
    while(i <= 10){

        i++;
        printf("Você deseja que o próximo número seja impresso (1 - sim / 0 - não)? ");
        scanf("%d", &opcao);

        if(opcao == 0)
            continue;

        printf("%d\n", i);
    }

    return 0;
}	
```