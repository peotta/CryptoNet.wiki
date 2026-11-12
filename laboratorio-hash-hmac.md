# Primitivas: funções hash e HMAC

SHA-2 reais, efeito avalanche visualizado bit a bit e HMAC calculado passo a passo ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)).

- **Categoria:** Criptografia Simétrica
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/hash-hmac>
- **Motor:** real (Web Crypto: SHA-1, SHA-256, SHA-384 e SHA-512) e HMAC passo a passo
- **Código-fonte:** `src/labs/hash-hmac/` (interface e fluxos) e `src/crypto/hash.ts` (operações)
- **Padrões e referências:** [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) (SHA-2); [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) e [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) (HMAC); A [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) está em processo de retirada: o NIST propôs mover o conteúdo para o [SP 800-224](https://csrc.nist.gov/pubs/sp/800/224/ipd) (rascunho de junho de 2024) e retirá-la quando o [SP 800-224](https://csrc.nist.gov/pubs/sp/800/224/ipd) final for publicado. Até lá, continua vigente; [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) (vetores de teste do HMAC-SHA-2).

## 1. Objetivos de aprendizagem

- Descrever as propriedades de uma função hash criptográfica: determinismo, saída de tamanho fixo, resistência à pré-imagem, à segunda pré-imagem e a colisões.
- Observar o efeito avalanche: a alteração de um único bit da entrada modifica, em média, metade dos bits do resumo.
- Calcular o HMAC passo a passo ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) e explicar o papel das duas passagens, do ipad e do opad.
- Distinguir hash (sem chave) de código de autenticação de mensagem (com chave) e justificar por que um hash simples não autentica.
- Reconhecer que o HMAC garante integridade e autenticidade, mas não confidencialidade.

## 2. Fundamentação

Uma função hash produz um resumo de tamanho fixo e tem o efeito avalanche: trocar um bit da entrada altera cerca de metade dos bits da saída. Hash não é cifragem nem autentica quem enviou. O HMAC combina o hash com uma chave secreta em duas passagens (ipad e opad), e só quem tem a chave calcula a etiqueta correta, o que impede Eva de alterar a mensagem sem ser notada.

**Artigos originais.**

- Bellare, M.; Canetti, R.; Krawczyk, H. *Keying hash functions for message authentication*. In: CRYPTO 1996, Lecture Notes in Computer Science, v. 1109, p. 1-15. Springer, 1996. [Acessar o artigo (PDF, página de Mihir Bellare)](https://cseweb.ucsd.edu/~mihir/papers/kmd5.pdf).
- Krawczyk, H.; Bellare, M.; Canetti, R. *HMAC: Keyed-Hashing for Message Authentication*. [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), IETF, 1997.

### 2.1 Diagramas da integridade e da autenticação de mensagens

Os diagramas abaixo mostram o uso do hash e do HMAC, antes do cenário executado da seção 5. Alice e Bob são os participantes legítimos e Eva controla o canal. **H** é uma função hash, como a SHA-256; **K** é uma chave secreta compartilhada por Alice e Bob; **ipad** e **opad** são constantes do HMAC. O hash é público: qualquer um o calcula.

#### 2.1.1 Um hash sem chave não autentica (Eva recalcula o resumo)

Alice envia a mensagem m e o seu hash H(m). Bob recalcula H sobre o que recebeu e compara. Isso detecta erros acidentais, mas não protege contra Eva, que controla o canal: ela troca m por m', calcula H(m') e envia os dois. Bob recalcula, o hash confere e ele aceita a mensagem adulterada. O hash garante integridade só se o resumo chegar por um canal que Eva não altera.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    A->>A: h = H(m)
    A->>E: m e h
    E->>E: Troca m por m' e calcula h' = H(m')
    E->>B: m' e h'
    B->>B: Recalcula H(m') e compara com h'
    Note over B: Confere, então Bob aceita m'<br/>sem perceber a troca
```

*Figura 2.1.1 (sequência).* Um hash sem chave não autentica.

#### 2.1.2 Autenticação de mensagem com HMAC (a chave secreta impede a falsificação)

Alice e Bob compartilham a chave K, combinada antes por um canal seguro. Alice calcula a etiqueta t = HMAC(K, m), que aplica o hash em duas passagens: um hash interno sobre a mensagem precedida de K ⊕ ipad e um hash externo sobre o resultado precedido de K ⊕ opad. Bob refaz o cálculo com a sua cópia de K e compara as etiquetas em tempo constante. Eva, sem K, não calcula a etiqueta correta para m' e, com isso, não consegue alterar a mensagem sem ser notada. Isso garante integridade e autenticidade da origem, mas não confidencialidade nem não repúdio, pois Bob também conhece K.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant E as Eva
    participant B as Bob
    Note over A,B: Chave secreta K já combinada
    A->>A: interno = H((K ⊕ ipad) ‖ m)
    A->>A: t = H((K ⊕ opad) ‖ interno)
    A->>E: m e t
    alt Eva não altera
        E->>B: m e t
    else Eva altera a mensagem
        E->>B: m' e t (Eva não conhece K)
    end
    B->>B: Recalcula t' = HMAC(K, mensagem recebida)
    alt t' é igual a t (tempo constante)
        B->>B: Mensagem autêntica e íntegra
    else t' é diferente de t
        B->>B: Rejeita a mensagem
    end
```

*Figura 2.1.2 (sequência).* Autenticação de mensagem com HMAC.

#### 2.1.3 Autenticação por desafio e resposta com HMAC (a repetição de respostas antigas falha)

O HMAC também prova posse da chave sem revelá-la. Bob quer saber se fala com Alice: envia um desafio aleatório (nonce) que nunca usou antes. Alice responde com HMAC(K, nonce). Bob calcula o mesmo valor e compara. Eva pode gravar a resposta, mas, em uma nova tentativa, Bob envia outro nonce e a resposta antiga não confere. Por isso o nonce deve ser imprevisível e usado uma única vez. Este é um esquema didático: protocolos reais também amarram as identidades à resposta, como mostra o laboratório do Needham-Schroeder.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    Note over A,B: Chave secreta K já combinada
    B->>B: Sorteia o nonce n1
    B->>A: Desafio n1
    A->>A: resposta = HMAC(K, n1)
    A->>B: resposta
    Note over E: Eva grava n1 e a resposta
    B->>B: Calcula HMAC(K, n1) e compara
    Note over B: Confere, então Bob autentica<br/>Alice
    B->>B: Em outra tentativa, sorteia n2
    B->>E: Desafio n2
    E->>B: Resposta antiga a n1
    B->>B: Compara com HMAC(K, n2), que é diferente
    Note over B: Não confere, então Bob<br/>rejeita Eva
```

*Figura 2.1.3 (sequência).* Autenticação por desafio e resposta com HMAC.

### 2.2 O problema que o hash e o HMAC resolvem

Uma **função hash** transforma uma mensagem de qualquer tamanho em um resumo de tamanho fixo. As famílias SHA-1 e SHA-2 estão na [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final). O hash sozinho não usa chave: quem altera uma mensagem recalcula o resumo sem dificuldade, e por isso ele detecta alterações acidentais, mas não autentica a origem. O **HMAC** (*keyed-Hash Message Authentication Code*) combina uma função hash com uma chave secreta compartilhada para produzir uma etiqueta de autenticação. Está definido na [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) e na [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final). Nenhum dos dois **cifra**: a mensagem continua em claro. Os objetivos de aprendizagem estão na Seção 1.

### 2.3 Parâmetros e tamanhos

Os valores abaixo são os do laboratório, que usa SHA-1, SHA-256, SHA-384 e SHA-512 ([FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final), Figura 1; para o HMAC, B é o tamanho do bloco da função hash, em bytes, e L é o tamanho da saída, em bytes).

| Algoritmo | Bloco (bits) | Palavra (bits) | Resumo (bits) | Mensagem máxima (bits) | B (bytes) | L (bytes) |
| --- | --- | --- | --- | --- | --- | --- |
| SHA-1 (legado) | 512 | 32 | 160 | menos de 2^64 | 64 | 20 |
| SHA-256 | 512 | 32 | 256 | menos de 2^64 | 64 | 32 |
| SHA-384 | 1024 | 64 | 384 | menos de 2^128 | 128 | 48 |
| SHA-512 | 1024 | 64 | 512 | menos de 2^128 | 128 | 64 |

A [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) (seção 4) confirma, nos seus vetores de teste, que o bloco do SHA-384 e do SHA-512 tem 128 bytes e o do SHA-224 e do SHA-256 tem 64 bytes. Parâmetros do HMAC ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), seções 2, 3 e 5):

| Parâmetro | Valor |
| --- | --- |
| ipad (interno) | o byte 0x36 repetido B vezes |
| opad (externo) | o byte 0x5C repetido B vezes |
| Chave K | de qualquer tamanho; se maior que B, é primeiro reduzida pela função hash a L bytes |
| Chave mínima recomendada | L bytes; menos que isso é fortemente desaconselhado, pois diminui a segurança |
| Saída | L bytes (a etiqueta completa) |
| Saída truncada | os t bits da esquerda, com t pelo menos metade do resumo e pelo menos 80 bits (recomendação da [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104); a [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) remete ao [SP 800-107](https://csrc.nist.gov/pubs/sp/800/107/r1/final), que não foi consultado) |

### 2.4 O formato dos dados

O hash e o HMAC trabalham sobre blocos de tamanho fixo. Os desenhos mostram o que as normas definem para a entrada: a mensagem preenchida pela função hash, a chave ajustada ao bloco e a entrada da passagem externa do HMAC. Cada linha do desenho tem 32 bits, e um campo com mais de 32 bits ocupa várias linhas, com o rótulo repetido em cada uma.

#### 2.4.1 A mensagem preenchida (SHA-256)

Antes do cálculo, a mensagem recebe um bit 1, depois zeros e, por fim, o comprimento da mensagem em 64 bits, de modo que o total seja múltiplo de 512 bits ([FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final), seção 5.1.1). A norma usa como exemplo a mensagem "abc", de 24 bits, que vira um único bloco de 512 bits, com 423 bits zero.

```mermaid
packet-beta
  0-23: "Mensagem abc (24 bits)"
  24: "1"
  25-447: "423 bits zero"
  448-511: "Comprimento da mensagem (64 bits)"
```

*Esquema 1 (bloco de 512 bits do SHA-256 para a mensagem "abc").* O número k de bits zero é a menor solução não negativa de comprimento + 1 + k = 448 (módulo 512). No SHA-384 e no SHA-512, o bloco é de 1024 bits, o módulo é 896 e o comprimento ocupa 128 bits (seção 5.1.2).

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Mensagem abc | 0 a 23 | 24 bits | os três bytes da mensagem de exemplo |
| 1 | 24 | 1 bit | bit 1 que marca o fim da mensagem |
| Zeros | 25 a 447 | 423 bits | preenchimento até 448 bits |
| Comprimento da mensagem | 448 a 511 | 64 bits | tamanho da mensagem original, em bits (aqui, 24) |

#### 2.4.2 A chave ajustada ao bloco (K0)

Se a chave é menor que o bloco B, completa-se com zeros até B bytes. A [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (seção 2) dá o exemplo de uma chave de 20 bytes com B = 64, que recebe 44 bytes 0x00. Se a chave é maior que B, ela é primeiro reduzida pelo hash e o resultado é completado com zeros ([FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final), seção 4, passo 2).

```mermaid
packet-beta
  0-159: "Chave K (20 bytes)"
  160-511: "44 bytes 0x00 (preenchimento)"
```

*Esquema 2 (chave de 20 bytes ajustada a um bloco de 64 bytes).* O resultado, K0, tem sempre B bytes e é o que entra nas duas passagens do HMAC. A [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) chama de K0 a chave depois do pré-processamento.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Chave K | 0 a 159 | 20 bytes (160 bits) | a chave secreta compartilhada |
| Preenchimento | 160 a 511 | 44 bytes (352 bits) | zeros que completam o bloco de 64 bytes |

#### 2.4.3 A entrada da passagem externa do HMAC-SHA-256

O HMAC calcula `HMAC(K, texto) = H((K0 XOR opad) || H((K0 XOR ipad) || texto))` ([FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final), seção 4, passos 1 a 9). A passagem interna aplica H ao bloco K0 XOR ipad seguido do texto. A passagem externa aplica H ao bloco K0 XOR opad seguido do resultado da passagem interna, e a saída é a etiqueta.

```mermaid
packet-beta
  0-511: "K0 XOR opad (B = 64 bytes)"
  512-767: "H((K0 XOR ipad) || texto) (L = 32 bytes)"
```

*Esquema 3 (entrada da passagem externa do HMAC-SHA-256).* Os 512 primeiros bits são o bloco da chave combinado com o opad, e os 256 bits seguintes são o resumo da passagem interna. A saída de H sobre essa entrada, com 256 bits, é a etiqueta.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| K0 XOR opad | 0 a 511 | 64 bytes (512 bits) | a chave ajustada, combinada por XOR com o byte 0x5C repetido |
| Resultado da passagem interna | 512 a 767 | 32 bytes (256 bits) | H((K0 XOR ipad) concatenado com o texto) |

### 2.5 Do bloco ao resumo: como o hash é calculado

As funções SHA-1 e SHA-2 são **iterativas**: processam a mensagem preenchida bloco a bloco ([FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final), seções 5 e 6), e a [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (seção 2) descreve essa estrutura como a iteração de uma função de compressão básica sobre blocos de dados. O laboratório usa a implementação do navegador (Web Crypto) para o hash e mostra o resultado, sem reproduzir a função de compressão. O que o laboratório visualiza é o **efeito avalanche**: ao inverter um bit da entrada, cerca de metade dos bits do resumo muda. Na Parte A, ele inverte um bit de uma mensagem e destaca os bits que diferem, e uma medição estatística repete o teste em 100 mensagens aleatórias de 32 bytes.

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Usar o hash sozinho como autenticação | quem altera a mensagem recalcula o resumo, e o receptor não percebe | o hash não depende de segredo | usar o HMAC, que depende da chave K | [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104); laboratório |
| Chave menor que L bytes | a segurança do HMAC diminui | menos bits para o atacante adivinhar | chave de pelo menos L bytes | [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), seção 3 |
| Chave fraca ou nunca renovada | o dano de uma chave exposta cresce | a chave deve ser aleatória e renovada periodicamente | gerar a chave com gerador aleatório criptográfico e renová-la | [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), seção 3 |
| Truncar a etiqueta demais | o atacante tem menos bits a prever | a etiqueta curta é mais fácil de acertar | manter t pelo menos igual à metade do resumo e a 80 bits | [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104), seção 5 |
| Comparar a etiqueta byte a byte e parar no primeiro erro | o tempo da comparação pode revelar quantos bytes iniciais coincidem | a comparação ingênua depende dos dados | comparação em tempo constante (o laboratório usa uma) | prática geral |
| Usar SHA-1 em novas aplicações | o laboratório o marca como legado | a função está superada | preferir o SHA-256 ou mais | laboratório (a transição do SHA-1 está no [SP 800-131A](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final), não consultado) |
| Achar que o HMAC cifra | o conteúdo continua legível | o HMAC só autentica | combinar com cifragem, de preferência em um AEAD | [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final); laboratório |
| Achar que o HMAC prova a autoria perante terceiros | quem tem a chave K também pode gerar etiquetas válidas | a chave é compartilhada entre Alice e Bob | assinatura digital, quando a prova de autoria é necessária | propriedade da chave compartilhada |

### 2.7 O que cada parte do laboratório mostra

- **Parte A (função hash e efeito avalanche):** a escolha do algoritmo (SHA-1, SHA-256, SHA-384 ou SHA-512) e de dois textos que diferem em um bit. O laboratório mostra os dois resumos, os bits que mudaram e uma medição estatística do efeito avalanche. Há um aviso de que o SHA-1 é legado.
- **Parte B (HMAC):** a escolha do algoritmo, da chave K e da mensagem, com a opção de Eva alterar a mensagem. O laboratório mostra K0, o bloco K0 XOR ipad, o resumo interno e a etiqueta, e o laboratório confere o resultado com o HMAC da implementação nativa do navegador.

Cenários recomendados, nesta ordem:

1. **Parte A:** inverta um bit e observe que cerca de metade dos bits do resumo muda; faça a medição de 100 mensagens.
2. **Parte B, sem adulteração:** acompanhe as duas passagens e veja Bob recalcular a mesma etiqueta.
3. **Parte B, com Eva alterando a mensagem:** Eva não conhece K, e as etiquetas diferem, de modo que Bob rejeita a mensagem.
4. **Parte B, chave maior que o bloco:** use uma chave com mais bytes que B e veja que K0 vem do hash da chave.

### 2.8 Limites do modelo

- O hash é calculado pela Web Crypto (SHA-1, SHA-256, SHA-384 e SHA-512). O laboratório não implementa a função de compressão, o SHA-224 nem as variantes SHA-512/224 e SHA-512/256 da [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final).
- O HMAC é reconstruído passo a passo sobre o hash e conferido com o HMAC nativo do navegador. Os vetores de teste da [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) não foram consultados nesta fundamentação além da confirmação do tamanho do bloco.
- O laboratório calcula a etiqueta completa, sem truncamento.
- A [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) foi atualizada pela [RFC 6151](https://www.rfc-editor.org/rfc/rfc6151) (considerações de segurança do MD5 e do HMAC-MD5), e o laboratório não usa o MD5.
- A [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final) segue vigente, mas o NIST anunciou em 2025 a intenção de retirá-la e mover o conteúdo para o [SP 800-224](https://csrc.nist.gov/pubs/sp/800/224/ipd) (rascunho). O [SP 800-224](https://csrc.nist.gov/pubs/sp/800/224/ipd) e o [SP 800-107](https://csrc.nist.gov/pubs/sp/800/107/r1/final) não foram consultados.
- O aviso do laboratório de que o SHA-1 sofreu colisões práticas em 2017 vem do texto do laboratório e não foi verificado nesta fundamentação.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Remetente | Chave compartilhada K (segredo); Mensagem m (texto claro); Hash interno (parâmetro público); Etiqueta HMAC (assinatura ou etiqueta) |
| Bob | Verificador | Chave compartilhada K (segredo); Mensagem recebida (texto claro); Etiqueta recebida (assinatura ou etiqueta); Etiqueta recalculada (assinatura ou etiqueta); Resultado da comparação (parâmetro público) |
| Eva | Atacante (observa e, se puder, altera o canal) | Mensagem observada ou capturada (texto claro); Etiqueta observada ou capturada (assinatura ou etiqueta); Mensagem alterada m' (enviada a Bob) (texto claro); Chave K: desconhecida para Eva (segredo) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-hmac-sha-256-com-eva-alterando-a-mensagem): HMAC-SHA-256 com Eva alterando a mensagem

## 5. Cenários

### 5.1 HMAC

#### 5.1.1 HMAC-SHA-256 com Eva alterando a mensagem

**Entradas usadas:** chave "segredo", mensagem "Transferir R$ 100".

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta a mensagem e a etiqueta
  n_alice->>n_eva: (m, tag)
  Note over n_alice,n_eva: Eva altera a mensagem e reenvia a Bob
  n_eva->>n_bob: [adulterada] (m', tag)
```

*Figura 5.1.1 (sequência).* HMAC-SHA-256 com Eva alterando a mensagem: 2 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham a chave K | Nenhum cálculo: K já é conhecida por ambos e não trafega pelo canal. |
| 2 | Alice escolhe a mensagem | Definição da mensagem m. |
| 3 | Alice calcula o hash interno | hash interno = SHA-256((K' ⊕ ipad) ‖ m). |
| 4 | Alice calcula a etiqueta (hash externo) | tag = SHA-256((K' ⊕ opad) ‖ hash interno). |
| 5 | Eva intercepta a mensagem e a etiqueta | Interceptação do par (m, tag). |
| 6 | Eva altera a mensagem e reenvia a Bob | Reenvio de (m', tag). |
| 7 | Bob recebe a mensagem e a etiqueta | Recepção de (m, tag). |
| 8 | Bob recalcula a etiqueta sobre a mensagem recebida | tag' = HMAC(K, m recebida). |
| 9 | As etiquetas diferem: mensagem rejeitada | Comparação em tempo constante entre tag e tag'. |

**Veredito do cenário:** Falha de autenticação: as etiquetas HMAC são diferentes e a mensagem foi rejeitada.

## 6. Perguntas de fixação

1. Alice envia (m, H(m)) a Bob, e Eva intercepta, troca m por m' e recalcula H(m'). Bob detecta a alteração? E se Alice enviasse (m, HMAC(K, m))?

   **Resposta.** Com hash simples, não: qualquer pessoa calcula H(m') e o par alterado parece válido. O hash só detecta alterações acidentais. Com HMAC, Eva não conhece K e, por isso, não consegue gerar a etiqueta correta de m'. Bob recalcula o HMAC, encontra valor diferente e rejeita a mensagem.

2. Por que não se usa simplesmente H(K ‖ m) como código de autenticação?

   **Resposta.** Funções da família Merkle-Damgård (SHA-1, SHA-256, SHA-512) são vulneráveis ao ataque de extensão de comprimento: dado H(K ‖ m) e o tamanho de K ‖ m, um atacante calcula H(K ‖ m ‖ preenchimento ‖ x) sem conhecer K. A construção HMAC, com duas passagens, elimina o problema.

3. O que o efeito avalanche garante, e por que ele é desejável?

   **Resposta.** Uma pequena alteração na entrada altera, em média, metade dos bits do resumo, de forma imprevisível. Isso impede deduzir a entrada ou encontrar entradas parecidas a partir da saída e é uma consequência esperada de um bom projeto da função.

4. Quantas mensagens diferentes um SHA-256 distingue? Colisões existem?

   **Resposta.** A saída tem 2^256 valores possíveis, mas as entradas são infinitas, logo colisões existem pelo princípio da casa dos pombos. O que a segurança exige é que encontrá-las seja computacionalmente inviável (cerca de 2^128 operações, pelo paradoxo do aniversário). O SHA-1 já tem colisões práticas demonstradas (2017) e não deve ser usado em novas aplicações.

5. O HMAC cifra a mensagem? Como combinar sigilo e autenticidade?

   **Resposta.** Não: a mensagem trafega em claro e apenas a etiqueta é acrescentada. Para sigilo e autenticidade juntos usa-se um modo de criptografia autenticada, como o AES-GCM, ou cifra-se e aplica-se o HMAC sobre o texto cifrado (encrypt-then-MAC).

6. Por que a comparação de etiquetas deve ser feita em tempo constante?

   **Resposta.** Uma comparação que termina no primeiro byte diferente revela, pelo tempo gasto, quantos bytes iniciais estão corretos. Um atacante pode explorar isso para descobrir uma etiqueta válida byte a byte (ataque de temporização). A comparação em tempo constante examina sempre todos os bytes.

## 7. Limitações e cuidados

- O SHA-1 está disponível apenas para comparação: é considerado legado.
- O avalanche é medido por amostragem de entradas aleatórias, não por prova.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AEAD** | Authenticated Encryption with Associated Data, cifra autenticada com dados associados | cifra que protege o sigilo e a integridade juntos e também autentica dados que ficam em claro, como cabeçalhos |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **IETF** | Internet Engineering Task Force | organização aberta que desenvolve e publica os padrões da Internet, as RFCs |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **SHA-1** | Secure Hash Algorithm 1 | hash de 160 bits com colisões demonstradas; evitado em assinaturas, mas ainda usado no HMAC do HOTP e do TOTP |
| **SHA-2** | Secure Hash Algorithm 2 | família de hashes (SHA-224 a SHA-512) padronizada no [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **SHA-512** | Secure Hash Algorithm, saída de 512 bits | hash da família SHA-2 com palavras de 64 bits |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **XOR** | Exclusive OR, ou exclusivo | operação bit a bit que combina o texto claro com o fluxo de chave e é a sua própria inversa |

