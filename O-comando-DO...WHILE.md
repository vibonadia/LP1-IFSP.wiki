# O comando DO...WHILE

O comando de repetição `do...while` é bastante similar ao loop `while`. A principal diferença entre os dois comandos é que o while primeiro avalia uma condição para depois decidir se irá ou não executar um bloco de código. Já e o comando do...while **sempre executa o bloco ao menos uma vez** e, só depois da primeira execusão, avalia se deve ou não executar o bloco novamente. A sintaxe deste comando é a seguinte:

```c
do
{
    // comandos;
} while ( condição );

```

## Exemplo de uso do comando DO...WHILE

```c
#include<stdio.h>

int main(){

    int i = 1;

    do{
				
        printf("%d\n", i);	
	
        i++;
    } while(i <= 10);
	
    return 0;
}	
```

## Quando usar DO...WHILE
> Existe uma estimativa que aponta os laços do..while necessários somente em 5% dos laços.
> Várias razões influem na consideração de laços que avaliam a expressão de teste antes de serem executados como superiores. Uma delas é a legibilidade, isto é, ler a expressão de teste antes de percorrer o laço ajuda o leitor a interpretar facilmente o sentido do bloco de instruções. Outra razão é a possibilidade da execução do laço, mesmo que o teste seja falso de início. [1]

# Referências
1. MIZRAHI, V. V. Treinamento em linguagem C: curso completo. 2. ed. São Paulo: Prentice / Hall Pearson Education, 2008.