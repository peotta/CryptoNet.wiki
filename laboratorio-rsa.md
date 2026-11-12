# RSA

Geração de chaves, cifragem, decifragem e assinatura digital, em versão didática (BigInt) e real (RSA-OAEP e RSA-PSS).

- **Categoria:** Criptografia Assimétrica e Acordo de Chaves
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/rsa>
- **Motor:** didático (BigInt, sem padding) e real (Web Crypto)
- **Código-fonte:** `src/labs/rsa/` (interface e fluxos) e `src/crypto/rsaDidactic.ts e src/crypto/rsaWebCrypto.ts` (operações)
- **Padrões e referências:** [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) (PKCS #1 v2.2: RSAES-OAEP e RSASSA-PSS); [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) (assinaturas RSA, incluindo o RSASSA-PSS); [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) (SHA-2, usado no OAEP e no PSS); NIST [SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) (estabelecimento de chaves com RSA); NIST [SP 800-57 Parte 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) (tamanhos de chave).

## 1. Objetivos de aprendizagem

- Calcular um par de chaves RSA a partir de dois primos (n, φ(n), e, d) e interpretar cada parâmetro.
- Cifrar e decifrar com exponenciação modular e explicar por que m^(e·d) ≡ m (mod n).
- Diferenciar RSA de livro-texto (sem padding) de RSA-OAEP e RSA-PSS, e justificar por que só os últimos são aceitáveis na prática.
- Distinguir cifragem (confidencialidade, chave pública cifra) de assinatura digital (autenticidade e integridade, chave privada assina).
- Observar o efeito da adulteração de uma cifra ou de uma mensagem assinada.

## 2. Fundamentação

No RSA, n = p·q, e é coprimo de φ(n) e d é o inverso de e módulo φ(n). Cifrar é c = mᵉ mod n e decifrar é m = cᵈ mod n; assinar usa a chave privada e verificar usa a pública. O modo didático usa primos pequenos e nenhum padding (inseguro); o modo real usa RSA-OAEP (cifragem) e RSA-PSS (assinatura) pela Web Crypto, com chaves de 2048 a 4096 bits.

**Artigo original.**

- Rivest, R. L.; Shamir, A.; Adleman, L. *A method for obtaining digital signatures and public-key cryptosystems*. Communications of the ACM, v. 21, n. 2, p. 120-126, fev. 1978. [Acessar o artigo (PDF, cópia de Ronald Rivest no MIT)](https://people.csail.mit.edu/rivest/Rsapaper.pdf); [DOI 10.1145/359340.359342](https://doi.org/10.1145/359340.359342).

### 2.1 Diagramas da geração de chaves, da cifragem e da assinatura digital

Os diagramas abaixo mostram o RSA em operação, antes dos cenários executados da seção 5. Alice e Bob são os participantes legítimos e Eva observa o canal. O **par de chaves** pertence a quem **recebe** a mensagem cifrada (Bob) ou a quem **assina** (Alice): a chave pública (n, e) é divulgada a todos, inclusive a Eva, e a chave privada d fica apenas com o dono. Cifrar usa a chave pública do destinatário, e assinar usa a chave privada do signatário.

#### 2.1.1 Geração do par de chaves e divulgação da chave pública (feita pelo dono do par, aqui Bob)

Bob escolhe dois primos grandes e distintos, p e q, e calcula o módulo n = p·q e o totiente φ(n) = (p-1)(q-1). Escolhe o expoente público e, coprimo de φ(n), e calcula o expoente privado d como o inverso de e módulo φ(n), ou seja, e·d ≡ 1 (mod φ(n)). Divulga (n, e) e guarda d, e também p, q e φ(n), em segredo. Eva e Alice recebem a mesma chave pública; recuperar d a partir de (n, e) exige fatorar n, o que é inviável para módulos de 2048 bits ou mais.

```mermaid
sequenceDiagram
    autonumber
    participant B as Bob (dono do par)
    participant A as Alice
    participant E as Eva
    B->>B: Escolhe dois primos grandes e distintos, p e q
    B->>B: n = p · q
    B->>B: φ(n) = (p - 1) · (q - 1)
    B->>B: Escolhe e coprimo de φ(n)
    B->>B: d = inverso de e módulo φ(n), isto é, e · d ≡ 1 mod φ(n)
    Note over B: Guarda d (e p, q, φ) em<br/>segredo: chave privada
    B->>A: Chave pública (n, e)
    B->>E: Chave pública (n, e), pois o canal é aberto
    Note over E: Eva conhece n e e, mas para<br/>obter d precisaria fatorar<br/>n
```

*Figura 2.1.1 (sequência).* Geração do par de chaves e divulgação da chave pública.

#### 2.1.2 Cifragem com a chave pública e decifragem com a chave privada (confidencialidade)

Alice quer enviar uma mensagem confidencial a Bob. Ela usa a chave pública de Bob para cifrar (c = m^e mod n) e envia c pelo canal aberto. Eva vê c, n e e, mas não consegue inverter a exponenciação sem d. Bob usa a sua chave privada para decifrar (m = c^d mod n), recuperando a mensagem original, pois m^(e·d) ≡ m (mod n). Qualquer um pode cifrar para Bob, mas só Bob decifra. Neste diagrama a mensagem é um número m < n, como no modo didático sem padding do laboratório (inseguro); o RSA real usa o preenchimento do diagrama seguinte.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (remetente)
    participant B as Bob (destinatário)
    participant E as Eva
    B->>A: Chave pública (n, e)
    Note over A: Mensagem m, com 0 ≤ m < n
    A->>A: c = m^e mod n (usa a chave pública de Bob)
    A->>B: c
    Note over E: Eva vê c, n e e, mas não<br/>consegue calcular m sem d
    B->>B: m = c^d mod n (usa a chave privada de Bob)
    Note over B: Bob recupera m, pois m^(e·d)<br/>≡ m mod n
```

*Figura 2.1.2 (sequência).* Cifragem com a chave pública e decifragem com a chave privada.

#### 2.1.3 Cifragem real com RSA-OAEP (com preenchimento aleatório)

O RSA de livro-texto é determinístico e maleável: a mesma mensagem produz sempre a mesma cifra, e Eva pode manipular a cifra de modo previsível. O RSA-OAEP corrige isso. Antes de exponenciar, Alice monta um bloco com a mensagem, um rótulo opcional e um valor aleatório, misturados por uma função de hash (máscara). Como o valor aleatório muda a cada cifragem, a mesma mensagem gera cifras diferentes. Ao decifrar, Bob desfaz a máscara e confere a estrutura do bloco; se a cifra foi alterada, a conferência falha e a mensagem é rejeitada.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (remetente)
    participant B as Bob (destinatário)
    participant E as Eva
    B->>A: Chave pública (n, e)
    A->>A: Sorteia um valor aleatório (semente)
    A->>A: Monta o bloco OAEP com a mensagem, o rótulo e a semente, mascarados por hash
    A->>A: c = (bloco)^e mod n
    A->>B: c
    Note over E: Eva vê c, mas cifrar a mesma<br/>mensagem de novo daria outra<br/>cifra
    B->>B: bloco = c^d mod n
    B->>B: Desfaz a máscara e confere a estrutura do bloco
    alt estrutura válida
        B->>B: Extrai a mensagem
    else cifra alterada ou chave errada
        B->>B: Rejeita sem revelar o motivo
    end
```

*Figura 2.1.3 (sequência).* Cifragem real com RSA-OAEP.

#### 2.1.4 Assinatura digital com a chave privada e verificação com a chave pública (autenticidade e integridade)

Aqui o par de chaves pertence a Alice, a signatária. Ela calcula o resumo (hash) da mensagem e o transforma com a sua chave privada, obtendo a assinatura s = h^d mod n, e envia a mensagem e a assinatura. Bob calcula o hash da mensagem recebida e aplica a chave pública de Alice à assinatura (h' = s^e mod n). Se os dois valores coincidem, a mensagem veio de quem possui a chave privada de Alice e não foi alterada. Se Eva muda a mensagem, o hash muda e a verificação falha; Eva não consegue refazer a assinatura sem a chave privada. No modo didático do laboratório assina-se o número m diretamente, e no RSA-PSS real o resumo passa por um preenchimento probabilístico antes da exponenciação.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (signatária)
    participant B as Bob (verificador)
    participant E as Eva
    A->>B: Chave pública (n, e)
    A->>A: h = Hash(m)
    A->>A: s = h^d mod n (usa a chave privada de Alice)
    A->>E: (m, s) passa pelo canal
    alt Eva não altera
        E->>B: (m, s)
    else Eva altera a mensagem
        E->>B: (m', s) com m' diferente de m
    end
    B->>B: h1 = Hash(mensagem recebida)
    B->>B: h2 = s^e mod n (usa a chave pública de Alice)
    alt h1 igual a h2
        B->>B: Assinatura válida: autêntica e íntegra
    else h1 diferente de h2
        B->>B: Assinatura inválida: mensagem alterada ou assinatura forjada
    end
```

*Figura 2.1.4 (sequência).* Assinatura digital com a chave privada e verificação com a chave pública.

#### 2.1.5 Cifrar e assinar a mesma mensagem (confidencialidade, autenticidade e integridade)

Os dois usos se combinam, cada um com a chave certa. Alice assina a mensagem com a sua chave privada (prova de autoria e integridade) e cifra o conjunto com a chave pública de Bob (confidencialidade). Bob decifra com a sua chave privada e, em seguida, verifica a assinatura com a chave pública de Alice. Eva vê apenas a cifra e não consegue lê-la nem alterá-la sem que a verificação falhe. Cada par de chaves serve a um único propósito: o de Bob, para receber cifras, e o de Alice, para assinar. Em sistemas reais, a mensagem longa é cifrada com uma chave simétrica e só essa chave é protegida pelo RSA.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Cada um conhece a chave<br/>pública do outro
    A->>A: s = Assinar(chave privada de Alice, Hash(m))
    A->>A: c = Cifrar(chave pública de Bob, m e s)
    A->>B: c
    Note over E: Eva vê apenas c, que não lê<br/>nem altera sem ser detectada
    B->>B: m e s = Decifrar(chave privada de Bob, c)
    B->>B: Verificar(chave pública de Alice, s, Hash(m))
    alt assinatura válida
        B->>B: Aceita m: confidencial, autêntica e íntegra
    else assinatura inválida
        B->>B: Rejeita m
    end
```

*Figura 2.1.5 (sequência).* Cifrar e assinar a mesma mensagem.

### 2.2 O problema que o RSA resolve

Dois desconhecidos precisam se comunicar com segurança **sem combinar antes um segredo**. O RSA (*Rivest-Shamir-Adleman*) é um criptossistema de **chave pública**: cada participante tem um par de chaves relacionadas, uma pública, que pode ser distribuída a qualquer pessoa, e uma privada, que fica só com o dono. Com ele, resolvem-se dois problemas diferentes:

- **Confidencialidade:** qualquer pessoa cifra com a chave pública de Bob, e só Bob decifra com a chave privada dele.
- **Autenticidade e integridade:** só Alice assina com a chave privada dela, e qualquer pessoa verifica a assinatura com a chave pública.

A segurança repousa em um problema matemático: calcular a raiz e-ésima módulo n, sem conhecer os fatores de n, é considerado inviável (a [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 7.1, apoia a segurança do RSAES-OAEP na hipótese de que esse cálculo seja inviável). Quem fatora n = p·q obtém a chave privada. Os objetivos de aprendizagem estão na Seção 1.

**Sobre o texto das normas.** Quem especifica o RSA na prática é o PKCS #1 versão 2.2, na [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), que traz as primitivas (RSAEP, RSADP, RSASP1 e RSAVP1), a cifragem **RSAES-OAEP** e a assinatura **RSASSA-PSS**. A [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) trata das assinaturas e exige o RSASSA-PSS ou o RSASSA-PKCS1-v1_5 com as restrições dela. Os tamanhos de chave e as forças de segurança correspondentes vêm da [SP 800-57 Parte 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final).

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor no laboratório | Observação |
| --- | --- | --- |
| Primos p e q (modo didático) | de 3 a 1.000.003 | limite didático: qualquer chave cai por fatoração |
| Expoente público e (modo didático) | informado pelo usuário (valor inicial 17), coprimo de φ(n); há um botão que sugere um valor | o laboratório rejeita um e que não seja coprimo de φ(n) |
| Módulo n (modo real) | 2048, 3072 ou 4096 bits | a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) exige módulo de ao menos 2048 bits, com tamanho par |
| Expoente público e (modo real) | 65537 (0x010001) | a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) exige e ímpar com 2^16 < e < 2^256 |
| Função de hash (modo real) | SHA-256 (hLen = 32 bytes) | no OAEP e no PSS, e na função de máscara MGF1 |
| Rótulo L (RSA-OAEP) | vazio | o OAEP calcula lHash = Hash(L) |
| Sal (RSA-PSS) | 32 bytes | a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) exige 0 ≤ sLen ≤ hLen |
| Mensagem máxima no OAEP | k - 2·hLen - 2 bytes | 190 bytes com 2048 bits, 318 com 3072 e 446 com 4096 (k é o tamanho do módulo em bytes) |
| Cifra e assinatura | k bytes | 256, 384 ou 512 bytes |

Dois detalhes de nomenclatura. A [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) define a chave privada com o **λ(n)**, o mínimo múltiplo comum de p - 1 e q - 1, e exige e·d ≡ 1 (mod λ(n)). O laboratório usa o **φ(n) = (p - 1)(q - 1)**, que é múltiplo de λ(n) e também serve: com p = 61, q = 53 e e = 17, φ(n) = 3120 dá d = 2753, enquanto λ(n) = 780 daria d = 413, e os dois valores funcionam. A [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) (seção 3.1) também admite o RSA com mais de dois primos (*multi-prime*), enquanto a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) admite somente dois (p e q).

**Força de segurança.** A [SP 800-57 Parte 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) (Tabela 2) associa a chave RSA de 2048 bits a 112 bits de segurança e a de 3072 bits a 128 bits. As chaves de 7680 e 15360 bits correspondem a 192 e 256 bits. A tabela não lista o tamanho de 4096 bits. A própria tabela adverte que as estimativas serão significativamente afetadas quando a computação quântica se tornar prática.

### 2.4 O algoritmo: das chaves à cifra e à assinatura

| Etapa | Cálculo | Observação |
| --- | --- | --- |
| Geração das chaves | n = p·q; φ(n) = (p - 1)(q - 1); d = e^(-1) mod φ(n) | p e q são primos distintos; e é coprimo de φ(n) |
| Chave pública | (n, e) | pode ser distribuída |
| Chave privada | (n, d) | a [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) admite também a forma (p, q, dP, dQ, qInv), com o Teorema Chinês dos Restos |
| Cifrar (RSAEP) | c = m^e mod n | com 0 ≤ m < n |
| Decifrar (RSADP) | m = c^d mod n | com 0 ≤ c < n |
| Assinar (RSASP1) | s = m^d mod n | usa a chave privada |
| Verificar (RSAVP1) | m' = s^e mod n, e compara com a mensagem | usa a chave pública |

Com p = 61, q = 53 e e = 17: n = 3233, φ(n) = 3120 e d = 2753. Para m = 65, c = 65^17 mod 3233 = 2790, e 2790^2753 mod 3233 = 65. A assinatura da mesma mensagem é s = 65^2753 mod 3233 = 588, e 588^17 mod 3233 = 65.

Cifrar ou assinar **o número m diretamente**, como acima, é o chamado "RSA de livro-texto". O modo didático do laboratório faz exatamente isso, e por isso é inseguro. Na prática, a mensagem passa antes por uma **codificação com padding**: o OAEP para cifrar e o PSS para assinar.

### 2.5 O formato dos dados

O RSA real do laboratório não manipula números soltos: a mensagem é primeiro codificada em uma mensagem codificada **EM** (*encoded message*) do mesmo tamanho do módulo, e só então entra na primitiva RSA. Os dois desenhos abaixo, **fora de escala**, mostram a estrutura da EM em cada esquema. Em ambos, o desenho tem 32 posições, e o tamanho real de cada campo está na tabela.

#### 2.5.1 A mensagem codificada do RSAES-OAEP

Conforme a [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) (seção 7.1.1), com o rótulo vazio, o bloco de dados é DB = lHash || PS || 0x01 || M, e a codificação é EM = 0x00 || maskedSeed || maskedDB. A semente **seed** (aleatória, de hLen bytes) mascara o DB, e o DB mascarado mascara a semente de volta, por meio da MGF (*Mask Generation Function*).

```mermaid
packet-beta
  0-0: "00"
  1-8: "maskedSeed"
  9-31: "maskedDB (lHash, PS, 01 e M)"
```

*Esquema 1 (EM do RSAES-OAEP, fora de escala; tamanhos para o módulo de 2048 bits, k = 256 bytes, com SHA-256).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| 0x00 | 0 | 1 byte | octeto inicial zero; garante que o inteiro EM seja menor que n |
| maskedSeed | 1 a 8 | hLen = 32 bytes | semente aleatória, mascarada pelo resultado da MGF aplicada ao maskedDB |
| maskedDB | 9 a 31 | k - hLen - 1 = 223 bytes | o DB mascarado, que contém lHash (32 bytes), o preenchimento PS de zeros, o octeto 0x01 e a mensagem M |

Como a semente é aleatória, **a mesma mensagem cifrada duas vezes produz cifras diferentes**. Na decifragem, o laboratório verifica a estrutura (o octeto inicial, lHash e o separador 0x01), e uma cifra alterada não passa nessa verificação.

#### 2.5.2 A mensagem codificada do RSASSA-PSS

Conforme a [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) (seção 9.1.1), o codificador calcula mHash = Hash(M), forma M' = 00 00 00 00 00 00 00 00 || mHash || salt, calcula H = Hash(M') e gera EM = maskedDB || H || 0xbc, em que o DB mascarado é DB = PS || 0x01 || salt. A EM tem emBits = modBits - 1 bits.

```mermaid
packet-beta
  0-23: "maskedDB (PS, 01 e sal)"
  24-30: "H"
  31-31: "bc"
```

*Esquema 2 (EM do RSASSA-PSS, fora de escala; tamanhos para o módulo de 2048 bits, emLen = 256 bytes, SHA-256 e sal de 32 bytes).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| maskedDB | 0 a 23 | emLen - hLen - 1 = 223 bytes | o DB mascarado pela MGF1 aplicada a H; contém PS (190 bytes de zeros), o octeto 0x01 e o sal de 32 bytes |
| H | 24 a 30 | hLen = 32 bytes | o hash de M', que mistura o hash da mensagem e o sal |
| 0xbc | 31 | 1 byte | octeto final fixo |

Como o sal é aleatório, **a mesma mensagem assinada duas vezes produz assinaturas diferentes**, e ambas verificam. Na verificação, quem recebe recalcula H a partir da mensagem e do sal recuperado, e compara com o H da EM.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Cifrar ou assinar sem padding (RSA de livro-texto) | mesma mensagem, mesma cifra; permite ataque de dicionário; a cifra pode ser alterada sem erro | a operação m^e mod n é determinística e multiplicativa: c1 · c2 mod n é a cifra de m1 · m2 | RSAES-OAEP para cifrar e RSASSA-PSS para assinar | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seções 7 e 8 |
| Usar o RSAES-PKCS1-v1_5 em aplicações novas | exposição a ataques de texto cifrado escolhido, a partir das mensagens de erro ou do tempo de resposta | o decodificador pode revelar informação sobre a mensagem codificada | RSAES-OAEP, que a RFC exige que seja suportado em aplicações novas | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 7 e seção 7.2.2 |
| Distinguir os erros da decodificação (mensagem de erro ou tempo diferentes) | o atacante obtém informação sobre a decifragem da cifra | cada falha do OAEP exposta é um oráculo | tratar todas as falhas do mesmo modo, no texto e no tempo | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 7.1.2 (nota) |
| Usar RSASSA-PKCS1-v1_5 em aplicações novas | sem ataque conhecido, mas com menos robustez | é o esquema antigo | RSASSA-PSS, que a RFC exige em aplicações novas | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 8 |
| Usar o mesmo par de chaves em dois esquemas (por exemplo, para cifrar e para assinar) | uma vulnerabilidade em um esquema pode comprometer o outro | as operações compartilham o mesmo segredo | um par de chaves para um só esquema; o laboratório gera pares separados para cifrar e para assinar | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 6 |
| Módulo pequeno | a fatoração de n revela a chave privada | n é público, e quem o fatora calcula φ(n) e d | módulo de ao menos 2048 bits | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final); [SP 800-57 Parte 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) |
| Expoente público fora da faixa | a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) não o aprova | a norma limita e entre 2^16 e 2^256 | e = 65537 | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) |
| Mensagem maior que o limite do OAEP | a RFC manda parar com o erro "message too long" | a EM precisa caber em k bytes | cifrar uma chave simétrica (cifragem híbrida) e usar essa chave para os dados | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017), seção 7.1.1 |
| Sal do PSS maior que o hash | a [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) não o aprova | a norma exige 0 ≤ sLen ≤ hLen | sLen entre 0 e hLen (32 bytes no laboratório) | [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) |
| Assinar sem verificar a identidade do dono da chave | a assinatura prova só a posse da chave privada | a chave pública sozinha não identifica ninguém | certificados e infraestrutura de chaves públicas | prática geral |

### 2.7 O que cada parte do laboratório mostra

- **Modo A (RSA didático):** a geração das chaves com primos pequenos (n, φ(n), e, d, e o algoritmo de Euclides estendido), a cifragem, a decifragem e a assinatura com números inteiros. Eva pode adulterar a cifra ou a mensagem, e o resultado mostra a falta de verificação de integridade no RSA sem padding.
- **Modo B (RSA real):** a geração do par de chaves de 2048, 3072 ou 4096 bits pela Web Crypto, com a chave privada não extraível, a cifragem RSA-OAEP e a assinatura RSA-PSS. Eva pode alterar um bit da cifra ou da mensagem, e a operação é rejeitada.

Cenários recomendados, nesta ordem:

1. **Modo A, cifragem:** p = 61, q = 53, e = 17, m = 65. Acompanhe n, φ(n) e d, e confira c = 2790 e a recuperação de m = 65.
2. **Modo A, assinatura com Eva adulterando:** a verificação mostra os dois valores a comparar, e a assinatura falha para a mensagem alterada.
3. **Modo A, cifragem com adulteração:** o resultado decifrado é um número sem sentido, e **nenhum erro é emitido**: sem padding, o RSA não detecta a alteração.
4. **Modo B, RSA-OAEP:** o mesmo texto cifrado duas vezes dá cifras diferentes. Compare com o modo A.
5. **Modo B, RSA-PSS com adulteração:** um bit alterado e a verificação rejeita a assinatura.

### 2.8 Limites do modelo

- O modo didático usa primos de até sete dígitos e não tem padding: é inseguro por construção, e qualquer chave cai por fatoração.
- O modo real usa a Web Crypto do navegador, com SHA-256, rótulo vazio no OAEP e sal de 32 bytes no PSS. As chaves são geradas no navegador, não são extraíveis e não são armazenadas.
- O laboratório não implementa o RSA com mais de dois primos, a forma CRT da chave privada nem o RSAES-PKCS1-v1_5 e o RSASSA-PKCS1-v1_5.
- Não foram consultados a [SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) (listada entre os padrões do laboratório) nem os artigos de Bleichenbacher e de Manger, citados na [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) apenas como referências.
- A implementação é didática, sem proteção contra ataques de canal lateral, e não deve proteger dados reais.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave pública (valor público); Mensagem m (texto claro); Cifra c (texto cifrado); Assinatura s (assinatura ou etiqueta); Chave privada (chave privada) |
| Bob | Destinatário | Chave pública de Alice (valor público); Cifra recebida c (texto cifrado); Mensagem recuperada m' (texto claro); Chave privada (chave privada); Mensagem recebida (texto claro); Assinatura recebida (assinatura ou etiqueta); Resultado da verificação (assinatura ou etiqueta) |
| Eva | Atacante (observa e, se puder, altera o canal) | Chave pública de Alice (observada) (valor público); Cifra observada ou capturada (texto cifrado); Mensagem alterada m' (enviada a Bob) (texto claro); Mensagem observada ou capturada (texto claro); Assinatura observada ou capturada (assinatura ou etiqueta) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-cifragem): Cifragem
- [Figura 5.1.2](#512-assinatura-digital-com-eva-adulterando): Assinatura digital com Eva adulterando
- [Figura 5.2.1](#521-rsa-oaep): RSA-OAEP
- [Figura 5.2.2](#522-rsa-pss-com-eva-adulterando): RSA-PSS com Eva adulterando

## 5. Cenários

### 5.1 RSA didático

#### 5.1.1 Cifragem

**Entradas usadas:** p = 61, q = 53, e = 17, m = 65.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A chave pública fica disponível para Alice
  n_bob->>n_alice: Chave pública
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra c
```

*Figura 5.1.1 (sequência).* Cifragem: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Bob gera o par de chaves | Geração do par de chaves RSA. |
| 2 | A chave pública fica disponível para Alice | Distribuição da chave pública de Bob. |
| 3 | A chave privada permanece com Bob | Nenhum cálculo: apenas a política de guarda da chave privada. |
| 4 | Alice escreve a mensagem | Codificação da mensagem. |
| 5 | Alice cifra com a chave pública de Bob | Cifragem RSA sem padding. |
| 6 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave privada | Decifragem RSA sem padding. |
| 9 | A mensagem original é recuperada | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** Mensagem original recuperada: m = 65.

#### 5.1.2 Assinatura digital com Eva adulterando

**Entradas usadas:** p = 61, q = 53, e = 17, m = 65; Eva altera a mensagem.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A chave pública é entregue a Bob
  n_alice->>n_bob: Chave pública
  Note over n_alice,n_eva: Eva intercepta a mensagem e a assinatura
  n_alice->>n_eva: (m, s)
  Note over n_alice,n_eva: Eva altera a mensagem e reenvia a Bob
  n_eva->>n_bob: [adulterada] (m', s)
```

*Figura 5.1.2 (sequência).* Assinatura digital com Eva adulterando: 3 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice gera o par de chaves de assinatura | Geração do par de chaves RSA. |
| 2 | A chave pública é entregue a Bob | Distribuição da chave pública de Alice. |
| 3 | Alice escreve a mensagem | Definição da mensagem a assinar. |
| 4 | Alice assina com a chave privada | Assinatura RSA sem hash e sem padding. |
| 5 | Eva intercepta a mensagem e a assinatura | Interceptação do par (m, s). |
| 6 | Eva altera a mensagem e reenvia a Bob | Reenvio de (m', s). |
| 7 | Bob recebe a mensagem e a assinatura | Recepção do par (m, s). |
| 8 | Bob verifica com a chave pública de Alice | Verificação RSA sem padding. |
| 9 | A assinatura é inválida | Conclusão da verificação. |

**Veredito do cenário:** Assinatura inválida: s^e mod n = 65, mas a mensagem recebida é 66. A mensagem ou a assinatura foi alterada.

### 5.2 RSA real (OAEP e PSS)

#### 5.2.1 RSA-OAEP

**Entradas usadas:** chave de 2048 bits gerada na hora.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A chave pública fica disponível para Alice
  n_bob->>n_alice: Chave pública
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra c
```

*Figura 5.2.1 (sequência).* RSA-OAEP: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Bob gera o par de chaves | Geração do par de chaves RSA. |
| 2 | A chave pública fica disponível para Alice | Distribuição da chave pública de Bob. |
| 3 | A chave privada permanece com Bob | Nenhum cálculo: apenas a política de guarda da chave privada. |
| 4 | Alice escreve a mensagem | Codificação da mensagem. |
| 5 | Alice cifra com a chave pública de Bob | Cifragem RSA-OAEP. |
| 6 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave privada | Decifragem RSA-OAEP. |
| 9 | A mensagem original é recuperada | Comparação entre a mensagem enviada e a recuperada. |

**Veredito do cenário:** Mensagem original recuperada: "Olá, Bob! Esta mensagem é confidencial.".

#### 5.2.2 RSA-PSS com Eva adulterando

**Entradas usadas:** chave de 2048 bits gerada na hora.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A chave pública é entregue a Bob
  n_alice->>n_bob: Chave pública
  Note over n_alice,n_eva: Eva intercepta a mensagem e a assinatura
  n_alice->>n_eva: (m, s)
  Note over n_alice,n_eva: Eva altera a mensagem e reenvia a Bob
  n_eva->>n_bob: [adulterada] (m', s)
```

*Figura 5.2.2 (sequência).* RSA-PSS com Eva adulterando: 3 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice gera o par de chaves de assinatura | Geração do par de chaves RSA. |
| 2 | A chave pública é entregue a Bob | Distribuição da chave pública de Alice. |
| 3 | Alice escreve a mensagem | Definição da mensagem a assinar. |
| 4 | Alice assina com a chave privada | Assinatura RSA-PSS (SHA-256). |
| 5 | Eva intercepta a mensagem e a assinatura | Interceptação do par (m, s). |
| 6 | Eva altera a mensagem e reenvia a Bob | Reenvio de (m', s). |
| 7 | Bob recebe a mensagem e a assinatura | Recepção do par (m, s). |
| 8 | Bob verifica com a chave pública de Alice | Verificação RSA-PSS. |
| 9 | A assinatura é inválida | Conclusão da verificação. |

**Veredito do cenário:** Assinatura inválida: a mensagem recebida difere da assinada (basta um único bit). A verificação RSA-PSS rejeita a adulteração.

## 6. Perguntas de fixação

1. Por que a segurança do RSA depende da dificuldade de fatorar n, e não de manter n em segredo?

   **Resposta.** O módulo n é público. Quem fatora n = p × q calcula φ(n) = (p - 1)(q - 1) e, com isso, obtém d como inverso modular de e. A chave privada deixa de ser secreta. Por isso n precisa ser grande o bastante para tornar a fatoração inviável (2048 bits ou mais).

2. Com p = 61, q = 53 e e = 17, qual é o valor de d? Verifique que e·d ≡ 1 (mod φ(n)).

   **Resposta.** φ(n) = 60 × 52 = 3120 e d = 2753, pois 17 × 2753 = 46801 = 15 × 3120 + 1. Logo e·d ≡ 1 (mod 3120).

3. Por que o RSA sem padding é inseguro mesmo com chaves grandes?

   **Resposta.** Ele é determinístico (mesma mensagem, mesma cifra), permite ataques de dicionário, é maleável (c1 × c2 mod n cifra m1 × m2) e não detecta adulteração. Padrões como OAEP e PSS acrescentam aleatoriedade e verificações de integridade.

4. Qual a diferença entre cifrar com a chave pública e assinar com a chave privada?

   **Resposta.** Na cifragem, qualquer pessoa pode cifrar para o dono da chave e só ele decifra (confidencialidade). Na assinatura, só o dono da chave privada assina e qualquer pessoa verifica com a pública (autenticidade, integridade e não repúdio). A assinatura, por si só, não oculta a mensagem.

5. No modo real, por que a decifragem falha quando um único bit da cifra é alterado?

   **Resposta.** O RSA-OAEP embute um teste de integridade no bloco codificado: após a operação com a chave privada, o decodificador verifica a estrutura (hash do rótulo e separador). Uma cifra alterada produz um bloco sem essa estrutura e a operação é rejeitada.

## 7. Limitações e cuidados

- O modo didático não tem padding e usa números pequenos: é inseguro por construção.
- No modo real, as chaves são geradas no navegador e não são extraíveis; nada é armazenado.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **MIT** | Massachusetts Institute of Technology (licença MIT), licença MIT | licença de código aberto permissiva sob a qual o CryptoNet é distribuído |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **OAEP** | Optimal Asymmetric Encryption Padding, preenchimento assimétrico ótimo para cifração | preenchimento aleatório que torna a cifração RSA segura contra textos cifrados escolhidos (PKCS #1) |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **PKCS** | Public-Key Cryptography Standards, padrões de criptografia de chave pública | série de padrões da RSA Laboratories, como o PKCS #1 (RSA) e o PKCS #5 (senhas) |
| **PSS** | Probabilistic Signature Scheme, esquema de assinatura probabilístico | preenchimento aleatório da assinatura RSA, com prova de segurança (PKCS #1) |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **RSA** | Rivest, Shamir e Adleman | sistema de chave pública cuja segurança vem da dificuldade de fatorar o produto de dois primos grandes; cifra e assina |
| **SHA-2** | Secure Hash Algorithm 2 | família de hashes (SHA-224 a SHA-512) padronizada no [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |

