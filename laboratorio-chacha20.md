# ChaCha20

Cifra de fluxo ARX ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)): quarter round e bloco operação por operação, nonce reutilizado e maleabilidade diante de Eva.

- **Categoria:** Criptografia Simétrica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/chacha20>
- **Motor:** didático (ChaCha20 sem Poly1305)
- **Código-fonte:** `src/labs/chacha20/` (interface e fluxos) e `src/crypto/chacha20.ts` (operações)
- **Padrões e referências:** [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) (ChaCha20 e Poly1305 para protocolos IETF); O ChaCha20 não é um algoritmo aprovado pelo NIST (não consta em nenhuma FIPS nem SP): a referência normativa é a [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439).

## 1. Objetivos de aprendizagem

- Descrever uma cifra de fluxo: um fluxo de chaves pseudoaleatório gerado de uma chave curta e combinado com a mensagem por XOR.
- Executar o quarter round (12 operações ARX) e a função de bloco do ChaCha20 (20 rodadas e soma final), conferidos com a [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439).
- Explicar a função da chave de 256 bits, do nonce de 96 bits e do contador de 32 bits.
- Mostrar por que reutilizar o par (chave, nonce) é catastrófico: C1 ⊕ C2 = m1 ⊕ m2, e o arrasto de texto provável de Eva.
- Demonstrar a maleabilidade: sem autenticação, Eva altera bits da mensagem sem conhecer a chave.
- Comparar com o one-time pad (fluxo realmente aleatório) e com o AES-CTR, e situar o ChaCha20-Poly1305 no TLS 1.3.

## 2. Fundamentação

O ChaCha20 é uma cifra de fluxo ARX (soma módulo 2³², rotação e XOR): o bloco de 64 bytes é calculado em 20 rodadas sobre um estado com constantes, chave de 256 bits, contador e nonce de 96 bits, e o fluxo de chaves é combinado com a mensagem por XOR. Repetir o par (chave, nonce) permite a Eva obter m1 ⊕ m2, e sem autenticação ela inverte bits do claro sem conhecer a chave.

**Artigos originais.**

- Bernstein, D. J. *ChaCha, a variant of Salsa20*. Documento técnico, 28 jan. 2008. [Acessar o documento (PDF, autor)](https://cr.yp.to/chacha/chacha-20080128.pdf).
- Bernstein, D. J. *The Salsa20 family of stream ciphers*, cifra da qual o ChaCha deriva. [Página da família Salsa20](https://cr.yp.to/snuffle.html); [Especificação do Salsa20 (PDF)](https://cr.yp.to/snuffle/spec.pdf).
- Nir, Y.; Langley, A. *ChaCha20 and Poly1305 for IETF Protocols*. [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), jun. 2018, que define o ChaCha20 de 96 bits de nonce e o modo autenticado.

### 2.1 Diagramas do ChaCha20 em uso e da estrutura do bloco

Os diagramas abaixo mostram o ChaCha20 antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e, quando indicado, altera a cifra. **K** é a chave de 256 bits, **N** o nonce de 96 bits, **KS** o fluxo de chaves e **m** a mensagem. O último diagrama é um fluxograma da estrutura interna: o estado de 16 palavras, as 20 rodadas e o *quarter round*.

#### 2.1.1 Cifragem com nonce novo e a alteração de um bit pela Eva (uso correto sem autenticação)

Alice e Bob compartilham K. Para cada mensagem Alice sorteia um nonce novo, calcula os blocos de 64 bytes do fluxo de chaves com o contador 1, 2, 3 e assim por diante, e soma o fluxo à mensagem por XOR. O nonce trafega em claro junto com a cifra. Como a cifra é só um XOR, Eva inverte um bit da cifra e o mesmo bit sai invertido no claro de Bob, que não percebe: o ChaCha20 sozinho garante sigilo, não integridade. A prática é usá-lo com o autenticador Poly1305 (ChaCha20-Poly1305).

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: K de 256 bits<br/>combinada antes
    A->>A: Sorteia um nonce N novo
    A->>A: KS = ChaCha20(K, N, contador 1, 2, ...)
    A->>A: C = m xor KS
    A->>E: N e C pelo canal público
    Note over E: Eva inverte<br/>um bit de C
    E->>B: N e C'
    B->>B: KS = ChaCha20(K, N, contador 1, 2, ...)
    B->>B: m' = C' xor KS
    Note over B: O mesmo bit de m<br/>sai invertido<br/>e Bob aceita
```

*Figura 2.1.1 (sequência).* Cifragem com nonce novo e a alteração de um bit pela Eva.

#### 2.1.2 Reutilização do nonce e o arrasto de texto provável (mesmo par (K, N) em duas mensagens)

Alice comete o erro de usar o mesmo nonce em duas mensagens, de modo que as duas são somadas ao mesmo fluxo de chaves. Eva captura as duas cifras e as soma: o fluxo se cancela e sobra m1 xor m2. Eva então arrasta um trecho de texto que ela supõe existir em uma das mensagens (um texto provável, ou *crib*) sobre m1 xor m2; onde o palpite acerta, aparece trecho legível da outra mensagem. Bob decifra normalmente e não detecta o problema. A regra é nunca repetir o par (chave, nonce).

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Mesma K e mesmo N<br/>nas duas mensagens
    A->>A: C1 = m1 xor KS
    A->>A: C2 = m2 xor KS
    A->>E: N e C1
    A->>E: N e C2
    E->>E: C1 xor C2 = m1 xor m2
    Note over E: O fluxo KS<br/>se cancelou
    E->>E: Arrasta um texto provável<br/>sobre m1 xor m2
    Note over E: Onde o palpite acerta,<br/>surge texto legível<br/>da outra mensagem
    E->>B: C1 e C2 seguem a Bob
    B->>B: Decifra normalmente
```

*Figura 2.1.2 (sequência).* Reutilização do nonce e o arrasto de texto provável.

#### 2.1.3 Estrutura interna: estado, 20 rodadas e quarter round (fluxograma)

O estado é uma matriz de 4 por 4 palavras de 32 bits: quatro constantes ("expand 32-byte k"), as oito palavras da chave, o contador de bloco e as três palavras do nonce. O bloco executa 20 rodadas, agrupadas em 10 pares: uma rodada de colunas e uma rodada de diagonais, cada uma aplicando o *quarter round* a quatro palavras. O quarter round usa apenas soma módulo 2^32, XOR e rotação (por isso se diz ARX, de *add-rotate-xor*), com rotações de 16, 12, 8 e 7 bits. Ao final, o estado inicial é somado ao estado embaralhado e o resultado é serializado em 64 bytes de fluxo de chaves. Cada bloco usa um valor diferente do contador.

```mermaid
flowchart TD
    CST["4 constantes"] --> ST
    KEY["Chave K: 8 palavras"] --> ST
    CTR["Contador de bloco"] --> ST
    NON["Nonce N: 3 palavras"] --> ST
    ST["Estado inicial: matriz 4 por 4 de palavras de 32 bits"] --> DR
    subgraph DR["10 repetições de um par de rodadas"]
        direction TB
        COL["Rodada de colunas: 4 quarter rounds"] --> DIA["Rodada de diagonais: 4 quarter rounds"]
    end
    DR --> ADD["Soma do estado inicial ao estado final, palavra a palavra"]
    ADD --> SER["Serializa em 64 bytes do fluxo de chaves"]
    SER --> XR["XOR com 64 bytes da mensagem"]
    subgraph QR["Quarter round sobre a, b, c, d"]
        direction TB
        Q1["a = a + b, d = d xor a, d gira 16 bits"] --> Q2["c = c + d, b = b xor c, b gira 12 bits"]
        Q2 --> Q3["a = a + b, d = d xor a, d gira 8 bits"]
        Q3 --> Q4["c = c + d, b = b xor c, b gira 7 bits"]
    end
    COL -.-> QR
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: estado, 20 rodadas e quarter round.

### 2.2 O problema que a cifra de fluxo resolve

Uma cifra de fluxo transforma uma chave curta em um fluxo de bytes de aparência aleatória, do tamanho da mensagem, e o combina com o texto claro por XOR (*exclusive or*). É a ideia do *one-time pad* (veja o laboratório de OTP) com um fluxo gerado em vez de sorteado. O ChaCha20, projetado por D. J. Bernstein como refinamento do Salsa20, usa chave de 256 bits e é especificado para os protocolos do IETF na [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.4. Decifrar é a mesma operação: o mesmo fluxo de chaves, combinado por XOR com a cifra, devolve o texto claro. A segurança depende de um único requisito de uso: **nunca repetir o par chave e nonce** (seção 4). Os objetivos de aprendizagem estão na Seção 1.

### 2.3 Parâmetros e tamanhos

Os valores abaixo são os da versão especificada na [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) (seções 2.3, 2.4 e 2.8). A RFC informa que o ChaCha original tinha nonce de 64 bits, contador de 64 bits, chaves de 128 bits e variantes de 8 e 12 rodadas, e que essas variantes estão fora do escopo do documento (seção 2.3).

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Chave | 256 bits (32 bytes) | tratada como oito inteiros de 32 bits em ordem *little-endian* (seção 2.3) |
| Nonce | 96 bits (12 bytes) | três inteiros de 32 bits *little-endian*; em alguns protocolos chama-se vetor de inicialização; **não deve se repetir** para a mesma chave |
| Contador de blocos | 32 bits | inteiro *little-endian*; o valor inicial pode ser qualquer um, em geral 0 ou 1 (seção 2.4) |
| Estado | 16 palavras de 32 bits (512 bits) | 4 constantes, 8 da chave, 1 do contador e 3 do nonce |
| Rodadas | 20 | 10 iterações de uma lista de 8 *quarter rounds* (4 de coluna e 4 de diagonal), com rodadas de coluna e de diagonal alternadas |
| Saída de um bloco | 64 bytes (512 bits) | um bloco de fluxo de chaves por valor do contador |
| Máximo por par (chave, nonce) | 2^32 blocos, ou 256 GB | limite do contador de 32 bits (seção 2.3) |
| Etiqueta do Poly1305 (no AEAD) | 128 bits | o laboratório **não** implementa o Poly1305 (seção 2.8) |

A rotação, a soma e o XOR são as únicas operações: soma módulo 2^32, XOR bit a bit e rotação à esquerda de n bits. Por isso a cifra é chamada **ARX** (*add, rotate, xor*).

### 2.4 O formato dos dados

O estado do ChaCha20 é uma matriz de 16 palavras de 32 bits, preenchida como mostra a [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.3. Cada linha do desenho tem 32 bits, que é exatamente uma palavra, e as quatro palavras de cada linha da matriz da RFC aparecem uma abaixo da outra.

#### 2.4.1 O estado inicial do bloco

As palavras 0 a 3 são constantes; 4 a 11 vêm da chave; 12 é o contador; 13 a 15 vêm do nonce (seção 2.3).

```mermaid
packet-beta
  0-31: "c0 (constante)"
  32-63: "c1 (constante)"
  64-95: "c2 (constante)"
  96-127: "c3 (constante)"
  128-159: "k0 (chave)"
  160-191: "k1 (chave)"
  192-223: "k2 (chave)"
  224-255: "k3 (chave)"
  256-287: "k4 (chave)"
  288-319: "k5 (chave)"
  320-351: "k6 (chave)"
  352-383: "k7 (chave)"
  384-415: "Contador de blocos"
  416-447: "n0 (nonce)"
  448-479: "n1 (nonce)"
  480-511: "n2 (nonce)"
```

*Esquema 1 (estado inicial de 512 bits).* Cada linha é uma palavra de 32 bits, na ordem das palavras 0 a 15. A RFC desenha essas 16 palavras em uma matriz de 4 por 4, com 4 palavras por linha.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| c0 | 0 a 31 | 32 bits | constante 0x61707865 |
| c1 | 32 a 63 | 32 bits | constante 0x3320646e |
| c2 | 64 a 95 | 32 bits | constante 0x79622d32 |
| c3 | 96 a 127 | 32 bits | constante 0x6b206574 |
| k0 a k7 | 128 a 383 | 8 palavras de 32 bits | a chave de 256 bits, lida em blocos de 4 bytes em ordem *little-endian* |
| Contador de blocos | 384 a 415 | 32 bits | número do bloco de 64 bytes; cresce de 1 em 1 ao longo da mensagem |
| n0 | 416 a 447 | 32 bits | primeiros 32 bits do nonce, como inteiro *little-endian* |
| n1 | 448 a 479 | 32 bits | palavra do meio do nonce |
| n2 | 480 a 511 | 32 bits | últimos 32 bits do nonce |

As quatro constantes, lidas como texto ASCII em ordem *little-endian*, formam "expand 32-byte k" (comentário do código do laboratório, `src/crypto/chacha20.ts`; a RFC dá os quatro valores hexadecimais). A RFC traz o vetor de teste do bloco na seção 2.3.2, com a chave 00, 01, ..., 1f, o nonce 00:00:00:09:00:00:00:4a:00:00:00:00 e o contador 1.

#### 2.4.2 O bloco final da entrada do Poly1305 no AEAD (fora do laboratório)

O ChaCha20 sozinho **não autentica**. A construção que a RFC define para isso, o AEAD_CHACHA20_POLY1305, calcula o Poly1305 sobre a concatenação de: dados associados (AAD), preenchimento com zeros até múltiplo de 16 bytes, a cifra, novo preenchimento, o comprimento da AAD e o comprimento da cifra, cada um em 64 bits *little-endian* (seção 2.8). O desenho mostra o último bloco dessa concatenação. A chave do Poly1305 sai do bloco de contador 0, e a cifragem usa o contador a partir de 1 (seções 2.6 e 2.8).

```mermaid
packet-beta
  0-63: "Comprimento da AAD (64 bits)"
  64-127: "Comprimento da cifra (64 bits)"
```

*Esquema 2 (bloco final da entrada do Poly1305).* O laboratório não calcula esse bloco: ele ilustra o que falta ao ChaCha20 sozinho. Os dois comprimentos são medidos em bytes, e não em bits (a RFC diz "in octets").

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Comprimento da AAD | 0 a 63 | 64 bits | tamanho dos dados associados, em bytes, *little-endian* |
| Comprimento da cifra | 64 a 127 | 64 bits | tamanho da cifra, em bytes, *little-endian* |

### 2.5 O quarter round e as rodadas

O *quarter round* opera sobre quatro palavras a, b, c e d e é o único elemento de mistura do ChaCha20 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.1). São doze operações, em quatro linhas:

| Linha | Operações | Efeito |
| --- | --- | --- |
| 1 | a += b; d ^= a; d <<<= 16 | mistura b em a, a em d e gira d de 16 bits |
| 2 | c += d; b ^= c; b <<<= 12 | mistura d em c, c em b e gira b de 12 bits |
| 3 | a += b; d ^= a; d <<<= 8 | repete a linha 1, com rotação de 8 bits |
| 4 | c += d; b ^= c; b <<<= 7 | repete a linha 2, com rotação de 7 bits |

Aqui "+=" é a soma módulo 2^32, "^=" é o XOR e "<<<=" é a rotação à esquerda. Em cada rodada o ChaCha20 aplica o quarter round a quatro conjuntos de palavras do estado (seção 2.3):

| Rodada | Quarter rounds sobre as palavras |
| --- | --- |
| Rodada de coluna | (0, 4, 8, 12), (1, 5, 9, 13), (2, 6, 10, 14), (3, 7, 11, 15) |
| Rodada de diagonal | (0, 5, 10, 15), (1, 6, 11, 12), (2, 7, 8, 13), (3, 4, 9, 14) |

Depois das 20 rodadas, o estado original é somado, palavra a palavra e módulo 2^32, ao estado misturado, e o resultado é serializado em *little-endian*: são os 64 bytes do bloco de fluxo de chaves. O fluxo de chaves de toda a mensagem é a concatenação desses blocos para os contadores c, c + 1, c + 2 e assim por diante, e o último bloco é usado apenas na parte necessária (seção 2.4).

### 2.6 O que dá errado: erros de uso e defesas

O ChaCha20 foi projetado para oferecer 256 bits de segurança ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 4). Os problemas abaixo vêm do **uso**, e as defesas são as da própria RFC, em nível defensivo.

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Repetir o nonce com a mesma chave | o XOR das duas cifras é igual ao XOR dos dois textos claros, o que revela informação sobre as mensagens | o fluxo de chaves é idêntico nas duas mensagens | nonce único por mensagem; contadores e LFSR são geradores aceitáveis | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 4 |
| Vários remetentes com a mesma chave e o mesmo nonce | colisões de nonce entre remetentes | cada remetente escolhe o nonce sem coordenação | repartir o espaço de nonces: os 32 primeiros bits identificam o remetente e os 64 restantes vêm de um contador | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.3 |
| Usar só o ChaCha20 (sem autenticação) | a cifra pode ser alterada em trânsito e Bob não percebe: o bit invertido na cifra inverte o mesmo bit no texto claro | o XOR é maleável, e o ChaCha20 não verifica integridade | usar o AEAD_CHACHA20_POLY1305, com etiqueta de 128 bits | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.8 |
| Truncar a etiqueta do Poly1305 | menor proteção contra falsificação | a etiqueta menor é mais fácil de acertar | usar a etiqueta completa; a RFC diz que o truncamento não deve ser feito | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 4 |
| Comparar a etiqueta byte a byte e parar no primeiro erro | o tempo da comparação revela quantos bytes iniciais coincidem | a comparação ingênua depende dos dados | comparação em tempo constante | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 4 |
| Estourar o contador de 32 bits | o fluxo de chaves voltaria a se repetir | um par (chave, nonce) só gera 2^32 blocos, ou 256 GB | trocar o nonce antes de chegar ao limite (o laboratório recusa a mensagem) | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 2.3 |
| Implementação que depende dos dados | vazamento de informação por tempo de execução | operações com tempo variável | usar operações em tempo constante; as do ChaCha20 (soma, XOR e rotação fixa) permitem isso | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439), seção 4 |

### 2.7 O que cada parte do laboratório mostra

- **Parte A (do quarter round ao fluxo de chaves):** o quarter round com quatro palavras editáveis, com o vetor da seção 2.1.1 da RFC; e o bloco completo, com chave, nonce e contador. O bloco é mostrado em 22 etapas: o estado inicial, as 20 rodadas (colunas e diagonais alternadas), a soma com o estado inicial e os 64 bytes do fluxo de chaves.
- **Parte B (cifra de fluxo, Alice, Bob e Eva):** Alice cifra uma mensagem com contador a partir de 1 e Bob decifra. O cenário de nonce reutilizado cifra duas mensagens com o mesmo par chave e nonce, e Eva usa um texto provável (*crib*) deslizante sobre o XOR das duas cifras.

Cenários recomendados, nesta ordem:

1. **Parte A, vetor da RFC:** use o vetor de teste do quarter round e confira o resultado. Depois execute o bloco e compare com a seção 2.3.2 da RFC.
2. **Parte B, nonce único sem adulteração:** a cifra parece aleatória para Eva e Bob recupera a mensagem.
3. **Parte B, com adulteração:** Eva inverte um bit da cifra, e exatamente esse bit muda no texto claro de Bob. Ele não percebe.
4. **Parte B, nonce reutilizado:** o XOR das duas cifras vaza a estrutura dos textos, e um texto provável aparece em uma das mensagens.

### 2.8 Limites do modelo

- A implementação é didática (`src/crypto/chacha20.ts`), com rastro das operações, e não deve proteger dados reais.
- O laboratório implementa o ChaCha20 sem Poly1305: não há AEAD, nem dados associados, nem etiqueta.
- Só a versão da [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) existe: chave de 256 bits, nonce de 96 bits, contador de 32 bits e 20 rodadas. Não há as variantes de 8 e 12 rodadas, nem o ChaCha com nonce de 64 bits.
- A Parte B usa o contador inicial 1, como o AEAD da RFC (o contador 0 é reservado à chave do Poly1305), e limita cada mensagem a 120 bytes.
- O ChaCha20 não é um algoritmo aprovado pelo NIST. A norma de referência é a [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439).
- O Poly1305 (seção 2.5) e a construção do AEAD (seção 2.8) foram consultados só nos pontos citados nesta seção.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (256 bits) (segredo); Nonce N (96 bits) (parâmetro público); Mensagem m (texto claro); Fluxo de chaves (segredo); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (256 bits) (segredo); Nonce N (96 bits) (parâmetro público); Cifra recebida (texto cifrado); Fluxo de chaves (segredo); Mensagem recuperada (texto claro) |
| Eva | Atacante (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); C1 ⊕ C2 (= m1 ⊕ m2) (parâmetro público); Trecho deduzido por Eva (texto claro); Cifra alterada C' (enviada a Bob) (texto cifrado) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-eva-observa-e-altera-um-byte): Eva observa e altera um byte
- [Figura 5.2.1](#521-arrasto-de-texto-provável): Arrasto de texto provável

## 5. Cenários

### 5.1 Uso correto

#### 5.1.1 Eva observa e altera um byte

**Entradas usadas:** chave e nonce aleatórios.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: Cifra C
  Note over n_alice,n_eva: Eva inverte um bit e reenvia a Bob
  n_eva->>n_bob: [adulterada] Cifra C'
```

*Figura 5.1.1 (sequência).* Eva observa e altera um byte: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escolhe um nonce novo | Escolha de um nonce de 96 bits. |
| 3 | Alice escreve a mensagem | Codificação UTF-8 da mensagem. |
| 4 | Alice gera o fluxo de chaves | Geração de 25 bytes de fluxo de chaves. |
| 5 | Alice faz o XOR da mensagem com o fluxo | XOR byte a byte: C = m ⊕ KS. |
| 6 | Eva intercepta a cifra | Interceptação da cifra. |
| 7 | Eva inverte um bit e reenvia a Bob | XOR de 0x01 no byte 10 da cifra. |
| 8 | Bob recebe a cifra e o nonce | Recepção da cifra e do nonce. |
| 9 | Bob gera o mesmo fluxo de chaves | Geração do fluxo de chaves. |
| 10 | Bob faz o XOR da cifra com o fluxo | XOR byte a byte: m = C ⊕ KS. |
| 11 | Bob aceita uma mensagem alterada | Avaliação do resultado. |

**Veredito do cenário:** Eva inverteu um bit do byte 10 da cifra, sem conhecer a chave, e Bob decifrou a mensagem com exatamente esse bit invertido (1 byte alterado), sem perceber. O ChaCha20 sozinho não autentica: é preciso um código de autenticação (Poly1305, no ChaCha20-Poly1305).

### 5.2 Nonce reutilizado

#### 5.2.1 Arrasto de texto provável

**Entradas usadas:** mesma chave e mesmo nonce, texto provável AMANHECER.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: As duas cifras atravessam o canal
  n_alice->>n_bob: N, C1, C2
```

*Figura 5.2.1 (sequência).* Arrasto de texto provável: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice usa o mesmo nonce nas duas mensagens (erro) | Reutilização do nonce. |
| 3 | Alice cifra a mensagem 1 | XOR da mensagem 1 com o fluxo de chaves. |
| 4 | Alice cifra a mensagem 2 com o mesmo fluxo | XOR da mensagem 2 com o mesmo fluxo de chaves. |
| 5 | As duas cifras atravessam o canal | Transmissão das duas cifras. |
| 6 | Eva faz o XOR das duas cifras | XOR de C1 com C2 (o fluxo de chaves cancela). |
| 7 | Eva arrasta um texto provável | XOR do texto provável com X em cada posição (arrasto). |
| 8 | Bob decifra normalmente | Decifragem das duas mensagens. |
| 9 | A reutilização do nonce destruiu o sigilo | Avaliação do resultado. |

**Veredito do cenário:** O texto provável "AMANHECER" aparece na mensagem 1 a partir do byte 19, e o mesmo trecho da mensagem 2 sai legível: "ESTA AO A". Eva obteve ainda 9 bytes do fluxo de chaves (C ⊕ texto provável), com os quais pode estender o ataque. Nenhuma chave foi descoberta, mas a reutilização do nonce destruiu o sigilo.

## 6. Perguntas de fixação

1. O que significa ARX e por que o ChaCha20 usa apenas essas operações?

   **Resposta.** ARX são as iniciais de Add (soma módulo 2³²), Rotate (rotação de bits) e XOR. Juntas são não lineares o bastante para misturar bem os bits e rodam em tempo constante em qualquer processador, sem tabelas de consulta. Por isso o ChaCha20 é rápido em software e resiste a ataques de tempo de acesso ao cache, ao contrário de implementações do AES baseadas em S-boxes sem instruções dedicadas.

2. Como o ChaCha20 transforma uma chave de 32 bytes em um fluxo de chaves longo?

   **Resposta.** Para cada contador i, monta-se um estado de 16 palavras (4 constantes, 8 da chave, o contador e 3 do nonce), aplica-se a função de bloco (20 rodadas) e soma-se o resultado ao estado inicial, obtendo 64 bytes. Com i = 1, 2, 3, ... os blocos são concatenados. A mensagem é combinada com esse fluxo por XOR, e a decifragem é a mesma operação.

3. Por que o nonce não pode se repetir com a mesma chave?

   **Resposta.** Porque o fluxo de chaves depende só de (chave, nonce, contador). Com o nonce repetido, duas mensagens usam o mesmo fluxo: C1 ⊕ C2 = (m1 ⊕ KS) ⊕ (m2 ⊕ KS) = m1 ⊕ m2. A chave se cancela, e Eva, com um trecho provável de uma das mensagens, lê o trecho correspondente da outra e recupera parte do fluxo de chaves. É o mesmo problema do one-time pad reutilizado.

4. O ChaCha20 sozinho protege a integridade da mensagem?

   **Resposta.** Não. Como C = m ⊕ KS, inverter um bit da cifra inverte exatamente o mesmo bit do texto claro, sem que Eva conheça a chave, e Bob não percebe. Por isso o ChaCha20 é combinado com o Poly1305 (código de autenticação) no ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)), um AEAD usado no TLS 1.3 e no WireGuard.

5. Qual a diferença entre o one-time pad e o ChaCha20?

   **Resposta.** No one-time pad a chave é aleatória, tão longa quanto a mensagem e de uso único: o sigilo é perfeito (Shannon). No ChaCha20 o fluxo é pseudoaleatório, gerado de uma chave de 256 bits: a segurança é computacional, e depende de ninguém conseguir distinguir o fluxo de uma sequência aleatória em tempo viável. Em troca, a chave é curta e reutilizável (com nonces diferentes).

6. Quantas mensagens de 64 bytes cabem em um mesmo nonce e quanto tempo dura uma chave?

   **Resposta.** O contador tem 32 bits, então um par (chave, nonce) cifra até 2³² blocos de 64 bytes, cerca de 256 GiB. Com nonces de 96 bits e escolhidos sem repetição (um contador de mensagens, por exemplo), a mesma chave pode proteger muito tráfego. Se os nonces forem sorteados ao acaso, a probabilidade de colisão limita a quantidade de mensagens por chave (paradoxo do aniversário), motivo para existir a variante XChaCha20 com nonce de 192 bits.

## 7. Limitações e cuidados

- O laboratório usa só o ChaCha20, sem o Poly1305: por isso a cifra não autentica (o ChaCha20-Poly1305 é o AEAD usado no TLS 1.3).
- A mensagem é limitada a 120 bytes.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AEAD** | Authenticated Encryption with Associated Data, cifra autenticada com dados associados | cifra que protege o sigilo e a integridade juntos e também autentica dados que ficam em claro, como cabeçalhos |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **AES-CTR** | AES no modo contador | cifra de fluxo construída com o AES; não autentica a mensagem |
| **ARX** | Add-Rotate-XOR | família de cifras construídas só com soma, rotação e XOR, como o ChaCha20 |
| **ASCII** | American Standard Code for Information Interchange | código que associa números aos caracteres básicos de texto |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **IETF** | Internet Engineering Task Force | organização aberta que desenvolve e publica os padrões da Internet, as RFCs |
| **LFSR** | Linear Feedback Shift Register, registrador de deslocamento com realimentação linear | gerador de sequências citado na [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439) como forma aceitável de produzir nonces que não se repetem |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **OTP** | One-Time Pad, cifra de uso único | cifra com chave aleatória do tamanho da mensagem e usada uma só vez; a cifra de fluxo gera o fluxo de chaves em vez de sorteá-lo |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |
| **UTF-8** | Unicode Transformation Format, 8 bits | codificação de texto Unicode em bytes, compatível com o ASCII |
| **XOR** | Exclusive OR, ou exclusivo | operação bit a bit que combina o texto claro com o fluxo de chave e é a sua própria inversa |

