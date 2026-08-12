# Atividade 1 - Programação Paralela

# Computação Distribuída x Computação Paralela

Embora os dois conceitos utilizem **múltiplos recursos computacionais**, eles possuem objetivos e características diferentes.

## 1. Computação Distribuída

A **Computação Distribuída** ocorre quando **dois ou mais computadores independentes**, chamados de nós, trabalham de forma coordenada e se comunicam por meio de uma rede para realizar uma tarefa ou fornecer um serviço. Esses computadores podem estar próximos, em uma mesma rede local, ou separados geograficamente. 

Cada máquina normalmente possui seus próprios recursos, como:

- processador;
- memória RAM;
- armazenamento;
- sistema operacional.

A comunicação entre as máquinas ocorre pela **rede**, utilizando mecanismos como mensagens, APIs, RPC (*Remote Procedure Call*) ou outros protocolos de comunicação.

**Exemplo:**

Imagine três computadores:

```text
Computador A        Computador B        Computador C
   CPU                 CPU                 CPU
   RAM                 RAM                 RAM
    |                   |                   |
    +-------- REDE -----+-------------------+
```

Cada computador é independente, mas eles cooperam para realizar alguma atividade.

Um exemplo comum são sistemas web formados por vários servidores: um pode cuidar do banco de dados, outro da aplicação e outro do processamento de determinadas tarefas.

A IBM caracteriza sistemas distribuídos justamente pela cooperação entre múltiplas máquinas conectadas por uma rede. 
---

## 2. Computação Paralela

A **Computação Paralela** consiste em dividir um problema em partes menores e executar essas partes **simultaneamente**, utilizando múltiplos processadores ou núcleos de processamento. O principal objetivo normalmente é **reduzir o tempo necessário para executar uma tarefa**. 

Por exemplo, suponha que seja necessário processar:

```text
1.000.000 de imagens
```

Em vez de um único processador realizar todo o trabalho:

```text
CPU
 |
 ├── imagem 1
 ├── imagem 2
 ├── imagem 3
 ├── ...
 └── imagem 1.000.000
```

o trabalho pode ser dividido:

```text
             PROBLEMA
                 |
      -------------------------
      |       |       |       |
    CPU 1   CPU 2   CPU 3   CPU 4
      |       |       |       |
    Parte   Parte   Parte   Parte
```

Assim, diversas partes são processadas ao mesmo tempo.

A Oracle define o processamento paralelo como a divisão de uma grande tarefa em tarefas menores executadas concorrentemente em vários processadores ou nós, permitindo que a tarefa maior termine mais rapidamente. 

A computação paralela pode ocorrer até mesmo **dentro de um único computador**, por exemplo utilizando os diferentes núcleos de um processador multicore. Cursos de algoritmos paralelos da Carnegie Mellon, por exemplo, tratam explicitamente de algoritmos voltados a arquiteturas multicore de memória compartilhada. 

### Diferença principal

| Computação Distribuída | Computação Paralela |
|---|---|
| Utiliza principalmente **múltiplas máquinas/nós** | Utiliza **múltiplos processadores ou núcleos** |
| Os nós comunicam-se normalmente através de uma **rede** | Os processadores podem utilizar **memória compartilhada** ou troca de mensagens |
| Cada computador pode possuir sua própria memória | Pode ocorrer dentro de uma única máquina |
| Busca distribuição de recursos, escalabilidade, disponibilidade etc. | Busca principalmente aumentar a velocidade do processamento |
| Os computadores podem estar geograficamente separados | Os processadores geralmente executam partes do mesmo problema simultaneamente |
| Ex.: sistemas em nuvem e microsserviços | Ex.: processamento científico, GPU e processamento de grandes matrizes |

Uma forma simples de memorizar é:

> **Distribuída = onde o processamento está acontecendo.**  
> **Paralela = como o processamento está acontecendo: várias tarefas ao mesmo tempo.**

E existe uma observação importante: **um sistema pode ser distribuído e paralelo ao mesmo tempo**. Um cluster com vários computadores pode dividir um grande cálculo entre as máquinas e executar as partes simultaneamente.

---

# Programação Distribuída x Programação Paralela

Agora a diferença deixa de estar apenas na infraestrutura e passa para a maneira como o **software é desenvolvido**.

## 3. Programação Distribuída

A **Programação Distribuída** é o desenvolvimento de programas cujos componentes executam em **processos ou computadores diferentes** e precisam se comunicar através de uma rede.

Em um sistema distribuído, diferentes partes do software podem estar em diferentes máquinas, embora cooperem como parte de um mesmo sistema. 

Por exemplo:

```text
Programa Cliente
Computador A
      |
      | HTTP / Rede
      ↓
Programa Servidor
Computador B
      |
      | Rede
      ↓
Banco de Dados
Computador C
```

O programador precisa se preocupar com questões como:

- comunicação entre máquinas;
- troca de mensagens;
- latência da rede;
- sincronização;
- falhas de comunicação;
- disponibilidade;
- consistência de dados;
- tolerância a falhas.

Isso explica por que tópicos como **comunicação distribuída, tolerância a falhas, disponibilidade e persistência** fazem parte do estudo de sistemas distribuídos.

### Tecnologias comuns

Alguns exemplos são:

```text
Sockets
HTTP/REST
gRPC
RPC
RabbitMQ
Kafka
MPI
```

Por exemplo, em Python, dois programas poderiam se comunicar:

```text
PC 1                       PC 2
Cliente                    Servidor

socket  -----------------> socket
          mensagem
```

Nesse caso estamos trabalhando com **programação distribuída**, pois existem programas executando em máquinas diferentes e se comunicando.

---

# 4. Programação Paralela

A **Programação Paralela** consiste em desenvolver um programa de maneira que diferentes partes de uma tarefa possam ser executadas **simultaneamente**.

A Oracle descreve programação paralela como a metodologia utilizada para implementar processamento paralelo, permitindo que diferentes atividades de uma aplicação sejam executadas simultaneamente. ([docs.oracle.com]

Por exemplo:

```text
Tarefa grande
    |
    +-------+-------+-------+
    |       |       |       |
 Thread1 Thread2 Thread3 Thread4
    |       |       |       |
    +-------+-------+-------+
            |
         Resultado
```

Um programa que precisa processar 400 arquivos poderia executar:

```text
Core 1 → arquivos   1 - 100
Core 2 → arquivos 101 - 200
Core 3 → arquivos 201 - 300
Core 4 → arquivos 301 - 400
```

em vez de processar os 400 arquivos sequencialmente.

As técnicas utilizadas podem envolver:

```text
Threads
Processos
Multicore
GPU
CUDA
OpenMP
MPI
Multiprocessing
```

Um dos principais desafios da programação paralela é identificar **quais partes do algoritmo podem executar simultaneamente** sem gerar problemas de sincronização ou dependência.

---

# Comparação: Programação Distribuída x Programação Paralela

| Programação Distribuída | Programação Paralela |
|---|---|
| Programa executado em diferentes máquinas/processos | Programa dividido em tarefas executadas simultaneamente |
| Comunicação normalmente ocorre pela rede | Comunicação pode ocorrer pela memória compartilhada |
| Pode envolver máquinas fisicamente distantes | Pode funcionar em apenas um computador |
| Preocupação forte com falhas de rede | Preocupação forte com sincronização e concorrência |
| Busca escalabilidade, disponibilidade e divisão de serviços | Busca principalmente maior desempenho |
| Ex.: sistema cliente-servidor | Ex.: processamento utilizando vários núcleos |
| Ex.: microsserviços | Ex.: processamento em GPU |

---

# Computação x Programação

Existe ainda uma diferença importante entre os termos **Computação** e **Programação**.

**Computação Distribuída/Paralela** é um conceito mais amplo, relacionado à forma como os recursos computacionais e o processamento são organizados.

**Programação Distribuída/Paralela** está relacionada às técnicas utilizadas pelo programador para criar softwares capazes de utilizar essas arquiteturas.

Podemos visualizar assim:

```text
COMPUTAÇÃO
     |
     +----------------------+
     |                      |
 Distribuída              Paralela
     |                      |
 Várias máquinas       Vários processamentos
 conectadas            simultâneos
     |                      |
     ↓                      ↓
Programação             Programação
Distribuída              Paralela
     |                      |
Sockets, RPC,          Threads,
REST, gRPC...          Processos, GPU...
```

## Resumo para memorizar

**Computação Distribuída**

```text
Vários computadores
        +
Comunicação por rede
        =
Sistema distribuído
```

**Computação Paralela**

```text
Um problema
      ↓
Divisão em partes
      ↓
Execução simultânea
      =
Processamento mais rápido
```

**Programação Distribuída**

```text
Programar aplicações que executam
em diferentes máquinas e se comunicam.
```

**Programação Paralela**

```text
Programar aplicações para executar
várias partes de uma tarefa simultaneamente.
```

A distinção mais importante é: **distribuído significa componentes separados que cooperam através de comunicação; paralelo significa trabalho sendo executado simultaneamente**. Os conceitos não são mutuamente exclusivos: um sistema distribuído também pode utilizar processamento paralelo. ([ibm.com](https://www.ibm.com/think/topics/parallel-computing?utm_source=chatgpt.com))
