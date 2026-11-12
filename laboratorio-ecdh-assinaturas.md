# ECDH, ECDSA e Ed25519

Aritmética de curvas elípticas passo a passo, ECDH e ECDSA em uma curva didática (com o ataque ao nonce reutilizado) e assinaturas reais ECDSA P-256 e Ed25519.

- **Categoria:** Criptografia Assimétrica e Acordo de Chaves
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/ecdh-assinaturas>
- **Motor:** didático (curva minúscula, BigInt) e real (Web Crypto: ECDSA P-256 e Ed25519)
- **Código-fonte:** `src/labs/ecc/` (interface e fluxos) e `src/crypto/ecc.ts` (operações)
- **Padrões e referências:** [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) (ECDSA determinístico); [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (Ed25519); [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) (X25519); [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) (ECDSA e EdDSA); NIST [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) (curvas elípticas recomendadas, como a P-256); NIST [SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) (ECDH).

## 1. Objetivos de aprendizagem

- Descrever uma curva elíptica sobre um corpo finito e a lei de grupo: soma de pontos, dobro, oposto e ponto no infinito.
- Executar, passo a passo, a soma de pontos (inclinação, inverso modular, coordenadas) e a multiplicação escalar por dobrar e somar.
- Explicar o ECDH e por que a segurança vem do problema do logaritmo discreto, que só é difícil em grupos grandes.
- Assinar e verificar com o ECDSA e entender cada quantidade (hash z, nonce k, r, s).
- Demonstrar o ataque de reutilização do nonce k, que revela a chave privada em qualquer tamanho de curva.
- Comparar o ECDSA P-256 e o Ed25519 (assinaturas determinísticas) com a Web Crypto, e relacionar ao handshake do TLS 1.3.

## 2. Fundamentação

Numa curva elíptica sobre um corpo finito, somar pontos e multiplicar por um escalar (dobrar e somar) são operações fáceis, mas descobrir k a partir de k·G é o logaritmo discreto elíptico. O ECDH acorda um segredo; o ECDSA assina com um nonce k que não pode se repetir (repetir k revela a chave privada, como no caso do PlayStation 3). O Ed25519 deriva o nonce da chave e da mensagem, sem sorteio.

**Artigos originais.**

- Miller, V. S. *Use of elliptic curves in cryptography*. In: CRYPTO 1985, Lecture Notes in Computer Science, v. 218, p. 417-426. Springer, 1986. [DOI 10.1007/3-540-39799-X_31](https://doi.org/10.1007/3-540-39799-X_31).
- Koblitz, N. *Elliptic curve cryptosystems*. Mathematics of Computation, v. 48, n. 177, p. 203-209, jan. 1987. [DOI 10.1090/S0025-5718-1987-0866109-5](https://doi.org/10.1090/S0025-5718-1987-0866109-5).
- Bernstein, D. J. *Curve25519: new Diffie-Hellman speed records*. In: PKC 2006, Lecture Notes in Computer Science, v. 3958, p. 207-228. Springer, 2006. [Acessar o artigo (PDF, página do autor)](https://cr.yp.to/ecdh/curve25519-20060209.pdf).
- Bernstein, D. J.; Duif, N.; Lange, T.; Schwabe, P.; Yang, B.-Y. *High-speed high-security signatures*. Journal of Cryptographic Engineering, v. 2, n. 2, p. 77-89, 2012. [Acessar o artigo (PDF, página do Ed25519)](https://ed25519.cr.yp.to/ed25519-20110926.pdf).
- Johnson, D.; Menezes, A.; Vanstone, S. *The Elliptic Curve Digital Signature Algorithm (ECDSA)*. International Journal of Information Security, v. 1, n. 1, p. 36-63, 2001. [DOI 10.1007/s102070100002](https://doi.org/10.1007/s102070100002).

### 2.1 Diagramas da geração de chaves, do acordo e das assinaturas em curvas elípticas

Os diagramas abaixo mostram o protocolo em si, antes dos cenários executados da seção 5. Alice e Bob são os participantes legítimos e Eva observa (ou, quando indicado, altera) o canal. Nas mensagens, **G** é o ponto gerador da curva, de ordem prima **n**; **d** é uma chave privada (um escalar) e **Q = d·G** a chave pública correspondente; **x(P)** é a coordenada x do ponto P. Recuperar d a partir de Q é o logaritmo discreto elíptico.

#### 2.1.1 Geração das chaves e acordo ECDH (visão de Eva, observadora passiva)

Alice e Bob usam a mesma curva e o mesmo ponto G, públicos. Cada um sorteia uma chave privada (d_A e d_B) e calcula a chave pública multiplicando G pelo escalar (Q_A = d_A·G e Q_B = d_B·G). Trocam as chaves públicas pelo canal aberto e cada um multiplica a chave pública recebida pela sua chave privada: d_A·Q_B = d_A·d_B·G = d_B·Q_A. O ponto S é o mesmo nos dois lados e a sua coordenada x é o segredo compartilhado, que na prática passa por uma função de derivação antes de virar chave simétrica. Eva conhece a curva, G, Q_A e Q_B, mas obter d_A ou d_B exige resolver o logaritmo discreto elíptico.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Curva e ponto G públicos
    A->>A: Sorteia a chave privada d_A
    B->>B: Sorteia a chave privada d_B
    A->>A: Q_A = d_A · G
    B->>B: Q_B = d_B · G
    A->>B: Q_A
    B->>A: Q_B
    Note over E: Eva copia Q_A e Q_B, mas não<br/>conhece d_A nem d_B
    A->>A: S = d_A · Q_B
    B->>B: S = d_B · Q_A
    Note over A,B: Os dois obtêm o mesmo ponto<br/>S = d_A · d_B · G
    A->>A: Segredo = x(S), depois derivação
    B->>B: Segredo = x(S), depois derivação
    Note over E: Obter S exige resolver o<br/>logaritmo discreto elíptico
```

*Figura 2.1.1 (sequência).* Geração das chaves e acordo ECDH.

#### 2.1.2 Assinatura e verificação com ECDSA (o nonce k deve ser secreto e único)

Alice tem o par (d, Q = d·G). Para assinar, calcula o hash h da mensagem, sorteia um nonce k, calcula o ponto R = k·G e toma r = x(R) mod n; depois s = k⁻¹·(h + r·d) mod n. A assinatura é o par (r, s). Bob recebe a mensagem e a assinatura, calcula w = s⁻¹, u1 = h·w e u2 = r·w, e então o ponto P = u1·G + u2·Q. A assinatura é válida se x(P) mod n for igual a r, pois P = k·G. Se Eva altera a mensagem, o hash muda e a verificação falha; sem d, ela não refaz (r, s).

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (signatária)
    participant B as Bob (verificador)
    participant E as Eva
    A->>B: Chave pública Q
    A->>A: h = Hash(m)
    A->>A: Sorteia o nonce k
    A->>A: R = k · G e r = x(R) mod n
    A->>A: s = k⁻¹ · (h + r · d) mod n
    A->>E: m e a assinatura (r, s)
    alt Eva não altera
        E->>B: m e (r, s)
    else Eva altera a mensagem
        E->>B: m' e (r, s)
    end
    B->>B: h = Hash(mensagem recebida)
    B->>B: w = s⁻¹, u1 = h · w, u2 = r · w mod n
    B->>B: P = u1 · G + u2 · Q
    alt x(P) mod n é igual a r
        B->>B: Assinatura válida
    else x(P) mod n é diferente de r
        B->>B: Assinatura inválida
    end
```

*Figura 2.1.2 (sequência).* Assinatura e verificação com ECDSA.

#### 2.1.3 O ataque ao nonce reutilizado no ECDSA (como a chave privada vaza)

Se Alice usa o mesmo nonce k em duas assinaturas, o valor r é o mesmo nas duas, e Eva, que vê as duas assinaturas e os hashes das mensagens, resolve duas equações lineares. Subtraindo s1 = k⁻¹·(h1 + r·d) e s2 = k⁻¹·(h2 + r·d), obtém k = (h1 - h2)·(s1 - s2)⁻¹ mod n e, com k, a chave privada: d = (s1·k - h1)·r⁻¹ mod n. É o erro de implementação que expôs a chave de assinatura do console PlayStation 3. O Ed25519 evita o problema derivando o nonce da chave e da mensagem.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (signatária)
    participant B as Bob
    participant E as Eva
    A->>A: Assina m1 com o nonce k, obtendo (r, s1)
    A->>B: m1 e (r, s1)
    Note over E: Eva copia m1 e (r, s1)
    A->>A: Assina m2 com o MESMO nonce k, obtendo (r, s2)
    A->>B: m2 e (r, s2)
    Note over E: Eva copia m2 e (r, s2)
    E->>E: Percebe que o valor r é igual nas duas assinaturas
    E->>E: k = (h1 - h2) · (s1 - s2)⁻¹ mod n
    E->>E: d = (s1 · k - h1) · r⁻¹ mod n
    Note over E: Eva obtém a chave privada de<br/>Alice e forja assinaturas
```

*Figura 2.1.3 (sequência).* O ataque ao nonce reutilizado no ECDSA.

#### 2.1.4 Assinatura e verificação com Ed25519 (nonce determinístico)

No Ed25519, Alice deriva da semente secreta um escalar a e um prefixo; a chave pública é A = a·B, em que B é o ponto base da curva. Para assinar, calcula o nonce r como o hash do prefixo seguido da mensagem, sem sorteio algum, e então R = r·B e S = r + H(R, A, m)·a (mod L). Bob verifica a equação S·B = R + H(R, A, m)·A. Como o nonce depende da chave e da mensagem, mensagens diferentes nunca reutilizam o mesmo nonce e uma falha do gerador de números aleatórios não compromete a chave.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (signatária)
    participant B as Bob (verificador)
    participant E as Eva
    A->>A: Deriva a e o prefixo da semente secreta
    A->>A: A = a · B (chave pública)
    A->>B: Chave pública A
    A->>A: r = Hash(prefixo e m), sem sorteio
    A->>A: R = r · B
    A->>A: S = r + Hash(R, A, m) · a mod L
    A->>E: m e a assinatura (R, S)
    E->>B: m' e (R, S) se Eva alterar a mensagem
    B->>B: h = Hash(R, A, m recebida)
    alt S · B é igual a R + h · A
        B->>B: Assinatura válida
    else a equação não fecha
        B->>B: Assinatura inválida
    end
```

*Figura 2.1.4 (sequência).* Assinatura e verificação com Ed25519.

### 2.2 O problema que as curvas elípticas resolvem

Os sistemas de chave pública precisam de um problema difícil. O RSA e o Diffie-Hellman de corpo finito usam a fatoração e o logaritmo discreto em números inteiros, que têm algoritmos subexponenciais e exigem chaves grandes. Em uma **curva elíptica** sobre um corpo finito, somar pontos e multiplicar um ponto por um escalar (dobrar e somar) são operações fáceis, mas descobrir k a partir de Q = k·G, o **logaritmo discreto elíptico**, não tem algoritmo subexponencial conhecido para as curvas padronizadas. Por isso chaves de 256 bits oferecem a força de segurança de 128 bits, e as chaves e assinaturas ficam pequenas.

Este laboratório usa a mesma matemática para três funções:

- **ECDH** (*Elliptic Curve Diffie-Hellman*): Alice e Bob acordam um segredo trocando pontos públicos.
- **ECDSA** (*Elliptic Curve Digital Signature Algorithm*): Alice assina com a chave privada e qualquer pessoa verifica com a pública. Exige um **nonce k** novo e secreto a cada assinatura.
- **Ed25519**: uma assinatura sobre uma curva de Edwards, na qual o nonce é derivado da chave e da mensagem, sem sorteio.

Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** A [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) define o ECDSA (seção 6) e o EdDSA. A [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) define as curvas recomendadas, como a P-256. O acordo de chaves ECDH está na [SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final). A [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) especifica o Ed25519, a [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) descreve o ECDSA determinístico e a [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) especifica o X25519.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Curva didática | P-256 (ECDSA real) | Ed25519 (real) |
| --- | --- | --- | --- |
| Equação | y² = x³ + 2x + 2 (mod 17) | y² = x³ - 3x + b, sobre o primo p = 2^256 - 2^224 + 2^192 + 2^96 - 1 | curva de Edwards com p = 2^255 - 19 |
| Ponto base G | (5, 1) | definido na [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) | definido na [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) |
| Ordem n de G | 19 (primo) | primo de 256 bits, com cofator h = 1 | L = 2^252 mais uma constante de 125 bits (valor na [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032), tabela 1) |
| Chave privada | 1 ≤ d ≤ n - 1 | 256 bits | 32 bytes aleatórios |
| Chave pública | ponto Q = d·G | 65 bytes (prefixo 0x04 mais X e Y) | 32 bytes |
| Assinatura | par (r, s) de inteiros | 64 bytes (r e s, 32 bytes cada) | 64 bytes (R e S, 32 bytes cada) |
| Função de hash | SHA-256, truncado aos bits de n | SHA-256 | SHA-512 |
| Força de segurança | nenhuma (19 pontos) | 128 bits | 128 bits (nominal) |

A curva didática tem exatamente 19 pontos (contando o ponto no infinito), e todos são gerados por G = (5, 1), de modo que qualquer chave privada cai por tentativa. A força de 128 bits da P-256, da Curve25519 e da Edwards25519 vem da tabela da [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final); a [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (seção 8.5) dá ao Ed25519 a força nominal de 128 bits. Na P-256, o cofator é h = 1 ([SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final), seção 3.2.1.3), isto é, todos os pontos da curva estão no subgrupo de G.

### 2.4 O algoritmo: ECDH, ECDSA e Ed25519

| Operação | Cálculo | Observação |
| --- | --- | --- |
| Chave pública | Q = d·G | multiplicação escalar por dobrar e somar |
| ECDH | Alice envia A = a·G; Bob envia B = b·G; o ponto compartilhado é a·B = b·A = (ab)·G, e o segredo é a coordenada x desse ponto | o laboratório rejeita um ponto recebido que não esteja na curva |
| ECDSA, assinar | r = x(k·G) mod n; s = k⁻¹ (e + r·d) mod n | e é o hash da mensagem, reduzido aos bits de n; se r = 0 ou s = 0, refaz com outro k |
| ECDSA, verificar | w = s⁻¹; u = e·w; v = r·w; R1 = u·G + v·Q; aceita se x(R1) mod n = r | rejeita se r ou s estiverem fora de [1, n - 1] |
| Ed25519, assinar | r = SHA-512(prefixo || M); R = r·B; k = SHA-512(R || A || M); S = (r + k·s) mod L | o nonce r é derivado da chave e da mensagem |
| Ed25519, verificar | confere [S]B = R + [k]A | |

As expressões do ECDSA são as da [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) (seções 6.4.1 e 6.4.2), e as do Ed25519, as da [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (seções 5.1.6 e 5.1.7). Na [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), o "e" é obtido do hash tomando os bits mais à esquerda, em número igual ao tamanho de n. A [SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) (seção 5.7.1.2) define o segredo do ECDH com cofator como a coordenada x do ponto h·d·Q, e manda descartar e sinalizar erro se o ponto resultante for o infinito.

**Exemplo na curva didática.** No ECDH com a = 11 e b = 7, com G = (5, 1), os pontos públicos são A = 11G = (13, 10) e B = 7G = (0, 6). O ponto compartilhado é 77G, e como 77 = 4 · 19 + 1, ele coincide com o próprio G = (5, 1): o segredo é x = 5. Esse acaso acontece porque a ordem do grupo é minúscula. Um atacante que testa os 18 valores possíveis de k encontra a chave em poucos passos.

No ECDSA didático, com d = 7 e k = 9, kG = (7, 6) e portanto r = 7. Para as mensagens "PAGAR R$ 100 A BOB" e "PAGAR R$ 900 A BOB", os hashes reduzidos dão e = 16 e e = 7 (o valor 26 reduzido módulo 19), e as assinaturas são (r, s) = (7, 3) e (7, 2).

### 2.5 O formato dos dados

O ECDH e o ECDSA didáticos manipulam inteiros e pontos, sem formato de bytes. Os formatos aparecem nas **assinaturas reais**, e os desenhos abaixo são **fora de escala**: cada desenho tem 32 posições, e o tamanho verdadeiro de cada campo está na tabela.

#### 2.5.1 A chave pública do Ed25519 (ponto codificado)

A [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (seção 5.1.2) codifica o ponto (x, y) assim: a coordenada y como um número de 32 octetos em *little-endian*, em que o bit mais significativo do último octeto é sempre zero; esse bit recebe o bit menos significativo da coordenada x. A chave pública A é a codificação do ponto [s]B (seção 5.1.5).

```mermaid
packet-beta
  0-30: "y (255 bits, little-endian)"
  31-31: "x0"
```

*Esquema 1 (chave pública do Ed25519, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| y | 0 a 30 | 255 bits | a coordenada y do ponto, em *little-endian* |
| x0 | 31 | 1 bit | o bit menos significativo da coordenada x, que resolve a ambiguidade do sinal |

#### 2.5.2 A assinatura do Ed25519

A [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) (seção 5.1.6) forma a assinatura pela concatenação de R (32 octetos, a codificação do ponto [r]B) com a codificação em *little-endian* de S (32 octetos, em que os três bits mais significativos do último octeto são sempre zero).

```mermaid
packet-beta
  0-15: "R (ponto, 32 bytes)"
  16-31: "S (inteiro, 32 bytes)"
```

*Esquema 2 (assinatura do Ed25519, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| R | 0 a 15 | 32 bytes | o ponto [r]B codificado como no esquema 1 |
| S | 16 a 31 | 32 bytes | S = (r + k·s) mod L, com os três bits mais altos do último octeto iguais a zero |

#### 2.5.3 A chave pública do ECDSA P-256 e a assinatura, como a Web Crypto as entrega

O laboratório mostra a chave pública de 65 bytes e a assinatura de 64 bytes. A chave tem o prefixo 0x04 seguido das coordenadas X e Y, de 32 bytes cada, e a assinatura é a concatenação de r e s, de 32 bytes cada. Esse formato bruto foi conferido por execução, e **não pelo texto do SEC 1 nem da especificação da Web Crypto**, que não foram consultados.

```mermaid
packet-beta
  0-1: "04"
  2-16: "X (32 bytes)"
  17-31: "Y (32 bytes)"
```

*Esquema 3 (chave pública P-256 de 65 bytes, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Prefixo | 0 e 1 | 1 byte | o valor 0x04 marca o ponto não comprimido |
| X | 2 a 16 | 32 bytes | coordenada x do ponto Q |
| Y | 17 a 31 | 32 bytes | coordenada y do ponto Q |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Reusar o nonce k no ECDSA | duas assinaturas com o mesmo k têm o mesmo r, e a chave privada d é calculada: k = (e1 - e2)/(s1 - s2) e d = (s1·k - e1)/r | s = k⁻¹ (e + r·d) é linear em d e k | k novo e secreto a cada assinatura, ou o ECDSA determinístico | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), seção 6.3 |
| Nonce com viés, mesmo pequeno | a chave pode ser recuperada | a [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) afirma que até pequenos vieses viram ataques | gerador aleatório criptograficamente seguro, ou k determinístico ([RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)) | [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979), seção 1 |
| Não proteger k e k⁻¹ | quem os obtém recupera d | k e k⁻¹ valem tanto quanto a chave privada | tratá-los como a chave privada e destruí-los após o uso | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), seção 6.4.1 |
| Aceitar r ou s fora de [1, n - 1] | assinatura inválida aceita ou rejeitada de modo incorreto | falta a verificação do primeiro passo | rejeitar essas assinaturas (o laboratório rejeita) | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), seção 6.4.2 |
| Aceitar chave pública fora da curva ou no infinito | o cálculo do ECDH opera sobre um ponto que não é uma chave pública válida | o ponto recebido não pertence ao grupo esperado da curva | validar o ponto (não é o infinito, coordenadas em [0, p - 1], está na curva e n·Q = infinito); o laboratório rejeita um ponto fora da curva | [SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final), seção 5.6.2.3.3 |
| ECDH sem autenticação | Eva faz um ECDH com cada lado (homem do meio) | o acordo não diz quem é o outro lado | autenticar a troca com uma assinatura (ECDSA ou Ed25519), como no TLS 1.3 | propriedade do protocolo |
| X25519 com ponto de ordem pequena | o segredo sai todo zero | o ponto recebido tem ordem que divide o cofator | verificar se o segredo é todo zero e abortar | [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748), seção 6.1 |
| Curva pequena | o logaritmo discreto cai por busca exaustiva | o grupo tem poucos elementos | usar curvas padronizadas, como a P-256 | [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) |

### 2.7 O que cada parte do laboratório mostra

- **Curva didática:** os 19 pontos de y² = x³ + 2x + 2 (mod 17), a soma e o dobro de pontos com a inclinação, o inverso modular e as coordenadas, e a multiplicação escalar por dobrar e somar.
- **ECDH na curva didática:** os pontos públicos de Alice e Bob, o ponto compartilhado, e a busca exaustiva de Eva pelo escalar.
- **ECDSA na curva didática:** a assinatura (r, s), a verificação com u e v, a alteração da mensagem por Eva e o ataque ao nonce reutilizado, com a recuperação de k e de d.
- **Assinaturas reais:** ECDSA P-256 e Ed25519 pela Web Crypto, com a chave pública, a assinatura, a segunda assinatura da mesma mensagem (diferente no ECDSA e idêntica no Ed25519), e a verificação depois de Eva alterar a mensagem.

Cenários recomendados, nesta ordem:

1. **ECDH didático:** a = 11 e b = 7. Confira A = (13, 10), B = (0, 6) e o segredo x = 5, e use a força bruta de Eva.
2. **ECDSA, uso correto, com Eva alterando a mensagem:** d = 7 e k = 9. A assinatura da mensagem original verifica, e a da mensagem alterada, não.
3. **ECDSA, nonce reutilizado:** d = 7 e k = 9 nas duas assinaturas. O laboratório recupera k = 9 e d = 7.
4. **ECDSA P-256 com Eva alterando a mensagem:** a verificação falha. Assine duas vezes a mesma mensagem e compare as duas assinaturas.
5. **Ed25519:** assine duas vezes a mesma mensagem e observe que as assinaturas são idênticas.

### 2.8 Limites do modelo

- A curva didática tem 19 pontos: qualquer chave privada cai por tentativa, e nada nela oferece segurança.
- As assinaturas reais usam a Web Crypto, e o Ed25519 pode não estar disponível em navegadores antigos. O ECDSA real usa um nonce aleatório (a segunda assinatura difere), e não a variante determinística da [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979).
- O laboratório não implementa o X25519 nem o ECDH sobre a P-256: o ECDH é feito só na curva didática, com o segredo como a coordenada x do ponto, sem o cofator (a curva didática tem h = 1).
- Os formatos de bytes da chave P-256 (65 bytes) e das assinaturas (64 bytes) foram conferidos por execução, e não pelo SEC 1 nem pela especificação da Web Crypto.
- Não foram consultados o apêndice A.3 da [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) (geração do k), o texto completo da [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979) e os demais trechos do [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final).
- A implementação é didática, sem proteção contra canal lateral, e não deve proteger dados reais.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Participante | Chave privada (segredo); Chave pública A = a·G (valor público); Ponto compartilhado (segredo); Nonce k (segredo); Assinatura (assinatura ou etiqueta) |
| Bob | Participante | Chave privada b (segredo); Chave pública de Alice (valor público); Ponto compartilhado (segredo); Resultado da verificação (parâmetro público) |
| Eva | Atacante (observa o canal) | Observado no canal (assinatura ou etiqueta); Chave privada deduzida (segredo); Ponto deduzido por Eva (segredo); Nonce k deduzido (segredo); Mensagem alterada (texto claro) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-ecdh-e-logaritmo-discreto-por-força-bruta): ECDH e logaritmo discreto por força bruta
- [Figura 5.2.1](#521-uso-correto-com-eva-alterando-a-mensagem): Uso correto, com Eva alterando a mensagem
- [Figura 5.2.2](#522-nonce-reutilizado): Nonce reutilizado
- [Figura 5.3.1](#531-ecdsa-p-256-com-eva-alterando-a-mensagem): ECDSA P-256 com Eva alterando a mensagem

## 5. Cenários

### 5.1 ECDH na curva didática

#### 5.1.1 ECDH e logaritmo discreto por força bruta

**Entradas usadas:** a = 11, b = 7.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia A a Bob
  n_alice->>n_bob: A
  Note over n_alice,n_eva: Bob envia B a Alice
  n_bob->>n_alice: B
```

*Figura 5.1.1 (sequência).* ECDH e logaritmo discreto por força bruta: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a curva e o ponto G | Nenhum cálculo: os parâmetros são públicos. |
| 2 | Alice calcula a chave pública A = a · G | Multiplicação escalar a · G. |
| 3 | Bob calcula a chave pública B = b · G | Multiplicação escalar b · G. |
| 4 | Alice envia A a Bob | Envio da chave pública A. |
| 5 | Bob envia B a Alice | Envio da chave pública B. |
| 6 | Alice calcula a · B | Multiplicação escalar a · B. |
| 7 | Bob calcula b · A | Multiplicação escalar b · A. |
| 8 | Eva procura a chave privada de Alice (força bruta) | Cálculo de G, 2G, 3G, ... até obter A. |
| 9 | Eva calcula k · B | Multiplicação escalar k · B. |
| 10 | A curva didática foi quebrada | Avaliação do resultado. |

**Veredito do cenário:** Eva viu A = (13, 10) e B = (0, 6) e testou os múltiplos de G até achar A: bastaram 11 somas (a ordem do grupo é só 19). Com a = 11, calculou a · B = (5, 1), o mesmo ponto de Alice e Bob. Numa curva real como a P-256, a ordem é cerca de 2²⁵⁶: a mesma busca exigiria cerca de 2¹²⁸ operações pelo melhor ataque conhecido (rho de Pollard), inviável. O que protege o ECDH é o tamanho do grupo, e não o formato da conta.

### 5.2 ECDSA na curva didática

#### 5.2.1 Uso correto, com Eva alterando a mensagem

**Entradas usadas:** d = 7, k = 9.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice tem o par de chaves e publica Q
  n_alice->>n_bob: Q
  Note over n_alice,n_eva: Eva altera a mensagem em trânsito
  n_alice->>n_eva: m, (r, s)
  n_eva->>n_bob: [adulterada] m', (r, s)
```

*Figura 5.2.1 (sequência).* Uso correto, com Eva alterando a mensagem: 3 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice tem o par de chaves e publica Q | Envio da chave pública Q. |
| 2 | Alice calcula o hash da mensagem 1 | SHA-256 e redução ao tamanho de n. |
| 3 | Alice assina com o nonce k | Cálculo de r e s. |
| 4 | Eva altera a mensagem em trânsito | Alteração da mensagem. |
| 5 | Bob verifica a assinatura | Verificação ECDSA. |
| 6 | A alteração foi detectada | Avaliação do resultado. |

**Veredito do cenário:** Eva alterou a mensagem em trânsito e manteve a assinatura de Alice. Bob recalculou o hash da mensagem recebida e a verificação falhou: a assinatura protege a integridade e a autoria. (Numa curva real o hash tem 256 bits e a colisão é inviável.) Eva não conseguiu forjar uma assinatura sem a chave privada. Nesta curva minúscula ela poderia achar d por força bruta, como na aba de ECDH; aqui Eva só usa ataques que valem em qualquer tamanho de curva.

#### 5.2.2 Nonce reutilizado

**Entradas usadas:** d = 7, k = 9 nas duas assinaturas.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice tem o par de chaves e publica Q
  n_alice->>n_bob: Q
  Note over n_alice,n_eva: Alice envia a mensagem 1 e a assinatura
  n_alice->>n_bob: m₁, (r, s₁)
  Note over n_alice,n_eva: Alice envia a mensagem 2 e a assinatura
  n_alice->>n_bob: m₂, (r, s₂)
  Note over n_alice,n_eva: Eva envia a mensagem falsa a Bob
  n_eva->>n_bob: [adulterada] m′, (r, s)
```

*Figura 5.2.2 (sequência).* Nonce reutilizado: 4 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice tem o par de chaves e publica Q | Envio da chave pública Q. |
| 2 | Alice calcula o hash da mensagem 1 | SHA-256 e redução ao tamanho de n. |
| 3 | Alice assina com o nonce k | Cálculo de r e s. |
| 4 | Alice envia a mensagem 1 e a assinatura | Envio de (m₁, r, s₁). |
| 5 | Alice assina a mensagem 2 com o MESMO k (erro) | Cálculo de r e s₂ com o mesmo k. |
| 6 | Alice envia a mensagem 2 e a assinatura | Envio de (m₂, r, s₂). |
| 7 | Eva calcula o nonce k | Cálculo de k = (z₁ − z₂)/(s₁ − s₂) mod n. |
| 8 | Eva calcula a chave privada d | Cálculo de d = (s₁ · k − z₁)/r mod n. |
| 9 | Eva assina uma mensagem falsa | Assinatura ECDSA com a chave roubada. |
| 10 | Eva envia a mensagem falsa a Bob | Envio da mensagem falsa e da assinatura forjada. |
| 11 | Bob verifica a assinatura forjada | Verificação ECDSA. |
| 12 | A reutilização de k revelou a chave privada | Avaliação do resultado. |

**Veredito do cenário:** As duas assinaturas têm o mesmo r = 7, o que mostra a Eva que o mesmo k foi usado. De s₁ − s₂ = k⁻¹(z₁ − z₂) ela obtém k = 9 e, de d = (s₁·k − z₁)/r, a chave privada d = 7, a mesma de Alice (7). Com ela, forjou uma assinatura de "TRANSFERIR TUDO PARA EVA" que Bob aceitou: aceita. Isso vale para qualquer curva, inclusive a P-256: foi assim que se extraiu a chave de assinatura do PlayStation 3 (2010). Por isso o ECDSA moderno deriva k de forma determinística ([RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)) e o Ed25519 não usa nonce aleatório.

### 5.3 Assinaturas reais

#### 5.3.1 ECDSA P-256 com Eva alterando a mensagem

**Entradas usadas:** mensagem "Transferir R$ 100".

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia a chave pública a Bob
  n_alice->>n_bob: Chave pública
  Note over n_alice,n_eva: Eva altera um bit da mensagem
  n_alice->>n_eva: m, assinatura
  n_eva->>n_bob: [adulterada] m', assinatura
```

*Figura 5.3.1 (sequência).* ECDSA P-256 com Eva alterando a mensagem: 3 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice gera o par de chaves | Geração do par ECDSA-P256. |
| 2 | Alice envia a chave pública a Bob | Envio da chave pública. |
| 3 | Alice assina a mensagem | Assinatura ECDSA-P256. |
| 4 | Eva altera um bit da mensagem | Inversão de um bit da mensagem. |
| 5 | Bob verifica a assinatura | Verificação ECDSA-P256. |
| 6 | A alteração foi detectada | Avaliação do resultado. |

**Veredito do cenário:** Eva trocou um bit da mensagem e manteve a assinatura. Bob verificou com a chave pública de Alice e rejeitou: qualquer alteração invalida a assinatura. Eva não pode gerar outra sem a chave privada, e o problema do logaritmo discreto em P-256 (cerca de 2²⁵⁶ elementos) impede que ela a derive da chave pública.

## 6. Perguntas de fixação

1. Na curva y² = x³ + 2x + 2 (mod 17), calcule 2G com G = (5, 1).

   **Resposta.** Dobro: λ = (3x² + a)/(2y) = (3·25 + 2)/2 = 77/2. Módulo 17, 77 ≡ 9 e 2⁻¹ = 9, então λ = 81 ≡ 13. x₃ = λ² − 2x = 169 − 10 = 159 ≡ 6. y₃ = λ(x − x₃) − y = 13·(5 − 6) − 1 = −14 ≡ 3. Logo 2G = (6, 3).

2. Por que o ECDH com chaves de 256 bits é seguro, se a conta k · G é tão simples?

   **Resposta.** Calcular k · G é rápido (cerca de 256 dobras e somas), mas descobrir k a partir de k · G é o logaritmo discreto em curva elíptica, para o qual o melhor ataque conhecido (rho de Pollard) leva cerca de 2¹²⁸ operações em uma curva de 256 bits. Na curva didática de ordem 19 bastam 19 tentativas. A segurança vem do tamanho do grupo, e não da conta em si.

3. Por que o ECDSA com a mesma chave de 256 bits oferece segurança equivalente a um RSA de 3072 bits?

   **Resposta.** Para o RSA existem algoritmos subexponenciais de fatoração (crivo de corpo de números), então o módulo precisa ser grande. Para curvas bem escolhidas só se conhecem ataques exponenciais (cerca de a raiz quadrada da ordem do grupo), de modo que 256 bits de curva dão cerca de 128 bits de segurança, o que o RSA só atinge com cerca de 3072 bits. Daí chaves e assinaturas menores e operações mais rápidas.

4. O que acontece se Alice reutilizar o nonce k em duas assinaturas ECDSA?

   **Resposta.** As duas assinaturas têm o mesmo r. Subtraindo as equações s = k⁻¹(z + r·d), obtém-se s₁ − s₂ = k⁻¹(z₁ − z₂), logo k = (z₁ − z₂)/(s₁ − s₂). Com k conhecido, d = (s₁·k − z₁)/r. Eva obtém a chave privada e assina o que quiser. Isso vale para qualquer curva. Casos reais: a chave de assinatura do PlayStation 3 (2010) e carteiras de bitcoin com geradores aleatórios defeituosos.

5. Como o Ed25519 evita o problema do nonce?

   **Resposta.** O nonce r é derivado por hash da parte secreta da chave e da mensagem, sem sorteio: duas assinaturas da mesma mensagem são idênticas, e mensagens diferentes dão nonces diferentes e imprevisíveis para quem não conhece a chave. O ECDSA moderno pode fazer o mesmo ([RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)), mas o Ed25519 já nasceu assim.

6. Por que a troca de chaves elíptica sozinha não protege contra o homem do meio?

   **Resposta.** O ECDH garante apenas que, se Alice e a outra ponta calculam o mesmo ponto, só elas o conhecem. Não diz quem é a outra ponta: Eva pode fazer um ECDH com cada lado. Por isso o TLS 1.3 combina o ECDHE com certificados e com uma assinatura (ECDSA ou Ed25519) sobre a transcrição do handshake.

## 7. Limitações e cuidados

- A curva didática tem 19 pontos: qualquer chave cai por tentativa e nada ali oferece segurança.
- As assinaturas reais (ECDSA P-256 e Ed25519) dependem do suporte do navegador à Web Crypto; o Ed25519 pode não estar disponível em versões antigas.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **ECDH** | Elliptic Curve Diffie-Hellman, Diffie-Hellman em curvas elípticas | acordo de chaves que obtém o mesmo segredo compartilhado com chaves bem menores que as do DH clássico |
| **ECDHE** | Elliptic Curve Diffie-Hellman Ephemeral, Diffie-Hellman efêmero em curvas elípticas | ECDH com chaves novas a cada sessão, o que dá sigilo perfeito para a frente |
| **ECDSA** | Elliptic Curve Digital Signature Algorithm, algoritmo de assinatura digital em curvas elípticas | assinatura digital sobre curvas elípticas ([FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)) |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **RSA** | Rivest, Shamir e Adleman | sistema de chave pública cuja segurança vem da dificuldade de fatorar o produto de dois primos grandes; cifra e assina |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **SHA-512** | Secure Hash Algorithm, saída de 512 bits | hash da família SHA-2 com palavras de 64 bits |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |

