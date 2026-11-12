# Transposição e cifra produto

Cerca de trilhos, transposição colunar e a combinação com substituição (confusão e difusão), com a anagramação de Eva.

- **Categoria:** Criptografia Clássica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/transposicao>
- **Motor:** didático (transposição e cifra produto)
- **Código-fonte:** `src/labs/transposicao/` (interface e fluxos) e `src/crypto/transposition.ts` (operações)
- **Padrões e referências:** Shannon, *Communication Theory of Secrecy Systems* (1949): confusão e difusão; Livro de referência: Stallings, *Cryptography and Network Security*, cap. 3.

## 1. Objetivos de aprendizagem

- Distinguir substituição (troca as letras) de transposição (troca as posições) e reconhecer cada uma pela estatística da cifra.
- Cifrar e decifrar com a cerca de trilhos e com a transposição colunar com palavra-chave.
- Explicar por que a transposição preserva o índice de coincidência e o histograma de letras, e por que isso a denuncia.
- Executar a criptoanálise por anagramação: testar números de trilhos e ordens de colunas e escolher o texto mais legível.
- Compreender confusão e difusão (Shannon) e por que a cifra produto resiste aos ataques que quebram cada parte isolada.
- Relacionar a cifra produto às rodadas do AES (SubBytes é confusão; ShiftRows e MixColumns são difusão).

## 2. Fundamentação

Na transposição as letras não mudam, apenas de lugar (cerca de trilhos e transposição colunar com palavra-chave). Como a frequência das letras permanece a do português, Eva reconhece a cifra e a quebra por anagramação, escolhendo a ordem que produz o texto mais legível. Combinar substituição (confusão) com transposição (difusão) resulta na cifra produto, a ideia por trás das cifras modernas.

**Artigo original.** A ideia de combinar substituição e transposição (confusão e difusão), base da cifra produto, vem de Shannon.

- Shannon, C. E. *Communication theory of secrecy systems*. Bell System Technical Journal, v. 28, n. 4, p. 656-715, out. 1949. [Acessar o artigo (Internet Archive)](https://archive.org/details/bstj28-4-656); [PDF hospedado pela Universidade de Virgínia](https://www.cs.virginia.edu/~evans/greatworks/shannon1949.pdf).

### 2.1 Diagramas da transposição e da cifra produto

Os diagramas abaixo mostram as cifras antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal e tenta reordenar o texto. Na transposição as letras não mudam, apenas de posição. O último diagrama é um fluxograma da transposição colunar.

#### 2.1.1 Transposição e a anagramação feita pela Eva (cerca de trilhos e transposição colunar)

Alice reordena as letras do texto: nos trilhos, escreve em zigue-zague e lê trilho a trilho; na transposição colunar, escreve em linhas sob uma palavra-chave e lê as colunas na ordem alfabética das letras da chave. As letras permanecem as mesmas, então a frequência continua a do português e Eva reconhece que se trata de uma transposição. Ela testa as ordens possíveis das colunas e escolhe a que produz o texto mais legível. Bob desfaz a reordenação com a chave.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Número de trilhos ou<br/>palavra-chave combinados
    A->>A: Reordena as letras<br/>do texto
    A->>E: Texto cifrado pelo canal
    Note over E: A frequência das letras<br/>é a do português
    E->>E: Reconhece uma transposição
    loop Para cada ordem candidata
        E->>E: Reordena e mede<br/>a legibilidade
    end
    Note over E: A ordem mais legível<br/>revela a chave
    E->>B: Texto cifrado segue a Bob
    B->>B: Desfaz a reordenação
```

*Figura 2.1.1 (sequência).* Transposição e a anagramação feita pela Eva.

#### 2.1.2 Cifra produto: substituição seguida de transposição (confusão e difusão)

Alice aplica primeiro uma substituição, que esconde a relação entre letra clara e letra cifrada (confusão), e depois uma transposição, que espalha a posição das letras (difusão). Eva, que sozinha quebraria cada etapa, enfrenta as duas ao mesmo tempo: a frequência das letras já não se parece com a do idioma e a ordem também foi embaralhada. Bob desfaz as etapas em ordem inversa. A repetição desse par de operações é a ideia por trás das cifras modernas, como o DES e o AES.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Chave de substituição<br/>e chave de transposição
    A->>A: Substitui as letras<br/>(confusão)
    A->>A: Reordena as letras<br/>(difusão)
    A->>E: Texto cifrado pelo canal
    Note over E: Frequências alteradas<br/>e ordem embaralhada
    E->>B: Texto cifrado segue a Bob
    B->>B: Desfaz a transposição
    B->>B: Desfaz a substituição
```

*Figura 2.1.2 (sequência).* Cifra produto: substituição seguida de transposição.

#### 2.1.3 Estrutura interna: transposição colunar com palavra-chave (fluxograma)

O texto é escrito em linhas, em uma grade com tantas colunas quanto letras da palavra-chave. As colunas são numeradas pela ordem alfabética das letras da chave e lidas nessa ordem para formar o texto cifrado. Para decifrar, Bob calcula o tamanho de cada coluna, preenche as colunas na ordem da chave e lê a grade por linhas.

```mermaid
flowchart TD
    T["Texto claro"] --> G["Escreve em linhas, com tantas colunas quantas as letras da chave"]
    K["Palavra-chave"] --> O["Numera as colunas pela ordem alfabética da chave"]
    G --> RD["Lê as colunas na ordem numerada"]
    O --> RD
    RD --> C["Texto cifrado"]
    C --> BD["Bob separa o texto em colunas pela mesma ordem"]
    BD --> BL["Lê a grade por linhas"]
    BL --> P["Texto claro recuperado"]
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: transposição colunar com palavra-chave.

### 2.2 O problema que a transposição resolve

Na substituição, as letras mudam, mas ficam no mesmo lugar. Na **transposição**, é o contrário: **as letras não mudam, apenas de posição**. O objetivo é esconder o sentido do texto desordenando as letras, mantendo-as intactas.

Esse é o lado da **difusão** de Shannon: espalhar a estrutura do texto claro por todo o texto cifrado. A substituição é o lado da **confusão**: esconder a relação entre a chave e o texto cifrado. A **cifra produto** aplica uma e depois a outra, e é a ideia que está por trás das cifras de bloco modernas.

A fraqueza da transposição pura é que **a contagem das letras não muda**: o texto cifrado tem exatamente as letras do texto claro, então a frequência é a do português, e Eva reconhece de imediato que a cifra é de transposição. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** Não há norma para essas cifras. A descrição segue o código do laboratório, e os livros de referência não foram consultados.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Cerca de trilhos | de 2 a 12 trilhos | o limite de 12 é didático; não pode haver mais trilhos que letras |
| Transposição colunar | palavra-chave com até 12 letras | cada letra define uma coluna; a ordem alfabética das letras define a ordem de leitura |
| Empate de letras na palavra-chave | desfeito da esquerda para a direita | por exemplo, as duas letras A de "ANA" |
| Cifra produto | substituição simples (26 letras) seguida de transposição colunar | a chave é o par formado pela permutação e pela palavra-chave |
| Dupla transposição | duas transposições colunares em sequência | função disponível no código |
| Espaço de chaves da cerca de trilhos | 11 valores (de 2 a 12 trilhos) | trivial |
| Espaço de chaves da transposição colunar | c! ordens de leitura para c colunas | por exemplo, 5! = 120, 8! = 40.320 |
| Ataque por anagramação | de 2 a 8 colunas | até 8! = 40.320 ordens por número de colunas |

### 2.4 O algoritmo

**Cerca de trilhos (*rail fence*).** O texto é escrito em **zigue-zague** sobre os trilhos, descendo e subindo, e lido trilho por trilho, de cima para baixo. O padrão se repete com período 2·(trilhos - 1).

**Exemplo (3 trilhos).** O texto WEAREDISCOVEREDFLEEATONCE é escrito assim:

| Trilho | Letras (nas posições do zigue-zague) |
| --- | --- |
| 0 | W, E, C, R, L, T, E |
| 1 | E, R, D, S, O, E, E, F, E, A, O, C |
| 2 | A, I, V, D, E, N |

A leitura trilho por trilho dá WECRLTEERDSOEEFEAOCAIVDEN.

**Transposição colunar com palavra-chave.** O texto é escrito em **linhas**, com uma coluna por letra da palavra-chave, e lido **coluna por coluna**, na ordem alfabética das letras da chave.

**Exemplo (palavra-chave CHAVE).** As cinco colunas são C, H, A, V, E. A ordem alfabética é A, C, E, H, V, ou seja, as colunas 2, 0, 4, 1 e 3 (contando de 0). O texto, em linhas de 5 letras, fica:

| C | H | A | V | E |
| --- | --- | --- | --- | --- |
| W | E | A | R | E |
| D | I | S | C | O |
| V | E | R | E | D |
| F | L | E | E | A |
| T | O | N | C | E |

A coluna A dá ASREN, a coluna C dá WDVFT, a coluna E dá EODAE, a coluna H dá EIELO e a coluna V dá RCEEC. O texto cifrado é ASRENWDVFTEODAEEIELORCEEC.

**Cifra produto.** Primeiro uma substituição simples (confusão), depois uma transposição colunar (difusão). Os ataques isolados falham: a anagramação depende de reconhecer texto legível, e a análise de frequência com bigramas depende de os pares de letras estarem na ordem certa. Cada cifra desfaz a premissa do ataque que quebra a outra.

**A criptoanálise de Eva** usa uma medida de **legibilidade**: a média do logaritmo da probabilidade dos pares de letras (bigramas) do português. O texto mais legível é o provável.

| Alvo | Método | Observação |
| --- | --- | --- |
| Cerca de trilhos | tenta de 2 a 12 trilhos e escolhe o texto mais legível | 11 candidatos |
| Transposição colunar | **anagramação**: para cada número de colunas de 2 a 8, testa todas as ordens de leitura e guarda a mais legível | quanto mais colunas, mais ordens |
| Cifra produto | os dois ataques anteriores, um de cada vez, **falham** | as letras foram trocadas e os pares foram embaralhados, então nenhum candidato fica legível |

O laboratório também mostra a **impressão digital** da cifra: o índice de coincidência (IC), a correlação de Pearson entre o histograma das letras e o do português e a legibilidade dos pares. Em uma transposição, as letras continuam as mesmas, então o histograma e o IC são os do português, mas os pares ficam embaralhados e a legibilidade cai.

### 2.5 O formato dos dados

Essas cifras não definem formato de mensagem nem campos em bits. As estruturas de dados são os **trilhos** (a posição de cada letra no zigue-zague) e a **grade de escrita** da transposição colunar, que as tabelas acima mostram. O laboratório apresenta a cifragem e a decifragem passo a passo, a impressão digital da cifra e o ataque de Eva.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar só transposição | Eva reconhece a cifra pela frequência e tenta as ordens | as letras são as do texto claro | combinar com substituição (cifra produto) | laboratório |
| Cerca de trilhos com poucos trilhos | só 11 chaves possíveis | o espaço de chaves é minúsculo | nenhuma: a cerca de trilhos é só didática | laboratório |
| Palavra-chave curta na colunar | poucas ordens de leitura | c! cresce devagar para c pequeno | chave longa; ainda assim a transposição colunar sozinha é fraca | laboratório |
| Palavra-chave com letras repetidas | o desempate pela posição reduz as ordens distintas | letras iguais empatam na ordem | letras distintas na palavra-chave | laboratório |
| Texto que não preenche a última linha | a última linha é incompleta e as colunas têm tamanhos diferentes | o texto não é múltiplo do número de colunas | o laboratório calcula o tamanho de cada coluna; o ataque tolera deslocamento de até 3 letras | laboratório (função `percentAligned`) |
| Achar que a cifra produto é segura | é só uma cifra de ensino, sem a estrutura das cifras modernas | as duas cifras são clássicas | cifras modernas, com várias rodadas de confusão e difusão | laboratório |
| Confiar na integridade | Bob decifra o texto adulterado sem perceber | cifras clássicas não detectam alteração | autenticação (laboratório de hash e HMAC) | laboratório (Eva altera uma letra) |

### 2.7 O que cada parte do laboratório mostra

- **Alice, Bob e Eva:** Alice cifra por trilhos, por colunas ou pela cifra produto, Bob desfaz a cifra, e Eva examina a estatística das letras e dos pares (a impressão digital), tenta o ataque que cabe ao modo escolhido e mostra se quebrou. Em cada modo, Eva também pode alterar uma letra do texto cifrado.

Cenários recomendados, nesta ordem:

1. **Cerca de trilhos, 4 trilhos:** veja o zigue-zague e a leitura por trilho. Eva testa de 2 a 12 trilhos.
2. **Transposição colunar, palavra-chave CHAVE:** veja a grade de escrita e a ordem de leitura. Eva usa a anagramação.
3. **Cifra produto, chave QWERTY… e palavra-chave CHAVE:** compare a impressão digital com a da transposição pura e veja os ataques isolados falharem.

### 2.8 Limites do modelo

- São cifras históricas e não oferecem segurança.
- A anagramação cobre de 2 a 8 colunas, e a legibilidade é medida por pares de letras de um corpus pequeno em português. Textos curtos podem enganar o ataque.
- Com a última linha incompleta, o texto mais legível pode ser o original deslocado de uma ou mais letras; o laboratório ainda conta isso como quebra.
- O alfabeto é o de 26 letras, e o texto é normalizado (sem acentos, espaços e pontuação).
- Shannon (1949), os livros de referência e o uso histórico da dupla transposição não foram conferidos em fonte primária.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (segredo); Mensagem m (texto claro); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (segredo); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro) |
| Eva | Criptoanalista (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); Impressão digital estatística (parâmetro público); Chave deduzida por Eva (segredo); Texto deduzido por Eva (texto claro); Cifra alterada C' (enviada a Bob) (texto cifrado) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-cerca-de-trilhos): Cerca de trilhos
- [Figura 5.1.2](#512-transposição-colunar): Transposição colunar
- [Figura 5.1.3](#513-cifra-produto-substituição-e-transposição): Cifra produto (substituição e transposição)

## 5. Cenários

### 5.1 Alice, Bob e Eva

#### 5.1.1 Cerca de trilhos

**Entradas usadas:** 4 trilhos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.1 (sequência).* Cerca de trilhos: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização do texto em letras de A a Z. |
| 3 | Alice cifra com a cerca de trilhos | Cifragem por cerca de trilhos de 388 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva examina a estatística das letras e dos pares | Cálculo do IC, da correlação do histograma e da legibilidade. |
| 6 | Eva testa todos os números de trilhos | Decifragem com 2 a 12 trilhos e escolha do texto mais legível. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob desfaz a cifra | Decifragem. |
| 9 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva reconheceu a transposição pela estatística (as letras estão intactas) e testou de 2 a 12 trilhos: o mais legível foi 4, e recuperou 100% da mensagem. Poucos trilhos significam um espaço de chaves minúsculo.

#### 5.1.2 Transposição colunar

**Entradas usadas:** palavra-chave CHAVE.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.2 (sequência).* Transposição colunar: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização do texto em letras de A a Z. |
| 3 | Alice cifra com a transposição colunar | Cifragem por transposição colunar de 388 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva examina a estatística das letras e dos pares | Cálculo do IC, da correlação do histograma e da legibilidade. |
| 6 | Eva testa todas as ordens de colunas (anagramação) | Decifragem com todas as ordens de colunas e escolha do texto mais legível. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob desfaz a cifra | Decifragem. |
| 9 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva reconheceu a transposição pela estatística e tentou todas as ordens de colunas para 2 a 8 colunas, escolhendo o texto mais legível: 5 colunas, 100% da mensagem. A palavra-chave só precisa ser deduzida como ordem das colunas.

#### 5.1.3 Cifra produto (substituição e transposição)

**Entradas usadas:** chave QWERTY… e palavra-chave CHAVE.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.3 (sequência).* Cifra produto (substituição e transposição): 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização do texto em letras de A a Z. |
| 3 | Alice cifra com a cifra produto | Cifragem por cifra produto de 388 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva examina a estatística das letras e dos pares | Cálculo do IC, da correlação do histograma e da legibilidade. |
| 6 | Eva aplica os dois ataques isolados à cifra produto | Anagramação e quebra por frequência e bigramas contra a cifra produto. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob desfaz a cifra | Decifragem. |
| 9 | Os ataques isolados falham contra a cifra produto | Avaliação do resultado. |

**Veredito do cenário:** Os ataques que quebram cada cifra sozinha (100% e 99%) recuperaram só 5% e 9% contra o produto: a substituição esconde as letras (confusão) e a transposição desfaz os pares de letras de que o ataque por bigramas depende (difusão). Cada cifra anula o ataque da outra. Ataques conjuntos existem e quebraram cifras produto históricas (a ADFGVX alemã, de 1918, foi quebrada pelo francês Georges Painvin), mas exigem mais texto e trabalho.

## 6. Perguntas de fixação

1. Cifre "WEAREDISCOVEREDFLEEATONCE" com a cerca de trilhos de 3 trilhos.

   **Resposta.** A escrita em zigue-zague coloca as letras nos trilhos 1, 2, 3, 2, 1, 2, 3, ... Lendo trilho por trilho: trilho 1 = WECRLTE, trilho 2 = ERDSOEEFEAOC, trilho 3 = AIVDEN. A cifra é "WECRLTEERDSOEEFEAOCAIVDEN".

2. Por que o índice de coincidência de uma cifra de transposição é igual ao do texto claro?

   **Resposta.** Porque a transposição só reordena as letras: a contagem de cada letra não muda, e o IC depende apenas dessas contagens. Por isso o histograma da cifra acompanha o do português, e Eva reconhece de imediato que se trata de transposição. O que se perde são os pares de letras vizinhas, e é isso que ela explora.

3. Como Eva quebra a transposição colunar de poucas colunas?

   **Resposta.** Por anagramação: para cada número de colunas testa todas as ordens de leitura (c! permutações) e escolhe a que dá o texto mais legível, medido pela probabilidade dos pares de letras. Com 8 colunas são 40.320 ordens, trivial para um computador. A palavra-chave não precisa ser descoberta como palavra, apenas a ordem das colunas.

4. Aumentar o número de colunas torna a transposição segura?

   **Resposta.** Não por si só. O espaço de chaves cresce como c! (12! ≈ 4,8 × 10⁸), mas a busca local (trocar colunas e manter o que melhora a legibilidade) e a análise de pares de colunas quebram chaves maiores sem testar todas. A dupla transposição, usada até a Segunda Guerra, dificulta mais, mas ainda é cifra clássica.

5. O que são confusão e difusão, e como a cifra produto as combina?

   **Resposta.** Shannon (1949) chamou de confusão a relação complexa entre chave e cifra (a substituição esconde as letras) e de difusão o espalhamento da estrutura do texto claro (a transposição desfaz os pares de letras). A cifra produto aplica as duas em sequência: a anagramação falha porque as letras já estão trocadas, e a análise de frequência com bigramas falha porque os pares estão embaralhados.

6. A cifra produto de substituição e transposição é segura?

   **Resposta.** Não. Resiste aos ataques isolados, mas existem ataques conjuntos: por exemplo, pares de letras repetidos são invariantes à substituição e revelam a estrutura da transposição. A ADFGVX alemã (1918), que combinava um quadrado de Polybius com transposição colunar, foi quebrada por Georges Painvin. A lição moderna é a do AES: muitas rodadas de confusão e difusão com chaves fortes e análise pública.

## 7. Limitações e cuidados

- Cifras históricas: não oferecem segurança.
- A anagramação cobre de 2 a 8 colunas e a legibilidade é medida por bigramas do português.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ADFGVX** | letras A, D, F, G, V e X (nome da cifra alemã de 1918) | cifra produto que combinava um quadrado de substituição com uma transposição, quebrada em 1918 |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **DES** | Data Encryption Standard, padrão de criptografia de dados | cifra de bloco de 64 bits com chave efetiva de 56 bits, padronizada em 1977 e hoje obsoleta |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **IC** | Índice de Coincidência (Index of Coincidence) | probabilidade de duas letras sorteadas do texto serem iguais; distingue um texto de substituição simples de um polialfabético |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |

