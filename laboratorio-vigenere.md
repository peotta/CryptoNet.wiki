# Vigenère, Kasiski e índice de coincidência

Cifra polialfabética, tabela de Vigenère e como Eva descobre o tamanho e as letras da chave por Kasiski, IC e frequência por coluna.

- **Categoria:** Criptografia Clássica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/vigenere>
- **Motor:** didático (cifra polialfabética)
- **Código-fonte:** `src/labs/vigenere/` (interface e fluxos) e `src/crypto/vigenere.ts` (operações)
- **Padrões e referências:** Teste de Kasiski (1863) e índice de coincidência de Friedman; Livro de referência: Stallings, *Cryptography and Network Security*, cap. 3.

## 1. Objetivos de aprendizagem

- Cifrar e decifrar com a Vigenère, somando a cada letra a letra da chave na posição i mod m (módulo 26).
- Usar a tabela de Vigenère e explicar por que a cifra é polialfabética.
- Explicar por que o índice de coincidência do texto inteiro cai e por que o IC de cada coluna não.
- Aplicar o teste de Kasiski e o IC médio por tamanho de chave para descobrir o tamanho da chave.
- Deduzir a chave por análise de frequência de cada coluna, reduzindo a Vigenère a vários Césares.
- Relacionar o tamanho da chave e do texto ao sucesso da criptoanálise.

## 2. Fundamentação

A cifra de Vigenère usa uma palavra como chave e aplica um César diferente a cada posição, o que achata as frequências. Eva descobre o tamanho da chave pela repetição de trechos (Kasiski) e pelo índice de coincidência por tamanho candidato, e então resolve cada coluna como um César.

**Artigos originais.**

- Vigenère, B. de. *Traicté des chiffres, ou secretes manieres d'escrire*. Paris: Abel L'Angelier, 1586. [Registro bibliográfico (Universidade de Liège)](https://hdl.handle.net/2268.1/9711).
- Kasiski, F. W. *Die Geheimschriften und die Dechiffrir-Kunst*. Berlim: E. S. Mittler und Sohn, 1863. [Acessar o livro (Google Livros)](https://books.google.com/books?id=fB5dAAAAcAAJ).
- Friedman, W. F. *The Index of Coincidence and Its Applications in Cryptography*. Geneva, Illinois: Riverbank Laboratories, Publicação n. 22, 1922.

### 2.1 Diagramas do Vigenère e do ataque de Kasiski

Os diagramas abaixo mostram a cifra e o ataque antes dos cenários executados da seção 5. Alice cifra, Bob decifra e Eva observa o canal. A **chave** é uma palavra de n letras que se repete ao longo do texto. O último diagrama é um fluxograma do ataque.

#### 2.1.1 Cifragem de Vigenère com uma palavra-chave (César variável)

Alice e Bob combinam uma palavra-chave. A i-ésima letra do texto claro é deslocada pela letra da chave na posição i módulo n, de modo que a mesma letra clara vira letras cifradas diferentes e as frequências ficam achatadas. Bob desfaz o deslocamento com a mesma chave. Como a chave se repete, a cifra é, em cada coluna, um César, e é essa regularidade que Eva explora.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Palavra-chave de n<br/>letras combinada antes
    A->>A: Ci = (Pi + K(i mod n)) mod 26
    A->>E: Texto cifrado pelo canal
    Note over E: Eva intercepta<br/>o texto cifrado
    E->>B: Texto cifrado segue a Bob
    B->>B: Pi = (Ci - K(i mod n)) mod 26
```

*Figura 2.1.1 (sequência).* Cifragem de Vigenère com uma palavra-chave.

#### 2.1.2 Eva descobre o tamanho da chave e resolve cada coluna (Kasiski e índice de coincidência)

Trechos repetidos no texto claro que caem na mesma posição da chave produzem trechos repetidos na cifra: a distância entre eles é múltiplo do tamanho da chave (teste de Kasiski). Eva confirma o tamanho pelo índice de coincidência calculado para cada tamanho candidato, que sobe ao valor do idioma quando o candidato é correto. Conhecido o tamanho n, ela separa o texto em n colunas, cada uma cifrada por um César, e resolve cada coluna por análise de frequências.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>E: Texto cifrado pelo canal
    E->>E: Procura trechos repetidos<br/>e mede as distâncias
    Note over E: O tamanho da chave<br/>divide as distâncias
    loop Para cada tamanho n candidato
        E->>E: Separa em n colunas<br/>e calcula o índice<br/>de coincidência
    end
    E->>E: Resolve cada coluna<br/>como um César
    Note over E: Eva obtém a palavra-chave<br/>e lê o texto
    E->>B: Texto cifrado segue a Bob
```

*Figura 2.1.2 (sequência).* Eva descobre o tamanho da chave e resolve cada coluna.

#### 2.1.3 Estrutura interna: do tamanho da chave à palavra-chave (fluxograma)

O ataque tem duas fases: descobrir o tamanho da chave (Kasiski e índice de coincidência) e, com o tamanho conhecido, quebrar cada coluna como um César, o que recai na análise de frequências ou no teste χ² das 26 letras possíveis para cada posição da chave.

```mermaid
flowchart TD
    T["Texto cifrado"] --> K["Kasiski: distâncias entre trechos repetidos"]
    K --> C["Candidatos a tamanho: divisores comuns"]
    C --> IC["Índice de coincidência por tamanho candidato"]
    IC --> N["Escolhe o tamanho n da chave"]
    N --> S["Separa o texto em n colunas"]
    S --> Q["Para cada coluna: testa as 26 letras de chave com χ²"]
    Q --> W["Junta as n letras: palavra-chave"]
    W --> D["Decifra o texto inteiro"]
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: do tamanho da chave à palavra-chave.

### 2.2 O problema que a cifra de Vigenère resolve (e por que também caiu)

Na substituição simples, a frequência das letras do português aparece intacta no texto cifrado. A **cifra de Vigenère** tenta **achatar** essas frequências: em vez de um único alfabeto, usa **vários**. A chave é uma palavra, e cada letra da chave define um César diferente, aplicado em revezamento. A mesma letra clara vira letras cifradas diferentes, conforme a posição.

O ganho é real: a análise de frequência simples deixa de funcionar sobre o texto inteiro. Mas o revezamento é **periódico**. Se Eva descobrir o tamanho da chave, o texto se divide em colunas, e cada coluna é um César, que ela já sabe quebrar. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** Não há norma para essa cifra. A descrição segue o código do laboratório, e os livros de referência não foram consultados.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Alfabeto | 26 letras, de A a Z | sem acentos, números nem pontuação |
| Chave | palavra de 1 a 20 letras | no laboratório, o tamanho máximo é 20 |
| Espaço de chaves | 26^m para uma chave de m letras | por exemplo, 26^7 = 8.031.810.176 para m = 7 |
| Chave com m = 1 | equivale ao César | |
| Período da chave | o menor tamanho que, repetido, reproduz a chave | "ABAB" tem período 2, e o laboratório usa o período mínimo |
| Índice de coincidência do português | 0,0745 (valor do laboratório) | |
| Índice de coincidência de um texto aleatório | 1/26 ≈ 0,0385 | |
| Repetições do Kasiski | trechos de 3 letras ou mais | o laboratório começa em 3 letras |

### 2.4 O algoritmo

**Cifrar.** A letra P na posição i é cifrada com a letra K_(i mod m) da chave: C = (P + K) mod 26. **Decifrar** é P = (C - K) mod 26.

**Exemplo.** Com a chave LEMON, o texto ATTACKATDAWN vira LXFOPVEFRNHR. As cinco primeiras letras usam L, E, M, O e N, e a chave recomeça em seguida. Note que as duas letras A de ATTACK viram letras diferentes (L e O), e que o T repetido vira X e F. Com a chave SEGREDO, o texto ATAQUE do laboratório vira SXGHYH.

**A criptoanálise de Eva** descobre primeiro o tamanho m da chave e depois cada letra:

| Passo | Método | O que faz |
| --- | --- | --- |
| 1. Tamanho da chave (repetições) | **teste de Kasiski** | procura trechos repetidos no texto cifrado; a distância entre repetições costuma ser múltipla do tamanho da chave |
| 2. Tamanho da chave (estatística) | **índice de coincidência por tamanho candidato** | para cada m, divide o texto em m colunas e calcula o IC médio; o IC sobe para perto do português quando m é o tamanho verdadeiro (ou um múltiplo dele) |
| 3. Estimativa de Friedman | IC do texto inteiro | dá uma estimativa do tamanho da chave a partir de um único número |
| 4. Letras da chave | análise de frequência por coluna | cada coluna foi cifrada por um César com uma única letra da chave; o deslocamento de menor χ² é essa letra |
| 5. Texto claro | decifrar com a chave encontrada | |

O laboratório escolhe o **menor m** cujo IC médio fica próximo do máximo, porque os múltiplos do tamanho verdadeiro também têm IC alto.

**Por que o Kasiski funciona.** Se o mesmo trecho do texto claro cai na mesma posição da chave em duas ocorrências, ele gera o mesmo trecho cifrado. A distância entre as duas é então um múltiplo do tamanho da chave. Eva reúne essas distâncias e vê qual divisor aparece mais.

### 2.5 O formato dos dados

A cifra de Vigenère não define formato de mensagem nem campos em bits. O laboratório mostra a cifragem e a decifragem passo a passo e, em duas etapas, a criptoanálise de Eva: o **tamanho da chave** (Kasiski e IC por coluna) e a **chave letra a letra** (frequência de cada coluna). Em um cenário, Eva também **altera uma letra** do texto cifrado, e a cifra não detecta a alteração.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Chave curta em um texto longo | Eva acha o tamanho da chave e quebra cada coluna | a chave se repete muitas vezes | chave tão longa quanto a mensagem e usada uma só vez é o one-time pad (laboratório correspondente) | laboratório |
| Reutilizar a mesma chave em muitas mensagens | mais texto cifrado com o mesmo período | a periodicidade é a fraqueza | trocar a chave; ainda assim, a cifra é fraca | laboratório |
| Escolher uma chave com repetição interna ("ABAB") | o tamanho efetivo é menor que o aparente | o período mínimo é 2, não 4 | o laboratório calcula o período mínimo da chave | laboratório |
| Escolher uma palavra comum como chave | Eva pode testar um dicionário | o espaço efetivo de palavras é pequeno | chave aleatória; aqui o laboratório usa a palavra só para fins didáticos | laboratório |
| Texto curto | o IC e o Kasiski ficam pouco confiáveis | poucas repetições e colunas pequenas demais | nesse caso, a estatística do ataque falha, e não a cifra se torna forte | laboratório |
| Achar que múltiplas letras de chave fazem a cifra segura | o ataque é só mais trabalhoso | cada coluna continua sendo um César | usar uma cifra moderna | laboratório |

### 2.7 O que cada parte do laboratório mostra

- **Alice, Bob e Eva:** Alice cifra com a chave SEGREDO, Bob decifra e Eva só vê o texto cifrado. Eva calcula as repetições do Kasiski, o IC por tamanho candidato e a estimativa de Friedman, escolhe o tamanho da chave, recupera cada letra por frequência e decifra.

Cenário recomendado: **Vigenère e criptoanálise de Eva**, com a chave SEGREDO.

1. Veja as repetições do Kasiski e os divisores das distâncias.
2. Compare o IC por tamanho de chave: ele sobe em 7 e nos seus múltiplos.
3. Veja as letras recuperadas coluna a coluna e confira que a chave achada é SEGREDO.

### 2.8 Limites do modelo

- É uma cifra histórica e não oferece segurança.
- A chave tem de 1 a 20 letras, e o texto é normalizado (26 letras, sem acentos).
- Textos curtos tornam o ataque estatístico pouco confiável.
- A estimativa de Friedman e o teste de Kasiski são aproximações: o laboratório confere o resultado com o IC médio por coluna.
- Kasiski (1863), Friedman e os livros de referência não foram conferidos em fonte primária.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave K (palavra) (segredo); Mensagem m (texto claro); Cifra C (texto cifrado) |
| Bob | Destinatário | Chave K (palavra) (segredo); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro) |
| Eva | Criptoanalista (observa e, se puder, altera o canal) | Cifra observada ou capturada (texto cifrado); Tamanho da chave deduzido (parâmetro público); Chave deduzida por Eva (segredo); Texto deduzido por Eva (texto claro); Cifra alterada C' (enviada a Bob) (texto cifrado) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-vigenère-e-criptoanálise-de-eva): Vigenère e criptoanálise de Eva

## 5. Cenários

### 5.1 Alice, Bob e Eva

#### 5.1.1 Vigenère e criptoanálise de Eva

**Entradas usadas:** chave SEGREDO.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.1 (sequência).* Vigenère e criptoanálise de Eva: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob combinam a chave | Nenhum cálculo: a chave já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização do texto em letras de A a Z. |
| 3 | Alice cifra com a Vigenère | Cifragem Vigenère de 388 letras com chave de 7 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra pelo canal público. |
| 5 | Eva descobre o tamanho da chave | Teste de Kasiski e IC médio das colunas para m = 1, 2, 3, ... |
| 6 | Eva deduz a chave coluna a coluna | Análise de frequência de 7 colunas. |
| 7 | Bob recebe a cifra | Recepção da mensagem cifrada. |
| 8 | Bob decifra com a chave K | Decifragem Vigenère. |
| 9 | A cifra foi quebrada por Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva descobriu o tamanho da chave (m = 7) e a própria chave (SEGREDO) e leu 100,0% da mensagem, sem conhecê-la. A Vigenère esconde a frequência das letras, mas não a periodicidade da chave.

## 6. Perguntas de fixação

1. Cifre "ATTACKATDAWN" com a chave LEMON. Qual é a cifra?

   **Resposta.** A chave se repete: LEMONLEMONLE. Somando letra a letra, módulo 26: A+L = L, T+E = X, T+M = F, A+O = O, C+N = P, K+L = V, e assim por diante. O resultado é "LXFOPVEFRNHR".

2. Por que a Vigenère resiste à análise de frequência simples, que quebra a substituição?

   **Resposta.** Porque a mesma letra clara vira letras cifradas diferentes, conforme a posição (cada letra da chave usa um alfabeto). O histograma da cifra fica quase plano e o IC do texto inteiro cai para perto de 0,04, escondendo a frequência do idioma.

3. Como o teste de Kasiski revela o tamanho da chave?

   **Resposta.** Se um trecho de texto claro se repete a uma distância que é múltiplo do tamanho m da chave, ele é cifrado do mesmo jeito nas duas vezes e a cifra repete a sequência. As distâncias entre repetições são múltiplos de m; o fator comum a muitas delas é candidato a m. Divisores pequenos (2, 3...) também aparecem, por isso o Kasiski sozinho pode ser ambíguo.

4. Por que o IC médio das colunas tem um pico no tamanho correto da chave (e em seus múltiplos)?

   **Resposta.** Com o tamanho certo, cada coluna foi cifrada por uma única letra da chave, isto é, é um César: tem o mesmo IC do português (cerca de 0,074). Com um tamanho errado, cada coluna mistura letras cifradas por chaves diferentes e o IC cai para perto de 0,04. Múltiplos do tamanho certo também separam colunas de uma única letra de chave; o menor deles é o tamanho da chave.

5. Depois de saber o tamanho da chave, como Eva encontra as letras da chave?

   **Resposta.** Separa o texto em m colunas. Cada coluna é um César com um deslocamento desconhecido; testando os 26 deslocamentos e escolhendo o que deixa a coluna mais parecida com português (menor χ²), obtém a letra da chave daquela coluna. A Vigenère se reduz, assim, a m cifras de César.

6. Por que uma chave tão longa quanto a mensagem, usada uma única vez, muda tudo?

   **Resposta.** Se a chave é aleatória, tão longa quanto o texto e nunca reutilizada, não há repetição para o Kasiski nem colunas para a frequência: é o one-time pad, que tem sigilo perfeito (Shannon). Chaves curtas e repetidas, como na Vigenère, deixam a periodicidade, e é ela que Eva explora.

## 7. Limitações e cuidados

- Cifra histórica: não oferece segurança.
- A chave tem de 1 a 20 letras; textos curtos tornam o ataque estatístico pouco confiável.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **IC** | Índice de Coincidência (Index of Coincidence) | probabilidade de duas letras sorteadas do texto serem iguais; distingue um texto de substituição simples de um polialfabético |

