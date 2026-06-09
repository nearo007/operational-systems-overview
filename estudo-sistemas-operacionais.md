# Estudo — Sistemas Operacionais (Revisão)

## Sumário

1. [Ciclo de Busca e Execução (PC, UC, ULA)](#1-ciclo-de-busca-e-execução-pc-uc-ula)
2. [Arquitetura de Caches (L1, L2, L3)](#2-arquitetura-de-caches-l1-l2-l3)
3. [Unidades Coprocessadoras (FPU, GPU, NPU)](#3-unidades-coprocessadoras-fpu-gpu-npu)
4. [Hierarquia de Memória](#4-hierarquia-de-memória)
5. [Memórias DDR (Double Data Rate)](#5-memórias-ddr-double-data-rate)
6. [NTFS — Master File Table (MFT)](#6-ntfs--master-file-table-mft)
7. [EXT4 — Extents](#7-ext4--extents)
8. [APFS — Clones e Copy-on-Write](#8-apfs--clones-e-copy-on-write)
9. [FAT32 — Limitação de 4 GB](#9-fat32--limitação-de-4-gb)
10. [TLB Miss com Page Hit](#10-tlb-miss-com-page-hit)
11. [Journaling — Metadata Journaling (Ordered Mode)](#11-journaling--metadata-journaling-ordered-mode)
12. [FPU, GPU, NPU — Verdadeiro ou Falso](#12-fpu-gpu-npu--verdadeiro-ou-falso)
13. [Escalonamento de Processos — Verdadeiro ou Falso](#13-escalonamento-de-processos--verdadeiro-ou-falso)
14. [Memória Virtual e Paginação — Verdadeiro ou Falso](#14-memória-virtual-e-paginação--verdadeiro-ou-falso)
15. [Sistemas de Arquivos e VFS — Verdadeiro ou Falso](#15-sistemas-de-arquivos-e-vfs--verdadeiro-ou-falso)
16. [EXT4 — Preenchimento de Lacunas](#16-ext4--preenchimento-de-lacunas)
17. [APFS — Preenchimento de Lacunas](#17-apfs--preenchimento-de-lacunas)
18. [FAT32 — Preenchimento de Lacunas](#18-fat32--preenchimento-de-lacunas)
19. [Pipeline de Cache — Preenchimento de Lacunas](#19-pipeline-de-cache--preenchimento-de-lacunas)
20. [MMU / TLB / Page Fault — Preenchimento de Lacunas](#20-mmu--tlb--page-fault--preenchimento-de-lacunas)
21. [Paralelismo / Locks / Deadlock — Preenchimento de Lacunas](#21-paralelismo--locks--deadlock--preenchimento-de-lacunas)
22. [Kernel / VFS / Inodes — Preenchimento de Lacunas](#22-kernel--vfs--inodes--preenchimento-de-lacunas)
23. [Swap / Thrashing / Tabela Invertida — Preenchimento de Lacunas](#23-swap--thrashing--tabela-invertida--preenchimento-de-lacunas)

---

## 1. Ciclo de Busca e Execução (PC, UC, ULA)

### Teoria

O **Ciclo de Busca e Execução (Fetch-Execute Cycle)** é o processo fundamental da CPU:

1. **Busca (Fetch):** O **Program Counter (PC)** contém o endereço da próxima instrução na memória. A **Unidade de Controle (UC)** busca essa instrução e a armazena no **Registrador de Instrução (IR)**.
2. **Decodificação (Decode):** A **UC** decodifica a instrução para determinar qual operação executar e quais operandos utilizar.
3. **Execução (Execute):** A **ULA (Unidade Lógico-Aritmética)** executa a operação (soma, subtração, AND, OR, etc.) sobre os operandos.
4. **Atualização do PC:** A **UC** atualiza o **PC** para o próximo endereço (PC + 1 ou endereço de desvio).

Papéis:
- **PC (Program Counter):** registrador que aponta para a próxima instrução.
- **UC (Unidade de Controle):** coordena a busca, decodificação e controla o fluxo de dados. **É ela quem atualiza o PC**.
- **ULA (Unidade Lógico-Aritmética):** executa operações aritméticas e lógicas. **Não atualiza o PC**.
- **Registradores:** armazenam operandos, resultados intermediários e o próprio PC.

### Questão

> No ciclo de busca e execução, o Program Counter (PC) desempenha um papel crucial. Qual das seguintes alternativas descreve precisamente a interação entre a Unidade de Controle (UC), os registradores e a ULA?

### Resposta Correta

A **UC decodifica a instrução apontada pelo PC** e coordena a execução. A **ULA realiza as operações aritméticas/lógicas** definidas pela instrução decodificada. O **PC é atualizado pela UC** (não pela ULA), seja para a próxima instrução sequencial ou para um desvio.

**Justificativa:** A ULA não tem função de controle — ela apenas processa dados. A atualização do PC é responsabilidade da UC (ou de um incrementador dedicado). A alternativa que atribui à ULA a atualização do PC está incorreta.

---

## 2. Arquitetura de Caches (L1, L2, L3)

### Teoria

A hierarquia de cache em processadores modernos segue esta organização típica:

| Cache | Tamanho típico | Associatividade | Compartilhamento | Latência (ciclos) |
|---|---|---|---|---|
| **L1** | 32–64 KB | 8-way | **Privada por core** (dividida em L1d + L1i) | ~2–4 ciclos |
| **L2** | 256–512 KB | 8–16 way | Geralmente **privada por core** (em CPUs modernas) | ~10–15 ciclos |
| **L3** | 2–64 MB | 16–20 way | **Compartilhada entre todos os cores** | ~30–50 ciclos |

Características importantes:
- **L1i (Instruction Cache):** cache de instruções, exclusiva para o ciclo de busca.
- **L1d (Data Cache):** cache de dados.
- **Coerência de cache:** protocolos como MESI garantem que todos os cores vejam dados consistentes.
- **Inclusão vs Exclusão:** L3 geralmente é inclusiva (contém cópias das L2), mas designs modernos usam NINE (Non-Inclusive Non-Exclusive).

### Questão

> Sobre a arquitetura de caches (L1, L2, L3) em processadores modernos. Qual das alternativas reflete a correta organização e comportamento físico/lógico dessas memórias?

### Resposta Correta

**L1 é privada por core** (tipicamente dividida em L1d e L1i), **L2 é privada por core** (na maioria das CPUs modernas Intel/AMD), e **L3 é compartilhada entre todos os cores**.

**Justificativa:** A alternativa que afirma "L1 e L2 são compartilhadas e L3 é exclusiva" inverte a realidade. Caches L1 e L2 ficam próximas a cada core para baixa latência; L3 é um pool maior compartilhado para reduzir a taxa de miss.

---

## 3. Unidades Coprocessadoras (FPU, GPU, NPU)

### Teoria

Com o aumento da especialização, a **ULA clássica** (que lida com inteiros) foi complementada por unidades dedicadas:

| Unidade | Função principal | Característica |
|---|---|---|
| **ULA** | Operações inteiras (aritmética, lógica, shifts) | Baixa latência, uso geral |
| **FPU** | Operações de ponto flutuante (IEEE 754) | Alta precisão, latência maior que ULA; usa instruções SIMD (SSE, AVX) |
| **GPU** | Processamento gráfico e paralelo massivo | Arquitetura SIMT (Single Instruction, Multiple Threads); centenas/milhares de cores simples |
| **NPU** | Aceleração de Deep Learning | Operações matriciais (INT8, FP16); baixa precisão, alto throughput |

### Questão

> O surgimento de unidades especializadas como FPU, GPU e NPU transformou o papel clássico da ULA. Sobre a divisão de trabalho entre elas, assinale a alternativa correta:

### Resposta Correta

**A ULA lida com inteiros, a FPU processa ponto flutuante via instruções SIMD de alta latência, a GPU foca em paralelismo massivo de threads simples e a NPU acelera operações matriciais de baixa precisão.**

**Justificativa:** Cada unidade tem seu domínio. A FPU não lida com inteiros (isso é da ULA). A GPU não é para operações precisas — é para throughput massivo. A NPU sacrifica precisão (INT8/FP16) por eficiência em matrizes de Deep Learning.

---

## 4. Hierarquia de Memória

### Teoria

A hierarquia de memória equilibra três fatores conflitantes: **velocidade**, **capacidade** e **custo**.

```
Mais rápida, menor capacidade, maior custo
    |
    Registradores (1 ciclo, ~1 KB)
    Cache L1 (~4 ciclos, ~64 KB)
    Cache L2 (~12 ciclos, ~512 KB)
    Cache L3 (~40 ciclos, ~16 MB)
    RAM (DRAM) (~100–300 ciclos, ~GB)
    Armazenamento Externo (NVMe: ~μs, SSD: ~100μs, HDD: ~10ms, ~TB)
    |
Mais lenta, maior capacidade, menor custo
```

**Princípio da Localidade:**
- **Localidade Temporal:** dados/instruções acessados recentemente tendem a ser acessados novamente.
- **Localidade Espacial:** dados próximos a um acesso tendem a ser acessados.

### Questão

> A hierarquia de memória busca balancear capacidade, custo e tempo de acesso. Ordenando do menor tempo de acesso (mais rápida) e menor capacidade para o maior tempo de acesso (mais lenta) e maior capacidade, temos:

### Resposta Correta

**Registradores → Cache L1 → Cache L2 → RAM → Armazenamento Externo (NVMe/HDD).**

**Justificativa:** Esta é a ordem clássica da hierarquia de memória. Note que L3 e NVMe podem aparecer como variações, mas a sequência principal é registradores → L1 → L2 → RAM → disco.

---

## 5. Memórias DDR (Double Data Rate)

### Teoria

**DDR (Double Data Rate)** significa que os dados são transferidos **nas duas bordas do clock** (subida e descida), dobrando a taxa de transferência em relação ao SDR (Single Data Rate).

| Geração | Clock (MHz) | Taxa (MT/s) | Tensão |
|---|---|---|---|
| DDR4 | 800–1600 | 1600–3200 | 1.2V |
| DDR5 | 1600–2800 | 3200–5600+ | 1.1V |

Características que **não** definem DDR:
- ❌ Full-Duplex (ler e escrever simultaneamente) — DDR usa barramento compartilhado half-duplex.
- ❌ Canais duplos (Dual Channel) — é uma configuração, não a definição de DDR.
- ❌ Taxa de clock dobrada — o clock permanece o mesmo; a taxa de transferência dobra.

### Questão

> As memórias DDR (Double Data Rate) evoluíram através de gerações (DDR4, DDR5). A principal característica técnica que define o termo "Double Data Rate" é:

### Resposta Correta

**A transferência de dados ocorre tanto na borda de subida quanto na borda de descida do sinal de clock.**

**Justificativa:** O termo "Double Data Rate" refere-se especificamente a isso: dois dados por ciclo de clock. As alternativas sobre full-duplex, canais duplos ou clock dobrado são incorretas.

---

## 6. NTFS — Master File Table (MFT)

### Teoria

O **NTFS** (New Technology File System) organiza todos os arquivos e diretórios através da **Master File Table (MFT)**.

Estrutura da MFT:
- Cada arquivo/pasta tem ao menos um registro de 1 KB na MFT.
- O registro contém atributos: `$STANDARD_INFORMATION`, `$FILE_NAME`, `$DATA`, `$SECURITY_DESCRIPTOR`, etc.

**Arquivos muito pequenos (< ~1 KB):** são armazenados **diretamente dentro do registro da MFT** como **dados residentes (resident data)**. Isso elimina a necessidade de blocos de dados separados, economizando espaço e acelerando o acesso.

**Arquivos maiores:** o atributo `$DATA` torna-se **não-residente** e aponta para clusters no disco via run-length encoding.

Outros componentes:
- `$LogFile`: journaling do NTFS (redo/undo logs para metadados).
- `$Bitmap`: controle de clusters livres/ocupados.
- `$MFTMirr`: backup do início da MFT (proteção).

### Questão

> No sistema de arquivos NTFS, a Master File Table (MFT) desempenha um papel central. Como o NTFS gerencia arquivos extremamente pequenos (geralmente menores que 1KB)?

### Resposta Correta

**Eles são armazenados diretamente como dados residentes dentro do próprio registro da MFT.**

**Justificativa:** Arquivos pequenos são mantidos dentro da MFT (resident data), sem alocar clusters separados. A alternativa que menciona `$LogFile` está incorreta — o journaling não armazena dados de arquivos, apenas registros de transação.

---

## 7. EXT4 — Extents

### Teoria

O **EXT4** substituiu o mapeamento por **blocos indiretos** do EXT3 pelo conceito de **Extents**.

**Blocos Indiretos (EXT3):** Cada bloco de dados era apontado individualmente. Para arquivos grandes, usava-se blocos indiretos duplos e triplos, gerando alto overhead de metadados e múltiplos acessos a disco.

**Extents (EXT4):** Um **extent** é um conjunto de blocos físicos contíguos. Um único extent descreve até 128 MB de dados contínuos com apenas 6 campos:
- `ee_block` (bloco lógico inicial)
- `ee_len` (comprimento)
- `ee_start_hi` / `ee_start_lo` (bloco físico inicial)

Vantagens:
- Redução drástica de metadados (menos ponteiros).
- Menos fragmentação (alocação contígua).
- Desempenho melhorado em arquivos grandes.

### Questão

> O sistema de arquivos EXT4 introduziu o conceito de "Extents" para substituir o antigo mapeamento de blocos indiretos do EXT3. A principal vantagem dos Extents é:

### Resposta Correta

**Reduzir a sobrecarga de metadados ao agrupar blocos contíguos em uma única entrada, eliminando a necessidade de múltiplos níveis de indireção.**

**Justificativa:** Extents descrevem intervalos contíguos de blocos com uma única entrada, em vez de um ponteiro por bloco. Isso reduz metadados, acelera a navegação e diminui a fragmentação. A alternativa "eliminar metadados" é incorreta — metadados continuam existindo, apenas são mais compactos.

---

## 8. APFS — Clones e Copy-on-Write

### Teoria

O **APFS (Apple File System)** foi projetado para SSDs/Flash com recursos avançados:

| Recurso | Descrição |
|---|---|
| **Copy-on-Write (CoW)** | Clones de arquivos compartilham blocos; apenas quando um é modificado, novos blocos são alocados |
| **Snapshots** | Instantâneos point-in-time do volume |
| **Space Sharing** | Múltiplos volumes compartilham o mesmo pool de armazenamento livre |
| **Clones** | Cópia instantânea de arquivos sem duplicar dados |
| **Encryption** | Criptografia nativa por arquivo |
| **Integrity** | Checksums para proteção contra bit-rot |

**Clone:** `cp --reflink` (macOS `clonefile`). Cria um ponteiro para os mesmos blocos do original. Apenas quando um dos dois é modificado, o CoW aloca novos blocos.

### Questão

> O APFS (Apple File System) foi projetado especificamente com foco em memórias Flash/SSD. Qual recurso nativo do APFS permite criar cópias instantâneas de arquivos (clones) ocupando espaço em disco adicional quase nulo no momento da criação?

### Resposta Correta

**Copy-on-Write (Clones).**

**Justificativa:** O APFS implementa clones via Copy-on-Write. O clone compartilha todos os blocos com o original; apenas em modificações futuras o espaço é consumido. Não tem relação com bit-rot protection.

---

## 9. FAT32 — Limitação de 4 GB

### Teoria

O **FAT32** (File Allocation Table 32) usa um campo de **32 bits** para armazenar o tamanho do arquivo no diretório. Isso limita:

- **Tamanho máximo de arquivo:** 2³² − 1 = **4.294.967.295 bytes = 4 GB − 1 byte**
- **Tamanho máximo de volume:** 2 TB (com setores de 512 bytes)

Alternativas:
- **exFAT:** criado pela Microsoft para superar as limitações do FAT32 sem o overhead do NTFS. Suporta arquivos > 4 GB e volumes > 64 ZB.
- **NTFS:** suporta arquivos até 16 EB, mas com mais overhead de metadados.

### Questão

> O sistema de arquivos FAT32 possui uma limitação arquitetural famosa decorrente do tamanho do campo utilizado para registrar o tamanho de cada arquivo em sua tabela. Essa limitação restringe o tamanho máximo de um arquivo individual a:

### Resposta Correta

**4 GB menos 1 byte.**

**Justificativa:** O campo de 32 bits sem sinal para o tamanho do arquivo permite no máximo 4.294.967.295 bytes. A alternativa "2 GB menos 1 byte" seria para um campo de 32 bits **com sinal**. ExFAT foi a solução da Microsoft para superar esse limite.

---

## 10. TLB Miss com Page Hit

### Teoria

A **TLB (Translation Lookaside Buffer)** é um cache de traduções de endereços virtuais para físicos, operado pela **MMU (Memory Management Unit)**.

| Cenário | Ação | Custo |
|---|---|---|
| **TLB Hit** | Tradução instantânea | 1 ciclo |
| **TLB Miss + Page Hit** | MMU percorre a Tabela de Páginas (page walk) na RAM | ~10–100 ciclos |
| **TLB Miss + Page Fault** | Página não está na RAM → interrupção → kernel carrega do disco | ~10⁷ ciclos |

**TLB Miss com Page Hit:** a página está na RAM, mas a tradução não está na TLB. A MMU realiza um **page walk** (caminhada pela tabela de páginas multinível) para encontrar a entrada e carregá-la na TLB. O processo **não** é suspenso e **não** há acesso a disco.

### Questão

> Quando ocorre um TLB Miss, mas a página correspondente está presente na memória RAM (Page Hit na Tabela de Páginas), qual é o impacto no processamento?

### Resposta Correta

**A MMU percorre a tabela de páginas para obter a tradução e carrega a entrada na TLB; o processo continua sem acesso a disco.**

**Justificativa:** Não há interrupção de hardware, nem suspensão do processo, nem swap. O page walk resolve a tradução a partir da tabela de páginas já residente na RAM. Apenas um TLB Miss com **Page Fault** (página ausente) gera interrupção e swap.

---

## 11. Journaling — Metadata Journaling (Ordered Mode)

### Teoria

**Journaling** garante consistência do sistema de arquivos após falhas, registrando operações pendentes em um log (journal).

Modos de journaling no EXT4:

| Modo | O que é journalado | Segurança | Desempenho |
|---|---|---|---|
| **Writeback** | Apenas metadados | Baixa (dados podem ficar corrompidos) | Alto |
| **Ordered (Metadata Journaling)** | Apenas metadados, mas **dados são escritos primeiro** | Média | Médio |
| **Data (Full Journaling)** | Metadados **e** dados | Alta | Baixo |

**Ordered Mode (padrão no EXT4):**
1. Dados do usuário são escritos nos blocos finais **primeiro**.
2. Metadados (ponteiros, tamanho, timestamps) são escritos no **journal**.
3. Após confirmação, metadados são aplicados (checkpoint).
4. Se o sistema falha, o journal permite reaplicar (redo) ou descartar (undo) operações incompletas.

Isso garante que metadados nunca apontem para blocos de dados corrompidos (pois os dados já foram escritos).

### Questão

> Sistemas de arquivos modernos usam Journaling para garantir a consistência estrutural. No modo de journaling conhecido como "Metadata Journaling" (ou Ordered Mode), o que é gravado no log diário?

### Resposta Correta

**Apenas os metadados são gravados no journal; os dados do usuário são escritos diretamente nos blocos finais antes da confirmação dos metadados.**

**Justificativa:** No Ordered Mode, apenas metadados vão para o journal. Dados são escritos primeiro nos blocos finais para garantir que, se a falha ocorrer, os metadados no journal nunca referenciem dados inválidos. A alternativa que diz "dados e metadados são duplicados" descreve o Full Data Journaling.

---

## 12. FPU, GPU, NPU — Verdadeiro ou Falso

### Teoria

Revisão das unidades:

| Unidade | Opera com | Precisão | Arquitetura | Aplicação |
|---|---|---|---|---|
| **FPU** | Ponto flutuante (float/double) | Alta | Pipeline escalar/SIMD | Cálculos científicos, 3D |
| **GPU** | Paralelismo massivo | Baixa/média | SIMT (centenas de cores) | Gráficos, GPGPU |
| **NPU** | Matrizes (INT8, FP16) | Baixa | Systolic array | Deep Learning / IA |

### Questão

> **[Coprocessadoras (FPU, GPU, NPU)]** Avalie as sentenças abaixo como Verdadeiras (V) ou Falsas (F) e assinale a sequência correta:
>
> I. A FPU lida nativamente com operações matemáticas de inteiros de alta precisão em sistemas embarcados.
>
> II. GPUs utilizam uma arquitetura do tipo SIMD/SIMT (Single Instruction, Multiple Threads/Data) otimizada para throughput massivo.
>
> III. NPUs aceleram a execução de operações matriciais com tipos de dados de baixa precisão (como INT8 ou FP16) comuns em Deep Learning.
>
> IV. O barramento PCIe é um limitador crítico para o desempenho de processamento quando grandes volumes de dados são transferidos para a GPU externa.

### Resposta Correta

**F, V, V, V**

**Justificativa:**
- **I — Falsa:** FPU lida com **ponto flutuante**, não com inteiros. Inteiros são domínio da ULA.
- **II — Verdadeira:** SIMD/SIMT é a arquitetura fundamental das GPUs para throughput massivo.
- **III — Verdadeira:** NPUs são projetadas para operações matriciais de baixa precisão (INT8, FP16) em Deep Learning.
- **IV — Verdadeira:** PCIe é um gargalo conhecido para transferência de dados CPU ↔ GPU.

---

## 13. Escalonamento de Processos — Verdadeiro ou Falso

### Teoria

| Algoritmo | Preemptivo? | Descrição |
|---|---|---|
| **FCFS (First-Come, First-Served)** | Não | Executa na ordem de chegada; sofre do efeito comboio |
| **SJF (Shortest Job First)** | Não | Seleciona o processo com menor tempo de execução restante |
| **SRTF (Shortest Remaining Time First)** | **Sim** | Versão preemptiva do SJF |
| **Round Robin** | Sim | Cada processo recebe um quantum de tempo; se não termina, volta ao fim da fila |

**Relação RR e FCFS:** Quando o quantum do Round Robin é **infinitamente maior** que o tempo de execução de qualquer processo, cada processo executa até o fim sem ser interrompido, comportamento idêntico ao FCFS.

**Hard Real-Time:** Prioriza o **cumprimento de deadlines** (determinismo), não o throughput. Perder um deadline em hard real-time pode ser catastrófico.

**Context Switch:** Ao trocar de processo, a MMU precisa invalidar/atualizar a TLB (Translation Lookaside Buffer) e os mapas de paginação, gerando overhead de hardware.

### Questão

> **[Escalonamento]** Avalie as sentenças abaixo como Verdadeiras (V) ou Falsas (F) e assinale a sequência correta:
>
> I. O algoritmo Round Robin torna-se idêntico ao First-Come, First-Served (FCFS) se o tamanho do quantum de tempo for infinitamente maior que o tempo de execução dos processos.
>
> II. Escalonamento em Sistemas de Tempo Real Rígido (Hard Real-Time) prioriza o throughput total em detrimento do determinismo de prazos (deadlines).
>
> III. O algoritmo Shortest Remaining Time First (SRTF) é a versão preemptiva do Shortest Job First (SJF).
>
> IV. Mudanças de contexto entre processos geram sobrecarga de hardware devido à necessidade de invalidação/atualização dos mapas de paginação na MMU.

### Resposta Correta

**V, F, V, V**

**Justificativa:**
- **I — Verdadeira:** Quantum infinito → cada processo roda até terminar → comportamento FCFS.
- **II — Falsa:** Hard Real-Time prioriza **deadlines**, não throughput.
- **III — Verdadeira:** SRTF = SJF preemptivo; a cada novo processo, o scheduler verifica se o processo atual ainda tem o menor tempo restante.
- **IV — Verdadeira:** Toda troca de contexto requer invalidar a TLB e atualizar registradores da MMU (como CR3 no x86).

---

## 14. Memória Virtual e Paginação — Verdadeiro ou Falso

### Teoria

**Tabela de Páginas Invertida:** Em vez de uma entrada por página virtual (que pode ser enorme em sistemas 64-bit), mantém uma entrada **por frame físico**. Economiza memória em sistemas com grandes espaços de endereçamento.

**Page Fault:** Ocorre quando a MMU tenta traduzir um endereço virtual e a página não está carregada na RAM. O kernel trata a falta carregando do disco (swap).

**Huge Pages:** Páginas maiores (2 MB ou 1 GB vs 4 KB). **Reduzem** o número de entradas na TLB para um determinado conjunto de dados, **diminuindo** TLB misses e melhorando desempenho em bancos de dados.

**LRU (Least Recently Used):** Substitui a página que **não foi acessada há mais tempo** (menos recentemente usada), não a que está na memória há mais tempo (essa seria FIFO).

### Questão

> **[Memória Virtual e Paginação]** Avalie as sentenças abaixo como Verdadeiras (V) ou Falsas (F) e assinale a sequência correta:
>
> I. A Tabela de páginas invertida mantém uma entrada para cada frame físico da RAM, em vez de uma entrada por página lógica do processo, economizando espaço em sistemas com grande espaço de endereçamento.
>
> II. Um "Page Fault" ocorre quando a MMU tenta traduzir um endereço cuja página lógica correspondente não está carregada na memória física RAM.
>
> III. O uso de Huge Pages (páginas de tamanho expandido) aumenta o overhead de buscas na TLB para bancos de dados de larga escala.
>
> IV. O algoritmo de substituição de páginas LRU (Least Recently Used) substitui a página que está na memória há mais tempo, independente de quando foi acessada.

### Resposta Correta

**V, V, F, F**

**Justificativa:**
- **I — Verdadeira:** Tabela invertida → 1 entrada por frame físico, economizando espaço.
- **II — Verdadeira:** Definição clássica de Page Fault.
- **III — Falsa:** Huge Pages **reduzem** o overhead da TLB (menos entradas necessárias), não aumentam.
- **IV — Falsa:** LRU substitui a página **menos recentemente usada**, não a mais antiga (FIFO que faz isso).

---

## 15. Sistemas de Arquivos e VFS — Verdadeiro ou Falso

### Teoria

**Metadados de arquivo:** nome, permissões, timestamps, tamanho, ponteiros para blocos. **Não** incluem o conteúdo textual do arquivo — isso são os **dados** do arquivo.

**Inode (Linux):** Estrutura que armazena metadados (permissões, timestamps, ponteiros para blocos). **Não armazena o nome do arquivo** — o nome fica no diretório (dentry).

**VFS (Virtual File System):** Camada de abstração do kernel Linux que permite suportar múltiplos sistemas de arquivos. Mantém caches:
- **dentry cache:** acelera resolução de caminhos (ex: `/home/user/file.txt`).
- **inode cache:** acelera acesso a inodes.
- **page cache:** acelera acesso a blocos de dados.

**Hard Links:** Múltiplos nomes de diretório apontando para o mesmo inode. **Não podem cruzar sistemas de arquivos** (partições diferentes têm tabelas de inodes distintas).

**Soft Links (Symlinks):** Podem cruzar sistemas de arquivos (são apenas arquivos especiais contendo o caminho de destino).

### Questão

> **[Sistemas de Arquivos e VFS]** Avalie as sentenças abaixo como Verdadeiras (V) ou Falsas (F) e assinale a sequência correta:
>
> I. Metadados de um arquivo incluem seu nome, conteúdo textual completo, permissões de segurança e carimbos de data/hora.
>
> II. No Linux, um Inode armazena os metadados do arquivo e os ponteiros para os blocos de dados, mas não armazena o nome do arquivo.
>
> III. O VFS gerencia o cache de nomes de caminhos (dentry cache) para acelerar a resolução de diretórios frequentemente acessados.
>
> IV. Hard links criados em sistemas Unix podem apontar para arquivos localizados em partições de sistemas de arquivos fisicamente distintos.

### Resposta Correta

**F, V, V, F**

**Justificativa:**
- **I — Falsa:** O **conteúdo textual** não é metadado — é o dado do arquivo. Metadados são nome, permissões, timestamps, etc.
- **II — Verdadeira:** O inode contém metadados e ponteiros para blocos; o nome fica no diretório (dentry).
- **III — Verdadeira:** O VFS mantém o dentry cache para acelerar a resolução de caminhos.
- **IV — Falsa:** Hard links **não podem** cruzar sistemas de arquivos (partições diferentes). Symlinks podem.

---

## 16. EXT4 — Preenchimento de Lacunas

### Questão

> "EXT4 substituiu blocos indiretos pelo conceito de **\_\_\_\_\_\_\_\_** , que agrupa blocos contíguos. O recurso de alocação **\_\_\_\_\_\_\_\_** adia a decisão física de gravação até os buffers esvaziarem, reduzindo fragmentação. Além disso, a indexação de grandes diretórios usa árvores orientadas a hash chamadas **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**Extents / Atrasada (Delayed) / H-Trees**

**Justificativa:**
1. **Extents:** Agrupam blocos contíguos em uma única entrada de metadado.
2. **Alocação Atrasada (Delayed Allocation):** O EXT4 adia a alocação física até que os buffers sejam liberados (via `fsync` ou pressão de memória), permitindo ao alocador escolher blocos contíguos e reduzir fragmentação.
3. **H-Trees (HTree):** Índice baseado em hash para diretórios grandes, substituindo a busca linear do EXT3 e reduzindo a complexidade de O(n) para O(log n).

---

## 17. APFS — Preenchimento de Lacunas

### Questão

> "APFS implementa o mecanismo de **\_\_\_\_\_\_\_\_** , o que significa que duplicar um arquivo não consome espaço inicial. O recurso de **\_\_\_\_\_\_\_\_** permite que vários volumes lógicos dinâmicos usem o mesmo pool de armazenamento livre físico. Toda a sua arquitetura foi otimizada para tirar vantagem nativa de mídias **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**Copy-on-Write (Clones) / Compartilhamento de Espaço / Flash (SSDs)**

**Justificativa:**
1. **Copy-on-Write (CoW) / Clones:** Clones compartilham blocos; espaço só é consumido em modificações.
2. **Compartilhamento de Espaço (Space Sharing):** Permite que múltiplos volumes APFS no mesmo contêiner compartilhem dinamicamente o espaço livre.
3. **Flash (SSDs):** O APFS foi projetado do zero para SSDs, com otimizações como TRIM nativo e alocação que minimiza write amplification.

---

## 18. FAT32 — Preenchimento de Lacunas

### Questão

> "FAT32 mapeia o espaço em disco usando uma tabela de encadeamento simples indexada por números de **\_\_\_\_\_\_\_\_** . Devido à largura desse campo de controle, arquivos individuais estão limitados rigidamente ao tamanho de **\_\_\_\_\_\_\_\_** . Para solucionar isso em mídias de alta capacidade sem o overhead do NTFS, a Microsoft projetou o **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**Clusters / 4 GB menos 1 byte / exFAT**

**Justificativa:**
1. **Clusters:** O FAT32 usa uma tabela de alocação indexada por números de cluster (32 bits), encadeando clusters para formar arquivos.
2. **4 GB menos 1 byte:** Limite do campo de 32 bits sem sinal para o tamanho do arquivo.
3. **exFAT:** Sistema de arquivos da Microsoft que remove o limite de 4 GB e é leve (sem journaling), ideal para cartões SD e pendrives.

---

## 19. Pipeline de Cache — Preenchimento de Lacunas

### Questão

> "As instruções no ciclo de instrução exigem barramentos limpos. A busca é realizada inicialmente na cache **\_\_\_\_\_\_\_\_** . Se ocorrer um **\_\_\_\_\_\_\_\_** , a busca propaga-se para as caches inferiores e, finalmente, para a **\_\_\_\_\_\_\_\_** , gerando maior latência de ciclos."

### Resposta Correta

**L1i / Cache Miss / Memória RAM**

**Justificativa:**
1. **L1i (L1 Instruction Cache):** Cache de nível 1 dedicada a instruções (separada da L1d). A busca de instruções começa aqui.
2. **Cache Miss:** Quando a instrução não está na L1i, a busca propaga para L2, L3 e finalmente RAM.
3. **Memória RAM:** Último nível antes do armazenamento permanente; a latência é de centenas de ciclos.

---

## 20. MMU / TLB / Page Fault — Preenchimento de Lacunas

### Questão

> "A unidade de hardware encarregada de interceptar e traduzir os endereços lógicos em físicos é a **\_\_\_\_\_\_\_\_** . Ela utiliza a **\_\_\_\_\_\_\_\_** localizada próxima ao processador como um atalho de cache de tradução. Quando uma página mapeada não está na RAM, ocorre um **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**MMU / TLB / Page Fault**

**Justificativa:**
1. **MMU (Memory Management Unit):** Hardware da CPU que traduz endereços virtuais para físicos.
2. **TLB (Translation Lookaside Buffer):** Cache de traduções recentes dentro da MMU.
3. **Page Fault:** Exceção gerada quando a página virtual não reside na RAM; o kernel a trata carregando do disco.

---

## 21. Paralelismo / Locks / Deadlock — Preenchimento de Lacunas

### Questão

> "Em sistemas de processamento multicore, a execução de múltiplas threads de forma simultânea e real em cores distintos caracteriza o **\_\_\_\_\_\_\_\_** . Para evitar falhas de concorrência em regiões críticas, utilizam-se primitivas de **\_\_\_\_\_\_\_\_** , que se mal planejadas podem levar a threads entrarem em **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**Paralelismo / Exclusão Mútua (Locks) / Deadlock**

**Justificativa:**
1. **Paralelismo:** Execução simultânea genuína em múltiplos cores (diferente de concorrência, que é intercalada).
2. **Exclusão Mútua (Locks):** Primitivas (mutex, semáforo) que impedem que duas threads acessem uma região crítica simultaneamente.
3. **Deadlock:** Estado onde threads aguardam indefinidamente por recursos retidos umas pelas outras.

---

## 22. Kernel / VFS / Inodes — Preenchimento de Lacunas

### Questão

> "Para abstrair as diferenças entre os diversos sistemas de arquivos (como EXT4, FAT ou NTFS), o sistema operacional usa uma camada de abstração chamada **\_\_\_\_\_\_\_\_** . Por sua vez, ao acessar um arquivo no sistema Linux, o sistema operacional localiza os metadados necessários, como permissões e localização dos blocos de dados no disco, através de estruturas denominadas **\_\_\_\_\_\_\_\_** ."

### Resposta Correta

**VFS (Virtual File System) / Inodes**

**Justificativa:**
1. **VFS (Virtual File System):** Camada de abstração do kernel Linux que provê uma interface comum para diferentes sistemas de arquivos.
2. **Inodes:** Estruturas de dados no disco (e no cache do VFS) que armazenam metadados do arquivo (permissões, timestamps, ponteiros para blocos), mas **não o nome**.

---

## 23. Swap / Thrashing / Tabela Invertida — Preenchimento de Lacunas

### Questão

> "Em cenários de alta demanda por memória RAM, quando o sistema operacional necessita liberar espaço físico movendo dados para o disco, ocorre o processo conhecido como **\_\_\_\_\_\_\_\_** . Caso a taxa de falhas de página se torne excessivamente alta, levando o sistema a gastar mais tempo na transferência de páginas do que na execução de processos, caracteriza-se o estado de **\_\_\_\_\_\_\_\_** . Para mitigar o consumo de memória das estruturas de tradução em sistemas de 64 bits com grandes espaços de endereçamento, muitos kernels modernos optam pelo uso de uma **\_\_\_\_\_\_\_\_** , que mapeia o endereço físico diretamente, otimizando o uso de memória da própria estrutura de controle."

### Resposta Correta

**Page Out (Swap) / Thrashing / Tabela de Páginas Invertida**

**Justificativa:**
1. **Page Out (Swap):** Processo de mover páginas da RAM para o disco (swap out) para liberar memória física.
2. **Thrashing:** Estado em que o sistema gasta mais tempo com paginação (page in/page out) do que executando processos. Ocorre quando a soma dos working sets excede a RAM disponível.
3. **Tabela de Páginas Invertida:** Estrutura que mantém uma entrada por frame físico (em vez de por página virtual), economizando memória em sistemas 64-bit com grandes espaços de endereçamento.
