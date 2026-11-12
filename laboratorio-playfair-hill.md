# Playfair e Hill

Cifras poligráficas: digrafos em uma grade 5 × 5 e multiplicação por matriz módulo 26, com o ataque de texto claro conhecido contra o Hill.

- **Categoria:** Criptografia Clássica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/playfair-hill>
- **Motor:** didático (digrafos e matrizes módulo 26)
- **Código-fonte:** `src/labs/playfair-hill/` (interface e fluxos) e `src/crypto/playfair.ts e src/crypto/hill.ts` (operações)
- **Padrões e referências:** Playfair (Wheatstone, 1854) e Hill (1929); Livro de referência: Stallings, *Cryptography and Network Security*, cap. 3.

## 1. Objetivos de aprendizagem

- Montar a grade 5 × 5 do Playfair a partir de uma palavra-chave e aplicar as regras da linha, da coluna e do retângulo.
- Explicar por que cifrar pares de letras (digrafos) achata o histograma de letras e resiste à análise de frequência simples.
- Cifrar e decifrar com a cifra de Hill por multiplicação de matrizes módulo 26, e calcular a inversa da chave.
- Explicar por que o determinante da matriz-chave precisa ser coprimo com 26.
- Executar o ataque de texto claro conhecido contra o Hill (K = C · P⁻¹) e entender por que a linearidade o torna frágil.
- Reconhecer que nenhuma das duas cifras tem integridade e que ambas são cifras clássicas, sem segurança real.

## 2. Fundamentação

O Playfair cifra pares de letras (digrafos) sobre uma grade 5 × 5 montada com uma palavra-chave (I e J compartilham a célula). O Hill cifra blocos de n letras multiplicando-os por uma matriz n × n invertível módulo 26. O Hill é linear e, por isso, cai diante de um ataque de texto claro conhecido: com n pares independentes, Eva resolve a matriz.

**Artigos originais do Hill.** O Playfair, popularizado por Lord Playfair a partir de uma invenção de Charles Wheatstone (1854), não tem artigo original com cópia pública conferida.

- Hill, L. S. *Cryptography in an algebraic alphabet*. The American Mathematical Monthly, v. 36, n. 6, p. 306-312, 1929. [DOI 10.1080/00029890.1929.11986963](https://doi.org/10.1080/00029890.1929.11986963).
- Hill, L. S. *Concerning certain linear transformation apparatus of cryptography*. The American Mathematical Monthly, v. 38, n. 3, p. 135-154, 1931. [DOI 10.1080/00029890.1931.11987161](https://doi.org/10.1080/00029890.1931.11987161).

### 2.1 Diagramas do Playfair e do Hill

Os diagramas abaixo mostram as cifras antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e, quando indicado, ataca a cifra. O último diagrama é um fluxograma das regras de cifragem de um par de letras no Playfair.

#### 2.1.1 Playfair: grade 5 por 5 e cifragem de digrafos (cifragem de pares de letras)

Alice e Bob montam a mesma grade 5 × 5 a partir de uma palavra-chave (I e J compartilham a célula). Alice divide o texto em pares de letras, separando letras iguais com um preenchimento, e cifra cada par conforme a posição na grade. Bob usa as regras inversas. Como cifra pares, o Playfair oculta as frequências de letras isoladas, mas preserva as de digrafos, o que Eva explora com bem mais texto.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Palavra-chave monta<br/>a grade 5 por 5
    A->>A: Divide o texto em pares<br/>de letras
    A->>A: Cifra cada par pelas<br/>regras da grade
    A->>E: Texto cifrado pelo canal
    Note over E: Eva intercepta<br/>o texto cifrado
    E->>B: Texto cifrado segue a Bob
    B->>B: Aplica as regras inversas<br/>a cada par
```

*Figura 2.1.1 (sequência).* Playfair: grade 5 por 5 e cifragem de digrafos.

#### 2.1.2 Hill: a linearidade e o ataque de texto claro conhecido (C = K·P mod 26)

No Hill, blocos de n letras viram vetores e são multiplicados por uma matriz-chave K, n por n, invertível módulo 26: C = K·P. Bob usa K⁻¹. Por ser linear, a cifra cai diante de um ataque de texto claro conhecido: se Eva conhece n blocos de texto claro com as cifras correspondentes, monta a matriz P dos claros e a matriz C das cifras, e resolve K = C·P⁻¹ módulo 26. Com a chave, lê todo o tráfego.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Matriz K n por n,<br/>invertível mod 26
    A->>A: C = K·P mod 26<br/>para cada bloco
    A->>E: Texto cifrado pelo canal
    Note over E: Eva conhece n blocos<br/>de texto claro
    E->>E: Monta as matrizes P e C
    E->>E: Resolve K = C·P⁻¹ mod 26
    E->>B: Texto cifrado segue a Bob
    B->>B: P = K⁻¹·C mod 26
    Note over E: Com K, Eva decifra<br/>todo o tráfego
```

*Figura 2.1.2 (sequência).* Hill: a linearidade e o ataque de texto claro conhecido.

#### 2.1.3 Estrutura interna: regras do Playfair para um par de letras (fluxograma)

Cada par é cifrado conforme as posições das duas letras na grade: na mesma linha, cada letra é substituída pela da direita; na mesma coluna, pela de baixo (com retorno ao início); nos demais casos, formam-se os vértices de um retângulo e cada letra é trocada pela da mesma linha e da coluna da outra. Para decifrar, os deslocamentos são para a esquerda e para cima.

```mermaid
flowchart TD
    P["Par de letras X e Y"] --> I{"X e Y são iguais?"}
    I -->|"sim"| PAD["Insere uma letra de preenchimento"]
    PAD --> P
    I -->|"não"| L{"Mesma linha da grade?"}
    L -->|"sim"| R["Cada letra vira a da direita"]
    L -->|"não"| C{"Mesma coluna da grade?"}
    C -->|"sim"| D["Cada letra vira a de baixo"]
    C -->|"não"| RET["Retângulo: cada letra vira a da própria linha e da coluna da outra"]
    R --> O["Par cifrado"]
    D --> O
    RET --> O
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: regras do Playfair para um par de letras.

### 2.2 O problema que o Playfair e o Hill resolvem

As cifras monoalfabéticas cifram **uma letra por vez**, e por isso as frequências de cada letra sobrevivem. O **Playfair** e o **Hill** cifram **grupos de letras**, e o objetivo é esconder essas frequências. O Playfair cifra **pares** de letras (digrafos), e o Hill cifra **blocos de n letras** com uma multiplicação de matrizes. Como o texto cifrado de cada grupo depende de todas as letras do grupo, a frequência de uma letra isolada deixa de aparecer.

O ganho é pequeno: o Playfair ainda deixa visível a estatística dos pares, e o Hill é **linear**, o que permite resolver a chave com um pouco de texto claro conhecido. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** Não há norma para essas cifras. A descrição segue o código do laboratório, e os livros de referência não foram consultados.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Playfair | Hill |
| --- | --- | --- |
| Unidade cifrada | par de letras (digrafo) | bloco de n letras, com n = 2 ou 3 no laboratório |
| Alfabeto | 25 letras (J é tratada como I) | 26 letras |
| Chave | palavra-chave que monta uma grade 5 × 5 | matriz n × n com elementos de 0 a 25 |
| Condição da chave | a grade tem 25 letras distintas | det da matriz coprimo com 26 (inversível módulo 26) |
| Espaço de chaves | até 25! ≈ 1,55 × 10²⁵ grades (o número de palavras-chave é bem menor) | 157.248 matrizes 2 × 2 inversíveis módulo 26 (contagem calculada, ver comentário do arquivo) |
| Preenchimento | letra X entre letras iguais e no fim de um digrafo incompleto (Z no lugar do X, se o X for a letra repetida) | letra X até completar um múltiplo de n |
| Tamanho do texto cifrado | par; pode ser maior que o claro, por causa dos X inseridos | o mesmo do claro, completado com X |

### 2.4 O algoritmo do Playfair

**A grade.** As letras da palavra-chave, sem repetir e com J = I, ocupam a grade 5 × 5 da esquerda para a direita e de cima para baixo. As demais letras do alfabeto completam a grade em ordem. Com a palavra-chave MONARQUIA, a grade é:

| | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | M | O | N | A | R |
| 1 | Q | U | I | B | C |
| 2 | D | E | F | G | H |
| 3 | K | L | P | S | T |
| 4 | V | W | X | Y | Z |

**Preparação.** O texto é dividido em pares. Se as duas letras de um par são iguais, insere-se um X entre elas. Se sobra uma letra no fim, completa-se com X.

**As três regras de cifragem** (a decifragem usa o sentido contrário):

| Caso | Regra | Exemplo (grade acima) |
| --- | --- | --- |
| Mesma linha | cada letra é trocada pela vizinha à direita (a linha é circular) | o par "OA" vira "NR" |
| Mesma coluna | cada letra é trocada pela vizinha abaixo (a coluna é circular) | o par "UE" vira "EL" |
| Retângulo | cada letra é trocada pela da sua linha na coluna da outra | o par "AT" vira "RS" |

**Exemplo.** O texto ATAQUE vira os pares AT, AQ e UE. Pela grade, AT está no retângulo e vira RS; AQ também e vira MB; UE está na mesma coluna e vira EL. O texto cifrado é RSMBEL.

### 2.5 O algoritmo do Hill

A mensagem é dividida em blocos de n letras, cada bloco é um vetor coluna p de números de 0 a 25, e a cifra é

c = K · p (mod 26).

A decifragem usa a **matriz inversa** módulo 26: p = K⁻¹ · c (mod 26). A inversa é K⁻¹ = det(K)⁻¹ · adj(K) (mod 26), em que adj é a matriz adjunta e det(K)⁻¹ é o inverso do determinante módulo 26. Ela só existe se mdc(det(K), 26) = 1.

**Exemplo (matriz 2 × 2).** Com K = [[3, 3], [2, 5]]: o determinante é 3·5 - 3·2 = 9, e mdc(9, 26) = 1. O inverso de 9 módulo 26 é 3, porque 9 × 3 = 27 = 26 + 1. A adjunta é [[5, -3], [-2, 3]], então K⁻¹ = 3 · [[5, -3], [-2, 3]] mod 26 = [[15, 17], [20, 9]]. O bloco "AT" é o vetor (0, 19). Então K · (0, 19) = (3·0 + 3·19, 2·0 + 5·19) = (57, 95), que módulo 26 dá (5, 17), ou seja, "FR". O texto ATAQUE (blocos AT, AQ, UE) vira FRWCUI.

### 2.6 O ataque de Eva ao Hill (texto claro conhecido)

Como c = K · p, se Eva conhece n blocos de texto claro **independentes** e os blocos cifrados correspondentes, ela monta duas matrizes: P (com os blocos claros nas colunas) e C (com os blocos cifrados nas colunas). Então C = K · P, e

K = C · P⁻¹ (mod 26).

Os blocos claros precisam formar uma matriz P inversível módulo 26. O laboratório procura, entre os primeiros blocos conhecidos (no máximo 10), n blocos cuja matriz seja inversível, resolve a chave e confere se ela reproduz os demais blocos conhecidos.

**Por que o Hill cai e o Playfair não cai tão fácil no laboratório.** O Hill é linear: a soma de duas mensagens cifra a soma das cifras. A linearidade é a fraqueza explorada. O Playfair não é linear, e o laboratório mostra apenas que **a análise de frequência de letras isoladas não revela a mensagem**, sem implementar um ataque completo ao Playfair.

### 2.7 O formato dos dados

Essas cifras não definem formato de mensagem nem campos em bits. As estruturas de dados são a **grade 5 × 5** do Playfair e a **matriz de chave** do Hill, mostradas acima. O laboratório apresenta a preparação em digrafos ou em blocos, a cifragem de cada digrafo ou bloco, a decifragem e, no caso do Hill, o ataque de Eva passo a passo.

### 2.8 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar o Hill com matriz não inversível módulo 26 | a decifragem é impossível | det(K) tem fator comum com 26 (por exemplo, par ou múltiplo de 13) | validar a chave: o laboratório recusa a matriz e mostra o determinante e o mdc | laboratório |
| Expor texto claro conhecido ao atacante | Eva resolve a chave do Hill | a cifra é linear: K = C · P⁻¹ | cifras não lineares e com difusão forte (cifras de bloco modernas) | laboratório |
| Tratar o Playfair como seguro | os pares de letras mantêm estatística | a cifra troca digrafos, mas sempre da mesma forma | cifras modernas, com chave e difusão em todo o bloco | laboratório |
| Esquecer que o Playfair não distingue I de J | o texto decifrado pode divergir do original | a grade tem 25 letras | combinar as duas letras, como o laboratório faz | laboratório |
| Letras iguais no mesmo digrafo | o digrafo não é cifrado pela regra | a regra do retângulo exige letras diferentes | inserir X entre as letras, como na preparação | laboratório |
| Confiar na integridade | Bob decifra um texto adulterado sem perceber | cifras clássicas não detectam alteração | autenticação (laboratório de hash e HMAC) | laboratório (Eva altera uma letra) |
| Texto curto para o ataque ao Hill | faltam blocos independentes | com poucos blocos, a matriz P pode não ser inversível | mais texto claro conhecido | laboratório |

### 2.9 O que cada parte do laboratório mostra

- **Playfair:** a preparação em digrafos, a cifragem de cada digrafo pela grade (com a regra usada), a decifragem pela regra inversa, e a tentativa de Eva com a análise de frequência, que não revela a mensagem.
- **Hill:** a preparação em blocos, a multiplicação de cada bloco pela matriz, a decifragem pela inversa e o ataque de texto claro conhecido, em que Eva resolve a chave.

Cenários recomendados, nesta ordem:

1. **Playfair com a palavra-chave MONARQUIA:** confira a grade e a regra de cada digrafo (linha, coluna ou retângulo).
2. **Hill 2 × 2 e ataque de texto claro conhecido:** matriz [[3, 3], [2, 5]] e 24 letras conhecidas. Confira os blocos que o laboratório escolhe e a chave recuperada.
3. **Alteração por Eva:** Eva troca uma letra do texto cifrado e Bob decifra sem perceber, em ambas as cifras.

### 2.10 Limites do modelo

- São cifras históricas e não oferecem segurança.
- O Hill aceita matrizes 2 × 2 e 3 × 3, e o ataque exige blocos independentes (determinante da matriz de blocos inversível módulo 26).
- O laboratório não implementa um ataque completo ao Playfair; mostra só que a frequência de letras isoladas não basta.
- O alfabeto é o de 26 letras (25 no Playfair), e o texto é normalizado, então **o texto decifrado não recupera pontuação, espaços nem a distinção entre I e J**, e os X de preenchimento permanecem.
- Wheatstone (1854), Hill (1929) e os livros de referência não foram conferidos em fonte primária.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (matriz 2 × 2) (segredo); Mensagem m (texto claro); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (matriz 2 × 2) (segredo); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro) |
| Eva | Criptoanalista (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); Estatísticas observadas por Eva (parâmetro público); Cifra alterada C' (enviada a Bob) (texto cifrado); Texto claro conhecido por Eva (texto claro); Chave deduzida por Eva (segredo) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-playfair-com-a-palavra-chave-monarquia): Playfair com a palavra-chave MONARQUIA
- [Figura 5.2.1](#521-hill-2--2-e-ataque-de-texto-claro-conhecido): Hill 2 × 2 e ataque de texto claro conhecido

## 5. Cenários

### 5.1 Playfair

#### 5.1.1 Playfair com a palavra-chave MONARQUIA

**Entradas usadas:** palavra-chave MONARQUIA.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.1 (sequência).* Playfair com a palavra-chave MONARQUIA: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a palavra-chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice prepara a mensagem em digrafos | Divisão em 197 digrafos. |
| 3 | Alice cifra cada digrafo pela grade | Cifragem de 197 digrafos com a grade. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva tenta a análise de frequência | Cálculo do IC e da frequência de digrafos da cifra. |
| 6 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 7 | Bob decifra pela regra inversa | Decifragem Playfair. |
| 8 | Eva não lê a mensagem só com a frequência de letras | Avaliação do resultado. |

**Veredito do cenário:** A frequência de letras isolada não revela a mensagem: o IC da cifra é 0,0567 (português: 0,0745) e o histograma é achatado. Eva precisaria de análise de digrafos com centenas de letras, de palavras prováveis ou de texto claro conhecido. O Playfair foi usado em campo por décadas, mas não é seguro: é quebrado por esses métodos, e por computador.

### 5.2 Hill

#### 5.2.1 Hill 2 × 2 e ataque de texto claro conhecido

**Entradas usadas:** matriz [3 3; 2 5], 24 letras conhecidas.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.2.1 (sequência).* Hill 2 × 2 e ataque de texto claro conhecido: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a matriz-chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice prepara a mensagem em blocos | Divisão em 35 blocos de 2 letras. |
| 3 | Alice multiplica cada bloco pela matriz | C = K · P (mod 26), bloco a bloco. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva resolve a chave com texto claro conhecido | Resolução de K = C · P⁻¹ com 2 blocos independentes. |
| 6 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 7 | Bob multiplica pela inversa da chave | Decifragem: P = K⁻¹ · C (mod 26). |
| 8 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva montou o sistema C = K · P com 2 blocos independentes e o resolveu: K = C · P⁻¹ (mod 26). Obteve a chave exata [3 3; 2 5] conhecendo apenas 24 letras do texto claro. A cifra de Hill é linear, e a linearidade é a sua fraqueza.

## 6. Perguntas de fixação

1. Cifre "HI" com o Playfair e a chave "PLAYFAIR EXAMPLE". Qual a regra aplicada?

   **Resposta.** A grade é PLAYF / IREXM / BCDGH / KNOQS / TUVWZ. H está na linha 3, coluna 5 e I na linha 2, coluna 1: linhas e colunas diferentes, regra do retângulo. H é trocada pela letra da sua linha na coluna de I (B) e I pela letra da sua linha na coluna de H (M). O resultado é "BM".

2. Por que o Playfair resiste à análise de frequência que quebra a substituição simples?

   **Resposta.** Porque cifra pares de letras: a mesma letra clara vira letras cifradas diferentes conforme a vizinha, e o histograma de letras fica achatado (o IC cai bastante, de cerca de 0,07 para cerca de 0,05). As estatísticas de digrafos existem, mas são cerca de 600 possíveis em vez de 26, e exigem muito mais texto cifrado para aparecer.

3. Por que o Playfair não é seguro, apesar disso?

   **Resposta.** Digrafos repetidos no texto claro geram digrafos repetidos na cifra, e a estrutura da língua (digrafos como "ES", "DE", "OS") sobrevive. Com algumas centenas de letras, análise de digrafos, palavras prováveis ou busca por computador recuperam a grade. Também vale o padrão inverso: se AB vira CD, então BA vira DC.

4. Por que o determinante da matriz do Hill precisa ser coprimo com 26?

   **Resposta.** Para a matriz ter inversa módulo 26: K⁻¹ = (det K)⁻¹ · adj(K), e o inverso de det K módulo 26 só existe se mdc(det K, 26) = 1. Sem inversa, Bob não consegue decifrar e blocos diferentes poderiam gerar a mesma cifra.

5. Como Eva quebra o Hill 2 × 2 conhecendo 4 letras do texto claro?

   **Resposta.** Dois blocos de texto claro P1 e P2 e as cifras C1 e C2 satisfazem C = K · P, em que as colunas de P e de C são os blocos. Se P é inversível módulo 26, então K = C · P⁻¹. Ela calcula P⁻¹ (inverso do determinante vezes a adjunta) e multiplica. A linearidade do Hill é a sua fraqueza.

6. Por que às vezes o ataque ao Hill precisa de mais texto claro conhecido do que o mínimo?

   **Resposta.** Porque os blocos conhecidos precisam formar uma matriz P inversível módulo 26. Dependendo das letras, o determinante pode ser par ou múltiplo de 13 e P não tem inversa (por exemplo, blocos repetidos). Com mais blocos, Eva escolhe outros que sejam independentes.

7. O Hill difunde cada letra por todo o bloco. Isso o protege contra adulteração?

   **Resposta.** Não. Se Eva altera uma letra da cifra, o bloco inteiro de n letras é decifrado errado (difusão), mas Bob não tem como perceber: não há verificação de integridade. Só cifras autenticadas, como o AES-GCM, detectam a alteração.

## 7. Limitações e cuidados

- Cifras históricas: não oferecem segurança.
- O Hill aceita matrizes 2 × 2 e 3 × 3; o ataque exige blocos independentes (determinante invertível módulo 26).
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **IC** | Índice de Coincidência (Index of Coincidence) | probabilidade de duas letras sorteadas do texto serem iguais; distingue um texto de substituição simples de um polialfabético |

