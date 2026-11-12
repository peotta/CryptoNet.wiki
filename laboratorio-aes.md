# AES e modos de operação

As rodadas do AES operação por operação e a comparação de ECB, CBC, CTR e GCM diante de Eva, que observa e altera a cifra.

- **Categoria:** Criptografia Simétrica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/aes>
- **Motor:** didático (ECB, CBC e CTR) e real (GCM, pela Web Crypto)
- **Código-fonte:** `src/labs/aes/` (interface e fluxos) e `src/crypto/aes.ts` (operações)
- **Padrões e referências:** [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES); NIST [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (ECB, CBC e CTR) e [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (GCM).

## 1. Objetivos de aprendizagem

- Descrever a estrutura do AES: bloco de 128 bits, chaves de 128, 192 e 256 bits, e as operações SubBytes, ShiftRows, MixColumns e AddRoundKey.
- Explicar confusão e difusão e identificar qual operação do AES contribui para cada propriedade.
- Diferenciar cifra de bloco de modo de operação, e justificar por que o modo importa tanto quanto o algoritmo.
- Observar o vazamento de padrões do ECB e a ausência dele em CBC, CTR e GCM.
- Mostrar o que um atacante (Eva) consegue fazer ao alterar bits da cifra em cada modo, sem conhecer a chave.
- Reconhecer o AES-GCM como criptografia autenticada (AEAD) e o papel do nonce.

## 2. Fundamentação

O AES opera em blocos de 16 bytes e repete rodadas de SubBytes, ShiftRows, MixColumns e AddRoundKey (10 rodadas com chave de 128 bits). O modo de operação define como os blocos se combinam: o ECB vaza padrões (blocos iguais geram cifras iguais), o CBC e o CTR os ocultam, mas só o GCM, um modo autenticado, detecta a adulteração por Eva.

**Artigos originais.**

- Daemen, J.; Rijmen, V. *AES Proposal: Rijndael*. Documento enviado ao NIST no concurso do AES, versão revista, 1999. [Acessar o documento (PDF, NIST)](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/aes-development/rijndael-ammended.pdf).
- McGrew, D. A.; Viega, J. *The Security and Performance of the Galois/Counter Mode (GCM) of Operation*. In: INDOCRYPT 2004, Lecture Notes in Computer Science, v. 3348, p. 343-355. Springer, 2004. [Acessar o artigo (ePrint IACR 2004/193)](https://eprint.iacr.org/2004/193).

### 2.1 Diagramas da cifragem de um bloco e dos modos de operação

Os diagramas abaixo mostram o AES em uso, antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e, quando indicado, altera a cifra. **K** é a chave secreta compartilhada, **P_i** é o bloco i do texto claro (16 bytes), **C_i** o bloco i da cifra, **E** a cifragem de um bloco com o AES e **D** a decifragem. A chave K foi combinada antes por um canal seguro.

#### 2.1.1 Cifragem de um bloco com as rodadas do AES (AES-128, 10 rodadas)

A chave é expandida em chaves de rodada. O bloco de 16 bytes entra em uma matriz de estado e recebe o AddRoundKey inicial. As rodadas 1 a 9 aplicam, em ordem, SubBytes (substituição não linear byte a byte pela caixa S), ShiftRows (deslocamento das linhas), MixColumns (mistura linear das colunas) e AddRoundKey (XOR com a chave da rodada). A rodada 10 é igual, mas sem MixColumns. Bob, que tem a mesma chave, aplica as operações inversas em ordem inversa e recupera o bloco. Uma única cifragem de bloco, sozinha, não define como cifrar uma mensagem longa: isso é papel do modo de operação.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>A: Expande K nas chaves de rodada
    A->>A: Estado = bloco de 16 bytes
    A->>A: AddRoundKey com a chave da rodada 0
    A->>A: Rodadas 1 a 9: SubBytes, ShiftRows, MixColumns, AddRoundKey
    A->>A: Rodada 10: SubBytes, ShiftRows, AddRoundKey
    A->>B: Bloco cifrado de 16 bytes
    Note over E: Eva vê o bloco cifrado
    B->>B: Expande K nas mesmas chaves de rodada
    B->>B: Aplica as operações inversas em ordem inversa
    B->>B: Recupera o bloco original
```

*Figura 2.1.1 (sequência).* Cifragem de um bloco com as rodadas do AES.

#### 2.1.2 Modo ECB: blocos iguais geram cifras iguais (o modo que vaza padrões)

No ECB, cada bloco é cifrado de forma independente, com a mesma chave: C_i = E(K, P_i). Dois blocos de texto claro iguais produzem dois blocos cifrados iguais, de modo que Eva enxerga a estrutura da mensagem mesmo sem decifrar (o exemplo clássico é a imagem cifrada em ECB cujo contorno continua visível). Como os blocos são independentes, Eva também pode trocar, repetir ou remover blocos, e Bob decifra tudo sem perceber. O ECB não deve ser usado para mensagens com mais de um bloco.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    A->>A: C1 = E(K, P1)
    A->>A: C2 = E(K, P2)
    A->>A: C3 = E(K, P3), com P3 igual a P1
    A->>E: C1, C2, C3
    Note over E: C3 é igual a C1, então Eva<br/>sabe que P3 é igual a P1
    E->>E: Troca a ordem dos blocos
    E->>B: C3, C2, C1
    B->>B: Decifra cada bloco de forma independente
    Note over B: Bob aceita o texto<br/>reordenado, sem erro algum
```

*Figura 2.1.2 (sequência).* Modo ECB: blocos iguais geram cifras iguais.

#### 2.1.3 Modo CBC: encadeamento com vetor de inicialização (cada bloco depende do anterior)

No CBC, Alice sorteia um vetor de inicialização (IV) imprevisível e cifra cada bloco após um XOR com a cifra anterior: C_i = E(K, P_i ⊕ C_(i-1)), com C_0 = IV. Blocos iguais deixam de gerar cifras iguais. Bob decifra cada bloco e aplica o XOR com a cifra anterior. Se Eva inverte um bit de C_i, o bloco P_i sai totalmente embaralhado e o bloco seguinte, P_(i+1), sofre a inversão do mesmo bit. O CBC oculta padrões, mas não autentica: a alteração passa sem que Bob receba um aviso.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    A->>A: Sorteia o IV imprevisível
    A->>A: C1 = E(K, P1 ⊕ IV)
    A->>A: C2 = E(K, P2 ⊕ C1)
    A->>E: IV, C1, C2
    E->>E: Inverte um bit de C1, obtendo C1'
    E->>B: IV, C1', C2
    B->>B: P1' = D(K, C1') ⊕ IV, bloco totalmente corrompido
    B->>B: P2' = D(K, C2) ⊕ C1', com o mesmo bit invertido
    Note over B: Nenhum erro é sinalizado:<br/>Eva alterou P2 de modo<br/>previsível
```

*Figura 2.1.3 (sequência).* Modo CBC: encadeamento com vetor de inicialização.

#### 2.1.4 Modo CTR: fluxo de chaves gerado pelo contador (cifra de fluxo construída com o AES)

No CTR, o AES não cifra o texto: cifra um contador, produzindo um fluxo de chaves que é combinado com o texto por XOR. Alice usa um nonce único por mensagem e um contador que cresce a cada bloco: C_i = P_i ⊕ E(K, nonce ‖ i). Bob gera o mesmo fluxo e repete o XOR. Não há preenchimento e os blocos podem ser calculados em paralelo. Mas, como a cifragem é um XOR, inverter um bit de C_i inverte o mesmo bit de P_i, e Eva faz mudanças previsíveis sem conhecer K. O nonce nunca pode se repetir com a mesma chave, pois a repetição revela P_1 ⊕ P_2.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    A->>A: Escolhe um nonce único para a mensagem
    A->>A: F1 = E(K, nonce e contador 1)
    A->>A: C1 = P1 ⊕ F1
    A->>E: nonce e C1
    E->>E: Inverte o bit j de C1, obtendo C1'
    E->>B: nonce e C1'
    B->>B: F1 = E(K, nonce e contador 1)
    B->>B: P1' = C1' ⊕ F1
    Note over B: O bit j de P1' está<br/>invertido, sem aviso: o CTR<br/>é maleável
```

*Figura 2.1.4 (sequência).* Modo CTR: fluxo de chaves gerado pelo contador.

#### 2.1.5 Modo GCM: cifragem autenticada (a etiqueta detecta a adulteração)

O GCM combina o CTR, para a confidencialidade, com uma função de autenticação sobre o corpo finito GF(2^128) (GHASH), que produz uma etiqueta de autenticação. Alice usa um nonce único, cifra e calcula a etiqueta sobre a cifra e sobre os dados associados (cabeçalhos em claro, quando houver). Bob recalcula a etiqueta antes de liberar qualquer texto claro. Se Eva alterou um bit da cifra, do nonce ou dos dados associados, as etiquetas diferem e Bob rejeita a mensagem. O GCM é o modo recomendado quando se quer sigilo e integridade juntos, com o mesmo cuidado de nunca repetir o nonce com a mesma chave.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    A->>A: Escolhe um nonce único
    A->>A: C = cifra em CTR do texto claro P
    A->>A: t = GHASH sobre os dados associados e C, com a chave
    A->>E: nonce, C e t
    alt Eva não altera
        E->>B: nonce, C e t
    else Eva inverte um bit de C
        E->>B: nonce, C' e t
    end
    B->>B: Recalcula a etiqueta t' sobre o que recebeu
    alt t' é igual a t
        B->>B: Decifra e entrega P
    else t' é diferente de t
        B->>B: Rejeita sem decifrar
    end
```

*Figura 2.1.5 (sequência).* Modo GCM: cifragem autenticada.

### 2.2 O problema que o AES e os modos de operação resolvem

O AES (*Advanced Encryption Standard*) é uma **cifra de bloco**: uma permutação, controlada pela chave, que transforma um bloco de 128 bits em outro bloco de 128 bits ([FIPS 197](https://csrc.nist.gov/pubs/fips/197/final), Tabela 3). Uma cifra de bloco sozinha só sabe cifrar um bloco. Mensagens reais têm tamanhos quaisquer, e é o **modo de operação** que define como os blocos são combinados: o NIST [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) define ECB, CBC, CFB, OFB e CTR, e o [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) define o GCM. Este laboratório trata de ECB, CBC, CTR e GCM. A escolha do modo muda o que Eva consegue observar e alterar, e por isso o laboratório compara os quatro diante dela. Os objetivos de aprendizagem estão na Seção 1.

### 2.3 Parâmetros e tamanhos

Os três tamanhos de chave compartilham o mesmo bloco e diferem no número de rodadas ([FIPS 197](https://csrc.nist.gov/pubs/fips/197/final), Tabela 3 e seção 5.2).

| Parâmetro | AES-128 | AES-192 | AES-256 | Observação |
| --- | --- | --- | --- | --- |
| Chave | 128 bits (16 bytes) | 192 bits (24 bytes) | 256 bits (32 bytes) | Nk = 4, 6 e 8 palavras de 32 bits |
| Bloco | 128 bits (16 bytes) | 128 bits (16 bytes) | 128 bits (16 bytes) | Nb = 4 palavras, nos três casos |
| Rodadas (Nr) | 10 | 12 | 14 | a última rodada não tem MixColumns |
| Chaves de rodada | 11 blocos de 16 bytes | 13 blocos de 16 bytes | 15 blocos de 16 bytes | Nr + 1, uma por AddRoundKey |
| Palavras da expansão da chave | 44 | 52 | 60 | 4 x (Nr + 1) |

Cada modo acrescenta os seus próprios parâmetros, com as exigências das normas e as escolhas do laboratório:

| Modo | Dado adicional | Exigência da norma | Preenchimento | Autentica? |
| --- | --- | --- | --- | --- |
| ECB | nenhum | para uma mesma chave, um mesmo bloco de texto claro gera sempre o mesmo bloco cifrado ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.1) | texto em múltiplos completos do bloco ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), Apêndice A) | não |
| CBC | IV de 128 bits (o tamanho do bloco) | o IV não precisa ser secreto, mas deve ser **imprevisível** ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2) | idem ECB | não |
| CTR | sequência de contadores | todos os contadores devem ser **distintos**, não só dentro de uma mensagem, mas entre todas as mensagens sob a mesma chave ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.5) | não exige: o último bloco pode ser parcial | não |
| GCM | IV (nonce) de 1 a 2^64 - 1 bits, com 96 bits recomendados | o IV deve ser **único** para a mesma chave ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seções 5.2.1.1 e 8) | não exige | sim: etiqueta T de 128, 120, 112, 104 ou 96 bits (64 e 32 só em casos especiais, [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 5.2.1.2) |

Limites do GCM ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 5.2.1.1): o texto claro tem no máximo 2^39 - 256 bits (cerca de 64 GiB), e os dados associados (AAD, *additional authenticated data*), que ficam em claro mas autenticados, têm no máximo 2^64 - 1 bits. Os três comprimentos devem ser múltiplos de 8 bits.

No laboratório, os valores usados são: chaves de 128, 192 ou 256 bits na Parte B (a Parte A usa AES-128); IV de 16 bytes no CBC; nonce de 12 bytes (96 bits) no CTR e no GCM; etiqueta GCM de 16 bytes (128 bits); mensagem de até 160 bytes.

### 2.4 O formato dos dados

As normas definem o algoritmo, e não um formato de mensagem para o CBC ou o CTR. Os desenhos abaixo mostram, por isso, duas coisas distintas: o que o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) e o [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) definem (o estado e o bloco J0 do GCM) e a **disposição adotada no laboratório** (a mensagem do CBC e o bloco contador do CTR). Cada linha do desenho tem 32 bits, numerados da esquerda para a direita. Um campo com mais de 32 bits ocupa várias linhas, e o programa de desenho repete o seu rótulo em cada uma delas: os quatro retângulos "IV (128 bits)" do Esquema 2, por exemplo, são um único campo.

#### 2.4.1 O bloco de entrada e o estado

O AES copia os 16 bytes de entrada para o estado, uma matriz de 4 por 4 bytes, pela regra s[r, c] = in[r + 4c] ([FIPS 197](https://csrc.nist.gov/pubs/fips/197/final), seção 3.4, Eq. 3.6 e Figura 1). Assim, os bytes in0 a in3 formam a **coluna 0** do estado, in4 a in7 a coluna 1, e assim por diante.

```mermaid
packet-beta
  0-7: "in0"
  8-15: "in1"
  16-23: "in2"
  24-31: "in3"
  32-39: "in4"
  40-47: "in5"
  48-55: "in6"
  56-63: "in7"
  64-71: "in8"
  72-79: "in9"
  80-87: "in10"
  88-95: "in11"
  96-103: "in12"
  104-111: "in13"
  112-119: "in14"
  120-127: "in15"
```

*Esquema 1 (bloco de entrada de 128 bits).* Cada linha do desenho é uma coluna do estado: a primeira linha (in0 a in3) é a coluna 0, a segunda (in4 a in7) é a coluna 1, a terceira é a coluna 2 e a quarta é a coluna 3. A saída é copiada de volta pela regra out[r + 4c] = s[r, c] (Eq. 3.7).

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| in0 a in3 | 0 a 31 | 4 bytes | coluna 0 do estado: s[0, 0], s[1, 0], s[2, 0] e s[3, 0] |
| in4 a in7 | 32 a 63 | 4 bytes | coluna 1 do estado |
| in8 a in11 | 64 a 95 | 4 bytes | coluna 2 do estado |
| in12 a in15 | 96 a 127 | 4 bytes | coluna 3 do estado |

#### 2.4.2 A mensagem no CBC (disposição do laboratório)

O laboratório envia o IV de 128 bits e, em seguida, os blocos cifrados. A decifragem usa o IV para o primeiro bloco e o bloco cifrado anterior para os demais: C1 = CIPH(P1 XOR IV) e Cj = CIPH(Pj XOR Cj-1) ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2).

```mermaid
packet-beta
  0-127: "IV (128 bits)"
  128-255: "C1 (128 bits)"
  256-383: "C2 (128 bits)"
  384-511: "Cn (128 bits, e assim por diante)"
```

*Esquema 2 (mensagem CBC no laboratório).* O IV viaja em claro junto com a cifra. A norma recomenda proteger também a integridade do IV ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2, com o Apêndice D), e o CBC sozinho não faz isso.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| IV | 0 a 127 | 128 bits | valor imprevisível combinado por XOR com o primeiro bloco de texto claro |
| C1 | 128 a 255 | 128 bits | primeiro bloco cifrado |
| C2 | 256 a 383 | 128 bits | segundo bloco cifrado, que também alimenta a cifragem do terceiro |
| Cn | 384 a 511 | 128 bits | último bloco (o desenho mostra dois blocos de exemplo) |

#### 2.4.3 O bloco contador do CTR (disposição do laboratório)

No CTR, o AES cifra uma sequência de contadores e o resultado é combinado por XOR com o texto claro: Oj = CIPH(Tj) e Cj = Pj XOR Oj, e o último bloco pode ser parcial, pois C*n = P*n XOR MSB_u(On) ([SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.5). A norma exige apenas que os contadores sejam distintos e deixa a construção para os apêndices. O laboratório monta cada contador como o nonce de 12 bytes seguido de um contador de 32 bits, em ordem de bytes da esquerda para a direita (*big-endian*), que começa em 0 (`src/crypto/aes.ts`, função `ctrXor`).

```mermaid
packet-beta
  0-95: "Nonce (96 bits, 12 bytes)"
  96-127: "Contador i (32 bits)"
```

*Esquema 3 (bloco contador do CTR no laboratório).* O nonce é fixo na mensagem e o contador cresce de 1 em 1 a cada bloco. Se o mesmo nonce for usado em duas mensagens com a mesma chave, os contadores se repetem.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Nonce | 0 a 95 | 96 bits | identifica a mensagem; não é secreto, mas não pode se repetir com a mesma chave |
| Contador i | 96 a 127 | 32 bits | número do bloco, de 0 em diante; distingue os blocos dentro da mensagem |

#### 2.4.4 O bloco J0 do GCM

O GCM deriva dos 96 bits do IV o bloco **pré-contador** J0 = IV || 0^31 || 1. A cifragem do texto claro usa os contadores a partir de inc32(J0), e a etiqueta usa o próprio J0 ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 7.1, passos 2, 3 e 6; a função inc32 está na seção 6.2).

```mermaid
packet-beta
  0-95: "IV (96 bits)"
  96-126: "Zeros (31 bits)"
  127: "1"
```

*Esquema 4 (bloco J0 do GCM com IV de 96 bits).* A função inc32 incrementa apenas os 32 bits da direita, módulo 2^32, e mantém os 96 bits da esquerda. Para IVs de outro comprimento, o J0 é calculado pela função GHASH (seção 7.1, passo 2); o laboratório usa somente 96 bits.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| IV | 0 a 95 | 96 bits | o nonce, que deve ser único para a mesma chave |
| Zeros | 96 a 126 | 31 bits | preenchimento com zeros |
| 1 | 127 | 1 bit | bit final que completa o bloco de 128 bits |

#### 2.4.5 O último bloco da autenticação do GCM

A etiqueta é calculada sobre A || 0^v || C || 0^u || [len(A)]64 || [len(C)]64, em que 0^v e 0^u completam os dados associados e a cifra até múltiplos de 128 bits, e o último bloco leva os dois comprimentos, cada um em 64 bits ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 7.1, passos 4 a 6). A saída do GCM é a cifra C, com o mesmo comprimento do texto claro, e a etiqueta T. No laboratório, a etiqueta de 16 bytes vem logo depois da cifra.

```mermaid
packet-beta
  0-63: "len(A), 64 bits"
  64-127: "len(C), 64 bits"
```

*Esquema 5 (bloco de comprimentos do GCM).* Incluir os comprimentos amarra a etiqueta ao tamanho exato dos dados associados e da cifra. O laboratório não usa dados associados, de modo que len(A) vale 0.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| len(A) | 0 a 63 | 64 bits | comprimento dos dados associados, em bits |
| len(C) | 64 a 127 | 64 bits | comprimento da cifra, em bits |

### 2.5 As operações da rodada

Cada rodada do AES aplica quatro transformações ao estado. A tabela traz o que cada uma faz, com a seção do [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final).

| Operação | O que faz | Seção |
| --- | --- | --- |
| SubBytes | substitui cada byte do estado pelo valor de uma tabela fixa, a caixa S | 5.1.1 |
| ShiftRows | desloca a linha r do estado r posições para a esquerda, com rotação (a linha 0 não muda): s'[r, c] = s[r, (c + r) mod 4] | 5.1.2 |
| MixColumns | multiplica cada coluna do estado por uma matriz fixa, com entradas {02}, {01}, {01} e {03} | 5.1.3 |
| AddRoundKey | combina o estado com a chave da rodada por XOR, coluna a coluna | 5.1.4 |

A cifragem (Algoritmo 1 do [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final), seção 5.1) faz um AddRoundKey inicial, depois as rodadas 1 a Nr - 1 com as quatro operações e, por fim, uma rodada final **sem MixColumns**. As chaves de rodada saem da expansão da chave (seção 5.2), que gera 4 x (Nr + 1) palavras. O diagrama de estrutura interna está no item 2.1.1.

### 2.6 O que dá errado: erros de uso e defesas

A segurança do AES, como cifra de bloco, não está em questão neste laboratório. Os problemas abaixo vêm do **uso** do modo. A tabela descreve efeito, motivo e defesa, em nível defensivo.

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| ECB com dados estruturados | blocos de texto claro iguais geram blocos cifrados iguais, e a estrutura do texto aparece na cifra | cada bloco é cifrado de forma independente e determinística | não usar o ECB; usar um modo com IV ou nonce, de preferência autenticado | [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.1 |
| IV previsível no CBC | quem prevê o IV de uma mensagem pode testar hipóteses sobre o texto claro | a norma exige IV imprevisível, e não apenas único | gerar o IV com gerador aleatório de qualidade criptográfica a cada mensagem | [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2 e Apêndice C |
| Contador repetido no CTR | a confidencialidade dos blocos com contador repetido pode ser perdida | o mesmo fluxo de chaves é combinado com textos claros diferentes | garantir contadores distintos entre todas as mensagens sob a mesma chave | [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.5; [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), Apêndice A |
| CTR e CBC sem autenticação | a cifra pode ser alterada sem que Bob perceba: no CTR, o bit invertido na cifra inverte o mesmo bit no texto claro | o modo cifra, mas não verifica integridade | usar um modo autenticado (GCM) ou acrescentar autenticação separada | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), Apêndice A |
| IV repetido no GCM | a norma classifica como grave: se um IV se repetir, a implementação pode ficar vulnerável a falsificações | a unicidade do IV é exigência de segurança, quase tão importante quanto o sigilo da chave | IV único por chave: construção determinística (campo fixo e contador) ou aleatória com no mínimo 96 bits | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seções 8 e 8.2, e Apêndice A |
| Excesso de mensagens com IV aleatório | a probabilidade de repetição do IV cresce | o IV aleatório de 96 bits tem colisão provável em volume alto | limitar o total de invocações com a mesma chave a 2^32 e trocar a chave antes | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 8.3 |
| Etiqueta truncada | a garantia de autenticidade diminui | etiquetas de 64 e 32 bits só são admitidas em casos específicos | usar etiqueta de 128 bits, como no laboratório | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 5.2.1.2 e Apêndice C |
| Usar o texto decifrado sem conferir a etiqueta | dados adulterados são tratados como válidos | a decifragem autenticada devolve o texto claro somente se a etiqueta conferir; caso contrário, devolve FAIL | descartar tudo quando houver FAIL | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), seção 7.2, passo 8 |
| Preenchimento inadequado | o receptor pode remover bits que não eram de preenchimento | a norma só dá exemplos de preenchimento e deixa o método fora de escopo | usar um método de preenchimento sem ambiguidade, ou um modo que dispense preenchimento | [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), Apêndice A |

### 2.7 O que cada parte e cada modo do laboratório mostram

- **Parte A (o AES bloco a bloco):** calcula um bloco, com a chave e o bloco de entrada em hexadecimal, a partir do exemplo do apêndice C.1 do [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final). A **visão por rodada** agrupa cada rodada, e a visão **todas as operações** mostra cada SubBytes, ShiftRows, MixColumns e AddRoundKey. A última rodada aparece sem MixColumns.
- **Parte B (modos de operação):** a mensagem padrão tem dois blocos iguais, para revelar o vazamento do ECB. As abas escolhem o modo, e o controle "Eva inverte 1 bit da cifra em trânsito" liga a adulteração, com a escolha do bloco alterado. O quadro de blocos mostra o texto claro, o cifrado, o recebido e o recuperado, com o estado de cada bloco (intacto, um bit alterado, corrompido ou rejeitado).

Cenários recomendados, nesta ordem:

1. **ECB sem adulteração:** os dois blocos iguais da mensagem geram dois blocos cifrados iguais, o que Eva vê sem a chave.
2. **ECB com adulteração no bloco 2:** só o bloco 2 é corrompido e os outros ficam íntegros. Bob não percebe.
3. **CBC com adulteração em um bloco intermediário:** o bloco alterado vira lixo e o mesmo bit é invertido no bloco seguinte. Eva controla esse bit, e Bob não percebe.
4. **CTR com adulteração:** muda exatamente o bit invertido. O modo é maleável.
5. **GCM com adulteração:** a etiqueta não confere e Bob rejeita a mensagem inteira.

### 2.8 Limites do modelo

- ECB, CBC e CTR usam a implementação didática (`src/crypto/aes.ts`), que não é resistente a ataques de canal lateral e não serve para proteger dados reais. O GCM usa a Web Crypto do navegador.
- O preenchimento é feito com espaços até completar múltiplos de 16 bytes. É uma escolha didática, e não um dos métodos descritos pelas normas.
- O contador do CTR do laboratório começa em 0, e o do GCM começa em inc32(J0). Os dois modos não são intercambiáveis nem produzem a mesma cifra.
- O GCM é usado com IV de 96 bits, etiqueta de 128 bits e sem dados associados.
- A Parte A cifra um único bloco com AES-128. As chaves de 192 e 256 bits aparecem apenas na Parte B.
- Não há CFB, OFB nem modos de cifragem de disco.
- Os Apêndices B e C do [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (geração de contadores e de IVs) e os Apêndices B e C do [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (garantia da etiqueta) foram consultados apenas nos pontos citados nesta seção. Para uma implementação real, leia-os por inteiro.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (segredo); Mensagem m (texto claro); IV ou nonce (parâmetro público); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (segredo); Cifra recebida (texto cifrado); Resultado da decifragem (texto claro) |
| Eva | Atacante (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); Padrões nos blocos cifrados (parâmetro público); Cifra alterada C' (enviada a Bob) (texto cifrado); Chave K: desconhecida para Eva (segredo) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-ecb-com-eva-alterando-um-bloco): ECB com Eva alterando um bloco
- [Figura 5.1.2](#512-cbc-com-eva-alterando-um-bloco): CBC com Eva alterando um bloco
- [Figura 5.1.3](#513-ctr-com-eva-alterando-um-bloco): CTR com Eva alterando um bloco
- [Figura 5.1.4](#514-gcm-com-eva-alterando-um-bloco): GCM com Eva alterando um bloco

## 5. Cenários

### 5.1 Modos de operação

#### 5.1.1 ECB com Eva alterando um bloco

**Entradas usadas:** modo ECB, chave de 128 bits aleatória.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: C
  Note over n_alice,n_eva: Eva inverte 1 bit do bloco 2 e reenvia a Bob
  n_eva->>n_bob: [adulterada] C'
```

*Figura 5.1.1 (sequência).* ECB com Eva alterando um bloco: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave K | Nenhum cálculo: K já é conhecida por Alice e por Bob e nunca trafega. |
| 2 | Alice escreve a mensagem | Divisão da mensagem em blocos de 16 bytes. |
| 3 | Alice cifra com AES-128 no modo ECB | Cifragem AES-128-ECB. |
| 4 | Eva intercepta a cifra | Interceptação da cifra. |
| 5 | Eva inverte 1 bit do bloco 2 e reenvia a Bob | Inversão de 1 bit no bloco cifrado 2 e reenvio. |
| 6 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 7 | Bob decifra com a chave K | Decifragem AES-128-ECB. |
| 8 | A mensagem chega alterada, sem que Bob perceba | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** O bloco 2 foi decifrado como lixo e os demais permanecem íntegros. Bob não tem como perceber a adulteração: o ECB não autentica.

#### 5.1.2 CBC com Eva alterando um bloco

**Entradas usadas:** modo CBC, chave de 128 bits aleatória.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: (IV, C)
  Note over n_alice,n_eva: Eva inverte 1 bit do bloco 2 e reenvia a Bob
  n_eva->>n_bob: [adulterada] (IV, C')
```

*Figura 5.1.2 (sequência).* CBC com Eva alterando um bloco: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave K | Nenhum cálculo: K já é conhecida por Alice e por Bob e nunca trafega. |
| 2 | Alice escreve a mensagem | Divisão da mensagem em blocos de 16 bytes. |
| 3 | Alice gera um IV aleatório | Sorteio do IV com gerador criptograficamente seguro. |
| 4 | Alice cifra com AES-128 no modo CBC | Cifragem AES-128-CBC. |
| 5 | Eva intercepta a cifra | Interceptação da cifra. |
| 6 | Eva inverte 1 bit do bloco 2 e reenvia a Bob | Inversão de 1 bit no bloco cifrado 2 e reenvio. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave K | Decifragem AES-128-CBC. |
| 9 | A mensagem chega alterada, sem que Bob perceba | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** O bloco 2 virou lixo e o MESMO bit foi invertido no bloco 3: Eva controla a alteração do bloco seguinte (manipulação de bits). Bob não percebe, pois o CBC não autentica.

#### 5.1.3 CTR com Eva alterando um bloco

**Entradas usadas:** modo CTR, chave de 128 bits aleatória.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: (IV, C)
  Note over n_alice,n_eva: Eva inverte 1 bit do bloco 2 e reenvia a Bob
  n_eva->>n_bob: [adulterada] (IV, C')
```

*Figura 5.1.3 (sequência).* CTR com Eva alterando um bloco: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave K | Nenhum cálculo: K já é conhecida por Alice e por Bob e nunca trafega. |
| 2 | Alice escreve a mensagem | Divisão da mensagem em blocos de 16 bytes. |
| 3 | Alice gera um nonce aleatório | Sorteio do nonce com gerador criptograficamente seguro. |
| 4 | Alice cifra com AES-128 no modo CTR | Cifragem AES-128-CTR. |
| 5 | Eva intercepta a cifra | Interceptação da cifra. |
| 6 | Eva inverte 1 bit do bloco 2 e reenvia a Bob | Inversão de 1 bit no bloco cifrado 2 e reenvio. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave K | Decifragem AES-128-CTR. |
| 9 | A mensagem chega alterada, sem que Bob perceba | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** Exatamente o bit invertido por Eva mudou no texto claro: o CTR é maleável, e Eva altera a mensagem de forma controlada sem conhecer a chave. Bob não percebe.

#### 5.1.4 GCM com Eva alterando um bloco

**Entradas usadas:** modo GCM, chave de 128 bits aleatória.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: (nonce, C, tag)
  Note over n_alice,n_eva: Eva inverte 1 bit do bloco 2 e reenvia a Bob
  n_eva->>n_bob: [adulterada] (nonce, C', tag)
```

*Figura 5.1.4 (sequência).* GCM com Eva alterando um bloco: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave K | Nenhum cálculo: K já é conhecida por Alice e por Bob e nunca trafega. |
| 2 | Alice escreve a mensagem | Divisão da mensagem em blocos de 16 bytes. |
| 3 | Alice gera um nonce aleatório | Sorteio do nonce com gerador criptograficamente seguro. |
| 4 | Alice cifra com AES-128 no modo GCM | Cifragem AES-128-GCM. |
| 5 | Eva intercepta a cifra | Interceptação da cifra. |
| 6 | Eva inverte 1 bit do bloco 2 e reenvia a Bob | Inversão de 1 bit no bloco cifrado 2 e reenvio. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob verifica a etiqueta e decifra | Verificação da etiqueta e decifragem AES-GCM. |
| 9 | A mensagem é rejeitada | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** Etiqueta de autenticação inválida: Bob rejeita a mensagem inteira. O GCM detecta qualquer adulteração da cifra.

## 6. Perguntas de fixação

1. Por que o AES, sozinho, não define como cifrar uma mensagem maior que 16 bytes?

   **Resposta.** O AES é uma cifra de bloco: transforma um bloco de 128 bits em outro, sob uma chave. Para mensagens maiores é preciso um modo de operação (ECB, CBC, CTR, GCM...) que defina como os blocos são encadeados, e essa escolha determina propriedades como vazamento de padrões e proteção de integridade.

2. Por que o ECB é considerado inseguro mesmo com o AES-256?

   **Resposta.** Porque cifra cada bloco de forma independente e determinística: blocos iguais geram cifras iguais. Quem observa a cifra vê a estrutura do texto claro (como o contorno de uma imagem), sem precisar da chave. A fraqueza está no modo, não no AES.

3. Eva inverte um bit do bloco 2 da cifra em CBC. O que acontece com os blocos 2 e 3 de texto claro?

   **Resposta.** O bloco 2 é decifrado como um valor aleatório (corrompido), e o mesmo bit é invertido no bloco 3, porque o texto claro do bloco 3 é o XOR da saída do AES com o bloco cifrado 2. Eva controla a alteração do bloco 3, e Bob não percebe, pois o CBC não autentica.

4. Por que reutilizar o nonce no CTR ou no GCM com a mesma chave é uma falha grave?

   **Resposta.** O fluxo de chaves seria idêntico nas duas mensagens: o XOR das duas cifras é igual ao XOR dos dois textos claros, o que permite análises e, com texto conhecido, a recuperação de uma das mensagens. No GCM, a repetição do nonce também compromete a chave de autenticação (GHASH).

5. O que o GCM oferece além da confidencialidade, e como Bob percebe uma adulteração?

   **Resposta.** Integridade e autenticidade (criptografia autenticada com dados associados, AEAD). A cifra vem acompanhada de uma etiqueta de 128 bits calculada com a chave; Bob a recalcula e, se não conferir, a operação falha e nenhuma mensagem é entregue. Eva não consegue produzir uma etiqueta válida sem a chave.

6. O IV do CBC precisa ser secreto? E precisa ser imprevisível?

   **Resposta.** Não precisa ser secreto (trafega junto com a cifra), mas deve ser imprevisível e aleatório a cada mensagem. IVs previsíveis permitem ataques, como o BEAST contra o TLS 1.0. Já o nonce de CTR e GCM precisa apenas ser único para cada chave.

## 7. Limitações e cuidados

- A implementação didática (ECB, CBC e CTR) não é resistente a ataques de canal lateral nem deve ser usada em produção.
- Não há preenchimento: a mensagem é completada com espaços até múltiplo de 16 bytes.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AAD** | Additional Authenticated Data, dados associados autenticados | dados que o GCM autentica mas deixa em claro, como cabeçalhos e números de sequência ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) |
| **AEAD** | Authenticated Encryption with Associated Data, cifra autenticada com dados associados | cifra que protege o sigilo e a integridade juntos e também autentica dados que ficam em claro, como cabeçalhos |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **BEAST** | Browser Exploit Against SSL/TLS | ataque de 2011 ao CBC com vetor de inicialização previsível no TLS 1.0 |
| **CBC** | Cipher Block Chaining, encadeamento de blocos cifrados | modo em que cada bloco é combinado por XOR com o bloco cifrado anterior antes de cifrar; exige vetor de inicialização imprevisível |
| **CFB** | Cipher Feedback, realimentação da cifra | modo de operação de cifra de bloco definido no [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), que realimenta a cifra anterior no bloco seguinte |
| **CTR** | Counter mode, modo contador | transforma uma cifra de bloco em cifra de fluxo cifrando contadores sucessivos |
| **ECB** | Electronic Codebook, livro de códigos eletrônico | modo em que cada bloco é cifrado separadamente; blocos iguais geram textos cifrados iguais, o que revela padrões |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **GCM** | Galois/Counter Mode, modo de Galois com contador | modo de operação que cifra em modo contador e autentica com um hash universal; é um modo AEAD ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) |
| **GF** | Galois Field, corpo de Galois | corpo finito em que o AES e o GHASH fazem suas multiplicações |
| **GHASH** | Galois Hash | função de autenticação do GCM, calculada por multiplicação no corpo de Galois GF(2^128) |
| **IACR** | International Association for Cryptologic Research | associação que organiza as conferências de criptologia e mantém o repositório de artigos ePrint |
| **IV** | Initialization Vector, vetor de inicialização | valor que torna distintas duas cifragens com a mesma chave; em geral público, mas único ou imprevisível conforme o modo |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **OFB** | Output Feedback, realimentação da saída | modo de operação de cifra de bloco definido no [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), que realimenta a saída da cifra para gerar um fluxo de chaves |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |
| **XOR** | Exclusive OR, ou exclusivo | operação bit a bit que combina o texto claro com o fluxo de chave e é a sua própria inversa |

