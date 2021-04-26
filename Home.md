
 # Algoritmos de Escalonamento

## EDF
* Algoritmo Earliest Deadline Schedule - Algoritmo de Escalonamento dinâmico;
* Prioridade do processo baseado no "deadline";
* Deadline - instante de tempo máximo em que um processo deve terminar sua execução para satisfazer os requisitos temporais;
* O algoritmo EDF possui um único processamento para um conjunto de processos, tal que cada processo inicia sua execução após seu release time e completa seu tempo de execução antes de seu deadline;
* É a matriz de processos que utiliza as prioridades de cada processo escalonado por prioridade, a cada processo restante;
* A cada processo terminado outro inicia independente colocando o processo de instância dinâmica e perto de atingir o limite(deadline) como prioridade;
* O algoritmo simula poucos processos sendo executados pelo S.O., o relógio simula o clock de processamento, o burst time é quando o processo excede o limite da sua execução, após o programa ser executado o programa vai indicar o maior tempo(hiper período) e a taxa de menor deadline por processo.

![](https://www.google.com/search?q=edf+algorithm&tbm=isch&ved=2ahUKEwiY063ly5zwAhX5ppUCHSCyCVcQ2-cCegQIABAA&oq=edf+&gs_lcp=CgNpbWcQARgAMgQIIxAnMgQIABBDMgIIADICCAAyAggAMgIIADICCAAyAggAMgIIADICCABQhAhYhAhg0xVoAHAAeACAAYYBiAGGAZIBAzAuMZgBAKABAaoBC2d3cy13aXotaW1nwAEB&sclient=img&ei=bQ2HYNjoO_nN1sQPoOSmuAU&bih=937&biw=1920#imgrc=gyUJFTjkcAjD3M)

