# Cifras de César e afim

Disco de cifra, aritmética modular e a criptoanálise de Eva por força bruta e frequência das letras.

- **Categoria:** Criptografia Clássica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/cesar-afim>
- **Motor:** didático (aritmética modular)
- **Código-fonte:** `src/labs/classica/` (interface e fluxos) e `src/crypto/classical.ts` (operações)
- **Padrões e referências:** Livro de referência: Stallings, *Cryptography and Network Security*, cap. 3 (cifras clássicas).

## 1. Objetivos de aprendizagem

- Cifrar e decifrar com a cifra de César e com a cifra afim, e escrever as fórmulas em aritmética modular (módulo 26).
- Explicar por que a cifra afim exige mdc(a, 26) = 1 e calcular o inverso multiplicativo de a.
- Calcular o tamanho do espaço de chaves de cada cifra (26 e 312) e relacioná-lo à força bruta.
- Usar a análise de frequência das letras e a estatística χ² para quebrar uma cifra de substituição.
- Reconhecer o princípio de Kerckhoffs e por que as cifras clássicas não oferecem integridade nem segurança.

## 2. Fundamentação

As cifras de César e afim substituem cada letra por outra por meio de uma função módulo 26 (C = a·P + b mod 26; no César, a = 1). O espaço de chaves é minúsculo (26 chaves no César, 312 no afim), e a distribuição das letras do português continua visível no texto cifrado. Eva quebra a cifra por força bruta e confirma a chave pela frequência das letras (teste χ²).

**Fonte histórica.** Não há artigo original do autor da cifra afim; o registro mais antigo do César é o relato de Suetônio.

- Suetônio. *Vidas dos Doze Césares*, Júlio César, cap. 56: descreve o deslocamento de três letras (D no lugar de A) usado por César em cartas confidenciais. Texto em tradução inglesa. [Acessar o texto (LacusCurtius, Universidade de Chicago)](https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Suetonius/12Caesars/Julius%2A.html).

### 2.1 Diagramas das cifras de César e afim

Os diagramas abaixo mostram as cifras antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e, quando indicado, altera a cifra ou testa as chaves. As letras são numeradas de 0 (A) a 25 (Z). **P** é uma letra do texto claro, **C** a letra cifrada, **a** e **b** os parâmetros da chave. O último diagrama é um fluxograma da função de cifragem.

#### 2.1.1 César e a busca por força bruta (deslocamento de b letras)

Alice e Bob combinam o deslocamento b. Alice desloca cada letra do texto claro b posições no alfabeto (C = P + b, módulo 26) e Bob desloca de volta (P = C - b). Com apenas 26 chaves, Eva não precisa conhecer b: ela decifra a cifra interceptada com cada deslocamento possível e escolhe o resultado que se parece com o português, o que ela confirma pelo teste χ² (qui-quadrado) da distribuição de letras.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Deslocamento b<br/>combinado antes
    A->>A: C = (P + b) mod 26
    A->>E: Texto cifrado pelo canal
    Note over E: Eva intercepta<br/>o texto cifrado
    loop Para cada b' de 0 a 25
        E->>E: Decifra com b'
        E->>E: Mede a distância às<br/>frequências do português
    end
    Note over E: O menor valor de χ²<br/>indica a chave b
    E->>B: Texto cifrado segue a Bob
    B->>B: P = (C - b) mod 26
```

*Figura 2.1.1 (sequência).* César e a busca por força bruta.

#### 2.1.2 Cifra afim e a alteração do texto cifrado (C = a·P + b mod 26)

Na cifra afim, a chave é o par (a, b). Para que Bob consiga decifrar, a deve ser coprimo de 26 (12 valores possíveis), o que dá 12 × 26 = 312 chaves. Alice calcula C = a·P + b módulo 26 e Bob usa o inverso multiplicativo de a: P = a⁻¹·(C - b) módulo 26. A cifra não autentica: Eva troca letras do texto cifrado e Bob as decifra sem perceber, obtendo letras diferentes das enviadas. Continua válida a força bruta, agora sobre 312 chaves.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Chave (a, b), com a<br/>coprimo de 26
    A->>A: C = (a·P + b) mod 26
    A->>E: Texto cifrado pelo canal
    Note over E: Eva troca letras<br/>do texto cifrado
    E->>B: Texto cifrado alterado
    B->>B: Calcula o inverso de a
    B->>B: P' = a⁻¹·(C' - b) mod 26
    Note over B: Bob obtém letras<br/>diferentes das enviadas<br/>e não percebe
```

*Figura 2.1.2 (sequência).* Cifra afim e a alteração do texto cifrado.

#### 2.1.3 Estrutura interna: função de cifragem e de decifragem (fluxograma)

A letra é convertida em um número de 0 a 25, passa pela função afim e volta a ser letra. O César é o caso particular a = 1. Para decifrar, o inverso multiplicativo de a módulo 26 é encontrado (existe apenas quando a é coprimo de 26) e a função inversa é aplicada.

```mermaid
flowchart TD
    L["Letra do texto claro"] --> N["Converte para número x, de 0 a 25"]
    N --> F["y = a·x + b, módulo 26"]
    F --> M["Converte y em letra"]
    M --> C["Letra do texto cifrado"]
    CH["Chave: a coprimo de 26 e b de 0 a 25"] --> F
    CH --> INV["Calcula o inverso a⁻¹ módulo 26"]
    C --> D["Converte a letra cifrada em número y"]
    D --> G["x = a⁻¹·(y - b), módulo 26"]
    INV --> G
    G --> R["Letra do texto claro recuperada"]
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: função de cifragem e de decifragem.

### 2.2 O problema que as cifras de César e afim resolvem (e por que deixaram de servir)

Uma **cifra de substituição monoalfabética** troca cada letra do texto claro por outra, sempre pela mesma regra. A **cifra de César** desloca todas as letras do alfabeto de k posições. A **cifra afim** generaliza o César com uma multiplicação: a letra P (um número de 0 a 25) vira C = (a·P + b) mod 26. O César é o caso a = 1.

Elas resolvem o problema de **esconder o conteúdo de quem lê a mensagem sem conhecer a chave**, mas só o escondem de quem não tenta quebrar a cifra. O espaço de chaves é minúsculo, e a regularidade da língua continua visível no texto cifrado. Por isso servem apenas para ensino: **não oferecem segurança alguma**. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** Não há norma (RFC, FIPS ou SP) para essas cifras. A descrição segue o código do laboratório, e os livros de referência indicados no cabeçalho não foram consultados para esta fundamentação.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Alfabeto | 26 letras, de A a Z | sem acentos, números nem pontuação |
| Módulo | 26 | todas as contas são feitas módulo 26 |
| Chave do César | k de 0 a 25 | no laboratório, escrita como a = 1 e b = k |
| Chave da cifra afim | par (a, b), com b de 0 a 25 e mdc(a, 26) = 1 | o fator a precisa ter inverso módulo 26 |
| Valores válidos de a | 1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23 e 25 | 12 valores coprimos com 26 |
| Espaço de chaves do César | 26 chaves | k = 0 não altera o texto |
| Espaço de chaves da afim | 12 × 26 = 312 chaves | (a, b) = (1, 0) também não altera o texto |
| Texto | maiúsculas, sem acentos nem pontuação | o laboratório normaliza o texto antes de cifrar |

### 2.4 O algoritmo

| Operação | Fórmula | Observação |
| --- | --- | --- |
| Cifrar (César) | C = (P + k) mod 26 | desloca cada letra k posições |
| Cifrar (afim) | C = (a·P + b) mod 26 | multiplica e depois desloca |
| Decifrar (César) | P = (C - k) mod 26 | |
| Decifrar (afim) | P = a⁻¹·(C - b) mod 26 | a⁻¹ é o inverso de a módulo 26: a·a⁻¹ ≡ 1 (mod 26) |
| Quebrar (força bruta) | tenta todas as chaves e mede o χ² de cada candidato | o menor χ² é o texto mais parecido com português |

O **teste χ²** (qui-quadrado) compara, letra a letra, a contagem do texto candidato com a esperada pela frequência do português (o laboratório usa a sua tabela, em que o A tem 14,63 % e o E, 12,57 %). Quanto menor o valor, mais o candidato se parece com o português.

**Exemplo (César, k = 3).** Cada letra avança três posições: ATAQUE vira DWDTXH (A→D, T→W, A→D, Q→T, U→X, E→H).

**Exemplo (afim, a = 5 e b = 8).** O inverso de 5 é 21, porque 5 × 21 = 105 = 4 × 26 + 1. Para A (P = 0): C = (5·0 + 8) mod 26 = 8, que é a letra I. Para T (P = 19): C = (5·19 + 8) mod 26 = 103 mod 26 = 25, a letra Z. O texto ATAQUE vira IZIKEC. Para decifrar a letra I (C = 8): P = 21·(8 - 8) mod 26 = 0, a letra A.

**Por que o mdc(a, 26) precisa ser 1.** Se a divide 26 (por exemplo, a = 2 ou a = 13), duas letras diferentes viram a mesma letra cifrada, e a decifragem deixa de ser única. Só os a coprimos com 26 definem uma permutação do alfabeto.

### 2.5 O formato dos dados

As cifras clássicas não definem formato de mensagem nem têm campos em bits. O laboratório mostra a cifragem, o envio e a decifragem passo a passo, com a fórmula e o resultado de cada operação. O código tem uma função (`groupsOfFive`) que agrupa o texto cifrado em blocos de 5 letras, como nas mensagens históricas, o que esconde os limites das palavras.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar o César ou a cifra afim para proteger algo | Eva recupera o texto em segundos | só há 26 ou 312 chaves, e o computador testa todas | usar uma cifra moderna, como o AES (laboratório correspondente) | laboratório |
| Confiar no sigilo do algoritmo | a segurança desaparece quando o método é conhecido | o espaço de chaves é pequeno demais para resistir à busca | a segurança deve estar na chave, não no algoritmo (princípio de Kerckhoffs) | princípio de Kerckhoffs, citado como conceito |
| Escolher a com mdc(a, 26) ≠ 1 | a cifra não é inversível | letras diferentes colidem | validar a chave antes de cifrar; o laboratório recusa valores inválidos | laboratório (função `checkKey`) |
| Achar que a cifra afim é muito mais forte que o César | continua fácil de quebrar | 312 chaves ainda é uma busca trivial | o aumento do espaço de chaves não basta: é preciso esconder a distribuição de frequências | laboratório |
| Manter a frequência das letras | Eva descobre a chave sem testar todas | cada letra clara vira sempre a mesma letra cifrada | cifras polialfabéticas (laboratório de Vigenère) escondem parte da frequência | laboratório |
| Texto curto demais | a análise de frequência pode escolher a chave errada | poucas letras dão uma estatística ruim | nesse caso, o ataque de texto claro conhecido resolve: um par (P, C) basta para recuperar o César | laboratório |

### 2.7 O que cada parte do laboratório mostra

- **Alice, Bob e Eva:** Alice cifra, Bob decifra, e Eva vê o texto cifrado no canal. Eva tenta a força bruta sobre todas as chaves, ordena pelo χ² e confere a chave pela frequência das letras. Em um dos cenários, Eva **altera uma letra** do texto cifrado, e o laboratório mostra que Bob decifra um texto adulterado **sem perceber**: as cifras clássicas não detectam alteração.

Cenários recomendados, nesta ordem:

1. **César sem adulteração:** deslocamento 3. Acompanhe a fórmula da cifragem e confira que a decifragem devolve o texto original.
2. **Afim, com Eva alterando o texto cifrado:** a = 5 e b = 8. Observe que uma letra trocada produz uma letra errada no texto claro de Bob, e que nada avisa dessa alteração.
3. **Força bruta sobre o César:** compare os 26 candidatos e veja que o de menor χ² é o texto legível.
4. **Força bruta sobre a cifra afim:** os 312 candidatos; o laboratório ordena pelo χ².

### 2.8 Limites do modelo

- São cifras históricas e não oferecem segurança alguma.
- O alfabeto é o de 26 letras, sem acentos. O texto é normalizado (maiúsculas, sem acentos nem pontuação), então **o texto decifrado não recupera a pontuação nem os espaços** do original.
- A tabela de frequências é a do português do laboratório, e textos muito curtos podem fazer o χ² escolher o candidato errado.
- Os livros de referência e as atribuições históricas não foram conferidos nesta fundamentação.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (segredo); Mensagem m (texto claro); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (segredo); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro) |
| Eva | Criptoanalista (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); Chave deduzida por Eva (segredo); Texto claro deduzido por Eva (texto claro); Cifra alterada C' (enviada a Bob) (texto cifrado) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-césar-sem-adulteração): César sem adulteração
- [Figura 5.1.2](#512-afim-com-eva-alterando-o-texto-cifrado): Afim com Eva alterando o texto cifrado

## 5. Cenários

### 5.1 Alice, Bob e Eva

#### 5.1.1 César sem adulteração

**Entradas usadas:** cifra César, deslocamento 3.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.1 (sequência).* César sem adulteração: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização e codificação das letras como números de 0 a 25. |
| 3 | Alice cifra com a cifra César | Cifragem César de 388 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva tenta todas as 26 chaves (força bruta) | Decifragem com as 26 chaves e escolha do menor χ². |
| 6 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 7 | Bob decifra com a chave K | Decifragem César. |
| 8 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva deduziu a chave (k = 3) apenas com o texto cifrado e a frequência das letras, e leu a mensagem. A cifra não oferece segurança.

#### 5.1.2 Afim com Eva alterando o texto cifrado

**Entradas usadas:** cifra afim, a = 5 e b = 8; Eva troca uma letra.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a cifra
  n_alice->>n_eva: Cifra C
  Note over n_alice,n_eva: Eva altera uma letra e reenvia a Bob
  n_eva->>n_bob: [adulterada] Cifra C'
```

*Figura 5.1.2 (sequência).* Afim com Eva alterando o texto cifrado: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização e codificação das letras como números de 0 a 25. |
| 3 | Alice cifra com a cifra afim | Cifragem afim de 388 letras. |
| 4 | Eva intercepta a cifra | Interceptação da cifra. |
| 5 | Eva tenta todas as 312 chaves (força bruta) | Decifragem com as 312 chaves e escolha do menor χ². |
| 6 | Eva altera uma letra e reenvia a Bob | Alteração da letra 195 e reenvio. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave K | Decifragem afim. |
| 9 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva deduziu a chave (a = 5, b = 8) apenas com o texto cifrado e a frequência das letras, e leu a mensagem. Além disso, Bob decifrou a mensagem alterada sem perceber: a cifra não tem integridade. A cifra não oferece segurança.

## 6. Perguntas de fixação

1. Cifre "ATAQUE" com a cifra de César e k = 3. Qual é a decifragem de "DWDTXH"?

   **Resposta.** A → D, T → W, A → D, Q → T, U → X e E → H, logo "ATAQUE" vira "DWDTXH". Decifrar é deslocar 3 posições para trás, o que devolve "ATAQUE".

2. Por que a cifra afim C = (a·P + b) mod 26 não aceita a = 2 nem a = 13?

   **Resposta.** Porque mdc(a, 26) precisa ser 1 para que a multiplicação tenha inverso módulo 26. Com a = 2, duas letras diferentes (por exemplo, A e N) viram a mesma letra cifrada, e a decifragem passa a ser ambígua. Há 12 valores válidos de a (1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23 e 25).

3. Quantas chaves tem a cifra afim? É seguro?

   **Resposta.** 12 valores de a e 26 de b: 312 chaves. Não é seguro: Eva testa as 312 em milissegundos e escolhe a que dá o texto mais parecido com português. Com duas letras claras conhecidas, ela resolve um sistema de duas equações e descobre a e b.

4. Por que a análise de frequência funciona contra o César e a cifra afim?

   **Resposta.** Porque cada letra do texto claro sempre vira a mesma letra cifrada: a cifra apenas permuta as letras. As frequências do português (A, E e O muito comuns; K, W e Y raras) sobrevivem, só trocadas de posição. O histograma da cifra é o do português reordenado.

5. Eva altera uma letra da cifra. Bob percebe?

   **Resposta.** Não. Cifras clássicas não têm nenhum mecanismo de integridade: Bob decifra a letra alterada e obtém outra letra no texto claro, sem nenhum aviso. Isso reaparece nos modos CBC e CTR do AES, e só o GCM, com a etiqueta de autenticação, detecta a alteração.

6. O que diz o princípio de Kerckhoffs, e como ele se aplica a estas cifras?

   **Resposta.** A segurança de um sistema deve depender somente do sigilo da chave, e não do sigilo do algoritmo. Eva conhece o algoritmo (César ou afim), e o que protege a mensagem seria apenas a chave, mas o espaço de chaves é tão pequeno que a proteção desaparece.

## 7. Limitações e cuidados

- Cifras históricas: não oferecem segurança alguma.
- O alfabeto é o de 26 letras sem acentos; o texto é normalizado (maiúsculas, sem acentos nem pontuação).
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **CBC** | Cipher Block Chaining, encadeamento de blocos cifrados | modo em que cada bloco é combinado por XOR com o bloco cifrado anterior antes de cifrar; exige vetor de inicialização imprevisível |
| **CTR** | Counter mode, modo contador | transforma uma cifra de bloco em cifra de fluxo cifrando contadores sucessivos |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **GCM** | Galois/Counter Mode, modo de Galois com contador | modo de operação que cifra em modo contador e autentica com um hash universal; é um modo AEAD ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |

