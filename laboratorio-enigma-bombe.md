# Enigma, fase 2: a Bombe

O ataque de Turing e Welchman: menu do texto provável, hipótese de plugue, propagação, contradição e paradas falsas, com Alice, Bob e Eva.

- **Categoria:** Criptografia Clássica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/enigma-bombe>
- **Motor:** didático (Bombe de Turing e Welchman)
- **Código-fonte:** `src/labs/enigma-bombe/` (interface e fluxos) e `src/crypto/bombe.ts` (operações)
- **Padrões e referências:** Turing e Welchman (Bletchley Park): a Bombe e o painel diagonal; Enigma I: rotores I a V, refletor B.

## 1. Objetivos de aprendizagem

- Montar o menu de um texto provável (crib): o grafo que liga a letra suposta à letra cifrada em cada tecla.
- Explicar a hipótese de plugue e a propagação de consequências, e reconhecer uma contradição (uma letra com dois plugues).
- Acompanhar passo a passo a propagação em uma posição inicial e ver por que a posição errada leva a contradição.
- Relacionar o número de laços do menu ao número de paradas falsas, e entender por que menus sem laços não funcionam.
- Reconhecer paradas verdadeiras e falsas e completar o painel de plugues pela legibilidade do texto.
- Comparar o custo da Bombe (17.576 posições por ordem de rotores) com a força bruta sobre o espaço de chaves inteiro.

## 2. Fundamentação

A Bombe testa as 17.576 posições iniciais dos rotores contra um texto provável. O menu liga as letras do texto claro às da cifra; uma hipótese de plugue para a letra de teste se propaga pelos laços do menu, e uma contradição elimina a posição. As posições que sobrevivem (paradas) são verificadas, e as paradas falsas são descartadas pelos laços.

**Documento histórico e artigo original.**

- Turing, A. M. *Mathematical theory of ENIGMA machine* (o "Prof's Book", ou *Treatise on the Enigma*), c. 1939-1942. The National Archives, Reino Unido, HW 25/3. [Registro no catálogo do National Archives](https://beta.nationalarchives.gov.uk/catalogue/id/C6136633).
- Rejewski, M. *An application of the theory of permutations in breaking the Enigma cipher*. Applicationes Mathematicae, v. 16, n. 4, p. 543-559, 1980. [Acessar o artigo (PDF digitalizado, Crypto Cellar)](https://cryptocellar.org/enigma/files/rew80.pdf); [DOI 10.4064/am-16-4-543-559](https://doi.org/10.4064/am-16-4-543-559).

### 2.1 Diagramas da Bombe

Os diagramas abaixo mostram a Bombe antes dos cenários executados da seção 5. Alice cifra com a Enigma, Bob decifra e Eva observa o canal e tenta recuperar a posição dos rotores. A **Bombe** é a máquina eletromecânica que testa, para um texto provável, todas as posições iniciais dos rotores. O último diagrama é um fluxograma do procedimento.

#### 2.1.1 Do texto provável ao menu (menu da Bombe)

Eva alinha um texto provável (crib) com a cifra, em uma posição que a regra da letra que nunca vira ela mesma não descartou. Cada par de letras (claro, cifra) em uma posição da mensagem é uma ligação entre duas letras do alfabeto, associada ao avanço dos rotores naquele ponto. O conjunto dessas ligações é o menu, um grafo cujos laços, quando existem, são o que permite à Bombe encontrar contradições. Menus com mais laços eliminam mais posições falsas.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>E: Mensagem cifrada pelo rádio
    Note over E: Eva supõe um trecho<br/>conhecido (crib)
    E->>E: Alinha o crib com a cifra
    E->>E: Descarta alinhamentos em<br/>que uma letra se cifra<br/>nela mesma
    E->>E: Liga a letra clara à letra<br/>cifrada em cada posição
    Note over E: As ligações formam<br/>o menu, com laços
    E->>B: Mensagem cifrada segue a Bob
```

*Figura 2.1.1 (sequência).* Do texto provável ao menu.

#### 2.1.2 Propagação, contradição e paradas (teste das 17.576 posições)

Para cada uma das 17.576 posições iniciais dos rotores, a Bombe adota uma hipótese sobre o plugue de uma letra de teste e a propaga pelas ligações do menu. Se em algum ponto a hipótese gera uma contradição (a mesma letra ligada a duas letras diferentes), a posição é eliminada. As posições em que não há contradição são paradas: elas são verificadas por Eva, e as paradas falsas são descartadas pelos laços do menu. A posição que resiste revela a configuração dos rotores e, com ela, Eva decifra a mensagem.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>E: Mensagem cifrada pelo rádio
    loop Para cada posição inicial dos rotores
        E->>E: Supõe o plugue de<br/>uma letra de teste
        E->>E: Propaga pelos laços<br/>do menu
        E->>E: Há contradição?<br/>Se sim, elimina a posição
    end
    Note over E: As posições sem contradição<br/>são as paradas
    E->>E: Verifica as paradas<br/>e descarta as falsas
    Note over E: A posição restante revela<br/>a configuração dos rotores
    E->>B: Mensagem cifrada segue a Bob
```

*Figura 2.1.2 (sequência).* Propagação, contradição e paradas.

#### 2.1.3 Estrutura interna: o procedimento da Bombe (fluxograma)

O procedimento começa pelo texto provável e pelo menu, percorre as posições dos rotores e, em cada uma, propaga a hipótese do plugue pelo menu até encontrar uma contradição ou esgotar os laços. As paradas passam por uma verificação final: a configuração candidata decifra a mensagem e o resultado é conferido com o texto esperado.

```mermaid
flowchart TD
    CR["Texto provável alinhado com a cifra"] --> MN["Monta o menu de ligações entre letras"]
    MN --> PO["Escolhe uma posição inicial dos rotores"]
    PO --> HP["Hipótese de plugue para a letra de teste"]
    HP --> PR["Propaga a hipótese pelos laços do menu"]
    PR --> CT{"Contradição?"}
    CT -->|"sim"| EL["Elimina a posição"]
    EL --> PX{"Há outra posição?"}
    CT -->|"não"| PA["Parada: posição candidata"]
    PA --> VF["Verifica a parada: decifra e confere com o texto esperado"]
    VF --> OK{"Confere?"}
    OK -->|"sim"| FIM["Configuração dos rotores encontrada"]
    OK -->|"não"| PX
    PX -->|"sim"| PO
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: o procedimento da Bombe.

### 2.2 O problema que a Bombe resolve

A Enigma tem cerca de 1,59 × 10²⁰ chaves (sem contar os anéis), e Eva não consegue testá-las uma a uma. A **Bombe** reduz o problema com duas ideias:

1. **Separar o painel de plugues do resto.** O painel só troca letras de forma fixa, e a Bombe testa os rotores sem conhecer os plugues.
2. **Usar um texto provável (*crib*) e as contradições.** Se Eva supõe que uma palavra aparece em certa posição da mensagem, ela sabe que letra clara corresponde a cada letra cifrada. Essas ligações formam um **grafo** (o *menu*), e as **consequências** de uma hipótese de plugue se propagam por ele. Uma contradição **elimina** a posição dos rotores.

Isso corta as 17.576 posições iniciais dos rotores para um punhado de **paradas**, que Eva verifica uma a uma. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** Não há norma para a Bombe. A descrição segue o código do laboratório. O funcionamento da máquina física e do painel diagonal, e a história do ataque, não foram conferidos contra uma fonte primária.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Posições iniciais testadas | 26³ = 17.576 | todas as posições dos três rotores |
| Hipóteses de plugue por posição | 26 | uma para cada letra a que a letra de teste pode estar ligada |
| Texto provável | no mínimo 3 letras | o laboratório recusa um texto provável menor |
| Menu | uma aresta por tecla do texto provável | liga a letra clara à letra cifrada |
| Letra de teste | a letra do maior componente do menu, com mais ligações | a hipótese de plugue é feita nela |
| Paradas verificadas | até 60 | acima disso, o menu é fraco demais e o laboratório não verifica |
| Dados que Eva supõe conhecer | ordem dos rotores, refletor e anéis | ela procura as posições iniciais e o painel de plugues |

### 2.4 O algoritmo

| Passo | O que acontece |
| --- | --- |
| 1. Alinhar o texto provável | Eva escolhe uma posição da mensagem em que supõe que o texto provável aparece e confere que nenhuma letra coincide com a cifrada (a Enigma nunca cifra uma letra nela mesma) |
| 2. Montar o menu | uma aresta liga cada letra do texto provável à letra cifrada da mesma tecla, e guarda o número da tecla |
| 3. Contar componentes e laços | laços = arestas - letras + componentes; os laços reforçam as contradições |
| 4. Escolher a letra de teste | a de maior componente e maior grau |
| 5. Para cada posição inicial e cada hipótese | calcula a permutação do núcleo (rotores e refletor, sem plugues) de cada tecla do menu e **propaga** a hipótese |
| 6. Propagar | se a letra a está ligada a y no painel e a tecla k liga a a b, então b está ligada a E_k(y); o painel é simétrico, e se a está ligada a y, então y está ligada a a |
| 7. Contradição | uma letra com dois plugues diferentes elimina a hipótese; se as 26 hipóteses falham, a posição é eliminada |
| 8. Verificar as paradas | decifra com a posição e o painel deduzidos, completa o painel e mede a legibilidade do texto |

**O que é uma parada.** É uma posição em que **pelo menos uma** das 26 hipóteses de plugue não levou a contradição. Há **paradas verdadeiras** (a posição certa) e **falsas**, que a verificação de legibilidade descarta.

**Por que os laços importam.** Cada laço do menu fecha um caminho: a consequência de uma hipótese volta a uma letra já deduzida e pode contradizê-la. Com poucos laços, há menos oportunidades de contradição, e sobram mais paradas falsas.

**O resultado no cenário do laboratório.** Com os rotores I, II e III, refletor B, anéis AAA, 10 plugues, posições iniciais QDV e o texto provável RELATORIODOTEMPO no início da mensagem, o laboratório obtém:

| Medida | Valor |
| --- | --- |
| Arestas do menu | 16 (uma por letra do texto provável) |
| Componentes e laços do menu | 2 componentes e 2 laços |
| Letra de teste | E |
| Posições eliminadas por contradição | 17.575 de 17.576 |
| Paradas | 1, na posição QDV |
| Painel recuperado | AV BS CG DL FU HZ IN KM OW RX |

### 2.5 O formato dos dados

A Bombe não define formato de mensagem nem campos em bits. Os dados são o **menu** (as arestas letra clara, letra cifrada e número da tecla), a **permutação do núcleo** em cada tecla e a **lista de paradas** (posição, plugues deduzidos e letras sem plugue). O laboratório apresenta a configuração do dia, a cifragem na Enigma, o menu, a propagação e as paradas.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar texto previsível nas mensagens | Eva escolhe um texto provável e monta o menu | a Bombe precisa de um texto provável certo | variar o texto e evitar fórmulas fixas | laboratório |
| Texto provável alinhado errado | nenhuma parada, ou paradas falsas | o menu liga letras que não correspondem | testar outras posições; o laboratório recusa o alinhamento em que uma letra coincide com a cifrada | laboratório (função `bombeMenu`) |
| Texto provável curto ou com poucos laços | muitas paradas falsas | o menu fraco não gera contradições | texto provável mais longo; acima de 60 paradas o laboratório não verifica | laboratório (`MAX_VERIFIED_STOPS`) |
| Achar que o painel de plugues, sozinho, protege | a Bombe testa os rotores sem os plugues | o painel é uma troca fixa de letras, e a propagação a contorna | não depender do painel; usar uma cifra moderna | laboratório |
| Supor que o ataque funciona sem hipóteses | Eva precisa conhecer a ordem dos rotores, o refletor e os anéis | o laboratório fixa essas hipóteses | cada hipótese adicional multiplica o trabalho | laboratório (limites) |
| Confiar na integridade | Bob decifra um texto adulterado sem perceber | a máquina não detecta alteração | autenticação (laboratório de hash e HMAC) | laboratório |

### 2.7 O que cada parte do laboratório mostra

- **Alice, Bob e Eva:** Alice e Bob ajustam a máquina do dia, Alice cifra na Enigma, e Eva monta o menu a partir do texto provável, executa a busca nas 17.576 posições, verifica as paradas, completa o painel de plugues e decifra.

Cenário recomendado: **Menu, propagação e paradas**, com os rotores I, II e III, refletor B, posições QDV e o texto provável RELATORIODOTEMPO.

1. Veja o menu e as medidas: arestas, componentes, laços e letra de teste.
2. Acompanhe a propagação de uma hipótese de plugue até a contradição.
3. Veja a lista de paradas e a verificação da posição certa (QDV) e do painel recuperado.

### 2.8 Limites do modelo

- É um ataque histórico, e a cifra não oferece segurança.
- O laboratório supõe que Eva conhece ou supõe a ordem dos rotores, o refletor, os anéis e o texto provável, e procura as posições iniciais e o painel de plugues.
- Simula a **lógica** da Bombe, não a máquina eletromecânica. A máquina física exigia que o rotor do meio não girasse durante o texto provável; aqui o avanço exato é simulado, e essa restrição não existe.
- Os números do cenário valem para a configuração e o texto fixos do laboratório; outros textos prováveis e outros menus dão outros números de paradas.
- O funcionamento da Bombe física e do painel diagonal, a atribuição a Turing e Welchman e a história de Bletchley Park não foram conferidos em fonte primária.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Operadora (transmissora) | Configuração do dia (segredo); Mensagem m (texto claro); Cifra C (texto cifrado) |
| Bob | Operador (receptor) | Configuração do dia (segredo); Cifra recebida (texto cifrado); Mensagem recuperada (texto claro) |
| Eva | Criptoanalista (opera a Bombe) | Cifra observada (texto cifrado); Menu do texto provável (parâmetro público); Paradas da Bombe (parâmetro público); Posições e plugues deduzidos (segredo); Texto deduzido por Eva (texto claro) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-menu-propagação-e-paradas): Menu, propagação e paradas

## 5. Cenários

### 5.1 Alice, Bob e Eva

#### 5.1.1 Menu, propagação e paradas

**Entradas usadas:** rotores I II III, refletor B, posições iniciais QDV, texto provável RELATORIODOTEMPO.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: A cifra atravessa o canal
  n_alice->>n_bob: Cifra C
```

*Figura 5.1.1 (sequência).* Menu, propagação e paradas: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob ajustam a máquina do dia | Nenhum cálculo: a configuração já é conhecida por Alice e por Bob. |
| 2 | Alice escreve a mensagem | Normalização do texto em letras de A a Z. |
| 3 | Alice cifra na Enigma | Cifragem de 184 letras. |
| 4 | A cifra atravessa o canal | Transmissão da cifra por rádio. |
| 5 | Eva monta o menu do texto provável | Montagem do grafo de letras do texto provável alinhado à cifra. |
| 6 | Eva roda a Bombe nas 17.576 posições | Propagação das hipóteses de plugue em cada posição inicial. |
| 7 | Eva verifica as paradas lendo o texto | Decifragem de cada parada e escolha pela legibilidade do texto. |
| 8 | Bob recebe a cifra | Recepção da cifra. |
| 9 | Bob decifra na Enigma | Decifragem na Enigma. |
| 10 | A Bombe quebrou a chave do dia | Avaliação do resultado. |

**Veredito do cenário:** A Bombe eliminou 17.575 das 17.576 posições e deixou 1 parada. Eva decifrou com as posições QDV e completou o painel de plugues pela legibilidade do texto: recuperou 100% da mensagem. O menu tinha 2 laços, o que tornou as contradições frequentes.

## 6. Perguntas de fixação

1. O que é o menu da Bombe e como se monta?

   **Resposta.** É um grafo cujos vértices são letras e cujas arestas representam as teclas do texto provável: na tecla k, liga-se a letra suposta do texto claro à letra cifrada, e a aresta leva o número k. Como cada tecla corresponde a uma posição diferente dos rotores, cada aresta representa uma permutação diferente da máquina. Os laços (ciclos) do grafo são o que dá poder ao ataque.

2. Por que a Bombe não precisa conhecer o painel de plugues para testar uma posição dos rotores?

   **Resposta.** Porque as consequências do texto provável dependem só da relação entre as letras ligadas por plugues. Se o plugue da letra a é y (S(a) = y), então S(b) = E_k(y), em que E_k é a permutação dos rotores e do refletor na tecla k. Basta supor um plugue para uma letra e propagar. Se a propagação exigir que alguma letra tenha dois plugues, a hipótese é impossível. Se todas as 26 hipóteses forem impossíveis, a posição dos rotores é descartada, sem que o painel seja conhecido.

3. O que é uma parada da Bombe e por que existem paradas falsas?

   **Resposta.** Uma parada é uma posição inicial dos rotores em que ao menos uma hipótese de plugue não leva a contradição. Pode ser a verdadeira ou acaso: cada hipótese errada escapa da contradição com probabilidade que cai muito com o número de laços do menu. Com poucos laços, milhares de posições falsas sobrevivem (como no experimento deste laboratório); com dois ou mais laços sobra praticamente só a verdadeira.

4. Por que o texto provável precisa estar na posição certa, e como os aliados lidavam com isso?

   **Resposta.** O menu é montado alinhando o texto provável à cifra. Se o alinhamento estiver errado, as contradições surgem em quase todas as posições e a Bombe não deixa a parada verdadeira. Os aliados exploravam a propriedade de que nenhuma letra se cifra em si mesma para descartar alinhamentos impossíveis (como na fase 1) e a regularidade das mensagens (relatórios do tempo, saudações, fórmulas finais) para propor textos prováveis em posições conhecidas.

5. Qual a diferença entre a Bombe polonesa (bomba) e a Bombe de Turing?

   **Resposta.** A bomba polonesa (1938) explorava a repetição da chave de mensagem enviada duas vezes no início de cada mensagem, um defeito do procedimento alemão. Quando os alemães mudaram o procedimento, Turing e Welchman projetaram, em Bletchley Park, uma máquina baseada em textos prováveis, que funcionava sem depender da repetição. Welchman acrescentou o painel diagonal, que explora a simetria do painel de plugues (se S(a) = y, então S(y) = a) e reduziu muito as paradas falsas.

6. Esta simulação reproduz a Bombe histórica fielmente?

   **Resposta.** Não. Ela reproduz a ideia lógica (menu, hipótese de plugue, propagação com simetria e contradição), mas simplifica: Eva conhece a ordem dos rotores, o refletor e os anéis (a máquina real era executada para cada ordem de rotores e tratava os anéis pelo cálculo de entalhes), o avanço dos rotores é simulado exatamente (a máquina física exigia que o rotor do meio não girasse durante o texto provável) e o completamento do painel usa a legibilidade do texto, em vez do trabalho manual dos analistas.

## 7. Limitações e cuidados

- Cifra histórica: não oferece segurança.
- O laboratório supõe que Eva conhece ou supõe a ordem dos rotores, o refletor e o texto provável, e simula a lógica da Bombe, não a máquina eletromecânica.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |

