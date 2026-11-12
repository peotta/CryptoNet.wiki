# DES e Triple DES

A rede de Feistel de 16 rodadas operação por operação, a busca exaustiva de Eva contra a chave de 56 bits e o Triple DES, com Alice e Bob.

- **Categoria:** Criptografia Simétrica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/des>
- **Motor:** didático (DES e Triple DES sobre bits, com rastro; conferido com o OpenSSL)
- **Código-fonte:** `src/labs/des/` (interface e fluxos) e `src/crypto/des.ts` (operações)
- **Padrões e referências:** [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) (Data Encryption Standard), retirada pelo NIST em 19 de maio de 2005; [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) (Triple DES), retirada pelo NIST em 1º de janeiro de 2024; [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES), o padrão vigente de cifra de bloco.

## 1. Objetivos de aprendizagem

- Descrever o DES como uma rede de Feistel de 16 rodadas sobre blocos de 64 bits e chave de 56 bits úteis.
- Acompanhar a geração das 16 subchaves de 48 bits (PC-1, giros de C e D e PC-2) e a função f (expansão E, XOR com a subchave, caixas S e permutação P), conferidas com o exemplo clássico, e consultar visualmente as oito caixas S na matriz 4 × 16.
- Explicar por que decifrar é cifrar com as subchaves em ordem inversa e qual é o papel das permutações inicial e final.
- Mostrar por que 56 bits não bastam: a busca exaustiva de Eva com texto claro conhecido, em escala didática, e a projeção para a chave inteira.
- Entender o Triple DES (cifrar, decifrar, cifrar), a segurança efetiva de 112 bits e o limite do bloco de 64 bits (Sweet32).
- Verificar o efeito avalanche, a propriedade do complemento e as chaves fracas, e situar o DES entre a [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) (retirada) e o AES.

## 2. Fundamentação

O DES cifra blocos de 64 bits com uma chave de 56 bits úteis, em 16 rodadas de uma rede de Feistel: a função f expande a metade direita para 48 bits, soma (XOR) a subchave, passa por oito caixas S e por uma permutação. Decifrar é cifrar com as subchaves em ordem inversa. A chave pequena permite a busca exaustiva (o EFF DES Cracker a fez em 56 horas, em 1998), e o Triple DES, que aplica cifrar, decifrar e cifrar, mantém o limite do bloco de 64 bits (ataque Sweet32). O padrão vigente é o AES.

**Artigos originais.**

- Feistel, H. *Cryptography and computer privacy*. Scientific American, v. 228, n. 5, p. 15-23, maio 1973. [DOI 10.1038/scientificamerican0573-15](https://doi.org/10.1038/scientificamerican0573-15).
- Diffie, W.; Hellman, M. E. *Exhaustive cryptanalysis of the NBS Data Encryption Standard*. Computer, v. 10, n. 6, p. 74-84, jun. 1977. [Acessar o artigo (PDF, Universidade de Stanford)](https://ee.stanford.edu/~hellman/publications/27.pdf).
- Bhargavan, K.; Leurent, G. *On the practical (in-)security of 64-bit block ciphers: collision attacks on HTTP over TLS and OpenVPN* (Sweet32). In: ACM CCS 2016. [Página do ataque Sweet32](https://sweet32.info/).

### 2.1 Diagramas do DES em uso e da rede de Feistel

Os diagramas abaixo mostram o DES antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e, quando indicado, altera a cifra ou testa chaves. **K** é a chave secreta, **IV** o vetor de inicialização (*initialization vector*), **P_i** o bloco i do texto claro (8 bytes) e **C_i** o bloco i da cifra. O último diagrama é um fluxograma da estrutura interna: a rede de Feistel de 16 rodadas e o escalonamento de chaves.

#### 2.1.1 DES em modo CBC e a alteração de um bit pela Eva (Cipher Block Chaining)

Alice completa a mensagem até um múltiplo de 8 bytes (preenchimento PKCS#7), sorteia um IV novo e cifra bloco a bloco: cada bloco claro é somado (XOR) à cifra anterior antes de entrar no DES, e o primeiro usa o IV. O IV trafega em claro junto com a cifra. Eva inverte um bit do bloco cifrado 2 e reenvia. Bob decifra: o bloco 2 sai embaralhado e o bloco 3 sai com exatamente o mesmo bit invertido, sem que o DES, que não autentica, perceba a alteração.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: K combinada antes<br/>por canal seguro
    A->>A: Completa a mensagem em blocos de 8 bytes
    A->>A: Sorteia um IV novo
    A->>A: C1 = DES(K, P1 xor IV)
    A->>A: Ci = DES(K, Pi xor C(i-1))
    A->>E: IV e C1, C2, C3 pelo canal público
    Note over E: Eva inverte<br/>um bit de C2
    E->>B: IV, C1, C2', C3
    B->>B: Pi = DES inverso(Ci) xor C(i-1)
    Note over B: P2 sai embaralhado<br/>e P3 sai com o bit<br/>invertido de Eva
```

*Figura 2.1.1 (sequência).* DES em modo CBC e a alteração de um bit pela Eva.

#### 2.1.2 Busca exaustiva contra o DES e o Triple DES (chave de 56 bits e bloco de 64 bits)

Eva conhece o início do texto claro (um cabeçalho de protocolo) e captura o IV e a cifra. Para cada uma das chaves possíveis ela decifra o primeiro bloco e compara com o cabeçalho conhecido; a chave que confere é a correta. Com 56 bits úteis o espaço é de 2^56 chaves, viável com máquinas dedicadas (o EFF DES Cracker o percorreu em 56 horas, em 1998). O Triple DES (cifrar, decifrar, cifrar com K1, K2 e K3) eleva o custo da busca, mas mantém o bloco de 64 bits: após cerca de 2^32 blocos sob a mesma chave, o paradoxo do aniversário produz colisões que vazam informação (ataque Sweet32).

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>B: IV e cifra em CBC com o DES
    Note over E: Eva captura o IV<br/>e a cifra
    E->>E: X = P1 conhecido xor IV
    loop Para cada chave K' possível
        E->>E: Calcula DES(K', X)
        E->>E: Compara com C1
    end
    Note over E: A chave que confere<br/>é a chave de Alice
    E->>E: Decifra a mensagem inteira
    Note over A,B: Troca para o Triple DES<br/>com K1, K2 e K3
    A->>A: C = E(K3, D(K2, E(K1, X)))
    A->>B: IV e cifra
    B->>B: Decifra na ordem inversa
    Note over E: A busca fica inviável,<br/>mas o bloco continua<br/>com 64 bits (Sweet32)
```

*Figura 2.1.2 (sequência).* Busca exaustiva contra o DES e o Triple DES.

#### 2.1.3 Estrutura interna: rede de Feistel de 16 rodadas e escalonamento de chaves (fluxograma)

O bloco de 64 bits sofre a permutação inicial (IP) e é dividido em duas metades de 32 bits, L e R. Em cada uma das 16 rodadas, a metade direita passa pela função f e o resultado é somado (XOR) à metade esquerda; depois as metades trocam de lugar. Dentro de f, R é expandido para 48 bits, somado à subchave da rodada, dividido em oito grupos de 6 bits que passam pelas caixas S (cada uma devolve 4 bits) e os 32 bits resultantes são permutados (P). Ao final, as metades são trocadas uma última vez e aplica-se a permutação final (IP inversa). As 16 subchaves de 48 bits vêm da chave de 64 bits (56 úteis): a permutação PC-1 descarta os bits de paridade, as duas metades de 28 bits sofrem rotações à esquerda a cada rodada e a permutação PC-2 seleciona 48 bits. Decifrar é executar o mesmo caminho com as subchaves em ordem inversa.

```mermaid
flowchart TD
    P["Bloco claro de 64 bits"] --> IP["Permutação inicial IP"]
    IP --> SPL["Divide em L0 e R0, 32 bits cada"]
    SPL --> RD
    subgraph RD["Rodada i, de 1 a 16"]
        direction TB
        R1["R(i-1), 32 bits"] --> EX["Expansão E: 48 bits"]
        EX --> XK["XOR com a subchave Ki"]
        XK --> SB["Oito caixas S: 6 bits entram, 4 saem"]
        SB --> PP["Permutação P: 32 bits"]
        PP --> XL["XOR com L(i-1)"]
        XL --> NR["Ri = resultado e Li = R(i-1)"]
    end
    RD --> SW["Troca final das metades"]
    SW --> FP["Permutação final IP inversa"]
    FP --> C["Bloco cifrado de 64 bits"]
    K["Chave de 64 bits, 56 úteis"] --> PC1["PC-1: descarta paridade"]
    PC1 --> ROT["Rotações à esquerda de C e D"]
    ROT --> PC2["PC-2: seleciona 48 bits"]
    PC2 --> KI["Subchave Ki"]
    KI --> XK
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: rede de Feistel de 16 rodadas e escalonamento de chaves.

### 2.2 O problema que o DES e o Triple DES resolveram (e por que foram aposentados)

O DES (*Data Encryption Standard*) é uma **cifra de bloco** de 64 bits com chave de 64 bits, dos quais 56 são usados pelo algoritmo e 8 servem à detecção de erros ([FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), Introdução). Foi o padrão de cifragem dos Estados Unidos por décadas. A [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) foi retirada em 19 de maio de 2005 e é mantida pelo NIST apenas como arquivo histórico. O Triple DES (TDEA, *Triple Data Encryption Algorithm*) estendeu a vida do DES aplicando-o três vezes, mas o [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) também foi retirado, em 1º de janeiro de 2024: o TDEA deixou de ser uma cifra de bloco aprovada e continua permitido apenas para decifrar, desembrulhar chaves e verificar códigos de autenticação de dados já protegidos. O padrão vigente é o AES ([FIPS 197](https://csrc.nist.gov/pubs/fips/197/final)). Estudar o DES mostra o que é uma rede de Feistel e por que o tamanho da chave e o do bloco importam. Os objetivos de aprendizagem estão na Seção 1.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Fonte |
| --- | --- | --- |
| Bloco | 64 bits | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), Introdução |
| Chave do DES | 64 bits, dos quais 56 são usados e 8 são de paridade ímpar por byte (bits 8, 16, ..., 64) | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), Introdução e seção do cálculo das subchaves |
| Rodadas | 16 | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), Figura 1 e texto |
| Subchave de rodada | 48 bits, escolhidos da chave pela função KS | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) |
| Entrada de cada caixa S | 6 bits | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) e [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) |
| Saída de cada caixa S | 4 bits | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) e [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) |
| Número de caixas S | 8 (S1 a S8) | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) |
| Metades do bloco | L e R, de 32 bits cada | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) |
| Chave do TDEA | três chaves DES (K1, K2, K3), o chamado feixe de chaves | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.1 |
| Limite de dados por feixe de chaves | 2^20 blocos de 64 bits (em 2012, o limite do TDEA de três chaves era 2^32 blocos) | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.4 |

O espaço de chaves do DES é de 2^56 = 72.057.594.037.927.936 chaves, e não 2^64: os 8 bits de paridade não entram no cálculo.

### 2.4 A rede de Feistel e a função f

O DES aplica ao bloco a permutação inicial **IP**, executa 16 iterações e aplica a permutação final **IP^-1**, inversa da inicial. Em cada iteração, o bloco é dividido nas metades L e R, e a saída é `L' = R` e `R' = L XOR f(R, K)`, em que K é a subchave de 48 bits da rodada ([FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), equação 1). Depois da 16ª iteração, as metades são trocadas antes de IP^-1: o bloco de pré-saída é R16 L16. Decifrar usa o mesmo algoritmo com as subchaves em ordem inversa.

A função f combina quatro passos:

1. **E** expande R de 32 para 48 bits, repetindo alguns bits (os três primeiros bits de E(R) são os bits 32, 1 e 2 de R).
2. O resultado é combinado por XOR com a subchave K de 48 bits e dividido em oito blocos B1 a B8, de 6 bits cada (equação 6).
3. Cada bloco Bi entra na caixa Si, que devolve 4 bits.
4. Os 32 bits resultantes passam pela permutação **P**: f(R, K) = P(S1(B1) S2(B2) ... S8(B8)) (equação 7).

As subchaves vêm da função **KS**: a permuted choice 1 (PC-1) escolhe 56 bits da chave e os divide em duas metades de 28 bits, C e D. A cada rodada, C e D giram à esquerda 1 ou 2 bits, e a permuted choice 2 (PC-2) escolhe 48 bits para a subchave. As rodadas 1, 2, 9 e 16 giram 1 bit, e as demais giram 2 (tabela de deslocamentos da [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final)).

### 2.5 O formato dos dados

Os desenhos mostram, com os tamanhos das normas, a chave, o bloco, a entrada e a saída das caixas S, o feixe de chaves do TDEA e a mensagem do laboratório no modo CBC. Cada linha do desenho tem 32 bits, e um campo com mais de 32 bits ocupa várias linhas, com o rótulo repetido em cada uma.

#### 2.5.1 A chave de 64 bits

Cada byte da chave tem 7 bits usados pelo algoritmo e 1 bit de paridade, o último, que deixa o número de bits 1 do byte ímpar ([FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), Introdução e cálculo das subchaves). Os bits de paridade são os de número 8, 16, ..., 64.

```mermaid
packet-beta
  0-6: "Byte 1: 7 bits"
  7: "p"
  8-14: "Byte 2: 7 bits"
  15: "p"
  16-22: "Byte 3: 7 bits"
  23: "p"
  24-30: "Byte 4: 7 bits"
  31: "p"
  32-38: "Byte 5: 7 bits"
  39: "p"
  40-46: "Byte 6: 7 bits"
  47: "p"
  48-54: "Byte 7: 7 bits"
  55: "p"
  56-62: "Byte 8: 7 bits"
  63: "p"
```

*Esquema 1 (chave DES de 64 bits).* Os 8 bits marcados p são os de paridade, nas posições 8, 16, 24, 32, 40, 48, 56 e 64 (contando de 1, da esquerda para a direita). Só os 56 bits restantes definem a chave.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Byte 1 (7 bits) | 0 a 6 | 7 bits | bits úteis do primeiro byte da chave |
| p (paridade do byte 1) | 7 | 1 bit | ajusta o byte para ter número ímpar de bits 1 |
| Byte 2 (7 bits) | 8 a 14 | 7 bits | bits úteis do segundo byte |
| p (paridade do byte 2) | 15 | 1 bit | idem |
| Byte 3 (7 bits) | 16 a 22 | 7 bits | bits úteis do terceiro byte |
| p (paridade do byte 3) | 23 | 1 bit | idem |
| Byte 4 (7 bits) | 24 a 30 | 7 bits | bits úteis do quarto byte |
| p (paridade do byte 4) | 31 | 1 bit | idem |
| Byte 5 (7 bits) | 32 a 38 | 7 bits | bits úteis do quinto byte |
| p (paridade do byte 5) | 39 | 1 bit | idem |
| Byte 6 (7 bits) | 40 a 46 | 7 bits | bits úteis do sexto byte |
| p (paridade do byte 6) | 47 | 1 bit | idem |
| Byte 7 (7 bits) | 48 a 54 | 7 bits | bits úteis do sétimo byte |
| p (paridade do byte 7) | 55 | 1 bit | idem |
| Byte 8 (7 bits) | 56 a 62 | 7 bits | bits úteis do oitavo byte |
| p (paridade do byte 8) | 63 | 1 bit | idem |

#### 2.5.2 O bloco dividido em L e R

O bloco de 64 bits, depois da permutação inicial, é dividido em duas metades de 32 bits, que a rede de Feistel troca a cada rodada.

```mermaid
packet-beta
  0-31: "L (32 bits)"
  32-63: "R (32 bits)"
```

*Esquema 2 (bloco de 64 bits em duas metades).* A metade R passa pela função f, e o resultado é combinado por XOR com L.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| L | 0 a 31 | 32 bits | metade esquerda, que recebe o XOR com f(R, K) |
| R | 32 a 63 | 32 bits | metade direita, que entra em f e se torna a nova L |

#### 2.5.3 A entrada das caixas S

O XOR entre E(R) e a subchave K produz 48 bits, divididos em oito blocos de 6 bits ([FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final), equação 6).

```mermaid
packet-beta
  0-5: "B1"
  6-11: "B2"
  12-17: "B3"
  18-23: "B4"
  24-29: "B5"
  30-35: "B6"
  36-41: "B7"
  42-47: "B8"
```

*Esquema 3 (K XOR E(R), em oito blocos de 6 bits).* Cada bloco Bi alimenta uma caixa Si diferente.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| B1 | 0 a 5 | 6 bits | entrada da caixa S1 |
| B2 | 6 a 11 | 6 bits | entrada da caixa S2 |
| B3 | 12 a 17 | 6 bits | entrada da caixa S3 |
| B4 | 18 a 23 | 6 bits | entrada da caixa S4 |
| B5 | 24 a 29 | 6 bits | entrada da caixa S5 |
| B6 | 30 a 35 | 6 bits | entrada da caixa S6 |
| B7 | 36 a 41 | 6 bits | entrada da caixa S7 |
| B8 | 42 a 47 | 6 bits | entrada da caixa S8 |

#### 2.5.4 A saída das caixas S

Cada caixa devolve 4 bits, e os oito resultados formam os 32 bits que entram na permutação P.

```mermaid
packet-beta
  0-3: "S1(B1)"
  4-7: "S2(B2)"
  8-11: "S3(B3)"
  12-15: "S4(B4)"
  16-19: "S5(B5)"
  20-23: "S6(B6)"
  24-27: "S7(B7)"
  28-31: "S8(B8)"
```

*Esquema 4 (saída das oito caixas S, antes da permutação P).* A permutação P apenas reordena esses 32 bits: o primeiro bit da saída de P é o bit 16 da entrada, o segundo é o bit 7, e assim por diante.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| S1(B1) | 0 a 3 | 4 bits | saída da caixa S1 |
| S2(B2) | 4 a 7 | 4 bits | saída da caixa S2 |
| S3(B3) | 8 a 11 | 4 bits | saída da caixa S3 |
| S4(B4) | 12 a 15 | 4 bits | saída da caixa S4 |
| S5(B5) | 16 a 19 | 4 bits | saída da caixa S5 |
| S6(B6) | 20 a 23 | 4 bits | saída da caixa S6 |
| S7(B7) | 24 a 27 | 4 bits | saída da caixa S7 |
| S8(B8) | 28 a 31 | 4 bits | saída da caixa S8 |

#### 2.5.5 O feixe de chaves do Triple DES

O TDEA cifra um bloco de 64 bits com três chaves DES: `O = E_K3(D_K2(E_K1(I)))`, e decifra com `O = D_K1(E_K2(D_K3(I)))` ([SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.1). A versão com três chaves distintas é a 3TDEA.

```mermaid
packet-beta
  0-63: "K1 (64 bits)"
  64-127: "K2 (64 bits)"
  128-191: "K3 (64 bits)"
```

*Esquema 5 (feixe de chaves do 3TDEA).* Cada chave tem os 8 bits de paridade do DES. O feixe tem 192 bits, e a parte útil são 3 x 56 = 168 bits. Segundo a norma, o feixe não pode ser formado por três chaves idênticas.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| K1 | 0 a 63 | 64 bits | primeira chave: cifra o bloco de entrada |
| K2 | 64 a 127 | 64 bits | segunda chave: decifra o resultado |
| K3 | 128 a 191 | 64 bits | terceira chave: cifra de novo e gera a saída |

#### 2.5.6 A mensagem no modo CBC (disposição do laboratório)

O laboratório cifra a mensagem no modo CBC, com IV de 64 bits (o tamanho do bloco). O modo está definido no [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2: o IV não precisa ser secreto, mas deve ser imprevisível. A norma define o modo, e não o formato da mensagem enviada. A disposição abaixo é a do laboratório.

```mermaid
packet-beta
  0-63: "IV (64 bits)"
  64-127: "C1 (64 bits)"
  128-191: "C2 (64 bits)"
  192-255: "Cn (64 bits, e assim por diante)"
```

*Esquema 6 (mensagem CBC com o DES no laboratório).* Cada bloco cifrado tem 64 bits. O laboratório completa a mensagem até um múltiplo de 8 bytes com o preenchimento PKCS#7 (o texto desse padrão não foi consultado nesta fundamentação), e o [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), no Apêndice A, só dá exemplos de preenchimento.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| IV | 0 a 63 | 64 bits | valor combinado por XOR com o primeiro bloco de texto claro |
| C1 | 64 a 127 | 64 bits | primeiro bloco cifrado |
| C2 | 128 a 191 | 64 bits | segundo bloco cifrado |
| Cn | 192 a 255 | 64 bits | último bloco (o desenho mostra dois blocos de exemplo) |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar o DES hoje | a chave é pequena demais para a força bruta | só 56 bits entram no cálculo, 2^56 chaves | usar o AES, que é o padrão vigente | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) (retirada); [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| Usar o Triple DES hoje | o TDEA deixou de ser aprovado | o [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) foi retirado em 2024 | migrar para o AES; o TDEA só serve para decifrar dados antigos | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final) (nota de retirada) |
| Chaves fracas e semifracas | a norma diz que o uso de chaves fracas pode reduzir a segurança efetiva, e que há pares de chaves que cifram o texto claro para a mesma cifra | são chaves com propriedades especiais na geração das subchaves | evitar as chaves das listas da norma e gerar as chaves com um gerador aprovado | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.3.2 |
| Processar blocos demais com um feixe de chaves | a segurança do TDEA diminui com o volume de dados | o bloco é de apenas 64 bits | no máximo 2^20 blocos de 64 bits por feixe de chaves | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.4 |
| Feixe de chaves degenerado | o TDEA vira DES simples | três chaves iguais anulam o efeito das duas operações extras | o feixe não deve ser formado por três chaves idênticas | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.1 |
| TDEA de duas chaves (2TDEA) | segurança menor | K3 = K1 | a norma o admite apenas para uso legado, sem proteger dados novos | [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seções 3.1 e 3.4 |
| Modo CBC sem autenticação | a cifra pode ser alterada: o bloco alterado vira lixo e o bit equivalente muda no bloco seguinte | o CBC cifra, mas não verifica integridade | usar um modo autenticado | laboratório (Parte B) |
| IV previsível no CBC | quem prevê o IV pode testar hipóteses sobre o texto claro | a norma exige IV imprevisível | gerar o IV aleatoriamente a cada mensagem | [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), seção 6.2 |
| Contar a chave como 64 bits | superestima o espaço de chaves | os 8 bits de paridade não entram no cálculo | considerar 56 bits úteis (ou 168, no 3TDEA) | [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final) |

### 2.7 O que cada parte do laboratório mostra

- **Parte A (subchaves, rodadas e função f):** com a chave de 8 bytes e o bloco em hexadecimal, o laboratório mostra as 16 subchaves de 48 bits (com a rotação de C e D a cada rodada), o bloco passando pela IP, pelas 16 rodadas e pela IP^-1, e a função f de uma rodada, com a expansão, as caixas S e a permutação. Há uma conferência com o exemplo clássico e com o OpenSSL.
- **Parte B (DES, força bruta e Triple DES):** três cenários. O DES em CBC com Alice, Bob e Eva (com a opção de Eva inverter um bit da cifra). A busca exaustiva de Eva, limitada a poucos bits desconhecidos para caber no navegador, com o cálculo do que a chave inteira exigiria. E o Triple DES com as três chaves, comparado ao DES simples.
- **Parte C (propriedades do DES):** o efeito avalanche ao mudar um bit do texto ou da chave, a propriedade do complemento, as chaves fracas e semifracas, e uma comparação entre as cifras.

Cenários recomendados, nesta ordem:

1. **Parte A:** execute o bloco com a chave e o bloco de exemplo e compare com o exemplo clássico.
2. **Parte B, DES em CBC sem adulteração:** Bob recupera a mensagem original.
3. **Parte B, CBC com adulteração:** o bloco alterado por Eva vira lixo, e o mesmo bit é invertido no bloco seguinte.
4. **Parte B, força bruta:** aumente os bits desconhecidos e observe como o número de chaves e o tempo crescem, e compare com 2^56.
5. **Parte B, Triple DES:** confira que a saída difere da do DES simples com K1.
6. **Parte C:** mude um bit da chave no efeito avalanche, depois mude um bit de paridade e veja que nada muda.

### 2.8 Limites do modelo

- A implementação é didática (`src/crypto/des.ts`), com rastro das operações, e é conferida com um exemplo clássico e com o OpenSSL. Não deve proteger dados reais.
- A busca exaustiva da Parte B é limitada a poucos bits desconhecidos, para caber no navegador. O espaço real de 2^56 chaves não é percorrido.
- As listas de chaves fracas e semifracas do laboratório (4 fracas e 6 pares de semifracas) coincidem com as do [SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final), seção 3.3.2. Essa seção também menciona 48 chaves "possivelmente fracas", que produzem só quatro subchaves distintas, e que o laboratório não lista.
- A propriedade do complemento (E(~K, ~P) = ~E(K, P)) é verificada pelo laboratório, mas não consta nas normas consultadas.
- As tabelas completas de IP, E, P, PC-1 e PC-2 e as oito caixas S não são reproduzidas aqui. Para o texto de cada tabela, consulte a [FIPS 46-3](https://csrc.nist.gov/pubs/fips/46-3/final).
- O modo CBC é o único do laboratório, com IV de 64 bits e preenchimento PKCS#7, cujo texto de referência não foi consultado.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (56 bits úteis) (segredo); Vetor de inicialização IV (64 bits) (parâmetro público); Mensagem m (texto claro); Cifra C (blocos de 64 bits) (texto cifrado); Chave K1 (segredo); Chave K2 (segredo); Chave K3 (segredo) |
| Bob | Destinatário | Chave K (56 bits úteis) (segredo); Vetor de inicialização IV (parâmetro público); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro); Chave K1 (segredo); Chave K2 (segredo); Chave K3 (segredo) |
| Eva | Atacante (observa e, se puder, altera o canal) | Cifra e IV observados (texto cifrado); Cifra alterada C' (enviada a Bob) (texto cifrado); Primeiro bloco do claro (conhecido) (texto claro); Entrada da cifra: P1 ⊕ IV (parâmetro público); Chave encontrada (segredo); Mensagem lida por Eva (texto claro) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-eva-inverte-um-bit-do-bloco-cifrado-2): Eva inverte um bit do bloco cifrado 2
- [Figura 5.2.1](#521-eva-testa-todas-as-chaves-12-bits-desconhecidos): Eva testa todas as chaves (12 bits desconhecidos)
- [Figura 5.3.1](#531-cifrar-decifrar-cifrar-com-três-chaves): Cifrar, decifrar, cifrar com três chaves

## 5. Cenários

### 5.1 DES em CBC

#### 5.1.1 Eva inverte um bit do bloco cifrado 2

**Entradas usadas:** chave e IV fixos, mensagem de 37 bytes.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: IV, C
  Note over n_alice,n_eva: Eva inverte um bit e reenvia a Bob
  n_eva->>n_bob: [adulterada] IV, C'
```

*Figura 5.1.1 (sequência).* Eva inverte um bit do bloco cifrado 2: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escolhe um IV novo | Escolha de um IV de 64 bits. |
| 3 | Alice escreve a mensagem e a completa | Codificação UTF-8 e preenchimento PKCS#7. |
| 4 | Alice cifra bloco a bloco em CBC | 5 cifragens DES de 16 rodadas, encadeadas. |
| 5 | Eva intercepta a cifra | Interceptação do IV e da cifra. |
| 6 | Eva inverte um bit e reenvia a Bob | XOR de 0x01 no primeiro byte do bloco cifrado 2. |
| 7 | Bob recebe o IV e a cifra | Recepção do IV e da cifra. |
| 8 | Bob decifra bloco a bloco | 5 decifragens DES e XOR com o bloco cifrado anterior. |
| 9 | Bob aceita uma mensagem alterada | Avaliação do resultado. |

**Veredito do cenário:** Eva inverteu um bit do bloco cifrado 2, sem conhecer a chave. No CBC, Bob recebeu o bloco 2 destruído (36 de 64 bits diferentes, resultado imprevisível) e o bloco 3 com 1 bit invertido, exatamente na mesma posição do bit que Eva alterou. Ela corrompe um bloco para mudar de forma dirigida o seguinte. O DES-CBC não autentica: é preciso um código de autenticação (HMAC ou um modo AEAD).

### 5.2 Busca exaustiva

#### 5.2.1 Eva testa todas as chaves (12 bits desconhecidos)

**Entradas usadas:** chave com 12 bits desconhecidos, primeiro bloco do claro conhecido.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: IV, C
```

*Figura 5.2.1 (sequência).* Eva testa todas as chaves (12 bits desconhecidos): 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham uma chave de poucos bits | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice cifra a mensagem em CBC | Cifragem DES-CBC. |
| 3 | A cifra atravessa o canal | Transmissão do IV e da cifra. |
| 4 | Bob recebe e decifra | Decifragem DES-CBC. |
| 5 | Eva usa o cabeçalho que conhece | Texto claro conhecido: primeiros 8 bytes. |
| 6 | Eva calcula a entrada do DES no primeiro bloco | XOR de P(1) com o IV. |
| 7 | Eva testa as 4.096 chaves possíveis | Até 4.096 cifragens DES de um bloco. |
| 8 | Eva decifra a mensagem inteira | Decifragem DES-CBC com a chave encontrada. |
| 9 | O DES não resiste à busca exaustiva | Avaliação do resultado. |

**Veredito do cenário:** Eva encontrou a chave testando 1.235 de 4.096 candidatas e leu a mensagem inteira. Aqui só 12 bits eram desconhecidos. Na chave inteira de 56 bits o espaço é 17.592.186.044.416 vezes maior: a projeção para este navegador está na tabela de resultados, e a máquina da EFF com a rede distributed.net (1999) acabaria em 41,7 horas em média. Hoje, com circuitos dedicados ou em nuvem, é uma questão de horas ou dias. Por isso o DES foi aposentado.

### 5.3 Triple DES

#### 5.3.1 Cifrar, decifrar, cifrar com três chaves

**Entradas usadas:** três chaves independentes e IV fixos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: IV, C
```

*Figura 5.3.1 (sequência).* Cifrar, decifrar, cifrar com três chaves: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham as chaves | Nenhum cálculo: as chaves já são conhecidas por Alice e por Bob. |
| 2 | Alice escolhe um IV novo | Escolha de um IV de 64 bits. |
| 3 | Alice combina o primeiro bloco com o IV | XOR de P(1) com o IV. |
| 4 | Primeiro estágio: cifrar com K1 | E(K1, X). |
| 5 | Segundo estágio: decifrar com K2 | D(K2, A). |
| 6 | Terceiro estágio: cifrar com K3 | E(K3, B). |
| 7 | A cifra atravessa o canal | Transmissão do IV e da cifra. |
| 8 | Eva avalia o custo de atacar | Estimativa de custo (sem cálculo). |
| 9 | Bob decifra na ordem inversa | Decifragem Triple DES em CBC. |
| 10 | Comunicação protegida, mas legada | Avaliação do resultado. |

**Veredito do cenário:** Bob recuperou a mensagem. O Triple DES triplica o trabalho por bloco e leva a chave a 168 bits armazenados, com segurança efetiva de 112 bits: o ataque do encontro no meio (meet-in-the-middle) reduz o custo de 2^168 para cerca de 2^112. Mesmo assim o bloco continua de 64 bits: depois de cerca de 2^32 blocos com a mesma chave, o paradoxo do aniversário permite recuperar texto claro (ataque Sweet32). Por isso o 3DES foi retirado pelo NIST em 2024.

## 6. Perguntas de fixação

1. O que é uma rede de Feistel e por que o DES decifra com o mesmo circuito de cifragem?

   **Resposta.** Em cada rodada o bloco é dividido em L e R, e o novo estado é L(i) = R(i-1) e R(i) = L(i-1) ⊕ f(R(i-1), K(i)). A função f não precisa ser inversível, porque a inversão da rodada é feita pelo XOR: L(i-1) = R(i) ⊕ f(L(i), K(i)). Por isso, para decifrar basta executar as mesmas 16 rodadas com as subchaves em ordem inversa (K16 primeiro), depois de trocar as metades no fim.

2. Quais são os papéis da expansão E, das caixas S e da permutação P na função f?

   **Resposta.** A expansão E leva 32 bits a 48 repetindo alguns, para casar com a subchave e para que cada bit influencie duas caixas S. O XOR com a subchave é o único ponto em que a chave entra. As oito caixas S (6 bits para 4 bits) são a única parte não linear, fonte da confusão; sem elas o DES seria uma função linear e se quebraria por álgebra. A permutação P espalha as saídas das caixas pelas entradas da rodada seguinte, produzindo difusão.

3. Por que a chave do DES tem 56 bits úteis se ocupa 64 bits?

   **Resposta.** O último bit de cada um dos 8 bytes é de paridade (ímpar) e é descartado pela PC-1. Os 56 bits restantes definem 2^56, cerca de 7,2 × 10^16 chaves. Os bits de paridade foram pensados para detectar erros de transmissão da chave, e não aumentam a segurança. Mudar um bit de paridade não altera a cifra.

4. Como Eva quebra um DES com um par de texto claro e cifra conhecidos?

   **Resposta.** Ela testa cada uma das 2^56 chaves cifrando o bloco claro conhecido e compara com o bloco cifrado observado; a chave certa é a que coincide (no CBC, o bloco claro é antes combinado com o IV, que é público). Em média basta metade do espaço, 2^55 testes. Isso é viável: o EFF DES Cracker (1998) levou 56 horas e, com a rede distributed.net (1999), 22 horas e 15 minutos. O laboratório faz o mesmo em escala reduzida, deixando poucos bits desconhecidos.

5. Por que o Triple DES usa cifrar, decifrar, cifrar (EDE) e não cifrar três vezes?

   **Resposta.** Com K1 = K2 = K3, o passo D(K2, ·) desfaz o E(K1, ·) e o conjunto equivale a uma única cifragem DES com K3, o que preservou a compatibilidade com sistemas antigos. Quanto à segurança, o ataque do encontro no meio (meet-in-the-middle) reduz o custo de 2^168 para cerca de 2^112 com três chaves independentes; com duas chaves (K3 = K1) a segurança cai para cerca de 80 bits (nível legado no [SP 800-57 Parte 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)). Duas cifragens em sequência (2DES) renderiam só cerca de 57 bits de segurança, por isso o 3DES.

6. O que é o ataque Sweet32 e por que ele condena o DES e o Triple DES?

   **Resposta.** Em um bloco de 64 bits, pelo paradoxo do aniversário, depois de cerca de 2^32 blocos (32 GiB) cifrados com a mesma chave em CBC surgem dois blocos cifrados iguais, e o XOR deles revela o XOR dos dois blocos claros. Em 2016 mostrou-se que isso é prático contra conexões longas (HTTPS e OpenVPN com 3DES ou Blowfish). Não adianta aumentar a chave: o limite é o tamanho do bloco. O AES tem blocos de 128 bits, e o limite sobe a 2^64 blocos.

7. O que mostra o CBC quando Eva inverte um bit de um bloco cifrado?

   **Resposta.** Bob decifra o bloco alterado por completo, e o resultado é irreconhecível (cerca de metade dos 64 bits muda). No bloco seguinte, o mesmo bit é invertido, porque o bloco cifrado alterado entra no XOR dele. Eva consegue modificar de forma dirigida um bloco ao preço de corromper o anterior, sem conhecer a chave. O CBC cifra, mas não autentica: é preciso um código de autenticação (HMAC) ou um modo autenticado, como o GCM.

## 7. Limitações e cuidados

- A busca exaustiva do laboratório é em escala reduzida (de 1 a 20 bits desconhecidos); o tempo da chave inteira é uma projeção a partir da velocidade medida no navegador.
- A implementação é didática e lenta, sem proteção contra ataques de canal lateral. O modo é o CBC com preenchimento PKCS#7, sem autenticação.
- A mensagem é limitada a 40 bytes.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **AEAD** | Authenticated Encryption with Associated Data, cifra autenticada com dados associados | cifra que protege o sigilo e a integridade juntos e também autentica dados que ficam em claro, como cabeçalhos |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **CBC** | Cipher Block Chaining, encadeamento de blocos cifrados | modo em que cada bloco é combinado por XOR com o bloco cifrado anterior antes de cifrar; exige vetor de inicialização imprevisível |
| **CCS** | Change Cipher Spec (no TLS) / Computer and Communications Security (conferência da ACM) | no TLS 1.3, mensagem mantida só por compatibilidade com middleboxes; nas referências, o simpósio ACM CCS |
| **DES** | Data Encryption Standard, padrão de criptografia de dados | cifra de bloco de 64 bits com chave efetiva de 56 bits, padronizada em 1977 e hoje obsoleta |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **EFF** | Electronic Frontier Foundation | organização de defesa de direitos digitais que construiu, em 1998, a máquina que quebrou o DES por força bruta |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **GCM** | Galois/Counter Mode, modo de Galois com contador | modo de operação que cifra em modo contador e autentica com um hash universal; é um modo AEAD ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **HTTP** | Hypertext Transfer Protocol, protocolo de transferência de hipertexto | protocolo de aplicação da Web |
| **HTTPS** | HTTP over TLS, HTTP sobre TLS | HTTP protegido por TLS |
| **IP** | Internet Protocol, protocolo de internet | endereça e encaminha pacotes entre redes, de origem a destino |
| **IV** | Initialization Vector, vetor de inicialização | valor que torna distintas duas cifragens com a mesma chave; em geral público, mas único ou imprevisível conforme o modo |
| **NBS** | National Bureau of Standards | antigo nome do NIST, que publicou o DES em 1977 |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **PC-1** | Permuted Choice 1, escolha permutada 1 | permutação que reduz a chave de 64 para 56 bits no escalonamento de chaves do DES |
| **PC-2** | Permuted Choice 2, escolha permutada 2 | permutação que seleciona 48 bits para formar cada subchave de rodada do DES |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **PKCS** | Public-Key Cryptography Standards, padrões de criptografia de chave pública | série de padrões da RSA Laboratories, como o PKCS #1 (RSA) e o PKCS #5 (senhas) |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **TDEA** | Triple Data Encryption Algorithm, algoritmo triplo de criptografia de dados | aplica o DES três vezes (cifrar, decifrar, cifrar) com três chaves; retirado pelo NIST em 2024 ([SP 800-67 Rev. 2](https://csrc.nist.gov/pubs/sp/800/67/r2/final)) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |
| **UTF-8** | Unicode Transformation Format, 8 bits | codificação de texto Unicode em bytes, compatível com o ASCII |
| **XOR** | Exclusive OR, ou exclusivo | operação bit a bit que combina o texto claro com o fluxo de chave e é a sua própria inversa |

