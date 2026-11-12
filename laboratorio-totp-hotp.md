# HOTP e TOTP: senhas de uso único

Segundo fator dos aplicativos autenticadores ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) e [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)): contador, HMAC e truncamento dinâmico passo a passo, conferidos com os vetores das RFCs, e o que Eva consegue com um código capturado.

- **Categoria:** Autenticação e Protocolos Seguros
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/totp-hotp>
- **Motor:** real (HMAC pela Web Crypto API) com truncamento dinâmico calculado passo a passo
- **Código-fonte:** `src/labs/totp-hotp/` (interface e fluxos) e `src/crypto/otpAuth.ts` (operações)
- **Padrões e referências:** [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) (HOTP: algoritmo de senha de uso único baseado em HMAC) e [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (TOTP: algoritmo de senha de uso único baseado em tempo), seção 5.2 sobre a validação; [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (HMAC) e [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) (Base32, usado na entrega do segredo por QR code); As RFCs 4226 e 6238 são informativas e continuam vigentes: não foram substituídas nem atualizadas.

## 1. Objetivos de aprendizagem

- Calcular um código HOTP passo a passo: contador de 8 bytes, HMAC, truncamento dinâmico e redução a 6 dígitos ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226)).
- Explicar como o TOTP troca o contador de eventos pelo contador de tempo e por que Alice e Bob chegam ao mesmo código sem trocar mensagens ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)).
- Conferir a implementação contra os vetores de teste publicados nas duas RFCs.
- Mostrar por que um código capturado por Eva deixa de valer depois da janela e por que o servidor deve registrar o último contador aceito.
- Reconhecer os limites do TOTP: não resiste a phishing em tempo real e depende de limitar as tentativas, pois o código tem poucos dígitos.

## 2. Fundamentação

O HOTP e o TOTP são as senhas de uso único dos aplicativos autenticadores. Alice e Bob compartilham um segredo K; a cada autenticação, Alice calcula o HMAC de um contador de 8 bytes com K, aplica o truncamento dinâmico (os 4 bits menos significativos do último byte dão o deslocamento de 4 bytes, de que se apaga o bit de sinal) e reduz o inteiro a 6 dígitos. Bob repete a conta e compara.

No HOTP o contador é o número de códigos gerados; no TOTP é o número de passos de 30 segundos desde 1970, e por isso Alice e Bob chegam ao mesmo código sem trocar mensagens e o código expira sozinho. O código prova a posse do segredo, mas não cifra nada e não identifica o site em que é digitado.

Por isso Eva lê o código no canal e o usa se o servidor ainda o aceitar, repete-o dentro da janela se o servidor não registrar o último contador aceito ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.2), retransmite-o em tempo real a partir de um site falso (phishing) e tenta adivinhá-lo, o que só é contido limitando as tentativas. A Parte A calcula o código operação por operação e confere os vetores das RFCs; a Parte B executa quatro cenários com Alice, Bob e Eva.

**Especificações e artigo de origem.**

- M'Raihi, D.; Bellare, M.; Hoornaert, F.; Naccache, D.; Ranen, O. *HOTP: An HMAC-Based One-Time Password Algorithm*. [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), dez. 2005.
- M'Raihi, D.; Machani, S.; Pei, M.; Rydell, J. *TOTP: Time-Based One-Time Password Algorithm*. [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), maio 2011.
- Lamport, L. *Password authentication with insecure communication*. Communications of the ACM, v. 24, n. 11, p. 770-772, nov. 1981, origem da ideia de senhas de uso único derivadas por função unidirecional. [DOI 10.1145/358790.358797](https://doi.org/10.1145/358790.358797).

### 2.1 Diagramas do HOTP e do TOTP

Os diagramas abaixo mostram o HOTP e o TOTP antes dos cenários executados da seção 5. Alice é a usuária, com um aplicativo autenticador, Bob é o servidor e Eva observa o canal e age na rede. **K** é o segredo compartilhado, **C** o contador de 8 bytes e **T** o horário Unix. O último diagrama é um fluxograma do cálculo do código.

#### 2.1.1 Cadastro do segredo e acesso com o código ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) e [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238))

No cadastro, Bob gera o segredo K e o entrega a Alice por um canal separado, em geral um QR code com K em Base32; Eva não participa dessa etapa. A cada acesso, o aplicativo de Alice calcula o contador (no TOTP, C = ⌊T / 30⌋), o HMAC de C com K e o código de 6 dígitos, e Alice o digita junto da senha. Bob repete o cálculo para o contador atual e os vizinhos e compara. Eva lê o código no canal, mas ele não revela K, pois sair do HMAC para o segredo exige inverter a função.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    B->>A: Segredo K em Base32, por QR code
    Note over A,B: K guardado nos dois lados<br/>e fora do alcance de Eva
    A->>A: C = piso(T / 30)
    A->>A: H = HMAC(K, C)
    A->>A: Código = truncamento de H, 6 dígitos
    A->>B: Usuário, senha e código
    Note over E: Eva lê o código<br/>no canal
    B->>B: Calcula o código para<br/>C - 1, C e C + 1
    B->>B: Compara com o recebido
    B->>A: Acesso concedido
```

*Figura 2.1.1 (sequência).* Cadastro do segredo e acesso com o código.

#### 2.1.2 O que Eva consegue com o código capturado ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.2)

O código vale só para um contador. Se Eva o apresenta depois da janela (mais de um passo de diferença), Bob o recusa. Dentro da janela, Eva o repete e Bob o aceita de novo, a menos que tenha guardado o último contador aceito: a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) exige que o verificador não aceite uma segunda tentativa de um código já validado. O ataque que o TOTP não impede é o de retransmissão em tempo real: Alice digita o código em um site falso de Eva, e Eva o repassa na hora ao servidor verdadeiro, porque o código não está vinculado ao site em que é digitado.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice
    participant B as Bob
    participant E as Eva
    A->>B: Código do contador C
    B->>B: Aceita e guarda<br/>o contador C
    Note over E: Eva captura o código
    E->>B: Código, 90 s depois
    B->>E: Recusa: fora da janela
    E->>B: Código, 5 s depois
    B->>E: Recusa: contador C já aceito
    Note over A,E: Phishing em tempo real
    A->>E: Código digitado em site falso
    E->>B: Código retransmitido na hora
    B->>E: Aceita: o código não prova<br/>em qual site foi digitado
```

*Figura 2.1.2 (sequência).* O que Eva consegue com o código capturado.

#### 2.1.3 Estrutura interna: do contador ao código de 6 dígitos (fluxograma)

O contador de 64 bits é autenticado com o segredo (HMAC-SHA-1 no padrão, com 20 bytes de saída). O truncamento dinâmico usa os 4 bits menos significativos do último byte como deslocamento, copia 4 bytes a partir dali e apaga o bit mais significativo (máscara 0x7FFFFFFF), o que evita ambiguidade de sinal. O resto da divisão por 10^6 dá o código. No HOTP o contador é o número de códigos gerados; no TOTP é o tempo dividido pelo passo de 30 segundos.

```mermaid
flowchart TD
    M{"Variante"} -->|"HOTP"| CE["C = contador de eventos"]
    M -->|"TOTP"| CT["C = piso de T dividido por 30"]
    CE --> CB["C em 8 bytes, big-endian"]
    CT --> CB
    K["Segredo K"] --> H["H = HMAC de C com K, 20 bytes no SHA-1"]
    CB --> H
    H --> O["Deslocamento = 4 bits menos significativos do último byte"]
    O --> Q["Copia 4 bytes a partir do deslocamento"]
    Q --> MK["Apaga o bit mais significativo: máscara 0x7FFFFFFF"]
    MK --> R["Código = inteiro mod 10^6, com zeros à esquerda"]
```

*Figura 2.1.3 (estrutura interna).* Estrutura interna: do contador ao código de 6 dígitos.

### 2.2 O problema que o HOTP e o TOTP resolvem

Uma senha fixa, se vazar uma vez, vale para sempre. As **senhas de uso único** (OTP, *One-Time Password*) trocam a cada autenticação: Alice e Bob compartilham um segredo K, e a cada acesso Alice mostra um **código curto** calculado a partir de K e de um valor que muda. O código prova a **posse do segredo** (algo que o usuário tem), sem revelá-lo. O HOTP (*HMAC-based One-Time Password*) usa um **contador** como valor variável; o TOTP (*Time-based One-Time Password*) usa o **tempo**.

A [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) especifica o HOTP, e a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) especifica o TOTP como uma variante do HOTP. As duas continuam vigentes. Os objetivos de aprendizagem estão na Seção 1.

**O que o código não faz.** Ele não cifra nada e não identifica o site em que é digitado. Por isso, ele reduz o risco de um vazamento de senha, mas não impede um atacante que consiga o código e o use a tempo, como mostram os cenários de Eva.

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor | Observação |
| --- | --- | --- |
| Segredo K | de 1 byte em diante no laboratório; a [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) (requisito R6) exige ao menos 128 bits e recomenda 160 bits | o vetor da RFC usa os 20 bytes "12345678901234567890" |
| Tamanho do segredo no TOTP | a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (seção 5.1) recomenda o tamanho da saída do HMAC | 20 bytes (SHA-1), 32 (SHA-256) ou 64 (SHA-512) |
| Contador | 64 bits (8 bytes), em ordem de bytes alta primeiro | no HOTP, o número de códigos gerados |
| Passo de tempo X | 30 s (valor padrão) | a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (seção 5.2) recomenda 30 s como equilíbrio entre segurança e uso |
| Origem do tempo T0 | 0 (1.º de janeiro de 1970) | valor padrão da [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (seção 4.1) |
| Contador do TOTP | T = piso((tempo Unix - T0) / X) | com T0 = 0 e X = 30, T = 1 aos 59 s e T = 2 aos 60 s |
| Função HMAC | HMAC-SHA-1 (padrão da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226)); o laboratório oferece também SHA-256 e SHA-512 | a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) permite os três |
| Saída do HMAC | 20, 32 ou 64 bytes | |
| Dígitos do código | 6 a 9 no laboratório | a [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) (seção 5.3) exige ao menos 6 dígitos e fala em 7 e 8 |
| Janela do servidor | o passo atual e um vizinho de cada lado | a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (seção 5.2) recomenda no máximo um passo de atraso de rede |

### 2.4 O algoritmo: do segredo ao código

A [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) (seção 5.3) define o cálculo em três passos.

| Passo | Cálculo | Observação |
| --- | --- | --- |
| 1. HMAC | HS = HMAC(K, C), com C o contador de 8 bytes | HS tem 20 bytes no SHA-1 |
| 2. Truncamento dinâmico | o deslocamento é o valor dos 4 bits menos significativos do último byte de HS; P são os 4 bytes de HS a partir desse deslocamento; usam-se os 31 últimos bits de P | o bit mais significativo é apagado para evitar ambiguidade entre inteiros com e sem sinal |
| 3. Redução | D = (inteiro de 31 bits) mod 10^dígitos | com zeros à esquerda até completar os dígitos |

No HOTP, o contador C é um número mantido pelas duas partes. No TOTP, C = T, o número de passos de tempo desde T0 ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 4.2). Por isso o prover e o verificador chegam ao mesmo código **sem trocar mensagens**, e o código **expira sozinho** ao fim do passo.

**Exemplo (vetor da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), Apêndice D).** Com K = "12345678901234567890" e C = 0: HS tem 20 bytes, começa em cc93cf18 e termina em e4b0 (valor completo no Apêndice D da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226)). O último byte é 0xb0, cujos 4 bits baixos valem 0, então o deslocamento é 0. Os 4 bytes de HS a partir da posição 0 são cc93cf18, e apagar o bit mais alto dá 4c93cf18 = 1284755224. Reduzindo módulo 10^6, o código é **755224**. Para C = 1, o código é 287082.

### 2.5 O formato dos dados

#### 2.5.1 O contador de 8 bytes

O HMAC recebe o contador como 8 bytes, em ordem de bytes alta primeiro ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), seção 5.2). O laboratório o monta assim (função `counterToBytes`), e a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (seção 4.2) exige que o valor de T caiba em mais de 32 bits, por causa do ano de 2038.

```mermaid
packet-beta
  0-63: "Contador C (64 bits, big-endian)"
```

*Esquema 1 (entrada de dados do HMAC, em escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Contador C | 0 a 63 | 64 bits (8 bytes) | no HOTP, o número de códigos; no TOTP, o número de passos de tempo T |

#### 2.5.2 A saída do HMAC-SHA-1 e o truncamento dinâmico

O desenho mostra os 20 bytes de HS **no exemplo do contador 0**, em que o deslocamento é 0. Em outro código, o deslocamento muda de 0 a 15, e o trecho de 4 bytes se move dentro do HS ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), seção 5.3).

```mermaid
packet-beta
  0-0: "x"
  1-31: "31 bits do código"
  32-151: "demais bytes de HS (15 bytes)"
  152-155: "4 bits"
  156-159: "desloc."
```

*Esquema 2 (HS de 160 bits no exemplo do contador 0, em escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Bit apagado | 0 | 1 bit | o bit mais significativo de P, apagado pela máscara 0x7FFFFFFF |
| 31 bits do código | 1 a 31 | 31 bits | o inteiro que será reduzido módulo 10^dígitos |
| Demais bytes | 32 a 151 | 120 bits (15 bytes) | não usados neste exemplo |
| 4 bits altos do último byte | 152 a 155 | 4 bits | não usados |
| Deslocamento | 156 a 159 | 4 bits | os 4 bits baixos do último byte; no exemplo, valem 0 |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Aceitar o mesmo código duas vezes no mesmo passo | Eva, que leu o código no canal, o reusa dentro da janela | o código é o mesmo durante todo o passo de tempo | recusar o segundo uso depois de uma validação bem-sucedida, registrando o último contador aceito | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.2 |
| Janela de validação grande | mais tempo para Eva usar um código capturado | cada passo extra amplia a janela de ataque | no máximo um passo de tolerância; passo padrão de 30 s | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.2 |
| Não limitar as tentativas | Eva adivinha o código (1 em 10^6, com 6 dígitos) | o código truncado é curto, e a força bruta é possível | limitar as tentativas, com atrasos crescentes ou bloqueio, valendo entre sessões | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), seção 7.3 |
| Janela de ressincronização do HOTP grande | mais códigos válidos para o atacante e risco de negação de serviço | a janela à frente do contador é uma região de aceitação | janela o menor possível; pedir uma sequência de códigos consecutivos | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), seção 7.4 |
| Segredo curto ou previsível | o código pode ser reproduzido por quem testar segredos | o segredo é o único elemento secreto | segredo aleatório de ao menos 128 bits, de preferência 160 bits ou o tamanho do HMAC | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), requisito R6; [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.1 |
| Guardar os segredos sem proteção no servidor | quem invadir a base reproduz os códigos de todos | o servidor precisa do segredo em claro para validar | guardar os segredos em área protegida, cifrados, e expô-los só durante a validação | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.1 |
| Código digitado em um site falso (retransmissão em tempo real) | o site falso repassa o código ao site verdadeiro dentro do passo, e Eva entra | o código não identifica o site em que é digitado | verificação de origem (como o WebAuthn), que o laboratório não implementa | limite do TOTP; laboratório |
| Transmitir o código ou o segredo por canal inseguro | o código ou o segredo vazam | a RFC recomenda canal seguro | usar TLS ou IPsec | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), requisito RP3; [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.1 |
| Usar só o código, sem outro fator | quem obtém o código entra | o código prova só a posse do segredo | combinar com algo que o usuário sabe, como uma senha | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226), requisito RP1 |

### 2.7 O que cada parte do laboratório mostra

- **Parte A (do segredo ao código):** o segredo em Base32 e em bytes, o contador, o HMAC, o deslocamento, os 4 bytes, a máscara e a redução, operação por operação, com a conferência dos vetores das RFCs.
- **Parte B (cenários com Alice, Bob e Eva):** o servidor de Bob valida códigos de Alice, e Eva tenta o código observado, a repetição dentro da janela, o código retransmitido em tempo real a partir de um site falso e a adivinhação.

Cenários recomendados, nesta ordem:

1. **HOTP, contador 0:** segredo "12345678901234567890", 6 dígitos. Confira o HMAC, que começa em cc93cf18 e termina em e4b0, o deslocamento 0 e o código 755224.
2. **TOTP, tempo 59 s:** com o passo de 30 s, o contador é 1. O vetor da [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (8 dígitos, SHA-1) dá 94287082.
3. **Código observado por Eva:** Eva usa o código capturado enquanto o servidor ainda o aceita.
4. **Repetição dentro da janela:** sem o registro do último contador aceito, o servidor aceita o código de novo; com o registro, recusa.
5. **Retransmissão em tempo real:** o código passa por um site falso, e o TOTP sozinho não impede.
6. **Adivinhação:** compare a probabilidade de acertar um código de 6 dígitos com e sem limite de tentativas.

### 2.8 Limites do modelo

- O HMAC é o da Web Crypto, e o segredo é gerado no navegador; nada é armazenado.
- O servidor do laboratório aceita o contador atual e um vizinho de cada lado. Servidores reais podem usar outra tolerância e ressincronizar o relógio do usuário ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 6, que não foi consultada).
- O laboratório aceita 6 a 9 dígitos, enquanto as RFCs falam em 6, 7 e 8.
- O cenário de retransmissão em tempo real mostra o limite do TOTP; a defesa por verificação de origem (WebAuthn) não está implementada.
- Não foram consultados a [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (HMAC), a [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) (Base32), o formato do URI de provisionamento dos aplicativos autenticadores, a [RFC 6030](https://www.rfc-editor.org/rfc/rfc6030) e os errata das [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) e 6238.
- A implementação é didática, sem proteção contra canal lateral, e não deve proteger dados reais.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Usuária (aplicativo autenticador) | Segredo compartilhado K (segredo); Contador C (8 bytes) (parâmetro público); HMAC(K, C) (segredo); Inteiro de 31 bits (parâmetro público); Código de uso único (assinatura ou etiqueta); Horário do aparelho (parâmetro público) |
| Bob | Servidor de autenticação | Segredo compartilhado K (segredo); Código recebido (assinatura ou etiqueta); Código esperado (assinatura ou etiqueta); Último contador aceito (parâmetro público) |
| Eva | Atacante (observa e age na rede) | Código capturado (assinatura ou etiqueta); Palpites (assinatura ou etiqueta) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-hotp-com-o-contador-0-vetor-da-rfc-4226httpswwwrfc-editororgrfcrfc4226): HOTP com o contador 0 (vetor da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226))
- [Figura 5.1.2](#512-totp-no-instante-59-s-vetor-da-rfc-6238httpswwwrfc-editororgrfcrfc6238): TOTP no instante 59 s (vetor da [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238))
- [Figura 5.2.1](#521-código-vencido): Código vencido
- [Figura 5.2.2](#522-repetição-do-código-dentro-da-janela): Repetição do código dentro da janela
- [Figura 5.2.3](#523-repetição-recusada-pelo-servidor): Repetição recusada pelo servidor
- [Figura 5.2.4](#524-phishing-em-tempo-real): Phishing em tempo real
- [Figura 5.2.5](#525-adivinhar-o-código): Adivinhar o código

## 5. Cenários

### 5.1 Do segredo ao código

#### 5.1.1 HOTP com o contador 0 (vetor da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226))

**Entradas usadas:** segredo "12345678901234567890", contador 0, 6 dígitos, HMAC-SHA-1.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  Note over n_alice,n_bob: Alice digita o código no site
  n_alice->>n_bob: Código
```

*Figura 5.1.1 (sequência).* HOTP com o contador 0 (vetor da [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226)): 1 mensagem, entre Alice e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice usa o contador de eventos | Codificação do contador em 8 bytes. |
| 3 | Alice calcula o HMAC-SHA-1 | HMAC-SHA-1 do contador com a chave K. |
| 4 | Alice escolhe a posição do truncamento | Leitura dos 4 bits menos significativos do último byte do HMAC. |
| 5 | Alice extrai 4 bytes e apaga o bit de sinal | Extração de 4 bytes e máscara 0x7FFFFFFF. |
| 6 | Alice reduz o inteiro a 6 dígitos | Resto da divisão por 10^6. |
| 7 | Alice digita o código no site | Envio do código ao servidor. |
| 8 | Bob calcula o mesmo código | Repetição do cálculo no servidor e comparação. |
| 9 | Os códigos coincidem | Avaliação do resultado. |

**Veredito do cenário:** Autenticação aceita: Alice provou conhecer K.

#### 5.1.2 TOTP no instante 59 s (vetor da [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238))

**Entradas usadas:** segredo "12345678901234567890", tempo 59 s, 8 dígitos, HMAC-SHA-1.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  Note over n_alice,n_bob: Alice digita o código no site
  n_alice->>n_bob: Código
```

*Figura 5.1.2 (sequência).* TOTP no instante 59 s (vetor da [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)): 1 mensagem, entre Alice e Bob.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice converte o horário em um contador | Divisão do tempo Unix pelo passo de 30 s e codificação em 8 bytes. |
| 3 | Alice calcula o HMAC-SHA-1 | HMAC-SHA-1 do contador com a chave K. |
| 4 | Alice escolhe a posição do truncamento | Leitura dos 4 bits menos significativos do último byte do HMAC. |
| 5 | Alice extrai 4 bytes e apaga o bit de sinal | Extração de 4 bytes e máscara 0x7FFFFFFF. |
| 6 | Alice reduz o inteiro a 8 dígitos | Resto da divisão por 10^8. |
| 7 | Alice digita o código no site | Envio do código ao servidor. |
| 8 | Bob calcula o mesmo código | Repetição do cálculo no servidor e comparação. |
| 9 | Os códigos coincidem | Avaliação do resultado. |

**Veredito do cenário:** Autenticação aceita: Alice provou conhecer K.

### 5.2 Alice, Bob e Eva

#### 5.2.1 Código vencido

**Entradas usadas:** segredo fixo, primeiro acesso às 13:30:10 UTC, segundo acesso 90 s depois.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia o código ao servidor
  n_alice->>n_bob: Código
  Note over n_alice,n_eva: Eva tenta usar o código 90 s depois
  n_eva->>n_bob: Código capturado
```

*Figura 5.2.1 (sequência).* Código vencido: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice gera o código do instante atual | Cálculo de TOTP(K, T) no aparelho de Alice. |
| 3 | Alice envia o código ao servidor | Envio do código pela rede. |
| 4 | Bob valida o código | Cálculo dos códigos esperados e comparação. |
| 5 | Eva tenta usar o código 90 s depois | Reapresentação do código capturado. |
| 6 | Bob recusa o código vencido | Cálculo dos códigos esperados e comparação. |
| 7 | O código vencido não serve a Eva | Avaliação do resultado. |

**Veredito do cenário:** Eva leu o código no canal, mas 90 segundos depois ele já não vale: o servidor só aceita os contadores vizinhos do atual. O código captado é inútil fora da janela de 30 s (com tolerância de um passo).

#### 5.2.2 Repetição do código dentro da janela

**Entradas usadas:** servidor sem registro do último contador aceito.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia o código ao servidor
  n_alice->>n_bob: Código
  Note over n_alice,n_eva: Eva repete o código 5 s depois
  n_eva->>n_bob: Código capturado
```

*Figura 5.2.2 (sequência).* Repetição do código dentro da janela: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice gera o código do instante atual | Cálculo de TOTP(K, T) no aparelho de Alice. |
| 3 | Alice envia o código ao servidor | Envio do código pela rede. |
| 4 | Bob valida o código | Cálculo dos códigos esperados e comparação. |
| 5 | Eva repete o código 5 s depois | Repetição do código capturado. |
| 6 | Bob aceita o código pela segunda vez | Cálculo dos códigos esperados e comparação. |
| 7 | Eva entrou com o código repetido | Avaliação do resultado. |

**Veredito do cenário:** Eva repetiu o código 5 segundos depois, ainda dentro da janela, e o servidor o aceitou de novo. Sem registrar o último contador aceito, "uso único" vale só para o relógio, não para o servidor. A [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) exige que o verificador não aceite uma segunda tentativa de um código já validado.

#### 5.2.3 Repetição recusada pelo servidor

**Entradas usadas:** servidor com registro do último contador aceito.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia o código ao servidor
  n_alice->>n_bob: Código
  Note over n_alice,n_eva: Eva repete o código 5 s depois
  n_eva->>n_bob: Código capturado
```

*Figura 5.2.3 (sequência).* Repetição recusada pelo servidor: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice gera o código do instante atual | Cálculo de TOTP(K, T) no aparelho de Alice. |
| 3 | Alice envia o código ao servidor | Envio do código pela rede. |
| 4 | Bob valida o código | Cálculo dos códigos esperados e comparação. |
| 5 | Eva repete o código 5 s depois | Repetição do código capturado. |
| 6 | Bob recusa o código já usado | Cálculo dos códigos esperados e comparação. |
| 7 | A repetição foi barrada | Avaliação do resultado. |

**Veredito do cenário:** Eva repetiu o código dentro da janela, mas o servidor guardou o contador do último código aceito e recusou a repetição. É a defesa exigida pela [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238), seção 5.2.

#### 5.2.4 Phishing em tempo real

**Entradas usadas:** Eva retransmite o código 4 s depois.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice digita o código em um site falso de Eva
  n_alice->>n_eva: Código
  Note over n_alice,n_eva: Eva repassa o código ao servidor verdadeiro em 4 s
  n_eva->>n_bob: Código retransmitido
```

*Figura 5.2.4 (sequência).* Phishing em tempo real: 2 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Alice gera o código do instante atual | Cálculo de TOTP(K, T) no aparelho de Alice. |
| 3 | Alice digita o código em um site falso de Eva | Envio do código ao site falso. |
| 4 | Eva repassa o código ao servidor verdadeiro em 4 s | Retransmissão do código ao servidor. |
| 5 | Bob valida o código | Cálculo dos códigos esperados e comparação. |
| 6 | O TOTP não impediu o phishing | Avaliação do resultado. |

**Veredito do cenário:** Alice digitou o código em um site falso de Eva, que o repassou ao servidor verdadeiro 4 segundos depois, ainda dentro da janela. O TOTP não vincula o código ao site em que ele é digitado, então não resiste a esse ataque de retransmissão em tempo real. A defesa é um fator que verifica a origem, como o WebAuthn.

#### 5.2.5 Adivinhar o código

**Entradas usadas:** cinco palpites antes do bloqueio da conta.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva faz 5 palpites
  n_eva->>n_bob: 5 palpites
```

*Figura 5.2.5 (sequência).* Adivinhar o código: 1 mensagem, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice e Bob compartilham o segredo | Nenhum cálculo: o segredo já é conhecido por Alice e por Bob. |
| 2 | Eva faz 5 palpites | Envio de palpites ao servidor. |
| 3 | Bob recusa todos e bloqueia a conta | Comparação de cada palpite e bloqueio. |
| 4 | Eva calcula a chance de sucesso | Cálculo da probabilidade de acerto. |
| 5 | O limite de tentativas protegeu a conta | Avaliação do resultado. |

**Veredito do cenário:** Com 3 códigos válidos em 10^6, cada palpite acerta com probabilidade 0,000003. Com o bloqueio após 5 erros, a chance total de Eva é de cerca de 0,0015%. Sem limite de tentativas, o código de 6 dígitos cairia em minutos.

## 6. Perguntas de fixação

1. Por que Alice e Bob geram o mesmo código TOTP sem trocar nenhuma mensagem?

   **Resposta.** Porque ambos têm o segredo K e calculam o mesmo contador C = ⌊T / 30⌋ a partir do horário Unix. O código é HOTP(K, C), uma função determinística de K e de C. Basta que os relógios estejam próximos, e por isso o servidor aceita também os contadores vizinhos.

2. Por que o HMAC é truncado, e por que a posição do corte muda de código para código?

   **Resposta.** O HMAC-SHA-1 tem 20 bytes e o usuário digita 6 dígitos, então é preciso reduzir. O truncamento dinâmico usa os 4 bits menos significativos do último byte como deslocamento: como esse byte é imprevisível sem K, o corte cai em lugares diferentes do HMAC e nenhum trecho fixo é exposto. A máscara 0x7FFFFFFF apaga o bit de sinal para que todas as implementações cheguem ao mesmo inteiro.

3. Eva leu o código no canal. Por que ela não consegue usá-lo mais tarde?

   **Resposta.** O código vale só para o contador em que foi gerado. O servidor aceita o contador atual e, no máximo, os vizinhos. Passados cerca de 90 segundos, o contador está três passos adiante e o código capturado não coincide com nenhum dos aceitos. Dentro da janela, porém, ele serve, e é por isso que o servidor deve guardar o último contador aceito.

4. O que a [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) exige do servidor depois de aceitar um código?

   **Resposta.** Que não aceite uma segunda tentativa com o mesmo código (seção 5.2). Para isso o servidor registra o último contador validado e recusa qualquer código de contador igual ou menor. Sem esse registro, Eva repete o código lido no canal dentro da mesma janela e entra.

5. O TOTP protege contra um site falso que repassa o código ao site verdadeiro na hora?

   **Resposta.** Não. O código não está vinculado ao site em que é digitado, então Eva o retransmite ao servidor verdadeiro dentro dos 30 segundos. A proteção exige um fator que verifique a origem, como o WebAuthn, em que a assinatura inclui o domínio.

6. Um código de 6 dígitos não é fácil de adivinhar? O que o torna aceitável?

   **Resposta.** Há 10^6 códigos e o servidor aceita 3 por vez, então cada palpite acerta com probabilidade de 3 em um milhão. Sem limite, a busca terminaria em minutos. O que o torna aceitável é limitar as tentativas e bloquear a conta após poucos erros: com 5 tentativas, a chance de Eva é de cerca de 0,0015%.

7. Qual a diferença entre HOTP e TOTP, e quando o HOTP ainda é usado?

   **Resposta.** O HOTP usa um contador de eventos que avança a cada código e precisa ser ressincronizado se o usuário gerar códigos sem usá-los; o código vale até ser usado. O TOTP usa o tempo e expira sozinho. O HOTP continua em tokens de hardware sem relógio, como chaves com um botão.

## 7. Limitações e cuidados

- O HMAC é o da Web Crypto API, e o segredo é gerado no navegador; nada é armazenado.
- O servidor do laboratório aceita o contador atual e um vizinho de cada lado; servidores reais podem usar outra tolerância e também ressincronizar o relógio do usuário.
- O cenário de phishing mostra o limite do TOTP; a defesa por verificação de origem (WebAuthn) não é implementada neste laboratório.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **ACM** | Association for Computing Machinery | sociedade científica que edita periódicos e anais de computação, como o Communications of the ACM |
| **API** | Application Programming Interface, interface de programação de aplicações | conjunto de funções que um programa oferece a outros, como a Web Crypto API usada no navegador |
| **DOI** | Digital Object Identifier, identificador de objeto digital | identificador permanente de uma publicação, que leva ao artigo pelo endereço doi.org |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **HOTP** | HMAC-based One-Time Password, senha de uso único baseada em HMAC | código de uso único derivado de um segredo e de um contador de eventos ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226)) |
| **QR** | Quick Response, resposta rápida | código de barras bidimensional; entrega o segredo do TOTP ao aplicativo autenticador, e no DAP leva a chave pelo canal óptico |
| **RFC** | Request for Comments, pedido de comentários | documento numerado do IETF que define ou descreve um protocolo da Internet; cada documento do projeto cita as RFCs com link para o RFC Editor |
| **SHA-1** | Secure Hash Algorithm 1 | hash de 160 bits com colisões demonstradas; evitado em assinaturas, mas ainda usado no HMAC do HOTP e do TOTP |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **SHA-512** | Secure Hash Algorithm, saída de 512 bits | hash da família SHA-2 com palavras de 64 bits |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |
| **TOTP** | Time-based One-Time Password, senha de uso único baseada em tempo | código que muda a cada 30 segundos, derivado de um segredo e do relógio ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)), usado como segundo fator |
| **URI** | Uniform Resource Identifier, identificador uniforme de recurso | texto padronizado que nomeia um recurso; os aplicativos autenticadores o usam para receber o segredo e os parâmetros do código |
| **UTC** | Coordinated Universal Time, tempo universal coordenado | referência de horário usada nos exemplos de TOTP e Kerberos |

