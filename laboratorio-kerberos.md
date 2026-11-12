# Kerberos: tíquetes e login único

Autenticação por terceiro de confiança ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120)): as trocas AS, TGS e AP com tíquetes e autenticadores, a repetição do autenticador por Eva e a adivinhação da senha contra o KDC.

- **Categoria:** Autenticação e Protocolos Seguros
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/kerberos>
- **Motor:** real (PBKDF2-HMAC-SHA-256 e AES-256-GCM pela Web Crypto API), simplificado em relação ao [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962)
- **Código-fonte:** `src/labs/kerberos/` (interface e fluxos) e `src/crypto/kerberos.ts` (operações)
- **Padrões e referências:** [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) (Kerberos V5), vigente e atualizada por outras RFCs, entre elas a [RFC 8429](https://www.rfc-editor.org/rfc/rfc8429) (recomendações sobre cifras); [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) (AES no Kerberos 5), [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113) (framework de pré-autenticação e FAST) e [RFC 6649](https://www.rfc-editor.org/rfc/rfc6649) (abandono do DES e do RC4-HMAC-EXP); [RFC 4121](https://www.rfc-editor.org/rfc/rfc4121) (mecanismo GSS-API do Kerberos 5), que descreve como as aplicações usam o Kerberos.

## 1. Objetivos de aprendizagem

- Acompanhar as três trocas do Kerberos (AS, TGS e AP) e dizer o que cada mensagem carrega e com qual chave é cifrada ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120)).
- Explicar por que a senha de Alice nunca trafega e como o TGT permite uma única autenticação por sessão (login único).
- Distinguir o tíquete (opaco para o cliente) do autenticador (prova de posse da chave de sessão) e dizer por que os dois são necessários.
- Mostrar que o carimbo de tempo limita a janela de repetição, mas só o registro de autenticadores a fecha.
- Reconhecer o ataque de adivinhação de senha contra a resposta do AS e a defesa pela pré-autenticação e por senhas fortes.

## 2. Fundamentação

O Kerberos autentica usuários e serviços numa rede insegura sem enviar senhas. Um terceiro de confiança, o centro de distribuição de chaves (KDC), conhece a chave de cada participante. Na troca AS, Alice recebe um tíquete de concessão de tíquetes (TGT) e uma chave de sessão cifrada com a chave derivada da sua senha; na troca TGS, troca o TGT por um tíquete para o serviço de Bob; na troca AP, apresenta esse tíquete a Bob, que não precisa consultar o KDC.

Cada tíquete é cifrado com a chave de quem o consome, de modo que Alice o carrega sem poder lê-lo. Um autenticador, com o horário, mostra que quem apresenta o tíquete conhece a chave de sessão naquele instante, e a devolução do horário por Bob dá a autenticação mútua. A segurança depende da senha de Alice e de relógios sincronizados dentro de uma tolerância (por padrão, 5 minutos).

Eva vê todas as mensagens, mas só texto cifrado. Ela reapresenta o autenticador capturado, que vale dentro da tolerância de relógio e só é barrado se o serviço guardar os autenticadores já vistos; e pede ao KDC uma resposta para Alice para testar senhas offline, o que a pré-autenticação impede e uma senha forte torna inviável. O palco tem quatro participantes: Alice, o KDC, Eva e Bob.

**Especificação e artigos de origem.**

- Neuman, C.; Yu, T.; Hartman, S.; Raeburn, K. *The Kerberos Network Authentication Service (V5)*. [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), jul. 2005 (atualizada por outras RFCs, entre elas a [RFC 8429](https://www.rfc-editor.org/rfc/rfc8429)).
- Needham, R. M.; Schroeder, M. D. *Using encryption for authentication in large networks of computers*. Communications of the ACM, v. 21, n. 12, p. 993-999, dez. 1978, base do uso de um servidor de chaves de confiança. [DOI 10.1145/359657.359659](https://doi.org/10.1145/359657.359659).
- Denning, D. E.; Sacco, G. M. *Timestamps in key distribution protocols*. Communications of the ACM, v. 24, n. 8, p. 533-536, ago. 1981, origem do uso de carimbos de tempo, adotado pelo Kerberos no lugar dos nonces nas mensagens com o serviço. [DOI 10.1145/358722.358740](https://doi.org/10.1145/358722.358740).
- Hartman, S.; Zhu, L. *A Generalized Framework for Kerberos Pre-Authentication*. [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113), abr. 2011, que define o FAST, a proteção do pedido inicial.

### 2.1 Diagramas do Kerberos

Os diagramas abaixo mostram o Kerberos antes dos cenários executados da seção 5. Alice é a cliente, o KDC reúne o serviço de autenticação (AS) e o de concessão de tíquetes (TGS), Bob é o serviço e Eva observa o canal e age na rede. **K_c** é a chave derivada da senha de Alice, **K_AT** e **K_AB** são chaves de sessão e **K_b** é a chave de Bob. O último diagrama é um fluxograma da validação feita pelo serviço.

#### 2.1.1 As três trocas: AS, TGS e AP ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seções 3.1 a 3.2)

Na troca AS, o KDC entrega a Alice a chave de sessão K_AT cifrada com K_c e o tíquete de concessão de tíquetes (TGT), selado com a chave do TGS, que Alice não consegue ler. Na troca TGS, Alice apresenta o TGT e um autenticador e recebe a chave K_AB e o tíquete de Bob, selado com K_b. Na troca AP, Alice apresenta a Bob o tíquete e um autenticador; Bob o valida sem consultar o KDC e prova quem é devolvendo o horário cifrado com K_AB. Eva vê todas as mensagens, mas só texto cifrado.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant K as KDC
    participant B as Bob
    participant E as Eva
    A->>K: AS-REQ: alice, krbtgt, N1
    K->>A: AS-REP: TGT e {K_AT, N1}K_c
    Note over E: Eva vê tudo,<br/>mas só texto cifrado
    A->>K: TGS-REQ: TGT, {alice, T}K_AT, bob, N2
    K->>A: TGS-REP: tíquete de Bob<br/>e {K_AB, N2}K_AT
    A->>B: AP-REQ: tíquete de Bob<br/>e {alice, T}K_AB
    B->>B: Abre o tíquete com K_b<br/>e o autenticador com K_AB
    B->>A: AP-REP: {T}K_AB
```

*Figura 2.1.1 (sequência).* As três trocas: AS, TGS e AP.

#### 2.1.2 O que Eva consegue fazer ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seções 3.2.3 e 5.2.7.2; [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113))

Dois ataques mostram os limites do protocolo. Na repetição, Eva reenvia o tíquete e o autenticador capturados: dentro da tolerância de relógio o carimbo de tempo ainda vale, e só o serviço que guarda os autenticadores já vistos recusa a repetição (KRB_AP_ERR_REPEAT). Na adivinhação de senha, Eva pede ao KDC uma resposta para Alice e testa senhas offline contra o texto cifrado com K_c; a pré-autenticação faz o KDC exigir antes uma prova de que o solicitante conhece K_c.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant K as KDC
    participant B as Bob
    participant E as Eva
    A->>B: AP-REQ com tíquete<br/>e autenticador
    Note over E: Eva captura o AP-REQ
    E->>B: AP-REQ repetido, 60 s depois
    B->>E: Sem registro: aceito<br/>Com registro: KRB_AP_ERR_REPEAT
    Note over E,K: Adivinhação de senha
    E->>K: AS-REQ em nome de Alice
    K->>E: Sem pré-autenticação: {K_AT, N1}K_c
    E->>E: Testa senhas offline<br/>até abrir a resposta
    K->>E: Com pré-autenticação:<br/>KDC_ERR_PREAUTH_REQUIRED
```

*Figura 2.1.2 (sequência).* O que Eva consegue fazer.

#### 2.1.3 Estrutura interna: validação do AP-REQ pelo serviço (fluxograma)

O serviço abre o tíquete com a sua chave K_b, o que prova que o KDC o emitiu para ele, e dele tira a chave de sessão K_AB. Com K_AB abre o autenticador, confere que o nome coincide com o do tíquete, que o horário está dentro da tolerância de relógio e que o autenticador não foi visto antes. Só então aceita o cliente e, se for pedida a autenticação mútua, devolve o horário cifrado com K_AB.

```mermaid
flowchart TD
    R["AP-REQ: tíquete e autenticador"] --> T{"Tíquete abre com K_b?"}
    T -->|"Não"| X1["Recusa: tíquete inválido"]
    T -->|"Sim"| S["Extrai K_AB, o cliente e a validade"]
    S --> V{"Tíquete dentro da validade?"}
    V -->|"Não"| X2["Recusa: KRB_AP_ERR_TKT_EXPIRED"]
    V -->|"Sim"| A{"Autenticador abre com K_AB e o nome confere?"}
    A -->|"Não"| X3["Recusa: autenticador inválido"]
    A -->|"Sim"| C{"Horário dentro da tolerância de relógio?"}
    C -->|"Não"| X4["Recusa: KRB_AP_ERR_SKEW"]
    C -->|"Sim"| Q{"Autenticador já visto?"}
    Q -->|"Sim"| X5["Recusa: KRB_AP_ERR_REPEAT"]
    Q -->|"Não"| OK["Aceita e registra o autenticador"]
    OK --> M["AP-REP: horário cifrado com K_AB"]
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: validação do AP-REQ pelo serviço.

### 2.2 O problema que o Kerberos resolve

Em uma rede insegura, um usuário precisa provar quem é a vários serviços, **sem enviar a senha pela rede** e sem digitá-la a cada acesso. O Kerberos resolve isso com um **terceiro de confiança**, o centro de distribuição de chaves (KDC, *Key Distribution Center*), que conhece a chave secreta de cada participante. O cliente prova a sua identidade ao KDC uma vez e recebe **tíquetes**, que apresenta aos serviços. O serviço confia no tíquete porque ele foi cifrado com a chave do próprio serviço, que só o KDC e o serviço conhecem.

A [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) especifica o Kerberos versão 5. Ela está **vigente**: nenhuma RFC a obsoleta, mas foi atualizada por várias outras, e a [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) define o uso do AES e da derivação de chave a partir da senha. O laboratório mostra a lógica do protocolo (tíquetes, chaves de sessão, autenticadores, carimbos de tempo), com quatro participantes: Alice, o KDC, Eva e Bob. Os objetivos de aprendizagem estão na Seção 1.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor no laboratório | Observação |
| --- | --- | --- |
| Reino (*realm*) | UNB.BR | o laboratório usa um só reino |
| Principais | alice (cliente) e bob (serviço) | o KDC reúne o serviço de autenticação (AS) e o de concessão de tíquetes (TGS) |
| Chave de Alice | PBKDF2-HMAC-SHA-256 sobre a senha, com 4096 iterações e sal "UNB.BR" mais o principal | 256 bits |
| Chaves do TGS e de Bob | 32 bytes aleatórios | 256 bits |
| Cifra das mensagens | AES-256-GCM, IV de 12 bytes, etiqueta de 16 bytes | |
| Tolerância de relógio | 300 s (5 minutos) | valor padrão, ajustável no laboratório |
| Validade do tíquete | 36000 s (10 horas) | |
| Atraso da repetição de Eva | 60 s | |
| Atraso da tentativa de adivinhar a senha | 10 s | |

**O que o laboratório simplifica.** A [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) define a derivação da chave por PBKDF2 com HMAC-SHA-1 e a cifra AES-CTS com HMAC-SHA1; o laboratório usa PBKDF2 com HMAC-SHA-256 e AES-GCM. A [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) adota 4096 iterações como valor padrão, e o laboratório usa o mesmo número. As mensagens do laboratório são serializadas como JSON, e não como estruturas ASN.1 do [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120). O laboratório não interopera com um KDC real.

### 2.4 O algoritmo: três trocas

O protocolo tem três trocas. Em cada uma, o conteúdo secreto vai cifrado com a chave de quem o consome, de modo que Alice carrega o tíquete sem poder lê-lo.

| Troca | Mensagens | O que acontece | Chaves usadas |
| --- | --- | --- | --- |
| AS (autenticação) | AS-REQ e AS-REP | Alice pede um tíquete de concessão de tíquetes (TGT). O KDC devolve o TGT e uma chave de sessão K_AT, cifrada com a chave de Alice | a chave de Alice (da senha) decifra a resposta; o TGT vai cifrado com a chave do TGS |
| TGS (concessão) | TGS-REQ e TGS-REP | Alice apresenta o TGT e um autenticador e pede um tíquete para o serviço de Bob. O KDC devolve o tíquete e a chave K_AB | o autenticador e a resposta usam K_AT; o tíquete de Bob vai cifrado com a chave de Bob |
| AP (aplicação) | AP-REQ e AP-REP | Alice apresenta a Bob o tíquete e um novo autenticador. Bob decifra o tíquete, obtém K_AB e confere o autenticador; opcionalmente, devolve o carimbo de tempo | o autenticador e a resposta usam K_AB |

**O autenticador** prova que quem apresenta o tíquete conhece a chave de sessão **naquele instante**: é o nome do cliente e um carimbo de tempo, cifrados com a chave de sessão. Na troca AP, a devolução do carimbo por Bob dá a **autenticação mútua**: a [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) (seção 3.2.4) manda que a resposta repita o carimbo e os microssegundos do cliente. A norma observa que, no Kerberos 4, a resposta somava 1 ao carimbo, o que o formato da versão 5 torna desnecessário.

**A pré-autenticação.** Por padrão, o KDC entrega a resposta a quem a pedir. Com a pré-autenticação por carimbo cifrado ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 5.2.7.2), o cliente envia o seu horário cifrado com a sua chave, e o KDC só responde a quem prova conhecê-la. O laboratório tem essa opção.

**A verificação do servidor** ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 3.2.3). Bob decifra o tíquete com a sua chave e o autenticador com a chave de sessão, compara o nome e o reino do cliente no tíquete e no autenticador, e confere se o horário do autenticador difere do dele em no máximo a tolerância de relógio (por exemplo, 5 minutos). A norma exige que o servidor, a menos que tenha outra defesa contra repetição, **guarde os autenticadores recebidos dentro dessa tolerância** (o *replay cache*) e rejeite a repetição com o erro KRB_AP_ERR_REPEAT.

### 2.5 O formato dos dados

As estruturas do [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) são definidas em ASN.1 (*Abstract Syntax Notation One*), sem desenho de bits. As tabelas abaixo mostram os campos da norma e o que o laboratório guarda em cada um.

#### 2.5.1 O tíquete

O Ticket ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 5.3) tem a versão (tkt-vno, igual a 5), o reino, o nome do serviço e a parte cifrada (enc-part), cifrada **com a chave do serviço** (uso de chave 2). A parte cifrada (EncTicketPart) traz:

| Campo da norma | Função | No laboratório |
| --- | --- | --- |
| flags | opções e indicadores (encaminhável, inicial, pré-autenticado e outros) | não representado |
| key | a chave de sessão compartilhada entre o cliente e o serviço | kab (no tíquete de Bob) e kat (no TGT), em hexadecimal |
| crealm e cname | o reino e o nome do cliente | o principal "alice" |
| transited | os reinos que participaram da autenticação | não representado (um só reino) |
| authtime, starttime e endtime | quando o cliente se autenticou, quando o tíquete começa e quando expira | início e fim, em segundos Unix; o fim é o início mais 36000 s |
| renew-till | limite de renovação | não representado |
| caddr e authorization-data | endereços e dados de autorização | não representados |

#### 2.5.2 O autenticador

O Authenticator ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 5.5.1) é cifrado com a chave de sessão e tem estes campos:

| Campo da norma | Função | No laboratório |
| --- | --- | --- |
| authenticator-vno | versão do formato (5) | não representado |
| crealm e cname | reino e nome do cliente, que o servidor compara com os do tíquete | o principal "alice" |
| cksum | soma de verificação opcional | não representada |
| cusec e ctime | microssegundos e hora do cliente | um só carimbo de tempo, em segundos |
| subkey e seq-number | subchave e número de sequência opcionais | não representados |
| authorization-data | dados de autorização opcionais | não representados |

#### 2.5.3 A mensagem cifrada do laboratório

Toda mensagem cifrada do laboratório (a resposta AS, o TGT, o tíquete de Bob, os autenticadores e as respostas) tem o mesmo formato: o IV de 12 bytes, o texto cifrado (um JSON) e a etiqueta do AES-GCM de 16 bytes no fim. O desenho usa **uma posição por byte** e mostra um trecho de 20 bytes do texto cifrado.

```mermaid
packet-beta
  0-11: "IV (12 bytes)"
  12-31: "Texto cifrado (JSON, variável)"
  32-47: "Etiqueta (16 bytes)"
```

*Esquema 1 (mensagem cifrada do laboratório; cada posição do desenho vale 1 byte).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| IV | 0 a 11 | 12 bytes | valor único por mensagem, sorteado pelo laboratório |
| Texto cifrado | 12 a 31 | igual ao do JSON | o conteúdo (chave de sessão, nome, tempos), combinado com o fluxo de chaves |
| Etiqueta de autenticação | 32 a 47 | 16 bytes (128 bits) | detecta alteração ou chave errada; a decifragem devolve nulo se ela falhar |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Servidor sem registro de autenticadores | Eva repete o autenticador capturado e o servidor aceita, se estiver dentro da tolerância de relógio | o autenticador é válido por um intervalo, e a repetição parece legítima | guardar os autenticadores recebidos nesse intervalo e rejeitar a repetição | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 3.2.3 |
| Perder o registro de autenticadores | uma repetição futura é aceita | o servidor esqueceu o que já viu | rejeitar todos os pedidos até passar o intervalo de tolerância | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 3.2.3 |
| Relógios dessincronizados além da tolerância | o servidor rejeita pedidos legítimos (KRB_AP_ERR_SKEW) | a verificação usa o horário do servidor e o do cliente | relógios sincronizados; a norma cita 5 minutos como exemplo | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 3.2.3 |
| Senha fraca | Eva testa palavras de um dicionário contra a resposta que o KDC lhe entregou, sem consultar o KDC de novo | a resposta vem cifrada com uma chave derivada da senha | senha forte; exigir a pré-autenticação | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 10 |
| Não exigir a pré-autenticação | qualquer um obtém uma resposta cifrada para qualquer principal | o KDC não sabe se o pedido é legítimo | exigir a pré-autenticação no reino (a norma a recomenda fortemente) | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 10 |
| Chave de serviço derivada de senha | um cliente pede um tíquete e tenta adivinhar a chave do serviço contra ele | a chave de serviço fraca fica exposta no tíquete | chaves de serviço geradas ao acaso | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 10 |
| Usar cifras antigas (DES, 3DES, RC4) | menos segurança | são algoritmos fracos ou obsoletos | usar o AES; a [RFC 8429](https://www.rfc-editor.org/rfc/rfc8429) recomenda não implementar o 3DES e o RC4, e a [RFC 6649](https://www.rfc-editor.org/rfc/rfc6649) faz o mesmo para o DES | [RFC 8429](https://www.rfc-editor.org/rfc/rfc8429); [RFC 6649](https://www.rfc-editor.org/rfc/rfc6649) |
| Vazamento da chave de um principal | o intruso se passa por ele ou por qualquer serviço perante ele | as chaves são o segredo do protocolo | manter as chaves em segredo | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), seção 10 |

### 2.7 O que cada parte do laboratório mostra

O laboratório tem uma só parte, com quatro participantes (Alice, o KDC, Eva e Bob), e executa as três trocas com cifras reais da Web Crypto.

- **Troca completa com Eva no canal:** Alice obtém o TGT, o tíquete de Bob e se apresenta. Eva vê as mensagens, mas só texto cifrado.
- **Repetição do autenticador:** Eva reapresenta o autenticador capturado, depois de um atraso. Com o registro de autenticadores ligado, Bob a rejeita; desligado, a repetição dentro da tolerância é aceita.
- **Adivinhar a senha:** Eva pede ao KDC uma resposta para Alice e testa um dicionário. Com a pré-autenticação ligada, o KDC não responde a Eva.

Cenários recomendados, nesta ordem:

1. **Troca completa:** acompanhe as chaves de cada participante e confira que Bob aceita Alice e que Alice confirma Bob (autenticação mútua).
2. **Repetição sem registro:** a repetição dentro da tolerância de 300 s é aceita.
3. **Repetição com registro:** Bob guarda o autenticador e rejeita a repetição.
4. **Senha fraca, sem pré-autenticação:** Eva acha a senha no dicionário.
5. **Com pré-autenticação:** o KDC só responde a quem prova conhecer a chave de Alice, e a tentativa de Eva falha.

### 2.8 Limites do modelo

- As chaves derivam da senha por PBKDF2 com SHA-256, e as mensagens usam AES-256-GCM. A [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) define PBKDF2 com HMAC-SHA-1 e AES-CTS com HMAC-SHA1. O laboratório não interopera com um KDC real.
- Os tíquetes e as mensagens são JSON, e não estruturas ASN.1: não há flags, campos transitados, endereços, subchaves, números de sequência nem dados de autorização.
- Há um só reino, e não há delegação, renovação de tíquetes nem referências entre reinos.
- O KDC reúne o AS e o TGS. A defesa por FAST ([RFC 6113](https://www.rfc-editor.org/rfc/rfc6113), framework de pré-autenticação) é apenas citada, e o laboratório não a implementa.
- Não foram consultadas as RFCs que atualizam a [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) (entre elas a [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113), a [RFC 8062](https://www.rfc-editor.org/rfc/rfc8062) e a [RFC 8553](https://www.rfc-editor.org/rfc/rfc8553)), a [RFC 4121](https://www.rfc-editor.org/rfc/rfc4121) (GSS-API) e a [RFC 9141](https://www.rfc-editor.org/rfc/rfc9141), que atualiza a [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962).
- A implementação é didática, sem proteção contra canal lateral, e não deve proteger dados reais.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Cliente (usuária) | Chave de Alice K_c (da senha) (segredo); Chave de sessão K_AT (segredo); TGT (opaco para Alice) (texto cifrado); Chave de sessão K_AB (segredo); Tíquete de Bob (opaco) (texto cifrado) |
| KDC | Centro de distribuição de chaves (AS e TGS) | Chave de Alice K_c (segredo); Chave do TGS K_tgs (segredo); Chave de Bob K_b (segredo) |
| Eva | Atacante (observa e age na rede) | Mensagens capturadas (texto cifrado); Senhas testadas offline (parâmetro público) |
| Bob | Serviço | Chave de Bob K_b (segredo); Chave de sessão K_AB (segredo); Autenticadores já vistos (parâmetro público) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-troca-completa-com-eva-no-canal): Troca completa com Eva no canal
- [Figura 5.1.2](#512-repetição-do-autenticador-sem-registro): Repetição do autenticador sem registro
- [Figura 5.1.3](#513-repetição-recusada-pelo-serviço): Repetição recusada pelo serviço
- [Figura 5.1.4](#514-adivinhar-a-senha-fraca-sem-pré-autenticação): Adivinhar a senha fraca, sem pré-autenticação
- [Figura 5.1.5](#515-senha-forte-sem-pré-autenticação): Senha forte, sem pré-autenticação
- [Figura 5.1.6](#516-pré-autenticação-exigida-pelo-kdc): Pré-autenticação exigida pelo KDC

## 5. Cenários

### 5.1 Alice, o KDC, Eva e Bob

#### 5.1.1 Troca completa com Eva no canal

**Entradas usadas:** senha fraca "primavera", tolerância de 300 s, horário fixo das 13:30:10 UTC.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: TGS-REQ: Alice pede um tíquete para Bob
  n_alice->>n_kdc: TGS-REQ
  Note over n_alice,n_bob: TGS-REP: o KDC entrega o tíquete de Bob
  n_kdc->>n_alice: TGS-REP
  Note over n_alice,n_bob: AP-REQ: Alice se apresenta a Bob
  n_alice->>n_bob: AP-REQ
  Note over n_alice,n_bob: AP-REP: Bob prova quem é (autenticação mútua)
  n_bob->>n_alice: AP-REP
```

*Figura 5.1.1 (sequência).* Troca completa com Eva no canal: 6 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | TGS-REQ: Alice pede um tíquete para Bob | Envio do TGT e do autenticador ao serviço de concessão de tíquetes (TGS). |
| 5 | TGS-REP: o KDC entrega o tíquete de Bob | Geração de K_AB e selagem de {K_AB, N2}K_AT e do tíquete de Bob. |
| 6 | AP-REQ: Alice se apresenta a Bob | Envio do tíquete e do autenticador ao serviço. |
| 7 | Bob valida o tíquete e o autenticador | Abertura do tíquete e do autenticador e verificação do horário. |
| 8 | AP-REP: Bob prova quem é (autenticação mútua) | Envio da prova de Bob a Alice. |
| 9 | Eva só viu texto cifrado | Avaliação do resultado. |

**Veredito do cenário:** Eva viu os tíquetes e os autenticadores no canal, mas todos estão cifrados com chaves que ela não tem (a de Alice, a do TGS, a de Bob e as chaves de sessão). A senha de Alice nunca trafegou, e Bob autenticou Alice sem falar com o KDC.

#### 5.1.2 Repetição do autenticador sem registro

**Entradas usadas:** Eva reenvia o AP-REQ 60 s depois; o serviço não guarda autenticadores.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: TGS-REQ: Alice pede um tíquete para Bob
  n_alice->>n_kdc: TGS-REQ
  Note over n_alice,n_bob: TGS-REP: o KDC entrega o tíquete de Bob
  n_kdc->>n_alice: TGS-REP
  Note over n_alice,n_bob: AP-REQ: Alice se apresenta a Bob
  n_alice->>n_bob: AP-REQ
  Note over n_alice,n_bob: AP-REP: Bob prova quem é (autenticação mútua)
  n_bob->>n_alice: AP-REP
  Note over n_alice,n_bob: Eva reapresenta o tíquete e o autenticador 60 s depois
  n_eva->>n_bob: AP-REQ repetido
```

*Figura 5.1.2 (sequência).* Repetição do autenticador sem registro: 7 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | TGS-REQ: Alice pede um tíquete para Bob | Envio do TGT e do autenticador ao serviço de concessão de tíquetes (TGS). |
| 5 | TGS-REP: o KDC entrega o tíquete de Bob | Geração de K_AB e selagem de {K_AB, N2}K_AT e do tíquete de Bob. |
| 6 | AP-REQ: Alice se apresenta a Bob | Envio do tíquete e do autenticador ao serviço. |
| 7 | Bob valida o tíquete e o autenticador | Abertura do tíquete e do autenticador e verificação do horário. |
| 8 | AP-REP: Bob prova quem é (autenticação mútua) | Envio da prova de Bob a Alice. |
| 9 | Eva reapresenta o tíquete e o autenticador 60 s depois | Reenvio do AP-REQ capturado. |
| 10 | Bob aceita Eva como Alice | Abertura do tíquete e do autenticador, verificação do horário e consulta ao registro. |
| 11 | Eva entrou com o autenticador repetido | Avaliação do resultado. |

**Veredito do cenário:** Eva reapresentou, 60 segundos depois, o tíquete e o autenticador que capturou. Como o carimbo de tempo ainda estava dentro da tolerância de 300 s e Bob não guardava os autenticadores já vistos, ele aceitou a repetição e tratou Eva como Alice. Eva não sabe a chave de sessão e não lê o restante da conversa, mas passou pela autenticação.

#### 5.1.3 Repetição recusada pelo serviço

**Entradas usadas:** o serviço guarda os autenticadores já vistos.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: TGS-REQ: Alice pede um tíquete para Bob
  n_alice->>n_kdc: TGS-REQ
  Note over n_alice,n_bob: TGS-REP: o KDC entrega o tíquete de Bob
  n_kdc->>n_alice: TGS-REP
  Note over n_alice,n_bob: AP-REQ: Alice se apresenta a Bob
  n_alice->>n_bob: AP-REQ
  Note over n_alice,n_bob: AP-REP: Bob prova quem é (autenticação mútua)
  n_bob->>n_alice: AP-REP
  Note over n_alice,n_bob: Eva reapresenta o tíquete e o autenticador 60 s depois
  n_eva->>n_bob: AP-REQ repetido
```

*Figura 5.1.3 (sequência).* Repetição recusada pelo serviço: 7 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | TGS-REQ: Alice pede um tíquete para Bob | Envio do TGT e do autenticador ao serviço de concessão de tíquetes (TGS). |
| 5 | TGS-REP: o KDC entrega o tíquete de Bob | Geração de K_AB e selagem de {K_AB, N2}K_AT e do tíquete de Bob. |
| 6 | AP-REQ: Alice se apresenta a Bob | Envio do tíquete e do autenticador ao serviço. |
| 7 | Bob valida o tíquete e o autenticador | Abertura do tíquete e do autenticador e verificação do horário. |
| 8 | AP-REP: Bob prova quem é (autenticação mútua) | Envio da prova de Bob a Alice. |
| 9 | Eva reapresenta o tíquete e o autenticador 60 s depois | Reenvio do AP-REQ capturado. |
| 10 | Bob recusa o autenticador repetido | Abertura do tíquete e do autenticador, verificação do horário e consulta ao registro. |
| 11 | A repetição foi barrada | Avaliação do resultado. |

**Veredito do cenário:** Eva reapresentou o autenticador capturado dentro da tolerância de relógio, mas Bob guarda os autenticadores já vistos e recusou a repetição (KRB_AP_ERR_REPEAT). O carimbo de tempo limita a janela do ataque; o registro de repetições a fecha.

#### 5.1.4 Adivinhar a senha fraca, sem pré-autenticação

**Entradas usadas:** dicionário de 10 palavras que inclui a senha.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: Eva faz um AS-REQ em nome de Alice
  n_eva->>n_kdc: AS-REQ
  Note over n_alice,n_bob: O KDC responde a Eva com {K_AT, N1}K_c
  n_kdc->>n_eva: AS-REP
```

*Figura 5.1.4 (sequência).* Adivinhar a senha fraca, sem pré-autenticação: 4 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | Eva faz um AS-REQ em nome de Alice | Envio de um AS-REQ sem prova de identidade. |
| 5 | O KDC responde a Eva com {K_AT, N1}K_c | Entrega do AS-REP a Eva. |
| 6 | Eva testa 10 senhas do dicionário offline | Derivação de chaves candidatas e tentativa de abertura da resposta. |
| 7 | Eva descobriu a senha de Alice | Avaliação do resultado. |

**Veredito do cenário:** Sem pré-autenticação, qualquer pessoa pede ao KDC uma resposta AS para Alice. Eva recebeu um texto cifrado com a chave derivada da senha e testou as palavras do dicionário offline, sem tocar mais na rede: a senha "primavera" abriu a resposta na tentativa 8. Senha fraca é o elo mais fraco do Kerberos.

#### 5.1.5 Senha forte, sem pré-autenticação

**Entradas usadas:** o mesmo dicionário não contém a senha.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: Eva faz um AS-REQ em nome de Alice
  n_eva->>n_kdc: AS-REQ
  Note over n_alice,n_bob: O KDC responde a Eva com {K_AT, N1}K_c
  n_kdc->>n_eva: AS-REP
```

*Figura 5.1.5 (sequência).* Senha forte, sem pré-autenticação: 4 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | Eva faz um AS-REQ em nome de Alice | Envio de um AS-REQ sem prova de identidade. |
| 5 | O KDC responde a Eva com {K_AT, N1}K_c | Entrega do AS-REP a Eva. |
| 6 | Eva testa 10 senhas do dicionário offline | Derivação de chaves candidatas e tentativa de abertura da resposta. |
| 7 | A senha resistiu | Avaliação do resultado. |

**Veredito do cenário:** Sem pré-autenticação, Eva obteve a resposta AS de Alice e testou 10 palavras offline, mas a senha não está no dicionário. O ataque só falha por causa da senha forte: o KDC entregou o texto cifrado a quem pediu, e Eva pode continuar tentando com listas maiores.

#### 5.1.6 Pré-autenticação exigida pelo KDC

**Entradas usadas:** o KDC recusa o pedido de Eva e não entrega texto cifrado.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_kdc as KDC
  participant n_eva as Eva
  participant n_bob as Bob
  Note over n_alice,n_bob: AS-REQ: Alice pede um TGT
  n_alice->>n_kdc: AS-REQ
  Note over n_alice,n_bob: AS-REP: o KDC entrega o TGT
  n_kdc->>n_alice: AS-REP
  Note over n_alice,n_bob: Eva faz um AS-REQ em nome de Alice
  n_eva->>n_kdc: AS-REQ
  Note over n_alice,n_bob: O KDC exige a pré-autenticação
  n_kdc->>n_eva: KDC_ERR_PREAUTH_REQUIRED
```

*Figura 5.1.6 (sequência).* Pré-autenticação exigida pelo KDC: 4 mensagens, entre Alice, KDC, Eva e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | As chaves de longo prazo | Derivação de K_c e distribuição prévia das chaves de longo prazo. |
| 2 | AS-REQ: Alice pede um TGT | Envio do pedido ao serviço de autenticação (AS). |
| 3 | AS-REP: o KDC entrega o TGT | Geração de K_AT e selagem de {K_AT, N1}K_c e do TGT. |
| 4 | Eva faz um AS-REQ em nome de Alice | Envio de um AS-REQ sem prova de identidade. |
| 5 | O KDC exige a pré-autenticação | Recusa do pedido sem pré-autenticação. |
| 6 | A senha resistiu | Avaliação do resultado. |

**Veredito do cenário:** Com a pré-autenticação, o KDC só responde a quem prova conhecer a chave de Alice (um carimbo de tempo cifrado com ela). Eva não a tem, recebeu um erro e não obteve nenhum texto cifrado para atacar. Um pedido legítimo de Alice, se capturado no canal, ainda pode ser atacado offline: por isso a senha precisa ser forte, e o [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113) (FAST) protege esse pedido.

## 6. Perguntas de fixação

1. Por que a senha de Alice nunca trafega no Kerberos?

   **Resposta.** Porque a senha só serve para derivar a chave K_c, que Alice e o KDC calculam cada um do seu lado. O KDC prova que conhece K_c cifrando com ela a chave de sessão; Alice prova que a conhece abrindo essa resposta. A rede só vê textos cifrados.

2. Qual a função do TGT, e por que Alice não consegue lê-lo?

   **Resposta.** O TGT guarda a chave de sessão K_AT e a identidade de Alice, selados com a chave do TGS. Ele permite que Alice peça tíquetes de serviço sem repetir a senha. Alice não o lê porque não tem K_tgs; ela apenas o apresenta ao KDC, que o abre e confia no conteúdo.

3. Por que o tíquete não basta e é preciso um autenticador?

   **Resposta.** O tíquete circula no canal e Eva pode copiá-lo. O autenticador {alice, T}K_AB mostra que quem o apresenta conhece a chave de sessão naquele instante. Sem K_AB, Eva não monta um autenticador novo.

4. Eva reenvia o AP-REQ capturado dentro da tolerância de relógio. O que o impede de funcionar?

   **Resposta.** O carimbo de tempo sozinho não impede: dentro de 5 minutos o autenticador ainda é válido. O serviço precisa guardar os autenticadores recentes e recusar a repetição (KRB_AP_ERR_REPEAT). A janela de guarda é a própria tolerância de relógio.

5. O que é o ataque de adivinhação de senha contra o AS-REP, e como a pré-autenticação o dificulta?

   **Resposta.** Sem pré-autenticação, qualquer pessoa recebe do KDC um texto cifrado com a chave derivada da senha de Alice e pode testá-lo offline contra um dicionário. Com a pré-autenticação, o KDC só responde a quem prova conhecer K_c, e Eva não recebe nada para atacar. Um pedido legítimo capturado no canal ainda contém um dado cifrado com K_c, por isso a senha deve ser forte e o [RFC 6113](https://www.rfc-editor.org/rfc/rfc6113) (FAST) protege o pedido.

6. Por que o Kerberos depende de relógios sincronizados?

   **Resposta.** Porque os autenticadores carregam um horário e o serviço só os aceita dentro de uma tolerância (por padrão, 5 minutos). Um relógio muito desviado faz o serviço recusar acessos legítimos (KRB_AP_ERR_SKEW), e uma tolerância grande demais alarga a janela de repetição.

7. Qual a simplificação criptográfica deste laboratório em relação ao [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120)?

   **Resposta.** As chaves derivam da senha por PBKDF2 com SHA-256 e as mensagens são seladas com AES-256-GCM. O [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) define a derivação com PBKDF2 e HMAC-SHA-1 e a cifra AES-CTS com HMAC-SHA1. A estrutura do protocolo (tíquetes, autenticadores, nonces, carimbos) é a mesma; a interoperabilidade com um KDC real não é.

## 7. Limitações e cuidados

- As chaves derivam da senha por PBKDF2 com SHA-256 e as mensagens usam AES-256-GCM; o [RFC 3962](https://www.rfc-editor.org/rfc/rfc3962) define PBKDF2 com HMAC-SHA-1 e AES-CTS com HMAC-SHA1. O laboratório não interopera com um KDC real.
- Os tíquetes e as mensagens são serializados como JSON, não como estruturas ASN.1 do [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120); delegação, renovação de tíquetes e referências entre reinos não são representadas.
- O KDC reúne o serviço de autenticação (AS) e o de concessão de tíquetes (TGS), como na maioria das instalações. A defesa por FAST ([RFC 6113](https://www.rfc-editor.org/rfc/rfc6113)) é apenas citada.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **AP** | Application Protocol (exchange), troca com a aplicação | troca em que o cliente apresenta o tíquete e o autenticador ao serviço |
| **API** | Application Programming Interface, interface de programação de aplicações | conjunto de funções que um programa oferece a outros, como a Web Crypto API usada no navegador |
| **AS** | Authentication Service, serviço de autenticação | parte do KDC que verifica o cliente e entrega o tíquete de concessão de tíquetes (TGT) |
| **DES** | Data Encryption Standard, padrão de criptografia de dados | cifra de bloco de 64 bits com chave efetiva de 56 bits, padronizada em 1977 e hoje obsoleta |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **FAST** | Flexible Authentication Secure Tunneling | túnel que protege o pedido inicial do Kerberos contra a adivinhação de senha offline ([RFC 6113](https://www.rfc-editor.org/rfc/rfc6113)) |
| **GSS-API** | Generic Security Service Application Program Interface | interface genérica que as aplicações usam para obter autenticação do Kerberos ([RFC 4121](https://www.rfc-editor.org/rfc/rfc4121)) |
| **IV** | Initialization Vector, vetor de inicialização | valor que torna distintas duas cifragens com a mesma chave; em geral público, mas único ou imprevisível conforme o modo |
| **JSON** | JavaScript Object Notation | formato de texto para dados estruturados; no laboratório do Kerberos, serializa o conteúdo dos tíquetes |
| **KDC** | Key Distribution Center, centro de distribuição de chaves | terceiro de confiança do Kerberos que conhece a chave de cada participante e emite tíquetes |
| **PBKDF2** | Password-Based Key Derivation Function 2 | deriva uma chave de uma senha repetindo um HMAC muitas vezes, para encarecer a adivinhação ([RFC 8018](https://www.rfc-editor.org/rfc/rfc8018)) |
| **RC4** | Rivest Cipher 4 | cifra de fluxo antiga, hoje proibida em protocolos modernos por vieses no fluxo de chaves |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **TGS** | Ticket-Granting Service, serviço de concessão de tíquetes | parte do KDC que troca o TGT por tíquetes de serviço |
| **TGT** | Ticket-Granting Ticket, tíquete de concessão de tíquetes | tíquete emitido pelo AS, que permite pedir tíquetes de serviço sem repetir a senha |
| **UTC** | Coordinated Universal Time, tempo universal coordenado | referência de horário usada nos exemplos de TOTP e Kerberos |

