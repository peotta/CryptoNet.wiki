# Needham-Schroeder e o ataque de Lowe

Autenticação mútua com chave pública em três mensagens, o ataque de Lowe com que Eva se passa por Alice diante de Bob e a correção que coloca a identidade de Bob na mensagem 2.

- **Categoria:** Autenticação e Protocolos Seguros
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/needham-schroeder>
- **Motor:** didático (RSA sem padding com módulo de 128 bits, em BigInt)
- **Código-fonte:** `src/labs/needham-schroeder/` (interface e fluxos) e `src/crypto/needhamSchroeder.ts` (operações)
- **Padrões e referências:** Needham, R. M.; Schroeder, M. D. *Using encryption for authentication in large networks of computers*. Communications of the ACM, v. 21, n. 12, p. 993-999, 1978; Lowe, G. *An attack on the Needham-Schroeder public-key authentication protocol*. Information Processing Letters, v. 56, n. 3, p. 131-133, 1995; Denning, D. E.; Sacco, G. M. *Timestamps in key distribution protocols*. Communications of the ACM, v. 24, n. 8, p. 533-536, 1981; [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) (Kerberos versão 5), com atualizações como a [RFC 8429](https://www.rfc-editor.org/rfc/rfc8429).

## 1. Objetivos de aprendizagem

- Descrever o protocolo de Needham-Schroeder de chave pública em três mensagens, {Na, A}, {Na, Nb} e {Nb}, e o papel dos nonces (números usados uma vez) na prova de atualidade e de posse da chave privada.
- Executar o protocolo passo a passo entre Alice e Bob, vendo o que cada um calcula, decifra e confere, e o que Eva observa no canal.
- Reproduzir o ataque de Lowe (1995): Eva, um participante legítimo, usa uma sessão iniciada por Alice para se passar por Alice diante de Bob e obter os dois nonces.
- Explicar por que o protocolo falha: a mensagem 2 não identifica quem a gerou, e Alice funciona, sem saber, como oráculo de decifragem para Eva.
- Aplicar a correção de Lowe (a identidade de Bob dentro da mensagem 2) e verificar que Alice aborta o protocolo diante do ataque.
- Situar o protocolo entre os de autenticação com servidor de chaves: a versão simétrica, a falha de repetição de Denning e Sacco e o Kerberos.

## 2. Fundamentação

O **protocolo de Needham-Schroeder de chave pública** (1978) permite que Alice e Bob, que conhecem as chaves públicas um do outro, se **autentiquem mutuamente** em três mensagens: {Na, A} cifrada para Bob, {Na, Nb} cifrada para Alice e {Nb} cifrada para Bob. Cada um prova que possui a sua chave privada devolvendo um **nonce** (número aleatório usado uma vez) que só quem a possui consegue ler. Em 1995, **Gavin Lowe** mostrou que Eva, um participante legítimo do sistema, pode usar uma sessão que Alice iniciou com ela para se passar por Alice diante de Bob e obter os dois nonces: a falha é de projeto, pois a mensagem 2 não diz quem a gerou, e não depende de quebrar o RSA. A **correção de Lowe** coloca a identidade de Bob dentro da mensagem 2, {Na, Nb, B}, e Alice, ao conferi-la, aborta o protocolo diante do ataque. A versão simétrica do protocolo, com servidor de chaves, tem a falha de repetição descrita por Denning e Sacco (1981) e deu origem ao Kerberos; ela não é simulada porque exige um quarto participante.

**Artigos originais.**

- Needham, R. M.; Schroeder, M. D. *Using encryption for authentication in large networks of computers*. Communications of the ACM, v. 21, n. 12, p. 993-999, dez. 1978. [Acessar o artigo (PDF, cópia hospedada na Universidade de Washington)](https://homes.cs.washington.edu/~arvind/cs422/doc/needham.pdf); [DOI 10.1145/359657.359659](https://doi.org/10.1145/359657.359659).
- Lowe, G. *An attack on the Needham-Schroeder public-key authentication protocol*. Information Processing Letters, v. 56, n. 3, p. 131-133, nov. 1995. [Página da publicação na Universidade de Oxford](https://www.cs.ox.ac.uk/publications/publication641-abstract.html); [DOI 10.1016/0020-0190(95)00144-2](https://doi.org/10.1016/0020-0190(95)00144-2).
- Denning, D. E.; Sacco, G. M. *Timestamps in key distribution protocols*. Communications of the ACM, v. 24, n. 8, p. 533-536, ago. 1981. [DOI 10.1145/358722.358740](https://doi.org/10.1145/358722.358740).

### 2.2 O problema que o protocolo resolve

Alice e Bob já conhecem as **chaves públicas** um do outro e querem, antes de trocar dados, ter certeza de **com quem estão falando** e de que a conversa é **recente**. O protocolo de Needham-Schroeder de chave pública resolve isso em três mensagens com **nonces** (números usados uma única vez): cada lado prova que consegue decifrar o que foi cifrado para a sua chave pública, ou seja, que possui a chave privada, e que a resposta foi produzida agora.

O protocolo foi publicado por Needham e Schroeder em 1978 (*Using encryption for authentication in large networks of computers*, *Communications of the ACM*, 21(12)). Em 1995, Gavin Lowe descreveu um ataque a ele (*An attack on the Needham-Schroeder public-key authentication protocol*, *Information Processing Letters*, 56(3), novembro de 1995), e propôs uma correção simples. O laboratório reproduz o protocolo, o ataque de Lowe e a correção. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as fontes.** O protocolo **não tem norma** (nem RFC, nem FIPS). Esta fundamentação se apoia nas páginas do [SPORE](https://lsv.ens-paris-saclay.fr/Software/spore/nspk.html) (*Security Protocols Open Repository*), que reproduzem as mensagens do protocolo original e a [versão corrigida](https://lsv.ens-paris-saclay.fr/Software/spore/nspkLowe.html) e citam as duas publicações. É uma fonte **secundária**: os artigos originais não foram consultados.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor no laboratório | Observação |
| --- | --- | --- |
| Participantes | Alice (A), Bob (B) e Eva (E) | Eva é um usuário legítimo do sistema, com par de chaves próprio, e também a atacante |
| Cifra | RSA didático, sem padding | inseguro como cifra real; o foco é a lógica do protocolo |
| Primos | 64 bits cada, módulo de 128 bits | |
| Expoente público | 65537 | |
| Nonce | 4 bytes (32 bits) | tamanho didático: um nonce real é bem maior |
| Identificador de participante | 1 byte (1 Alice, 2 Bob, 3 Eva) | |
| Tamanho máximo do conteúdo cifrado | 14 bytes | um octeto 0x01 à frente preserva o tamanho |
| Cifra de cada mensagem | 128 bits (32 dígitos hexadecimais) | |

### 2.4 O algoritmo: as mensagens, o ataque e a correção

#### 2.4.1 O protocolo original

Na notação do SPORE, `{x}KPb` é o conteúdo x cifrado com a chave pública de Bob. O SPORE inclui a troca com o servidor de chaves públicas (mensagens 1, 2, 4 e 5 da página), que o laboratório **omite**: nele, as chaves públicas já são conhecidas de todos. O núcleo do protocolo é:

| Passo | De | Para | Conteúdo | O que prova |
| --- | --- | --- | --- | --- |
| 1 | Alice | Bob | {Na, A} cifrado para Bob | Alice propõe uma sessão e envia um nonce |
| 2 | Bob | Alice | {Na, Nb} cifrado para Alice | só quem decifrou a mensagem 1 conhece Na: Bob prova a posse da sua chave privada e a atualidade |
| 3 | Alice | Bob | {Nb} cifrado para Bob | só quem decifrou a mensagem 2 conhece Nb: Alice prova a posse da sua chave privada |

#### 2.4.2 O ataque de Lowe

O ataque exige um modelo de adversário em que **Eva é também um participante legítimo**, que conversa de verdade com Alice. Na notação do SPORE, o ataque tem duas sessões entrelaçadas, a sessão i entre Alice e Eva e a sessão ii entre Eva (fazendo-se passar por Alice) e Bob:

| Passo | De | Para | Conteúdo |
| --- | --- | --- | --- |
| i.3 | Alice | Eva | {Na, A} cifrado para Eva |
| ii.3 | Eva, como Alice | Bob | {Na, A} cifrado para Bob |
| ii.6 | Bob | Eva, como Alice | {Na, Nb} cifrado para Alice |
| i.6 | Eva | Alice | {Na, Nb} cifrado para Alice (repassado sem alteração) |
| i.7 | Alice | Eva | {Nb} cifrado para Eva |
| ii.7 | Eva, como Alice | Bob | {Nb} cifrado para Bob |

**Por que funciona** (descrição do laboratório). Eva decifra a mensagem 1 que Alice lhe enviou, aprende Na e a recifra para Bob, apresentando-se como Alice. Bob responde com {Na, Nb}, cifrado para Alice. Eva não consegue lê-lo, mas o repassa a Alice, que o decifra, reconhece o seu Na e devolve {Nb} cifrado para Eva, como faria com qualquer parceiro. Alice funciona, sem saber, como **oráculo de decifragem** para Eva. A mensagem 2 não identifica quem a gerou: Alice não tem como saber que ela veio de Bob. No fim, Bob acredita estar falando com Alice, e Eva conhece Na e Nb.

#### 2.4.3 A correção de Lowe

A correção, segundo o SPORE, **inclui a identidade do respondente na mensagem 2**: {Na, Nb, B} cifrado para Alice. Ao decifrar, Alice confere que o B interno é o participante com quem ela iniciou a sessão. No ataque, ela iniciou a sessão com Eva, mas a mensagem 2 traz B, e ela percebe o desencontro e aborta antes de enviar a mensagem 3. O SPORE informa ainda que a verificação com a ferramenta FDR (modelo em CSP) não encontrou ataque nessa versão.

### 2.5 O formato dos dados

As mensagens do laboratório são sequências de bytes cifradas pelo RSA didático. Os desenhos abaixo mostram o **conteúdo em claro** de cada mensagem, **em escala**. Antes de cifrar, o laboratório coloca um octeto 0x01 à frente, para que o tamanho do conteúdo se preserve na decifragem.

#### 2.5.1 O conteúdo da mensagem 1

```mermaid
packet-beta
  0-31: "Na (nonce)"
  32-39: "A"
```

*Esquema 1 (conteúdo em claro da mensagem 1, em escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Na | 0 a 31 | 32 bits (4 bytes) | nonce de Alice |
| A | 32 a 39 | 8 bits (1 byte) | identificador de quem inicia a sessão |

#### 2.5.2 O conteúdo da mensagem 2 (versão corrigida)

```mermaid
packet-beta
  0-31: "Na (nonce de Alice)"
  32-63: "Nb (nonce de Bob)"
  64-71: "B"
```

*Esquema 2 (conteúdo em claro da mensagem 2 na versão corrigida, em escala).* No protocolo original, a mensagem 2 tem só os dois nonces (64 bits).

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Na | 0 a 31 | 32 bits | o nonce de Alice, devolvido para provar que Bob decifrou a mensagem 1 |
| Nb | 32 a 63 | 32 bits | nonce de Bob |
| B | 64 a 71 | 8 bits | a identidade do respondente; existe só na versão corrigida |

#### 2.5.3 O conteúdo da mensagem 3

```mermaid
packet-beta
  0-31: "Nb (nonce de Bob)"
```

*Esquema 3 (conteúdo em claro da mensagem 3, em escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Nb | 0 a 31 | 32 bits | o nonce de Bob, devolvido para provar que Alice decifrou a mensagem 2 |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Mensagem 2 sem a identidade do respondente | Eva se passa por Alice diante de Bob, por meio de uma sessão iniciada pela própria Alice | a mensagem 2 não diz quem a gerou, e Alice a aceita de quem quer que a repasse | incluir o B na mensagem 2 e conferir, na decifragem, que ele é o parceiro da sessão | Lowe (1995), via SPORE |
| Projetar o protocolo supondo que o adversário não é um participante legítimo | uma falha passa despercebida durante anos | o ataque exige que Eva converse de verdade com Alice | modelar Eva também como usuário do sistema; verificar o protocolo com ferramentas (o laboratório cita o FDR) | laboratório; SPORE |
| Não conferir o nonce devolvido (Na na mensagem 2, Nb na 3) | o lado que responde não prova a posse da chave nem a atualidade | o nonce é a prova de que quem respondeu decifrou a mensagem anterior | conferir cada nonce e abortar se divergir | propriedade do protocolo |
| Nonce curto ou previsível | o atacante pode adivinhá-lo ou repeti-lo | o laboratório usa 32 bits, por simplicidade | nonce aleatório e grande, de um gerador criptograficamente seguro | prática geral |
| Cifrar sem padding | as mensagens são determinísticas e maleáveis | é o RSA de livro-texto do laboratório | RSA-OAEP ([RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)) em implementações reais | [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) |
| Aceitar a chave pública sem autenticá-la | um impostor se faz passar pelo dono da chave | o protocolo supõe que as chaves públicas são conhecidas e corretas (o SPORE inclui o servidor de chaves) | obter as chaves de uma fonte autenticada, como um certificado | SPORE |

### 2.7 O que cada parte do laboratório mostra

O laboratório tem uma só parte, com Alice, Bob e Eva, e executa o protocolo com RSA didático, nas duas versões (original e corrigida).

- **Execução normal:** Alice e Bob trocam as três mensagens, e cada um decifra e confere o seu nonce. Eva só observa as cifras.
- **Ataque de Lowe:** Eva intermedia uma sessão iniciada por Alice, repassa as mensagens e obtém os dois nonces. Na versão original, Bob aceita Eva como se fosse Alice.
- **Versão corrigida:** com a identidade de Bob na mensagem 2, Alice vê o desencontro e aborta antes da mensagem 3.

Cenários recomendados, nesta ordem:

1. **Original, execução normal:** acompanhe o que Alice e Bob calculam, decifram e conferem.
2. **Original, ataque de Lowe:** observe a sessão de Alice com Eva e a de Eva (como Alice) com Bob. Confira que Eva termina conhecendo Na e Nb e que Bob aceita.
3. **Corrigida, ataque de Lowe:** Alice compara o B interno com o parceiro da sessão e aborta.
4. **Corrigida, execução normal:** com o respondente correto, o protocolo funciona como antes.

### 2.8 Limites do modelo

- O protocolo não tem norma, e as fontes são secundárias: os artigos de Needham e Schroeder (1978), de Lowe (1995 e 1996) e de Denning e Sacco (1981) não foram consultados. A descrição do ataque como "Alice serve de oráculo", a observação sobre os 17 anos e as demais afirmações do laboratório sobre esses artigos não foram conferidas no texto original.
- A cifra é o RSA didático sem padding, com módulo de 128 bits: nenhuma cifra do laboratório oferece segurança, e o conteúdo cabe em no máximo 14 bytes.
- Os nonces têm 32 bits. Um nonce real é bem maior.
- O servidor de chaves públicas e as mensagens com ele são omitidos: as chaves públicas são conhecidas de todos.
- A versão simétrica do protocolo, a falha de repetição de Denning e Sacco e a comparação com o Kerberos aparecem apenas no texto do laboratório, e não foram conferidas aqui. O laboratório de Kerberos trata o protocolo da [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120).
- A implementação é didática e não deve proteger dados reais.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Inicia a sessão (iniciadora) | K_A^+ (chave pública) (valor público); K_A^- (chave privada) (chave privada); Na (nonce de Alice) (segredo); Nb (recebido) (segredo); Conclusão de Alice (texto claro) |
| Bob | Responde (respondente) | K_B^+ (chave pública) (valor público); K_B^- (chave privada) (chave privada); Na (recebido) (segredo); Nb (nonce de Bob) (segredo); Conclusão de Bob (texto claro) |
| Eva | Participante legítima, mas desonesta; controla o canal | K_E^+ (chave pública) (valor público); K_E^- (chave privada) (chave privada); Na (aprendido por Eva) (segredo); Nb (aprendido por Eva) (segredo); O que Eva alcançou (texto claro) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-sessão-normal-entre-alice-e-bob): Sessão normal entre Alice e Bob
- [Figura 5.2.1](#521-eva-se-passa-por-alice-diante-de-bob): Eva se passa por Alice diante de Bob
- [Figura 5.3.1](#531-sessão-normal-com-a-correção): Sessão normal com a correção
- [Figura 5.3.2](#532-o-mesmo-ataque-barrado-por-alice): O mesmo ataque, barrado por Alice

## 5. Cenários

### 5.1 O protocolo original

#### 5.1.1 Sessão normal entre Alice e Bob

**Entradas usadas:** valores fixos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia a mensagem 1 a Bob
  n_alice->>n_bob: {Na, A}_KB+
  Note over n_alice,n_eva: Bob envia a mensagem 2 a Alice
  n_bob->>n_alice: {Na, Nb}_KA+
  Note over n_alice,n_eva: Alice cifra {Nb} com a chave de Bob e envia a mensagem 3
  n_alice->>n_bob: {Nb}_KB+
```

*Figura 5.1.1 (sequência).* Sessão normal entre Alice e Bob: 3 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Cada participante tem um par de chaves e publica a chave pública | Geração dos pares (K+, K-) e publicação de K+. |
| 2 | Alice sorteia o nonce Na | Sorteio de Na (32 bits). |
| 3 | Alice cifra {Na, A} com a chave pública de Bob | Mensagem 1: A → B: {Na, A}_KB+. |
| 4 | Alice envia a mensagem 1 a Bob | A → B: {Na, A}_KB+. |
| 5 | Bob decifra a mensagem 1 e sorteia o nonce Nb | Bob calcula Na \| A = D(K_B-, C₁) e sorteia Nb. |
| 6 | Bob cifra {Na, Nb} com a chave pública de Alice | Mensagem 2: B → A: {Na, Nb}_KA+. |
| 7 | Bob envia a mensagem 2 a Alice | B → A: {Na, Nb}_KA+. |
| 8 | Alice decifra a mensagem 2 e confere | Alice confere Na. |
| 9 | Alice cifra {Nb} com a chave de Bob e envia a mensagem 3 | A → B: {Nb}_KB+. |
| 10 | Bob decifra a mensagem 3 e confere Nb | Bob calcula Nb' = D(K_B-, C₃) e compara com Nb. |

**Veredito do cenário:** Autenticação mútua concluída: Alice sabe que Bob decifrou a mensagem 1 e Bob sabe que Alice decifrou a mensagem 2. Eva viu apenas texto cifrado e não conhece Na nem Nb.

### 5.2 O ataque de Lowe

#### 5.2.1 Eva se passa por Alice diante de Bob

**Entradas usadas:** valores fixos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia a mensagem 1 a Eva
  n_alice->>n_eva: {Na, A}_KE+
  Note over n_alice,n_eva: Eva envia a Bob a mensagem 1 como se fosse Alice
  n_eva->>n_bob: [adulterada] {Na, A}_KB+ (como Alice)
  Note over n_alice,n_eva: Bob envia a mensagem 2 a quem lhe escreveu (Eva, no papel de Alice)
  n_bob->>n_eva: {Na, Nb}_KA+
  Note over n_alice,n_eva: Eva repassa a mensagem 2 a Alice, sem alterar
  n_eva->>n_alice: {Na, Nb}_KA+ (repasse)
  Note over n_alice,n_eva: Alice cifra {Nb} com a chave de Eva e envia a mensagem 3
  n_alice->>n_eva: {Nb}_KE+
  Note over n_alice,n_eva: Eva recifra Nb com a chave pública de Bob e envia, como Alice
  n_eva->>n_bob: [adulterada] {Nb}_KB+ (como Alice)
```

*Figura 5.2.1 (sequência).* Eva se passa por Alice diante de Bob: 6 mensagens (2 adulteradas), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Cada participante tem um par de chaves e publica a chave pública | Geração dos pares (K+, K-) e publicação de K+. |
| 2 | Alice sorteia o nonce Na | Sorteio de Na (32 bits). |
| 3 | Alice cifra {Na, A} com a chave pública de Eva | Mensagem 1: A → E: {Na, A}_KE+. |
| 4 | Alice envia a mensagem 1 a Eva | A → E: {Na, A}_KE+. |
| 5 | Eva decifra a mensagem 1, que era para ela | Eva calcula D(K_E-, C₁) = Na \| A. |
| 6 | Eva recifra Na com a chave pública de Bob, dizendo ser Alice | E(A) → B: {Na, A}_KB+. |
| 7 | Eva envia a Bob a mensagem 1 como se fosse Alice | E(A) → B: {Na, A}_KB+. |
| 8 | Bob decifra a mensagem 1 e sorteia o nonce Nb | Bob calcula Na \| A = D(K_B-, C₁) e sorteia Nb. |
| 9 | Bob cifra {Na, Nb} com a chave pública de Alice | Mensagem 2: B → A: {Na, Nb}_KA+. |
| 10 | Bob envia a mensagem 2 a quem lhe escreveu (Eva, no papel de Alice) | B → E(A): {Na, Nb}_KA+. |
| 11 | Eva repassa a mensagem 2 a Alice, sem alterar | E → A: {Na, Nb}_KA+ (repasse). |
| 12 | Alice decifra a mensagem 2 e confere | Alice confere Na. |
| 13 | Alice cifra {Nb} com a chave de Eva e envia a mensagem 3 | A → E: {Nb}_KE+. |
| 14 | Eva decifra a mensagem 3 e aprende Nb | Eva calcula Nb = D(K_E-, C₃). |
| 15 | Eva recifra Nb com a chave pública de Bob e envia, como Alice | E(A) → B: {Nb}_KB+. |
| 16 | Bob decifra a mensagem 3 e confere Nb | Bob calcula Nb' = D(K_B-, C₃) e compara com Nb. |

**Veredito do cenário:** Ataque de Lowe bem-sucedido: Bob autenticou "Alice", mas quem estava do outro lado era Eva. Eva conhece Na e Nb e pode derivar a chave de sessão que Alice e Bob supostamente combinariam.

### 5.3 A correção de Lowe

#### 5.3.1 Sessão normal com a correção

**Entradas usadas:** valores fixos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia a mensagem 1 a Bob
  n_alice->>n_bob: {Na, A}_KB+
  Note over n_alice,n_eva: Bob envia a mensagem 2 a Alice
  n_bob->>n_alice: {Na, Nb, B}_KA+
  Note over n_alice,n_eva: Alice cifra {Nb} com a chave de Bob e envia a mensagem 3
  n_alice->>n_bob: {Nb}_KB+
```

*Figura 5.3.1 (sequência).* Sessão normal com a correção: 3 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Cada participante tem um par de chaves e publica a chave pública | Geração dos pares (K+, K-) e publicação de K+. |
| 2 | Alice sorteia o nonce Na | Sorteio de Na (32 bits). |
| 3 | Alice cifra {Na, A} com a chave pública de Bob | Mensagem 1: A → B: {Na, A}_KB+. |
| 4 | Alice envia a mensagem 1 a Bob | A → B: {Na, A}_KB+. |
| 5 | Bob decifra a mensagem 1 e sorteia o nonce Nb | Bob calcula Na \| A = D(K_B-, C₁) e sorteia Nb. |
| 6 | Bob cifra {Na, Nb, B} com a chave pública de Alice | Mensagem 2: B → A: {Na, Nb, B}_KA+. |
| 7 | Bob envia a mensagem 2 a Alice | B → A: {Na, Nb, B}_KA+. |
| 8 | Alice decifra a mensagem 2 e confere | Alice confere Na e a identidade (esperada: Bob). |
| 9 | Alice cifra {Nb} com a chave de Bob e envia a mensagem 3 | A → B: {Nb}_KB+. |
| 10 | Bob decifra a mensagem 3 e confere Nb | Bob calcula Nb' = D(K_B-, C₃) e compara com Nb. |

**Veredito do cenário:** Autenticação mútua concluída: Alice sabe que Bob decifrou a mensagem 1 e Bob sabe que Alice decifrou a mensagem 2. Eva viu apenas texto cifrado e não conhece Na nem Nb.

#### 5.3.2 O mesmo ataque, barrado por Alice

**Entradas usadas:** valores fixos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia a mensagem 1 a Eva
  n_alice->>n_eva: {Na, A}_KE+
  Note over n_alice,n_eva: Eva envia a Bob a mensagem 1 como se fosse Alice
  n_eva->>n_bob: [adulterada] {Na, A}_KB+ (como Alice)
  Note over n_alice,n_eva: Bob envia a mensagem 2 a quem lhe escreveu (Eva, no papel de Alice)
  n_bob->>n_eva: {Na, Nb, B}_KA+
  Note over n_alice,n_eva: Eva repassa a mensagem 2 a Alice, sem alterar
  n_eva->>n_alice: {Na, Nb, B}_KA+ (repasse)
```

*Figura 5.3.2 (sequência).* O mesmo ataque, barrado por Alice: 4 mensagens (1 adulterada), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Cada participante tem um par de chaves e publica a chave pública | Geração dos pares (K+, K-) e publicação de K+. |
| 2 | Alice sorteia o nonce Na | Sorteio de Na (32 bits). |
| 3 | Alice cifra {Na, A} com a chave pública de Eva | Mensagem 1: A → E: {Na, A}_KE+. |
| 4 | Alice envia a mensagem 1 a Eva | A → E: {Na, A}_KE+. |
| 5 | Eva decifra a mensagem 1, que era para ela | Eva calcula D(K_E-, C₁) = Na \| A. |
| 6 | Eva recifra Na com a chave pública de Bob, dizendo ser Alice | E(A) → B: {Na, A}_KB+. |
| 7 | Eva envia a Bob a mensagem 1 como se fosse Alice | E(A) → B: {Na, A}_KB+. |
| 8 | Bob decifra a mensagem 1 e sorteia o nonce Nb | Bob calcula Na \| A = D(K_B-, C₁) e sorteia Nb. |
| 9 | Bob cifra {Na, Nb, B} com a chave pública de Alice | Mensagem 2: B → A: {Na, Nb, B}_KA+. |
| 10 | Bob envia a mensagem 2 a quem lhe escreveu (Eva, no papel de Alice) | B → E(A): {Na, Nb, B}_KA+. |
| 11 | Eva repassa a mensagem 2 a Alice, sem alterar | E → A: {Na, Nb, B}_KA+ (repasse). |
| 12 | Alice decifra a mensagem 2 e confere | Alice confere Na e a identidade (esperada: Eva). |

**Veredito do cenário:** Ataque barrado: Alice viu que o respondente é Bob, e não Eva, com quem pretendia falar, e abortou antes de enviar a mensagem 3. Eva não aprendeu Nb.

## 6. Perguntas de fixação

1. Qual é o papel dos nonces Na e Nb no protocolo de chave pública?

   **Resposta.** Um nonce é um valor aleatório usado uma única vez. Na prova a Alice que a mensagem 2 é recente e foi produzida por quem decifrou a mensagem 1, pois só quem possui a chave privada do destinatário lê Na. Nb prova a Bob que a mensagem 3 foi produzida por quem decifrou a mensagem 2, ou seja, por quem possui a chave privada de Alice. Dessa forma, cada lado recebe uma prova de posse da chave privada do outro e de atualidade, sem relógio sincronizado.

2. Como Eva realiza o ataque de Lowe e por que Alice não percebe?

   **Resposta.** Alice inicia uma sessão legítima com Eva (um usuário do sistema). Eva decifra a mensagem 1, aprende Na, e a recifra com a chave pública de Bob, apresentando-se como Alice. Bob responde com {Na, Nb} cifrado para Alice; Eva não consegue lê-lo, mas o repassa a Alice sem alterar. Alice decifra, vê o seu Na correto e devolve {Nb} a Eva, achando que conversa com Eva. Eva decifra Nb, recifra para Bob e é aceita como Alice. Alice não percebe porque, na versão original, a mensagem 2 não contém nada que identifique Bob como o seu autor.

3. Qual foi a correção proposta por Lowe e por que ela funciona?

   **Resposta.** Colocar a identidade do respondente dentro da mensagem 2: {Na, Nb, B}_KA+. Ao decifrá-la, Alice confere que o B interno é o participante com quem iniciou a sessão. No ataque, Alice iniciou a sessão com Eva, mas a mensagem 2 contém B, de modo que ela vê o desencontro e aborta antes de enviar a mensagem 3. Eva não aprende Nb e Bob nunca recebe a confirmação. O vínculo entre a resposta e o seu autor é o que faltava.

4. Por que o protocolo ficou 17 anos sem que se conhecesse a falha?

   **Resposta.** O protocolo foi publicado em 1978 e a falha só foi descrita por Gavin Lowe em 1995; em 1996, ele mostrou como o verificador de modelos FDR encontra o ataque e confirma a correção. O ataque exige um modelo de adversário em que Eva é também um participante legítimo, que conversa de verdade com Alice. Modelos que consideravam o adversário apenas como alguém de fora do sistema não o enxergavam. É um bom exemplo de como a análise formal revela erros que a revisão informal não vê.

5. O que é a versão simétrica do protocolo e que falha ela tem?

   **Resposta.** Na versão simétrica, Alice e Bob compartilham chaves de longo prazo com um servidor de confiança S, que gera uma chave de sessão Kab e a entrega a Alice cifrada, junto com um bilhete {Kab, A} cifrado para Bob. A falha foi descrita por Denning e Sacco em 1981: Bob não tem como saber se o bilhete é recente. Se uma chave de sessão antiga for comprometida, Eva reapresenta o bilhete antigo a Bob e o convence a usar uma chave que ela conhece. A solução foi acrescentar carimbos de tempo, que é o que o Kerberos faz. Este laboratório não simula essa versão, porque ela exige um servidor de chaves, um quarto participante.

6. Como o Kerberos se relaciona com o Needham-Schroeder?

   **Resposta.** O Kerberos ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120)) é descendente direto do protocolo simétrico: usa um servidor de autenticação e um servidor de concessão de bilhetes, e entrega ao cliente bilhetes cifrados para o servidor de aplicação. Corrige a falha de Denning e Sacco com carimbos de tempo e validade nos bilhetes e nos autenticadores, o que exige relógios aproximadamente sincronizados.

## 7. Limitações e cuidados

- A cifra é RSA didático sem padding, com módulo de 128 bits: serve para mostrar a lógica do protocolo e é insegura como cifra real.
- A versão simétrica do Needham-Schroeder e o Kerberos aparecem só na comparação, porque exigem um servidor de chaves, um quarto participante além de Alice, Bob e Eva.
- Eva é um participante legítimo, com par de chaves próprio, que escolhe se comportar de modo desonesto; a análise formal da correção não é feita no laboratório.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **CSP** | Communicating Sequential Processes, processos sequenciais comunicantes | linguagem formal em que o protocolo foi modelado para a verificação com o FDR |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **FDR** | Failures-Divergences Refinement | verificador de modelos com que Lowe encontrou o ataque ao protocolo Needham-Schroeder |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **PDF** | Portable Document Format, formato de documento portátil | formato de arquivo das cópias dos artigos citados |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **RSA** | Rivest, Shamir e Adleman | sistema de chave pública cuja segurança vem da dificuldade de fatorar o produto de dois primos grandes; cifra e assina |

