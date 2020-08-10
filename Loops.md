Se observamos os sistemas que utilizamos no nosso dia-a-dia podemos perceber que eles frequentemente realizam ações repetitivas. Por exemplo, quando vamos acessar uma rede social ou e-mail precisamos inserir nosso login e senha. Se fornecemos um login ou senha incorreto o sistema solicita nossos dados novamente e esse processo se **repete** até que nossos dados sejam inseridos corretamente. 

Agora imagine um programa que imprime os números de 1 até 10. Este programa pode ser implementado com vários comandos printf, por exemplo: 

```c
printf("1");
printf("2");
printf("3");
printf("4");
printf("5");
printf("6");
printf("7");
printf("8");
printf("9");
printf("10");
```
Escrever 10 linhas de código para resolver este problema não parece algo muito prático. Agora imagine uma programa que imprime os números de 1 até 10000. Utilizar a mesma estratégia do exemplo acima torna-se inviável! Existe uma forma de extraírmos um "modelo" das linhas de código acima e então repetir esse modelo diversas vezes. Algo como por exemplo:

```c
printf(numero);
```

A resposta para a pergunta anterior é SIM! Quando nos deparamos com problemas como estes, em que precisamos repetir tarefas, podemos utilizar os **comandos de repetição** e com isso evitamos o trabalho de escrever tantas linhas de código. Em C existem três comandos que permitem repetir trechos de código: `while`, `do...while` e `for`.
