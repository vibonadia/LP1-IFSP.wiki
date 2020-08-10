Muitos algoritmos necessitam executar um bloco de código por um número predeterminado de vezes. Quando usamos os comandos `while` ou
`do...while` para executar um bloco um número específico de vezes, sempre teremos uma variável contadora e as quatro etapas seguintes:
* Criação da variável controladora e inicialização da mesma;
* Teste para verificar se uma condição é verdadeira ou falsa e com base nisso decidir se o bloco deve ou não ser executado;
* Execução do bloco (quando a condição é verdadeira)
* Atualização da variável contadora.

Podemos tranquilamente utilizar `while` e `do...while` para escrever todos os nossos os programas que precisam repetir um certo bloco de código. Porém, precisamos estar sempre antetos a inicialização da variável controladora e sua atualização. Caso um desses passos seja esquecido, o programa certamente não funcionará corretamente.

Quando desejamos escrever um bloco de código que precisa ser executado por um número predeterminado de vezes, ao invés de usarmos `while` e `do...while` podemos usar o comando `for` que fornece uma sintaxe simples e evita que esqueçamos de inicializar e atualizar nossa variável controladora. Uma vez que a sintaxe deste comando nos obriga a declarar toda a lógica de execução em uma única linha e de uma só vez. Este comando possui a seguinte sintaxe:

```c
for (inicialização ; condição ; incremento) {
    // comandos;
};
```

* A **inicialização** é a atribuição de um valor a variável de controle e é sempre executado uma única vez.
* O **teste** é uma condição avaliada como verdadeira ou falsa. Esta condição é avaliada a cada execução do laço.
* **Incremento** é a atualização da variável de controle. Esta expressão sempre é executada após a execução do corpo do laço.

O exemplo a seguir imprime os números de 1 até 10 usando o comando `for`:

```c
#include<stdio.h>

int main(){

    int i = 1;

    for(i = 1; i <= 10; i++){
        printf("%d\n", i);
    }

    return 0;
}	

```
## Omitindo expressões do laço for

Embora não seja muito recomendado, qualquer uma das três expressões do laço for podem ser omitidas. Porém os ponto-e-vírgulas que separam as expressões devem permanecer. Podemos, por exemplo, escrever o seguinte trecho de código para imprimir n números ímpares:

```c
n = 10;
impar = 1;
for(; n > 0; n--){
    printf("%d\n", impar);
    impar += 2;
}
```

## O operador vírgula

Também podemos adicionar mais de uma instrução em qualquer uma das expressões do laço for. Neste caso, as expressões devem ser separadas por vírgulas e são avaliadas da esquerda para a direita. O programa abaixo usa esta estratégia para imprimir os n primeiros números ímpares.

```c
for(i = 0, impar = 1; i < n; i++, impar += 2)
    printf("%d\n", impar);
```

## Laços aninhados

Dentro de bloco de repetição podemos escrever qualquer conjunto de instruções, inclusive um outro laço. Quando isso acontece, dizemos que o laço internto está **aninhado**. Para exemplificar o uso de laços aninhados, vamos considerar que desejamos criar um programa que imprime a tabuada do 1 até o 10.

```
1 * 1 = 1
1 * 2 = 2
1 * 3 = 3
1 * 4 = 4
1 * 5 = 5
1 * 6 = 6
1 * 7 = 7
1 * 8 = 8
1 * 9 = 9
1 * 10 = 10


2 * 1 = 2
2 * 2 = 4
2 * 3 = 6
2 * 4 = 8
2 * 5 = 10
2 * 6 = 12
2 * 7 = 14
2 * 8 = 16
2 * 9 = 18
2 * 10 = 20

...

```
Para codificar nosso programa da tabuada vamos precisar de um laço que percorra os valores de 1 até 10 e para cada valor, vamos precisar de um outro laço que também percorre os valores de 1 até 10. Veja o exemplo abaixo:

```c
int main(){

    int i, j;

    for(i = 1; i <= 10; i++){
        for(j = 1; j <= 10; j++){
            printf("%d * %d = %d\n", i, j, i * j);
        }
        printf("\n");
    }
    return 0;
}
```

