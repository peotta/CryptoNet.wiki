# ML-KEM e reticulados (pós-quântica)

O problema LWE em escala didática e o ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)) passo a passo, com Eva observando e adulterando o texto cifrado, e a comparação de tamanhos com os algoritmos atuais.

- **Categoria:** Criptografia Pós-Quântica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/ml-kem>
- **Motor:** didático (LWE com números minúsculos) e ML-KEM real (TypeScript, conferido contra o OpenSSL 3.5)
- **Código-fonte:** `src/labs/ml-kem/` (interface e fluxos) e `src/crypto/mlkem.ts` (operações)
- **Padrões e referências:** [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM, antigo CRYSTALS-Kyber); [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final) (SHA-3 e SHAKE, usados pelo ML-KEM); [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (ML-DSA) e [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) (SLH-DSA): assinaturas pós-quânticas, citadas e não implementadas.

## 1. Objetivos de aprendizagem

- Explicar por que um computador quântico suficientemente grande quebra o RSA, o Diffie-Hellman e a criptografia de curvas elípticas, e por que a criptografia simétrica sofre bem menos.
- Descrever o problema LWE (Learning With Errors) e o papel do ruído: sem ele, a eliminação de Gauss revela o segredo.
- Acompanhar a geração de chaves, o encapsulamento e o desencapsulamento do ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)), com Alice, Bob e Eva.
- Entender a rejeição implícita: um texto cifrado adulterado leva a uma chave diferente, sem mensagem de erro, e por que isso protege o segredo.
- Comparar tamanhos de chaves e textos cifrados (X25519, P-256, ML-KEM e o modo híbrido) e relacionar ao custo no TLS.
- Reconhecer a urgência de migrar a troca de chaves (colher agora, decifrar depois) e o papel do modo híbrido.

## 2. Fundamentação

O ML-KEM é o mecanismo de encapsulamento de chave pós-quântico padronizado pelo NIST. Sua segurança vem do problema Module-LWE: a chave pública é uma sequência de equações lineares com ruído pequeno, que só quem conhece o segredo consegue resolver. Alice gera o par de chaves, Bob encapsula uma chave de 32 bytes na chave pública dela e Alice a recupera por desencapsulamento. Se Eva alterar o texto cifrado, a transformação de Fujisaki-Okamoto faz Alice derivar uma chave diferente, sem aviso de erro (rejeição implícita). A Parte A mostra o LWE com números minúsculos, em que Eva vence; a Parte B executa o ML-KEM real; a Parte C compara tamanhos e trata do modo híbrido com o X25519.

**Artigos originais.**

- Regev, O. *On lattices, learning with errors, random linear codes, and cryptography*. In: ACM Symposium on Theory of Computing (STOC), p. 84-93, 2005. Versão estendida no Journal of the ACM, v. 56, n. 6, art. 34, 2009. [Acessar o artigo (PDF, página do autor)](https://cims.nyu.edu/~regev/papers/qcrypto.pdf).
- Bos, J.; Ducas, L.; Kiltz, E.; Lepoint, T.; Lyubashevsky, V.; Schanck, J. M.; Schwabe, P.; Seiler, G.; Stehlé, D. *CRYSTALS-Kyber: a CCA-secure module-lattice-based KEM*. In: IEEE European Symposium on Security and Privacy (EuroS&P), 2018. [Acessar o artigo (ePrint IACR 2017/634)](https://eprint.iacr.org/2017/634).

### 2.1 Diagramas do LWE, do encapsulamento de chave e do modo híbrido

Os diagramas abaixo mostram o protocolo em si, antes dos cenários executados da seção 5. Alice gera o par de chaves e Bob encapsula uma chave nela; Eva observa o canal e, quando indicado, altera o texto cifrado. **ek** é a chave de encapsulamento (pública), **dk** a de desencapsulamento (privada), **c** o texto cifrado e **K** a chave compartilhada de 32 bytes. Os valores aqui são símbolos, não números.

#### 2.1.1 Cifragem de um bit com LWE em escala didática (a ideia do aprendizado com erros)

A chave secreta de Alice é um vetor pequeno s. Ela publica uma matriz aleatória A e o vetor b = A·s + e, em que e é um erro pequeno: sem o erro, s sairia de um sistema linear; com ele, o problema é difícil. Para cifrar um bit, Bob escolhe um vetor r pequeno e calcula u = rᵀ·A e v = rᵀ·b + bit·⌊q/2⌋. Alice calcula v - u·s = rᵀ·e + bit·⌊q/2⌋: o termo de erro é pequeno, e o resultado fica perto de 0 (bit 0) ou perto de q/2 (bit 1). Eva, que vê A, b, u e v, não separa o erro do segredo.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>A: Escolhe o segredo s e o erro pequeno e
    A->>A: b = A · s + e
    A->>B: Chave pública (A, b)
    Note over E: Eva copia (A, b)
    B->>B: Escolhe r pequeno
    B->>B: u = rᵀ · A e v = rᵀ · b + bit · ⌊q/2⌋
    B->>A: (u, v)
    Note over E: Eva vê (u, v), mas não<br/>separa o erro do segredo
    A->>A: d = v - u · s = rᵀ · e + bit · ⌊q/2⌋
    A->>A: Perto de 0 é bit 0, perto de q/2 é bit 1
```

*Figura 2.1.1 (sequência).* Cifragem de um bit com LWE em escala didática.

#### 2.1.2 Geração de chaves, encapsulamento e desencapsulamento (o fluxo do ML-KEM)

Alice executa a geração de chaves e obtém ek e dk; envia ek a Bob e guarda dk. Bob sorteia uma mensagem m, executa o encapsulamento sobre ek e obtém a chave K e o texto cifrado c; envia c a Alice e mantém K. Alice executa o desencapsulamento com dk e c e recupera a mesma K. Eva vê ek e c, mas sem dk não resolve o problema Module-LWE que protege K. A chave K é então usada em um algoritmo simétrico, e não para cifrar dados diretamente.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>A: (ek, dk) = ML-KEM.KeyGen
    A->>B: ek
    Note over E: Eva copia ek
    B->>B: Sorteia a mensagem m
    B->>B: (K, c) = ML-KEM.Encaps(ek, m)
    B->>A: c
    Note over E: Eva copia c, mas não obtém K
    A->>A: K = ML-KEM.Decaps(dk, c)
    Note over A,B: Os dois têm a mesma chave K<br/>de 32 bytes
    A->>B: Dados cifrados com K (algoritmo simétrico)
```

*Figura 2.1.2 (sequência).* Geração de chaves, encapsulamento e desencapsulamento.

#### 2.1.3 Eva altera o texto cifrado: rejeição implícita (a transformação de Fujisaki-Okamoto)

Se Eva inverte um bit de c, Alice não recebe nenhum erro. No desencapsulamento, ela decifra, recifra o resultado com a chave pública e compara com o c recebido. Como o c alterado não confere, em vez de devolver a chave derivada da mensagem Alice devolve uma chave pseudoaleatória calculada a partir de um valor secreto de dk e do próprio c. A chave de Alice passa a ser diferente da de Bob, e a falha só aparece depois, quando os dados cifrados com K não decifram. Não há mensagem de erro que sirva de oráculo para Eva.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    B->>B: (K, c) = ML-KEM.Encaps(ek, m)
    B->>E: c
    E->>E: Inverte um bit, obtendo c'
    E->>A: c'
    A->>A: m' = decifra c' com dk
    A->>A: Recifra m' e compara com c'
    alt a comparação falha (c' foi alterado)
        A->>A: K' = Hash(valor secreto de dk e c'), pseudoaleatória
    else a comparação confere
        A->>A: K = derivada de m'
    end
    Note over A,B: Alice não vê erro algum, mas<br/>K' é diferente de K
    A->>B: Dados cifrados com K'
    B->>B: A autenticação falha e os dados são descartados
```

*Figura 2.1.3 (sequência).* Eva altera o texto cifrado: rejeição implícita.

#### 2.1.4 Modo híbrido com X25519 (clássico e pós-quântico juntos)

No modo híbrido, o acordo combina um segredo clássico (ECDH com X25519) e um segredo pós-quântico (ML-KEM). Cada lado calcula os dois segredos e os concatena como entrada de uma função de derivação, de modo que a chave final só é obtida por Eva se ela quebrar os dois mecanismos. Isso protege contra um computador quântico futuro, sem abrir mão da segurança comprovada ao longo de anos do X25519 caso o ML-KEM tenha uma falha ainda desconhecida. O custo é o aumento do tamanho das mensagens trocadas.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>A: Gera o par X25519 e o par ML-KEM
    A->>B: Chave pública X25519 e ek
    B->>B: Gera o par X25519 e encapsula em ek
    B->>A: Chave pública X25519 e c
    Note over E: Eva vê as duas chaves<br/>públicas, ek e c
    A->>A: K1 = X25519 e K2 = Decaps(dk, c)
    B->>B: K1 = X25519 e K2 = chave encapsulada
    A->>A: K = KDF(K1 e K2)
    B->>B: K = KDF(K1 e K2)
    Note over E: Eva precisa quebrar o X25519<br/>e o ML-KEM
```

*Figura 2.1.4 (sequência).* Modo híbrido com X25519.

### 2.2 O problema que o ML-KEM resolve

O RSA, o Diffie-Hellman e o ECDH baseiam-se na fatoração e no logaritmo discreto. A [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (seção 1.2) observa que, se computadores quânticos de grande escala forem construídos, a segurança de muitos sistemas de chave pública hoje comuns ficará em risco, e que o NIST abriu um processo de padronização de criptografia pós-quântica para escolher algoritmos resistentes. O **ML-KEM** (*Module-Lattice-Based Key-Encapsulation Mechanism*), derivado do CRYSTALS-Kyber da terceira rodada, é um mecanismo de **encapsulamento de chave**: ele estabelece uma chave secreta compartilhada, e é considerado seguro mesmo contra adversários com um computador quântico.

Um KEM (*Key-Encapsulation Mechanism*) tem três operações. Alice gera um par de chaves, composto da **chave de encapsulamento** (pública) e da **chave de desencapsulamento** (privada). Bob usa a chave de encapsulamento para gerar uma chave compartilhada de 32 bytes e um **texto cifrado**. Alice usa o texto cifrado e a chave de desencapsulamento para recuperar a mesma chave. Quem só observa o canal vê a chave de encapsulamento e o texto cifrado, mas não a chave compartilhada. A [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) evita os termos "chave pública" e "chave privada" e usa os termos específicos acima.

A segurança vem do problema **Module-LWE** (*Learning With Errors*): dado um sistema de equações lineares com **ruído** pequeno, achar o segredo é difícil, ainda que sem o ruído a eliminação de Gauss o revele. Os objetivos de aprendizagem estão na Seção 1.

**Sobre a norma.** A [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) especifica o ML-KEM. Ela constrói um esquema de cifragem de chave pública, o K-PKE, a partir do problema MLWE, e o converte em um KEM pela transformação de Fujisaki-Okamoto, o que lhe dá a segurança IND-CCA2. A norma afirma que o **K-PKE não é IND-CCA2 e não deve ser usado isoladamente** (seção 3.2).

### 2.3 Parâmetros e tamanhos

A [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (seção 8, Tabela 2) aprova três conjuntos de parâmetros, todos com n = 256 e q = 3329.

| Conjunto | k | η1 | η2 | d_u | d_v | Categoria de segurança |
| --- | --- | --- | --- | --- | --- | --- |
| ML-KEM-512 | 2 | 3 | 2 | 10 | 4 | 1 |
| ML-KEM-768 | 3 | 2 | 2 | 10 | 4 | 3 |
| ML-KEM-1024 | 4 | 2 | 2 | 11 | 5 | 5 |

A [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (seção 8) recomenda o **ML-KEM-768 como o conjunto padrão**, por dar uma grande margem de segurança a um custo razoável de desempenho. As três categorias correspondem à resistência de uma cifra de bloco ou de uma função de hash de referência, e não a um único número de bits.

| Conjunto | Chave de encapsulamento | Chave de desencapsulamento | Texto cifrado | Chave compartilhada |
| --- | --- | --- | --- | --- |
| ML-KEM-512 | 800 bytes | 1632 bytes | 768 bytes | 32 bytes |
| ML-KEM-768 | 1184 bytes | 2400 bytes | 1088 bytes | 32 bytes |
| ML-KEM-1024 | 1568 bytes | 3168 bytes | 1568 bytes | 32 bytes |

Os tamanhos seguem as fórmulas 384k + 32 (chave de encapsulamento), 768k + 96 (chave de desencapsulamento) e 32(d_u·k + d_v) (texto cifrado). Para comparação, a chave de um lado no X25519 tem 32 bytes ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)). A taxa de falha de desencapsulamento (Tabela 1) é de 2^-138,8, 2^-164,8 e 2^-174,8 para os três conjuntos.

### 2.4 O algoritmo: gerar, encapsular e desencapsular

As três funções de hash da [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (seção 4.1) são H = SHA3-256, J = SHAKE256 com saída de 32 bytes e G = SHA3-512.

| Etapa | Quem | O que faz | Referência |
| --- | --- | --- | --- |
| Geração das chaves | Alice | sorteia as sementes d e z (32 bytes cada); executa o K-PKE.KeyGen(d); a chave de encapsulamento ek é a chave de cifragem do K-PKE; a de desencapsulamento é dk = dkPKE, ek, H(ek) e z | Algoritmos 16 e 19 |
| Encapsulamento | Bob | sorteia m (32 bytes); calcula (K, r) = G(m, H(ek)); o texto cifrado é c = K-PKE.Encrypt(ek, m, r); a chave compartilhada é K | Algoritmos 17 e 20 |
| Desencapsulamento | Alice | decifra c e obtém m'; calcula (K', r') = G(m', h); recifra para obter c'; calcula K̄ = J(z, c); se c ≠ c', usa K̄ no lugar de K'; devolve a chave | Algoritmos 18 e 21 |

**Rejeição implícita.** No desencapsulamento, Alice recifra o m' recuperado e compara o resultado com o texto cifrado recebido. Se forem diferentes, **ela não devolve um erro**: devolve uma chave derivada por J(z, c), a partir do valor secreto z guardado na chave de desencapsulamento. A norma (seção 6.3) exige que o indicador dessa comparação seja destruído antes do fim do algoritmo, e proíbe devolvê-lo de qualquer forma. Com isso, Eva, que altera o texto cifrado, não recebe nenhum sinal sobre o que aconteceu.

**O ruído.** Para ver a ideia do problema, o laboratório tem uma parte com o LWE em escala minúscula: um segredo s de dimensão 3, uma matriz pública A de 8 linhas, o módulo primo q = 97 e erros pequenos e entre -1 e 1. A chave pública é b = A·s + e (mod q). Sem o erro e, b = A·s é um sistema linear, e a eliminação de Gauss recupera s. Com o ruído, as equações ficam levemente inconsistentes.

### 2.5 O formato dos dados

Os três objetos do ML-KEM são cadeias de bytes de tamanho fixo. Os desenhos abaixo são **fora de escala**: cada um tem 32 posições, e os tamanhos verdadeiros (para o ML-KEM-768, k = 3) estão nas tabelas.

#### 2.5.1 A chave de encapsulamento

A chave de encapsulamento (Algoritmo 13, etapa 19) é a codificação em 12 bits por coeficiente do vetor t̂, com 384 bytes por polinômio e k polinômios, seguida da semente pública ρ de 32 bytes. Com k = 3, são 1152 + 32 = 1184 bytes.

```mermaid
packet-beta
  0-28: "t codificado (384·k bytes)"
  29-31: "ρ"
```

*Esquema 1 (chave de encapsulamento do ML-KEM-768, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| t codificado | 0 a 28 | 384·k = 1152 bytes | o vetor t = A·s + e, em 12 bits por coeficiente |
| ρ | 29 a 31 | 32 bytes | semente pública que regenera a matriz A |

#### 2.5.2 O texto cifrado

O texto cifrado (Algoritmo 14) é c = c1 seguido de c2: c1 é o vetor u comprimido em d_u bits por coeficiente, e c2 é o polinômio v comprimido em d_v bits por coeficiente. Com k = 3, d_u = 10 e d_v = 4, são 960 + 128 = 1088 bytes.

```mermaid
packet-beta
  0-27: "c1 (32·d_u·k bytes)"
  28-31: "c2"
```

*Esquema 2 (texto cifrado do ML-KEM-768, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| c1 | 0 a 27 | 32·d_u·k = 960 bytes | o vetor u, comprimido |
| c2 | 28 a 31 | 32·d_v = 128 bytes | o polinômio v, comprimido, que carrega a mensagem m |

#### 2.5.3 A chave de desencapsulamento

A chave de desencapsulamento (Algoritmo 16, etapa 3) concatena a chave de decifragem do K-PKE, a chave de encapsulamento, o hash da chave de encapsulamento e o valor z da rejeição implícita. Com k = 3, são 1152 + 1184 + 32 + 32 = 2400 bytes.

```mermaid
packet-beta
  0-14: "dkPKE (384·k bytes)"
  15-29: "ek (384·k + 32 bytes)"
  30-30: "h"
  31-31: "z"
```

*Esquema 3 (chave de desencapsulamento do ML-KEM-768, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| dkPKE | 0 a 14 | 384·k = 1152 bytes | o segredo s, em 12 bits por coeficiente |
| ek | 15 a 29 | 384·k + 32 = 1184 bytes | a chave de encapsulamento, repetida para a recifragem |
| h | 30 | 32 bytes | H(ek), o hash da chave de encapsulamento |
| z | 31 | 32 bytes | o valor secreto da rejeição implícita |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Reusar a aleatoriedade m do encapsulamento | duas chaves compartilhadas iguais, e o texto cifrado se repete | m define K e r | sortear m novo, com um gerador aprovado, a cada encapsulamento | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 3.3 |
| Usar o K-PKE isoladamente | falta a segurança IND-CCA2 | a transformação de Fujisaki-Okamoto é o que a garante | usar sempre o ML-KEM completo | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seções 3.2 e 3.3 |
| Devolver um erro quando o texto cifrado é inválido | Eva descobre se uma alteração foi aceita e pode montar um ataque de texto cifrado escolhido | o indicador da comparação é um dado secreto | rejeição implícita: devolver a chave derivada de z, sem sinalizar | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 6.3 |
| Encapsular com chave de encapsulamento não verificada | operação sobre valores fora do intervalo | o texto pode ter coeficientes maiores que q - 1 | verificar o tamanho e refazer ByteEncode12(ByteDecode12(ek)), que deve igualar a ek | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 7.2 |
| Desencapsular sem verificar o texto cifrado | falha de tamanho não detectada | o texto tem tamanho fixo, 32(d_u·k + d_v) | verificar o tamanho a cada desencapsulamento | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 7.3 |
| Guardar as sementes d e z sem proteção | as sementes regeneram a chave de desencapsulamento | quem as tem calcula dk | proteger as sementes como a própria chave de desencapsulamento | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 7.1 |
| Combinar o ML-KEM com outro mecanismo sem cuidado | o conjunto pode não ser IND-CCA2 | a segurança de um KEM combinado não é herdada automaticamente | seguir o guia de KEMs do NIST citado na [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 3.3 |
| Escolher o conjunto de parâmetros sem pensar na transição futura | uma troca posterior para um conjunto mais forte é custosa | o conjunto fica embutido nos protocolos e nos dados | usar o conjunto mais forte viável, com o ML-KEM-768 como padrão | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), seção 8 |
| LWE sem ruído (parte A do laboratório) | o segredo é recuperado por eliminação de Gauss | b = A·s é um sistema linear | ruído suficiente e parâmetros reais | laboratório |

### 2.7 O que cada parte do laboratório mostra

- **Parte A (LWE em escala didática):** a matriz pública, o segredo de Alice, o ruído e a chave pública b = A·s + e, a cifragem de um bit por Bob e a decifragem por Alice, com o ruído de -1 a 1 e sem ruído (cenário inseguro, em que Eva resolve o sistema).
- **Parte B (ML-KEM-768):** a geração do par de chaves, o encapsulamento por Bob, o desencapsulamento por Alice e o que Eva observa. Com Eva invertendo um bit do texto cifrado, o laboratório mostra a rejeição implícita: Alice obtém uma chave diferente, sem erro.
- **Parte C (tamanhos, híbrido e migração):** a comparação dos tamanhos de X25519, P-256, ML-KEM e do modo híbrido, e a ideia de migração.

Cenários recomendados, nesta ordem:

1. **Parte A, com ruído (±1) e n = 3:** acompanhe a chave pública, a cifragem de um bit e a decifragem.
2. **Parte A, sem ruído:** veja que o segredo s é recuperado por eliminação de Gauss.
3. **Parte B, com Eva observando:** as duas chaves compartilhadas são iguais, e Eva só vê a chave de encapsulamento e o texto cifrado.
4. **Parte B, com Eva invertendo um bit do texto cifrado:** Alice obtém uma chave diferente e nenhum erro é mostrado.
5. **Parte C:** compare os tamanhos (1184 bytes da chave de encapsulamento e 1088 do texto cifrado, contra 32 bytes do X25519).

### 2.8 Limites do modelo

- A Parte A usa dimensão 2 ou 3 e módulo 97, só para que cada conta caiba na tela: Eva sempre a quebra.
- O ML-KEM da Parte B é uma implementação em TypeScript, conferida byte a byte contra o OpenSSL 3.5, sem proteção contra canal lateral (tempo constante, zeroização) e sem os testes de conformidade completos do NIST. Não deve proteger dados reais.
- Na Parte B, as sementes d, z e m são fixas, para que o resultado seja reproduzível. Na [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), elas devem ser sorteadas por um gerador aprovado a cada uso.
- O laboratório trata só do estabelecimento de chaves. O modo híbrido com o X25519 é descrito na Parte C, mas não é executado, e as assinaturas pós-quânticas (ML-DSA e SLH-DSA, [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) e [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)) não estão implementadas.
- Os algoritmos foram lidos na [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) pela estrutura das etapas, porque os símbolos matemáticos do PDF se perderam na extração; o guia de KEMs do NIST, a especificação do modo híbrido no TLS e a [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final) não foram consultados.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Participante (gera as chaves) | Segredo s (segredo); Ruído e (segredo); b = A·s + e (valor público); Bit decifrado (texto claro); Sementes d e z (segredo); Semente pública ρ (valor público); Chave de encapsulamento ek (valor público); Chave de desencapsulamento dk (segredo); Texto cifrado recebido (texto cifrado); Mensagem recuperada m′ (segredo); Chave K de Alice (segredo) |
| Bob | Participante (cifra um bit) | Chave pública (A, b) (valor público); Escolha aleatória r (segredo); Bit a cifrar (texto claro); Texto cifrado (u, v) (texto cifrado); ek recebida (valor público); Mensagem aleatória m (segredo); Chave K de Bob (segredo); Texto cifrado c (texto cifrado) |
| Eva | Atacante (observa o canal) | Observado no canal (valor público); Segredo deduzido (segredo); Bit lido por Eva (texto claro); Texto cifrado alterado (texto cifrado); Chave K deduzida (segredo) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-com-ruído-1-e-n--3): Com ruído (±1) e n = 3
- [Figura 5.1.2](#512-sem-ruído-inseguro): Sem ruído (inseguro)
- [Figura 5.2.1](#521-estabelecimento-de-chave-com-eva-observando): Estabelecimento de chave, com Eva observando
- [Figura 5.2.2](#522-eva-inverte-um-bit-do-texto-cifrado-rejeição-implícita): Eva inverte um bit do texto cifrado (rejeição implícita)

## 5. Cenários

### 5.1 LWE em escala didática

#### 5.1.1 Com ruído (±1) e n = 3

**Entradas usadas:** semente 7, bit 1.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia (A, b) a Bob
  n_alice->>n_bob: (A, b)
  Note over n_alice,n_eva: Bob envia (u, v) a Alice
  n_bob->>n_alice: (u, v)
```

*Figura 5.1.1 (sequência).* Com ruído (±1) e n = 3: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam os parâmetros | Nenhum cálculo: os parâmetros são públicos. |
| 2 | Alice sorteia o segredo s | Sorteio de s. |
| 3 | Alice sorteia a matriz pública A | Sorteio de A. |
| 4 | Alice sorteia o ruído e | Sorteio de e. |
| 5 | Alice calcula b = A·s + e | Multiplicação matriz-vetor com ruído. |
| 6 | Alice envia (A, b) a Bob | Envio da chave pública. |
| 7 | Bob escolhe um subconjunto r das linhas | Sorteio de r. |
| 8 | Bob calcula u = Aᵀ·r | Soma das linhas escolhidas de A. |
| 9 | Bob calcula v = b·r + bit·⌊q/2⌋ | Soma dos b escolhidos mais o bit na metade do módulo. |
| 10 | Bob envia (u, v) a Alice | Envio do texto cifrado. |
| 11 | Alice decifra com o segredo s | Subtração e arredondamento. |
| 12 | Eva tenta resolver o sistema por eliminação de Gauss | Eliminação de Gauss módulo q. |
| 13 | Eva testa todos os segredos possíveis | Busca exaustiva de s. |
| 14 | Eva decifra o bit | Subtração e arredondamento com o s deduzido. |
| 15 | Em escala didática, Eva quebra o esquema | Avaliação do resultado. |

**Veredito do cenário:** Com ruído de até ±1, a eliminação de Gauss resolve um sistema que não é o verdadeiro (resíduo 38, contra o máximo 1 esperado do ruído). A busca exaustiva testou 10086 dos 912673 segredos possíveis e achou s. Eva leu o bit 1: em escala didática (n = 3, q = 97) o ruído só barra a álgebra, e o espaço de segredos é pequeno demais. No ML-KEM-768 o segredo tem 768 coeficientes módulo 3329 (3329^768 possibilidades), e os melhores ataques conhecidos, por redução de reticulados, custam algo comparável à busca de chave do AES-192 (categoria 3 do NIST).

#### 5.1.2 Sem ruído (inseguro)

**Entradas usadas:** semente 7, bit 0.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia (A, b) a Bob
  n_alice->>n_bob: (A, b)
  Note over n_alice,n_eva: Bob envia (u, v) a Alice
  n_bob->>n_alice: (u, v)
```

*Figura 5.1.2 (sequência).* Sem ruído (inseguro): 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam os parâmetros | Nenhum cálculo: os parâmetros são públicos. |
| 2 | Alice sorteia o segredo s | Sorteio de s. |
| 3 | Alice sorteia a matriz pública A | Sorteio de A. |
| 4 | Alice sorteia o ruído e | Sorteio de e. |
| 5 | Alice calcula b = A·s + e | Multiplicação matriz-vetor com ruído. |
| 6 | Alice envia (A, b) a Bob | Envio da chave pública. |
| 7 | Bob escolhe um subconjunto r das linhas | Sorteio de r. |
| 8 | Bob calcula u = Aᵀ·r | Soma das linhas escolhidas de A. |
| 9 | Bob calcula v = b·r + bit·⌊q/2⌋ | Soma dos b escolhidos mais o bit na metade do módulo. |
| 10 | Bob envia (u, v) a Alice | Envio do texto cifrado. |
| 11 | Alice decifra com o segredo s | Subtração e arredondamento. |
| 12 | Eva tenta resolver o sistema por eliminação de Gauss | Eliminação de Gauss módulo q. |
| 13 | Eva testa todos os segredos possíveis | Busca exaustiva de s. |
| 14 | Eva decifra o bit | Subtração e arredondamento com o s deduzido. |
| 15 | Em escala didática, Eva quebra o esquema | Avaliação do resultado. |

**Veredito do cenário:** Sem ruído, o sistema b = A·s é linear e a eliminação de Gauss resolve em um instante. A busca exaustiva testou 10086 dos 912673 segredos possíveis e achou s. Eva leu o bit 0: em escala didática (n = 3, q = 97) o ruído só barra a álgebra, e o espaço de segredos é pequeno demais. No ML-KEM-768 o segredo tem 768 coeficientes módulo 3329 (3329^768 possibilidades), e os melhores ataques conhecidos, por redução de reticulados, custam algo comparável à busca de chave do AES-192 (categoria 3 do NIST).

### 5.2 ML-KEM-768

#### 5.2.1 Estabelecimento de chave, com Eva observando

**Entradas usadas:** ML-KEM-768, sementes fixas.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia ek a Bob
  n_alice->>n_bob: ek
  Note over n_alice,n_eva: Bob envia c a Alice
  n_bob->>n_alice: c
```

*Figura 5.2.1 (sequência).* Estabelecimento de chave, com Eva observando: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob escolhem o ML-KEM-768 | Nenhum cálculo: os parâmetros são públicos. |
| 2 | Alice sorteia as sementes d e z | Sorteio de 2 × 32 bytes. |
| 3 | Alice separa ρ e σ com SHA3-512 | Cálculo de SHA3-512(d ‖ k). |
| 4 | Alice expande a matriz pública Â | Expansão de 9 polinômios com SHAKE128. |
| 5 | Alice sorteia o segredo s | Amostragem binomial centrada de s. |
| 6 | Alice sorteia o ruído e | Amostragem binomial centrada de e. |
| 7 | Alice calcula t̂ = Â∘ŝ + ê | Multiplicação matriz-vetor no domínio da NTT mais o ruído. |
| 8 | Alice empacota ek e dk | Codificação em bytes. |
| 9 | Alice envia ek a Bob | Envio da chave pública ek. |
| 10 | Bob verifica a chave recebida | Verificação de módulo da [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final). |
| 11 | Bob sorteia a mensagem m | Sorteio de 32 bytes. |
| 12 | Bob deriva a chave K e a semente r | Cálculo de SHA3-512(m ‖ H(ek)). |
| 13 | Bob sorteia y, e₁ e e₂ a partir de r | Amostragem binomial centrada. |
| 14 | Bob calcula u = NTT⁻¹(Âᵀ∘ŷ) + e₁ | Multiplicação e soma com ruído. |
| 15 | Bob calcula v = NTT⁻¹(t̂ᵀ∘ŷ) + e₂ + μ | Produto interno com t̂, ruído e a mensagem. |
| 16 | Bob comprime u e v e monta o texto cifrado | Compressão e codificação em bytes. |
| 17 | Bob envia c a Alice | Envio do texto cifrado. |
| 18 | Alice decifra e recupera m′ | Decifragem K-PKE e arredondamento. |
| 19 | Alice deriva K′ e r′ da mensagem recuperada | Cálculo de SHA3-512(m′ ‖ H(ek)). |
| 20 | Alice refaz a cifragem e compara | Recifragem K-PKE e comparação. |
| 21 | Alice adota a chave K′ | Escolha entre K′ e K̄. |
| 22 | Alice e Bob têm a mesma chave | Avaliação do resultado. |

**Veredito do cenário:** Alice e Bob chegaram à mesma chave de 32 bytes (ea41c37d3ce5bba7…). Eva viu a chave de encapsulamento (1184 bytes) e o texto cifrado (1088 bytes), mas para chegar à chave precisaria do segredo s, escondido pelo ruído no problema Module-LWE. O ruído acumulado na decifragem chegou a no máximo 205, bem abaixo do limite q/4 = 832, por isso a decifragem não falha.

#### 5.2.2 Eva inverte um bit do texto cifrado (rejeição implícita)

**Entradas usadas:** ML-KEM-768, sementes fixas.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia ek a Bob
  n_alice->>n_bob: ek
  Note over n_alice,n_eva: Eva inverte um bit do texto cifrado
  n_bob->>n_eva: c
  n_eva->>n_alice: [adulterada] c′
```

*Figura 5.2.2 (sequência).* Eva inverte um bit do texto cifrado (rejeição implícita): 3 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob escolhem o ML-KEM-768 | Nenhum cálculo: os parâmetros são públicos. |
| 2 | Alice sorteia as sementes d e z | Sorteio de 2 × 32 bytes. |
| 3 | Alice separa ρ e σ com SHA3-512 | Cálculo de SHA3-512(d ‖ k). |
| 4 | Alice expande a matriz pública Â | Expansão de 9 polinômios com SHAKE128. |
| 5 | Alice sorteia o segredo s | Amostragem binomial centrada de s. |
| 6 | Alice sorteia o ruído e | Amostragem binomial centrada de e. |
| 7 | Alice calcula t̂ = Â∘ŝ + ê | Multiplicação matriz-vetor no domínio da NTT mais o ruído. |
| 8 | Alice empacota ek e dk | Codificação em bytes. |
| 9 | Alice envia ek a Bob | Envio da chave pública ek. |
| 10 | Bob verifica a chave recebida | Verificação de módulo da [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final). |
| 11 | Bob sorteia a mensagem m | Sorteio de 32 bytes. |
| 12 | Bob deriva a chave K e a semente r | Cálculo de SHA3-512(m ‖ H(ek)). |
| 13 | Bob sorteia y, e₁ e e₂ a partir de r | Amostragem binomial centrada. |
| 14 | Bob calcula u = NTT⁻¹(Âᵀ∘ŷ) + e₁ | Multiplicação e soma com ruído. |
| 15 | Bob calcula v = NTT⁻¹(t̂ᵀ∘ŷ) + e₂ + μ | Produto interno com t̂, ruído e a mensagem. |
| 16 | Bob comprime u e v e monta o texto cifrado | Compressão e codificação em bytes. |
| 17 | Eva inverte um bit do texto cifrado | Inversão de um bit do texto cifrado. |
| 18 | Alice decifra e recupera m′ | Decifragem K-PKE e arredondamento. |
| 19 | Alice deriva K′ e r′ da mensagem recuperada | Cálculo de SHA3-512(m′ ‖ H(ek)). |
| 20 | Alice refaz a cifragem e compara | Recifragem K-PKE e comparação. |
| 21 | Alice adota a chave de rejeição K̄ | Escolha entre K′ e K̄. |
| 22 | A adulteração foi neutralizada | Avaliação do resultado. |

**Veredito do cenário:** Eva inverteu o bit 0 do byte 5 do texto cifrado. Alice decifrou, refez a cifragem e viu que o resultado não bate com o que recebeu. Em vez de acusar erro, devolveu a chave de rejeição K̄ = J(z ‖ c) = 6489f2622b7eaff2…, diferente da chave de Bob (ea41c37d3ce5bba7…). Alice e Bob não compartilham chave, e Eva não aprendeu nada sobre s: a falha só aparece depois, quando o que Bob cifrar com K não abrir em Alice (por exemplo, a etiqueta do AES-GCM). Isso evita que Eva use as respostas de Alice como oráculo para descobrir o segredo.

## 6. Perguntas de fixação

1. Por que o algoritmo de Shor ameaça o RSA, o Diffie-Hellman e o ECDH, mas o AES-256 continua seguro?

   **Resposta.** O algoritmo de Shor resolve a fatoração de inteiros e o logaritmo discreto (inclusive em curvas elípticas) em tempo polinomial em um computador quântico grande o bastante, o que desfaz a base do RSA, do Diffie-Hellman e do ECDH. Contra a criptografia simétrica e as funções de hash, o melhor ataque quântico conhecido é o de Grover, que dá apenas um ganho quadrático na busca: uma chave de 256 bits passa a valer cerca de 128 bits, ainda seguro. Para o AES basta usar chaves de 256 bits.

2. O que é "colher agora, decifrar depois" e por que a troca de chaves precisa migrar antes de existir o computador quântico?

   **Resposta.** Um atacante pode gravar hoje o tráfego cifrado (incluindo o acordo de chaves, que é público) e guardá-lo até ter um computador quântico, quando recuperaria as chaves de sessão e leria tudo. Dados que precisam permanecer secretos por muitos anos já estão em risco. Por isso a troca de chaves deve ser pós-quântica já, enquanto as assinaturas só precisam migrar antes de alguém conseguir forjá-las em tempo real.

3. No LWE, por que o ruído é necessário? O que acontece sem ele?

   **Resposta.** Sem ruído, b = A·s (mod q) é um sistema linear, e a eliminação de Gauss recupera s com poucas contas. O ruído pequeno e aleatório torna as equações levemente inconsistentes: a álgebra deixa de funcionar e o problema vira "achar o vetor do reticulado mais próximo", que não tem algoritmo eficiente conhecido, nem quântico, em dimensões grandes. O ruído não atrapalha quem tem s, porque o erro acumulado fica bem abaixo de q/4 e some no arredondamento.

4. Por que o ML-KEM usa q = 3329 e polinômios de 256 coeficientes?

   **Resposta.** Cada polinômio vive no anel Z_q[X]/(X^256 + 1). Com q = 3329 (primo), q − 1 = 3328 = 2^8 · 13 é divisível por 256, então existe uma raiz primitiva 256ª da unidade (17). Isso permite a NTT, a versão modular da transformada de Fourier, que multiplica polinômios em cerca de 256·log 256 operações, em vez de 256². Também mantém todos os coeficientes em 12 bits.

5. O que é a rejeição implícita e por que Alice não devolve um erro quando o texto cifrado foi alterado?

   **Resposta.** Alice recifra a mensagem que recuperou e compara com o texto cifrado recebido. Se diferirem, em vez de sinalizar erro ela devolve K̄ = J(z ‖ c), uma chave pseudoaleatória derivada de uma semente secreta z. Se Alice respondesse "inválido", Eva poderia testar textos cifrados modificados e usar a resposta como oráculo para descobrir o segredo (ataque de texto cifrado escolhido). Com a rejeição implícita, toda resposta parece uma chave normal e não vaza nada.

6. Qual é o tamanho da chave pública e do texto cifrado no ML-KEM-768, e que impacto isso tem no TLS?

   **Resposta.** A chave de encapsulamento tem 384·k + 32 = 1184 bytes e o texto cifrado tem 32·(d_u·k + d_v) = 32·(10·3 + 4) = 1088 bytes, contra 32 bytes do X25519. No modo híbrido X25519 mais ML-KEM-768, o key_share do cliente passa a ter 1216 bytes e o do servidor 1120 bytes. O ClientHello fica grande, podendo ultrapassar um pacote, mas o custo é pequeno perto do benefício. A computação é rápida, comparável à de curvas elípticas.

7. Por que usar um modo híbrido (X25519 mais ML-KEM) em vez de só ML-KEM?

   **Resposta.** O ML-KEM foi padronizado em 2024 e os reticulados têm menos décadas de criptoanálise que as curvas elípticas. No híbrido, a chave final depende dos dois segredos: se alguém quebrar o ML-KEM por um defeito matemático ou de implementação, o X25519 ainda protege contra atacantes clássicos; se surgir o computador quântico, o ML-KEM protege. Para o atacante vencer, precisa quebrar os dois.

## 7. Limitações e cuidados

- A implementação é didática, sem proteção contra ataques de canal lateral (tempo constante, zeroização) e sem os testes de conformidade completos do NIST; foi conferida byte a byte contra o OpenSSL 3.5 e não deve proteger dados reais.
- O LWE da Parte A usa dimensão 2 ou 3 e módulo 97, só para que cada conta caiba na tela: Eva sempre o quebra.
- O laboratório trata só do estabelecimento de chaves. O modo híbrido com o X25519 é descrito na Parte C, mas não é executado, e as assinaturas pós-quânticas (ML-DSA e SLH-DSA) não estão implementadas.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **CCA** | Chosen-Ciphertext Attack, ataque de texto cifrado escolhido | modelo de ataque em que o adversário pede a decifração de textos cifrados à sua escolha; "CCA-secure" é resistir a ele |
| **ECDH** | Elliptic Curve Diffie-Hellman, Diffie-Hellman em curvas elípticas | acordo de chaves que obtém o mesmo segredo compartilhado com chaves bem menores que as do DH clássico |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **IACR** | International Association for Cryptologic Research | associação que organiza as conferências de criptologia e mantém o repositório de artigos ePrint |
| **IEEE** | Institute of Electrical and Electronics Engineers | entidade profissional que publica padrões e periódicos, como o IEEE Transactions on Information Theory |
| **KEM** | Key Encapsulation Mechanism, mecanismo de encapsulamento de chave | esquema de chave pública que transporta um segredo compartilhado: quem encapsula gera o segredo e o texto cifrado, e quem desencapsula recupera o segredo |
| **LWE** | Learning With Errors, aprendizado com erros | problema de reticulados, difícil mesmo para computadores quânticos, em que se baseiam o ML-KEM e outros esquemas pós-quânticos |
| **ML-DSA** | Module-Lattice-Based Digital Signature Algorithm | assinatura pós-quântica padronizada no [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), derivada do CRYSTALS-Dilithium |
| **ML-KEM** | Module-Lattice-Based Key-Encapsulation Mechanism, mecanismo de encapsulamento de chave baseado em reticulados de módulo | KEM pós-quântico padronizado no [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), derivado do CRYSTALS-Kyber |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **NTT** | Number-Theoretic Transform, transformada teórica dos números | análogo da FFT em corpos finitos, que acelera a multiplicação de polinômios no ML-KEM |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **RSA** | Rivest, Shamir e Adleman | sistema de chave pública cuja segurança vem da dificuldade de fatorar o produto de dois primos grandes; cifra e assina |
| **SHA-3** | Secure Hash Algorithm 3 | família de hashes baseada na esponja Keccak, padronizada no [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final) |
| **SLH-DSA** | Stateless Hash-Based Digital Signature Algorithm | assinatura pós-quântica baseada em hash, padronizada no [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |

