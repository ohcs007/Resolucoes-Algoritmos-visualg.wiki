algoritmo "EXERCICIOS LOGICA DE PROGRAMACAO"
// Função : Resoluções de exercícios propostos em Algoritmos e lógica de programacão
// Autor :
// Data : 1/12/2024
// Seção de Declarações 
var

inicio
//1) Escreva um programa que mostre na tela a mensagem "Olá, Mundo!"

     //ESCREVA("Olá, Mundo!")
//2) Faça um programa que leia o nome de uma pessoa e mostre uma mensagem de boasvindas para ela:
//Ex:
//Qual é o seu nome? João da Silva
//Olá João da Silva, é um prazer te conhecer!

      //Escreva("Qual é o seu nome?")
      //Leia(Nome)
      //Escreva("Olá ",Nome," é um prazer te conhecer!")
//3) Crie um programa que leia o nome e o salário de um funcionário, mostrando no
//final uma mensagem.
//Ex:
//Nome do Funcionário: Maria do Carmo
//Salário: 1850,45
//O funcionário Maria do Carmo tem um salário de R$1850,45 em Junho.

       //Escreva("Nome do Funcionario: ")
       //leia(NomeFuncionario)
       //Escreva("Salário: ")
       //leia(SalarioFuncionario)
       //Escreva("Mês: ")
       //leia(Mes)
       //Escreva("O funcionário ",NomeFuncionario," tem um salário de R$",SalarioFuncionario, " em ",Mes)
//4) Desenvolva um algoritmo que leia dois números inteiros e mostre o somatório
//entre eles.
//Ex:
//Digite um valor: 8
//Digite outro valor: 5
//A soma entre 8 e 5 é igual a 13.

    //escreva("Digite um valor:")
    //Leia(N1)
    //Escreva("Digite outro valor:")
    //Leia(N2)
    //Soma<-N1+N2
    //Escreva("A soma entre ",N1," e ",N2," é igual a ", Soma )
//5) Faça um programa que leia as duas notas de um aluno em uma matéria e mostre
//na tela a sua média na disciplina.
//Ex:
//Nota 1: 4.5
//Nota 2: 8.5
//A média entre 4.5 e 8.5 é igual a 6.5

    //escreva("Digite um valor:")
    //Leia(N1)
    //Escreva("Digite outro valor:")
    //Leia(N2)
    //Media <- (N1 + N2) / 2
    //Escreva("A média entre ",N1," e ",N2," é igual a ", Media )
//6) Faça um programa que leia um número inteiro e mostre o seu antecessor e seu
//sucessor.
//Ex:
//Digite um número: 9
//O antecessor de 9 é 8
//O sucessor de 9 é 10

    //escreva("Digite um valor:")
    //Leia(N)
    //S <- N + 1
    //A <- N - 1
    //Escreval("O antecessor de ", N," é ", A)
    //Escreva("O sucessor de ", N," é ", S)
//7) Crie um algoritmo que leia um número real e mostre na tela o seu dobro e a
//sua terça parte.
//Ex:
//Digite um número: 3.5
//O dobro de 3.5 é 7.0
//A terça parte de 3.5 é 1.16666

    //escreva("Digite um valor:")
    //Leia(N)
    //D <- N * 2
    //T <- N / 3
    //Escreval("O dobro de ", N," é ", D)
    //Escreva("A terça parte de ", N," é ", T)
//8) Desenvolva um programa que leia uma distância em metros e mostre os valores
//relativos em outras medidas.
//Ex:
//Digite uma distância em metros: 185.72
//A distância de 185.72m corresponde a:
//0.18572Km
//1.8572Hm
//18.572Dam
//1857.2dm
//18572.0cm
//185720.0mm

            //Escreva("Digite uma distância em metros: ")
            //Leia(dist)
            //Escreval("A distância de ",dist,"m corresponde a:")
            //escreval(dist / 1000,"Km")
            //escreval(dist / 100,"Hm")
            //escreval(dist / 10,"Dam")
            //escreval(dist * 10," dm")
            //escreval(dist * 100," cm")
            //escreval(dist * 1000," mm")
//9) Faça um algoritmo que leia quanto dinheiro uma pessoa tem na carteira (em R$)
//e mostre quantos dólares ela pode comprar. Considere US$1,00 = R$3,45.

    //Dolar <- 3,45
    //escreva("Quantos R$ você tem na carteira?")
    //Leia(Carteira)
    //Conversao <- Carteira / Dolar
    //Escreva("Você pode comprar ", Conversao,"$")
//10) Faça um algoritmo que leia a largura e altura de uma parede, calcule e
//mostre a área a ser pintada e a quantidade de tinta necessária para o serviço,
//sabendo que cada litro de tinta pinta uma área de 2 metros quadrados.

          //escreva("Altura da parede: ")
          //Leia(Alt)
          //Escreva("Largura da parede: ")
          //Leia(Larg)
          //Calc <- (Alt * Larg) / 2
          //Escreva("Quantidade de tinta necessária: ", Calc,"m²")
//11) Desenvolva uma lógica que leia os valores de A, B e C de uma equação do
//segundo grau e mostre o valor de Delta.

          //Escreva("Digite o valor de A: ")
          //Leia(A)
          //Escreva("Digite o valor de B: ")
          //Leia(B)
          //Escreva("Digite o valor de C: ")
          //Leia(C)
          //Delta <-RaizQ(B^2-4*A*C)
          //Escreva("O valor de Delta é:",Delta)
//12) Crie um programa que leia o preço de um produto, calcule e mostre o seu
//PREÇO PROMOCIONAL, com 5% de desconto.

        //Escreva("Digite o valor do produto: ")
        //Leia(Produto)
        //Desconto <- ((Produto * 5 ) / 100)
        //ValorFinal <- Produto - Desconto
        //Escreva("PREÇO PROMOCIONAL, com 5% de desconto R$", ValorFinal)
//13) Faça um algoritmo que leia o salário de um funcionário, calcule e mostre o
//seu novo salário, com 15% de aumento.

        //Escreva("Salário Funcionário: ")
        //Leia(Salario)
        //Aumento <- ((Salario * 15 ) / 100)
        //ValorFinal <- Salario + Aumento
        //Escreva("Seu novo salário, com 15% de aumento R$", ValorFinal)
//14) A locadora de carros precisa da sua ajuda para cobrar seus serviços. Escreva
//um programa que pergunte a quantidade de Km percorridos por um carro alugado e a
//quantidade de dias pelos quais ele foi alugado. Calcule o preço total a pagar,
//sabendo que o carro custa R$90 por dia e R$0,20 por Km rodado.

          //Escreva("KM Rodados: ")
          //Leia(KmRodados)
          //Escreva("Quantidade de dias alugado: ")
          //Leia(DiasAlugado)
          //Total <- (DiasAlugado * 90) + (KmRodados * 0.20)
          //Escreva("Total a pagar: R$",Total)
//15) Crie um programa que leia o número de dias trabalhados em um mês e mostre o
//salário de um funcionário, sabendo que ele trabalha 8 horas por dia e ganha R$25
//por hora trabalhada.

          //Escreva("Dias trabalhados: ")
          //Leia(DiasTrabalhados)
          //Salario <- (DiasTrabalhados * 8) * 25
          //Escreva("Salário: R$",Salario)
//16) [DESAFIO] Escreva um programa para calcular a redução do tempo de vida de um
//fumante. Pergunte a quantidade de cigarros fumados por dias e quantos anos ele
//já fumou. Considere que um fumante perde 10 min de vida a cada cigarro. Calcule
//quantos dias de vida um fumante perderá e exiba o total em dias.

          //Escreva("Quantos cigarros você fuma por dia?")
          //Leia(QtdCigarrosDia)
          //Escreva("A Quantos anos você fuma?")
          //Leia(QtdCigarrosAnos)
          //TotalCigarros <- QtdCigarrosDia*(QtdCigarrosAnos * 365)
          //CigarroDias <- (TotalCigarros * 10)\1440 /24h = 1440 min/
          //Escreva("Você perderá ", CigarroDias," dias de vida")
fimalgoritmo