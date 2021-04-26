
 # Algoritmos de Escalonamento

## EDF
* Algoritmo Earliest Deadline Schedule - Algoritmo de Escalonamento dinâmico;
* Prioridade do processo baseado no "deadline";
* Deadline - instante de tempo máximo em que um processo deve terminar sua execução para satisfazer os requisitos temporais;
* O algoritmo EDF possui um único processamento para um conjunto de processos, tal que cada processo inicia sua execução após seu release time e completa seu tempo de execução antes de seu deadline;
* É a matriz de processos que utiliza as prioridades de cada processo escalonado por prioridade, a cada processo restante;
* A cada processo terminado outro inicia independente colocando o processo de instância dinâmica e perto de atingir o limite(deadline) como prioridade;
* O algoritmo simula poucos processos sendo executados pelo S.O., o relógio simula o clock de processamento, o burst time é quando o processo excede o limite da sua execução, após o programa ser executado o programa vai indicar o maior tempo(hiper período) e a taxa de menor deadline por processo.

![](https://imgs.developpaper.com/imgs/3974984258-5e8d4d494e996_articlex.png)



## FCFS
* Pega o primeiro processo, executa e joga no final da fila;
* Similar ao Algoritmo FIFO(primeiro a ir ser executado/último a sair e ser executado) o FCFS prioriza o primeiro processo e seu encerramento, no algoritmo apresentado o Programa utiliza as funções, que são parâmetros de cada processo, compilando mostra todo o burst time e etc.
* Tempo de chegada dos processos;
* Tempo de espera alto e performance inferior comparada com outros algoritmos;
* Somente quando finalizar um outro processo poderá ser executado.

![](https://1.bp.blogspot.com/-O5iRZuzEut4/U7ugjllgDhI/AAAAAAAAA7I/5arZwTG8kFA/s1600/FCFS.png)


