# K-Means Paralelo: OpenMP, MPI e CUDA

Implementações do algoritmo de agrupamento K-Means em C++, da versão sequencial até versões paralelas em CPU (OpenMP, MPI e híbrida MPI + OpenMP) e em GPU (OpenMP offload e CUDA). Trabalho da disciplina de Computação Paralela, Ciência da Computação, PUC Minas.

**Resultado principal:** com OpenMP e 8 threads, o Método do Cotovelo completo (K de 2 a 20) caiu de **22,5 s na versão sequencial para 7,3 s**, cerca de **3x mais rápido**.

## O problema

O estudo de caso usa o dataset **US Wildfire** para agrupar focos de incêndio pelas coordenadas geográficas. Para escolher o número de grupos, o programa roda o **Método do Cotovelo**: executa o K-Means para cada K de 2 a 20 e calcula a soma dos quadrados intra-cluster (WCSS). Como são 19 execuções completas do algoritmo, o custo cresce rápido e o problema é um bom candidato à paralelização.

## Versões implementadas

| Arquivo | Plataforma | Estratégia |
| --- | --- | --- |
| `kmeans.cpp` | CPU | Versão sequencial de referência |
| `kmeansOpenMP.cpp` | CPU | OpenMP: paralelismo no cálculo do WCSS, na atualização dos centróides e no laço do Método do Cotovelo |
| `kmeans_parallel.cpp` | CPU, cluster | Híbrida MPI + OpenMP: os valores de K são divididos entre processos MPI, e cada processo usa threads OpenMP |
| `kmeans_mpi_bcast.cpp` | CPU, cluster | Híbrida MPI + OpenMP em que só o processo 0 lê o CSV e envia os dados aos outros com `MPI_Bcast` |
| `kmeans_omp.cpp` | GPU | OpenMP com offload para GPU (`target teams distribute parallel for`) |
| `kmeans_cuda.cu` | GPU | CUDA: um kernel em que cada thread calcula o centróide mais próximo de um ponto |

## Tempos medidos

Método do Cotovelo completo (K de 2 a 20) sobre `Sample.csv`, medidos no ambiente da disciplina.

| Versão | Configuração | Tempo total |
| --- | --- | --- |
| Sequencial | 1 thread | 22,5 s |
| OpenMP | 1 thread | 24,4 s |
| OpenMP | 2 threads | 16,4 s |
| OpenMP | 4 threads | 10,9 s |
| OpenMP | 8 threads | 7,3 s |
| MPI + OpenMP | 1 processo × 4 threads | 38,7 s |
| MPI + OpenMP | 2 processos × 2 threads | 19,9 s |
| MPI + OpenMP | 4 processos × 1 thread | 11,6 s |

Na versão híbrida, distribuir os valores de K entre processos rendeu mais do que usar threads dentro de um único processo.

## Tecnologias

C++ · OpenMP · MPI · CUDA

## Como compilar e executar

Todas as versões recebem o arquivo de entrada e uma pasta de saída.

**Sequencial**
```bash
g++ kmeans.cpp -o kmeans -fopenmp
./kmeans Sample.csv saida
```

**OpenMP (CPU)**
```bash
g++ -O3 -fopenmp kmeansOpenMP.cpp -o kmeans_openmp
./kmeans_openmp Sample.csv saida
```

**Híbrida MPI + OpenMP**
```bash
mpicxx -fopenmp -o kmeans_parallel kmeans_parallel.cpp
OMP_NUM_THREADS=2 mpirun -np 2 ./kmeans_parallel Sample.csv saida   # 2 processos com 2 threads
```

**Híbrida com broadcast**
```bash
mpicxx -O3 -fopenmp -march=native -o kmeans_mpi_bcast kmeans_mpi_bcast.cpp
OMP_NUM_THREADS=4 mpirun -np 1 ./kmeans_mpi_bcast Sample.csv saida
```

**GPU com OpenMP offload**
```bash
nvc++ -mp=gpu -O3 kmeans_omp.cpp -o kmeans_omp     # ou: g++ -fopenmp -fopenmp-targets=nvptx64 -O3
./kmeans_omp Sample.csv saida
```

**GPU com CUDA**
```bash
nvcc -O3 kmeans_cuda.cu -o kmeans_cuda
./kmeans_cuda Sample.csv saida
```

## Autores

- Daniel Valadares Souza
- Leonardo de Oliveira Carvalho
- Victor Monteiro Martinelli
