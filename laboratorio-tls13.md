# Handshake do TLS 1.3

ECDHE, cronograma de chaves com HKDF, certificado, CertificateVerify e Finished, com Eva observando e como homem do meio.

- **Categoria:** Criptografia Assimétrica e Acordo de Chaves
- **Abrir o laboratório:** <https://peotta.github.io/CryptoNet/#/lab/tls13>
- **Motor:** real (Web Crypto: ECDHE P-256, HKDF-SHA-256, ECDSA P-256, HMAC e AES-128-GCM)
- **Código-fonte:** `src/labs/tls13/` (interface e fluxos) e `src/crypto/tls13.ts` (operações)
- **Padrões e referências:** [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (TLS 1.3; substitui a [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)); [RFC 8448](https://www.rfc-editor.org/rfc/rfc8448) (exemplos de handshakes do TLS 1.3, usados para conferir o cronograma de chaves); [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869) (HKDF); NIST [SP 800-52 Rev. 2](https://csrc.nist.gov/pubs/sp/800/52/r2/final) (diretrizes do NIST para TLS); [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) (ECDSA); NIST [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (AES-GCM).

## 1. Objetivos de aprendizagem

- Descrever as mensagens do handshake 1-RTT do TLS 1.3 (ClientHello, ServerHello, voo cifrado do servidor, Finished) e o que cada uma entrega.
- Acompanhar o ECDHE: por que as duas pontas chegam ao mesmo segredo e por que Eva, que vê as chaves públicas, não o obtém.
- Seguir o cronograma de chaves do TLS 1.3 (HKDF): Early Secret, Handshake Secret, Master Secret e os segredos de tráfego, conferidos com a [RFC 8448](https://www.rfc-editor.org/rfc/rfc8448).
- Distinguir o papel de cada verificação: certificado (quem é o dono da chave), CertificateVerify (posse da chave privada) e Finished (integridade da transcrição).
- Mostrar que a troca de chaves sozinha não autentica: o ataque do homem do meio e o que o impede.
- Explicar o sigilo adiante (chaves efêmeras) e a proteção dos registros por AES-128-GCM com nonce derivado do número de sequência.

## 2. Fundamentação

O handshake de 1-RTT do TLS 1.3 acorda a chave com ECDHE, deriva os segredos pelo cronograma de chaves (HKDF-Extract e HKDF-Expand-Label), autentica o servidor com certificado e CertificateVerify e confirma tudo com o Finished. Eva vê o ClientHello e o ServerHello, mas não as mensagens cifradas. Como homem do meio, ela só passa se o cliente deixar de validar o certificado.

Especificação.

- IETF. *The Transport Layer Security (TLS) Protocol Version 1.3*. [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), 2026, que substitui a [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446).

### 2.1 Diagramas do handshake e do cronograma de chaves

Os diagramas abaixo mostram o TLS 1.3 em si, antes dos cenários executados da seção 5. Alice é o cliente, Bob é o servidor e Eva observa o canal (e, quando indicado, o controla). **ECDHE** é o acordo de chaves com curvas elípticas efêmeras; **HKDF** é a função de derivação de chaves; o **transcrito** é o resumo de todas as mensagens do handshake até aquele ponto. As mensagens marcadas como cifradas já usam as chaves de handshake.

#### 2.1.1 Handshake completo de 1-RTT (ClientHello até os dados de aplicação)

Alice envia o ClientHello com um valor aleatório, as suítes aceitas e a sua parte do acordo ECDHE (key_share). Bob responde com o ServerHello, que traz a parte dele do ECDHE, e a partir daí os dois derivam o segredo de handshake e passam a cifrar tudo. Bob então envia, cifrados, as extensões, o certificado, o CertificateVerify (assinatura do transcrito com a chave privada do certificado) e o Finished (um HMAC do transcrito). Alice valida o certificado, a assinatura e o Finished, responde com o seu Finished e ambos derivam as chaves de tráfego da aplicação. Eva vê o ClientHello e o ServerHello, mas as demais mensagens estão cifradas.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (cliente)
    participant B as Bob (servidor)
    participant E as Eva
    A->>A: Gera o par ECDHE efêmero e um valor aleatório
    A->>B: ClientHello (valor aleatório, suítes e key_share)
    Note over E: Eva vê o ClientHello
    B->>B: Gera o par ECDHE efêmero
    B->>A: ServerHello (suíte escolhida e key_share)
    Note over E: Eva vê o ServerHello, mas<br/>não as próximas mensagens
    A->>A: Segredo ECDHE e chaves de handshake
    B->>B: Segredo ECDHE e chaves de handshake
    B->>A: EncryptedExtensions (cifrada)
    B->>A: Certificate (cifrada)
    B->>A: CertificateVerify, assinatura do transcrito (cifrada)
    B->>A: Finished, HMAC do transcrito (cifrada)
    A->>A: Valida o certificado, a assinatura e o Finished
    A->>B: Finished do cliente (cifrada)
    B->>B: Valida o Finished do cliente
    A->>A: Deriva as chaves de tráfego da aplicação
    B->>B: Deriva as chaves de tráfego da aplicação
    A->>B: Dados de aplicação (cifrados)
    B->>A: Dados de aplicação (cifrados)
```

*Figura 2.1.1 (sequência).* Handshake completo de 1-RTT.

#### 2.1.2 Cronograma de chaves com HKDF (do segredo ECDHE às chaves de tráfego)

Cada lado, com os mesmos insumos, executa a mesma sequência de derivações. Parte-se de um Early Secret (sem chave pré-compartilhada, entra um valor nulo). O Handshake Secret mistura o segredo ECDHE ao anterior com o HKDF-Extract, e dele saem, com o transcrito do ClientHello ao ServerHello, os segredos de tráfego de handshake de cada sentido. O Master Secret é derivado do Handshake Secret, e dele saem, com o transcrito até o Finished do servidor, os segredos de tráfego da aplicação. De cada segredo de tráfego o HKDF-Expand-Label extrai a chave e o IV usados pelo algoritmo de cifragem autenticada. Como o ECDHE é efêmero, o comprometimento futuro das chaves de longo prazo não expõe o tráfego passado (sigilo futuro).

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (cliente)
    participant B as Bob (servidor)
    Note over A,B: Mesmos insumos nos dois<br/>lados
    A->>A: Early Secret = HKDF-Extract(nulo, nulo)
    B->>B: Early Secret = HKDF-Extract(nulo, nulo)
    A->>A: Handshake Secret = HKDF-Extract(derivado do anterior, segredo ECDHE)
    B->>B: Handshake Secret = HKDF-Extract(derivado do anterior, segredo ECDHE)
    A->>A: Segredos de tráfego de handshake (cliente e servidor)
    B->>B: Segredos de tráfego de handshake (cliente e servidor)
    A->>A: Master Secret = HKDF-Extract(derivado do Handshake Secret, nulo)
    B->>B: Master Secret = HKDF-Extract(derivado do Handshake Secret, nulo)
    A->>A: Segredos de tráfego da aplicação
    B->>B: Segredos de tráfego da aplicação
    A->>A: Chave e IV = HKDF-Expand-Label de cada segredo
    B->>B: Chave e IV = HKDF-Expand-Label de cada segredo
```

*Figura 2.1.2 (sequência).* Cronograma de chaves com HKDF.

#### 2.1.3 Eva como homem do meio diante de um cliente que valida (a autenticação do servidor barra o ataque)

Eva intercepta o ClientHello e responde a Alice com o seu próprio ServerHello, fazendo o ECDHE com ela. Para completar o handshake, porém, precisa provar que é Bob. Se apresenta o seu próprio certificado, Alice o recusa, pois não é válido para o nome de Bob nem emitido por uma autoridade confiável. Se repassa o certificado verdadeiro de Bob, que é público, não consegue produzir o CertificateVerify, porque a assinatura do transcrito exige a chave privada de Bob. Nos dois casos Alice aborta o handshake. O ataque só passa se o cliente deixar de validar o certificado.

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (cliente)
    participant E as Eva
    participant B as Bob (servidor)
    A->>E: ClientHello (key_share de Alice)
    E->>A: ServerHello (key_share de Eva)
    Note over A,E: Alice e Eva derivam chaves<br/>de handshake
    alt Eva apresenta o próprio certificado
        E->>A: Certificate de Eva (cifrada)
        A->>A: O certificado não vale para o nome de Bob
        A->>E: Alerta e aborta o handshake
    else Eva repassa o certificado real de Bob
        E->>A: Certificate de Bob (cifrada)
        E->>A: CertificateVerify forjado (cifrada)
        A->>A: A assinatura não confere com a chave pública de Bob
        A->>E: Alerta e aborta o handshake
    end
    Note over B: Bob nunca chega a falar com<br/>Alice
```

*Figura 2.1.3 (sequência).* Eva como homem do meio diante de um cliente que valida.

### 2.2 O problema que o TLS 1.3 resolve

Alice (cliente) precisa falar com um servidor que ela **nunca encontrou antes**, por uma rede em que Eva escuta e pode alterar tudo. Ela precisa de três garantias: **confidencialidade** (só os dois leem), **integridade** (qualquer alteração é detectada) e **autenticação** (o servidor é mesmo quem diz ser). O TLS (*Transport Layer Security*) 1.3, especificado na [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), as obtém com um *handshake* (apresentação) de uma única ida e volta (1-RTT, *Round-Trip Time*), seguido de registros protegidos por um algoritmo AEAD (*Authenticated Encryption with Associated Data*).

O laboratório mostra duas ideias centrais. A primeira: a troca de chaves **sozinha não autentica ninguém**, e por isso o ECDHE (*Elliptic Curve Diffie-Hellman Ephemeral*) precisa vir acompanhado de um certificado, de uma assinatura (CertificateVerify) e de uma verificação de integridade da transcrição (Finished). A segunda: as chaves de sessão são **efêmeras**, o que dá sigilo adiante. Os objetivos de aprendizagem estão na Seção 1.

**Sobre as normas.** A [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) é a especificação vigente e **obsoleta** a [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), a [RFC 5246](https://www.rfc-editor.org/rfc/rfc5246) (TLS 1.2), a [RFC 5077](https://www.rfc-editor.org/rfc/rfc5077), a [RFC 6961](https://www.rfc-editor.org/rfc/rfc6961), a [RFC 7627](https://www.rfc-editor.org/rfc/rfc7627) e a [RFC 8422](https://www.rfc-editor.org/rfc/rfc8422). Para o governo dos Estados Unidos, a NIST [SP 800-52 Rev. 2](https://csrc.nist.gov/pubs/sp/800/52/r2/final) exige o suporte ao TLS 1.3 a partir de 1.º de janeiro de 2024. As derivações usam o HKDF da [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869).

### 2.3 Parâmetros e tamanhos

| Parâmetro | Valor no laboratório | Observação |
| --- | --- | --- |
| Suíte de cifras | TLS_AES_128_GCM_SHA256 | a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 9.1) exige que toda aplicação conforme a implemente |
| Troca de chaves | ECDHE sobre a P-256 (secp256r1) | a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 9.1) exige o suporte à secp256r1 e recomenda o X25519 |
| Assinatura | ECDSA P-256 com SHA-256 (ecdsa_secp256r1_sha256) | a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 9.1) exige o suporte a esse algoritmo |
| Função de hash e HKDF | SHA-256, saída de 32 bytes | Hash.length = 32 |
| Chave de tráfego | 16 bytes (AES-128) | HKDF-Expand-Label(segredo, "key", "", 16) |
| IV de tráfego | 12 bytes | HKDF-Expand-Label(segredo, "iv", "", 12) |
| Chave do Finished | 32 bytes | HKDF-Expand-Label(segredo, "finished", "", 32) |
| Etiqueta do GCM | 16 bytes | vai no fim de cada registro |
| Número de sequência | 64 bits | zero no primeiro registro de cada chave |
| Tamanho máximo do registro cifrado | 2^14 + 256 bytes | a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 5.2) manda encerrar com "record_overflow" se excedido |
| Limite de uso do AES-GCM | até 2^24,5 registros completos por chave | a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 5.5) exige trocar a chave (KeyUpdate) ou encerrar antes disso |
| Ponto público P-256 | 65 bytes (0x04, X e Y de 32 bytes) | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.3.8.2 |

O laboratório faz **uma só suíte e um só grupo**, sem negociação, sem HelloRetryRequest, sem retomada de sessão (PSK, *Pre-Shared Key*) e sem 0-RTT. O certificado é um registro didático, assinado por uma autoridade certificadora fictícia, e não um certificado X.509.

### 2.4 O algoritmo: o handshake e o cronograma de chaves

#### 2.4.1 O handshake 1-RTT

| Passo | Mensagem | Quem envia | O que entrega |
| --- | --- | --- | --- |
| 1 | ClientHello | Alice | número aleatório de 32 bytes e a chave pública ECDHE de Alice (key_share) |
| 2 | ServerHello | Bob | número aleatório de 32 bytes e a chave pública ECDHE de Bob |
| 3 | EncryptedExtensions | Bob | extensões do servidor (vazias no laboratório); já protegida pelas chaves do handshake |
| 4 | Certificate | Bob | o certificado: o nome, a chave pública de assinatura e a assinatura da autoridade |
| 5 | CertificateVerify | Bob | assinatura de Bob sobre o hash da transcrição até o Certificate |
| 6 | Finished | Bob | HMAC da transcrição até o CertificateVerify, com a chave do Finished |
| 7 | Finished | Alice | o mesmo cálculo, com a chave do Finished do cliente |
| 8 | Dados de aplicação | Alice | primeiro registro protegido pelas chaves de aplicação |

Depois do ServerHello, Bob e Alice calculam o mesmo segredo ECDHE, e tudo o que vem a seguir viaja **cifrado**.

#### 2.4.2 O cronograma de chaves

A [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 7.1) define HKDF-Expand-Label(Segredo, Rótulo, Contexto, Tamanho) como HKDF-Expand(Segredo, HkdfLabel, Tamanho), em que HkdfLabel tem o tamanho (2 bytes), o rótulo prefixado por "tls13 " e o contexto. Derive-Secret(Segredo, Rótulo, Mensagens) é o HKDF-Expand-Label com o contexto igual ao hash da transcrição (Transcript-Hash).

```mermaid
flowchart TD
  Z0["0 (32 bytes zero)"] --> E["Early Secret = HKDF-Extract(0, 0)"]
  E --> D1["Derive-Secret(., derived, vazio)"]
  D1 --> H["Handshake Secret = HKDF-Extract(derived, segredo ECDHE)"]
  H --> CH["c hs traffic e s hs traffic<br/>(hash de ClientHello até ServerHello)"]
  H --> D2["Derive-Secret(., derived, vazio)"]
  D2 --> M["Main Secret = HKDF-Extract(derived, 0)"]
  M --> AP["c ap traffic e s ap traffic<br/>(hash de ClientHello até o Finished do servidor)"]
  CH --> K1["chave, IV e finished_key do handshake"]
  AP --> K2["chave e IV da aplicação"]
```

*Figura 2.2.1 (cronograma de chaves do laboratório, sem PSK).* Na [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), o segredo que o laboratório chama de Master Secret é chamado de **Main Secret** (a norma observa que os rótulos continuam usando a palavra "master", por compatibilidade).

| Segredo | Cálculo | Entrada de contexto |
| --- | --- | --- |
| Early Secret | HKDF-Extract(0, 0) | sem PSK, os dois valores são 32 bytes zero |
| Handshake Secret | HKDF-Extract(Derive-Secret(Early, "derived", ""), segredo ECDHE) | |
| client_handshake_traffic_secret | Derive-Secret(Handshake, "c hs traffic", ClientHello...ServerHello) | hash das duas mensagens Hello |
| server_handshake_traffic_secret | Derive-Secret(Handshake, "s hs traffic", ClientHello...ServerHello) | idem |
| Main Secret | HKDF-Extract(Derive-Secret(Handshake, "derived", ""), 0) | |
| client_application_traffic_secret_0 | Derive-Secret(Main, "c ap traffic", ClientHello...Finished do servidor) | hash da transcrição até o Finished do servidor |
| server_application_traffic_secret_0 | Derive-Secret(Main, "s ap traffic", ClientHello...Finished do servidor) | idem |

A **transcrição** é a concatenação das mensagens de handshake **com o cabeçalho de tipo e tamanho, sem o cabeçalho do registro** ([RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.1). Cada segredo de tráfego gera a chave e o IV de um registro (seção 7.3). Depois de usar os segredos, a norma manda apagá-los.

### 2.5 O formato dos dados

Os desenhos abaixo mostram os campos que o laboratório monta. Os cinco primeiros esquemas são em bits (os dois primeiros e o quarto em escala), e o terceiro e o quinto são **fora de escala**, com 32 posições.

#### 2.5.1 O cabeçalho de uma mensagem de handshake

Conforme a [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 4), toda mensagem de handshake começa por um tipo de 1 byte e um comprimento de 3 bytes (uint24), seguidos do corpo. O laboratório monta as mensagens assim (função `handshakeMessage`).

```mermaid
packet-beta
  0-7: "msg_type"
  8-31: "length (uint24)"
```

*Esquema 1 (cabeçalho de uma mensagem de handshake, em escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| msg_type | 0 a 7 | 8 bits | tipo: 1 ClientHello, 2 ServerHello, 8 EncryptedExtensions, 11 Certificate, 15 CertificateVerify, 20 Finished |
| length | 8 a 31 | 24 bits | quantidade de bytes do corpo que segue |

#### 2.5.2 O registro protegido (TLSCiphertext)

Depois que as chaves existem, cada mensagem viaja em um registro com o cabeçalho abaixo ([RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 5.2). O tipo externo é sempre 23 e a versão é sempre 0x0303, por compatibilidade com equipamentos intermediários. O cabeçalho é o **dado associado** do AEAD.

```mermaid
packet-beta
  0-7: "opaque_type (23)"
  8-23: "legacy_record_version (0x0303)"
  24-39: "length"
  40-63: "encrypted_record (variável)"
```

*Esquema 2 (registro TLSCiphertext; só os 3 primeiros bytes do corpo aparecem no desenho).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| opaque_type | 0 a 7 | 8 bits | sempre 23 (application_data); o tipo verdadeiro vai dentro do registro cifrado |
| legacy_record_version | 8 a 23 | 16 bits | sempre 0x0303 |
| length | 24 a 39 | 16 bits | tamanho do registro cifrado, no máximo 2^14 + 256 |
| encrypted_record | 40 em diante | variável | a saída do AEAD: o texto cifrado e a etiqueta de 16 bytes |

#### 2.5.3 O que vai cifrado dentro do registro (TLSInnerPlaintext)

O conteúdo cifrado é a estrutura TLSInnerPlaintext: o conteúdo, o **tipo verdadeiro** (22 para handshake, 23 para dados da aplicação) e um preenchimento opcional de zeros. O laboratório não usa preenchimento.

```mermaid
packet-beta
  0-23: "content (variável)"
  24-24: "type"
  25-31: "zeros"
```

*Esquema 3 (TLSInnerPlaintext, fora de escala; cada posição vale 1 byte).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| content | 0 a 23 | variável | a mensagem de handshake ou os bytes da aplicação |
| type | 24 | 1 byte | o tipo verdadeiro do conteúdo |
| zeros | 25 a 31 | 0 ou mais bytes | preenchimento opcional (não usado no laboratório) |

#### 2.5.4 O nonce de cada registro

A [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 5.3) forma o nonce do AEAD assim: o número de sequência de 64 bits, em ordem de rede, é completado à esquerda com zeros até o tamanho do IV (12 bytes) e combinado por XOR com o IV de tráfego. O laboratório faz o mesmo (`recordNonce`).

```mermaid
packet-beta
  0-31: "zeros (32 bits)"
  32-95: "número de sequência (64 bits)"
```

*Esquema 4 (número de sequência alinhado ao tamanho de 96 bits do IV, em escala).* O resultado desse desenho é combinado por XOR, bit a bit, com o IV de 96 bits.

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Zeros | 0 a 31 | 32 bits | preenchimento à esquerda |
| Número de sequência | 32 a 95 | 64 bits | zero no primeiro registro e somado de 1 a cada registro; recomeça a cada chave |

#### 2.5.5 O conteúdo assinado no CertificateVerify

A assinatura do CertificateVerify não cobre o hash diretamente. A [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seção 4.5.2) define a concatenação de **64 bytes 0x20**, da **cadeia de contexto**, de um byte **0x00** e do **hash da transcrição** até o Certificate. A cadeia de contexto do servidor é "TLS 1.3, server CertificateVerify". O laboratório monta exatamente isso (`certificateVerifyContent`).

```mermaid
packet-beta
  0-11: "64 bytes 0x20"
  12-23: "contexto (33 bytes)"
  24-24: "00"
  25-31: "hash (32 bytes)"
```

*Esquema 5 (conteúdo assinado pelo servidor, fora de escala).*

| Campo | Bits no desenho | Tamanho | Função |
| --- | --- | --- | --- |
| Preenchimento | 0 a 11 | 64 bytes (cada um 0x20) | afasta o ataque de prefixo escolhido das versões anteriores |
| Contexto | 12 a 23 | 33 bytes | separa as assinaturas do servidor das do cliente e de outros protocolos |
| Separador | 24 | 1 byte (0x00) | termina a cadeia de contexto |
| Hash | 25 a 31 | 32 bytes (SHA-256) | Transcript-Hash(ClientHello ... Certificate) |

### 2.6 O que dá errado: erros de uso e defesas

| Erro de uso | Efeito | Por que acontece | Defesa | Fonte |
| --- | --- | --- | --- | --- |
| Cliente não valida o certificado nem o CertificateVerify | Eva, no meio, faz um ECDHE com cada lado e lê o tráfego | o ECDHE sozinho não autentica; o certificado é público e qualquer um o repete | validar o certificado e a assinatura do CertificateVerify, e encerrar com "decrypt_error" se falhar | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.5.2 |
| Não verificar o Finished | alterações na transcrição passam despercebidas | o Finished é a prova de integridade de toda a conversa | verificar o Finished e encerrar com "decrypt_error" se for incorreto | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.5.3 |
| Usar SHA-1 no CertificateVerify | assinatura sem a força necessária | o SHA-1 só existe na norma para certificados antigos | nunca usar o SHA-1 no CertificateVerify | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.5.2 |
| Não validar o ponto ECDHE do par | o cálculo opera sobre um ponto que não é uma chave válida | falta a verificação da curva | verificar que o ponto não é o infinito, que as coordenadas estão no intervalo e que ele está na curva | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 4.3.8.2 |
| Truncar os zeros à esquerda do segredo ECDHE | os dois lados podem divergir | versões anteriores do TLS removiam zeros | manter o tamanho constante do segredo | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 7.4.2 |
| Reusar o nonce do AES-GCM (repetir o número de sequência com a mesma chave) | o fluxo de chaves se repete, e o sigilo e a autenticação se perdem | o GCM exige um nonce único por chave | número de sequência de 64 bits que só cresce, e chave nova quando ele recomeça | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 5.3 |
| Cifrar registros demais com a mesma chave | perde-se a margem de segurança do AES-GCM | há limite de uso por chave | trocar a chave (KeyUpdate) ou encerrar antes de 2^24,5 registros completos | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 5.5 |
| Aceitar registros acima do tamanho máximo | exaustão de recursos | o limite é 2^14 + 256 bytes | encerrar a conexão com "record_overflow" | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 5.2 |
| Guardar os segredos depois de usá-los | o sigilo adiante enfraquece | segredos guardados permitem decifrar o tráfego passado | apagar os segredos e as chaves efêmeras ao terminar | [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846), seção 7.1 |

### 2.7 O que cada parte do laboratório mostra

O laboratório executa um handshake **real** com a Web Crypto (ECDHE, HKDF, ECDSA, HMAC e AES-128-GCM), em dois cenários, com Alice como cliente e Bob como servidor.

- **Cenário normal:** as chaves públicas do ECDHE, o segredo compartilhado, o cronograma de chaves, o voo cifrado do servidor, as três verificações de Alice (certificado, CertificateVerify e Finished) e a mensagem de aplicação.
- **Cenário com Eva ativa:** Eva faz um ECDHE com Alice, repete o certificado verdadeiro de Bob e assina com a sua própria chave. Com a opção "Alice verifica o certificado e o CertificateVerify" marcada, o CertificateVerify falha e Alice encerra. Desmarcada, Alice aceita e Eva lê a mensagem.

Cenários recomendados, nesta ordem:

1. **Handshake normal:** acompanhe o ECDHE, o Early, o Handshake e o Main Secret, e confira que os dois lados chegam às mesmas chaves.
2. **Eva só observa:** Eva vê as chaves públicas e o tráfego cifrado, mas não obtém o segredo.
3. **Eva ativa, com Alice validando:** o CertificateVerify falha, porque Eva não tem a chave privada do certificado.
4. **Eva ativa, sem Alice validar:** o handshake termina "com sucesso" e Eva lê a mensagem. A troca de chaves sem autenticação não protege.

### 2.8 Limites do modelo

- Há uma só suíte (TLS_AES_128_GCM_SHA256) e um só grupo (P-256), sem negociação, HelloRetryRequest, retomada de sessão (PSK) nem 0-RTT.
- As mensagens têm campos reduzidos: o ClientHello e o ServerHello levam apenas a versão (0x0303), o número aleatório e a chave pública ECDHE, sem o identificador de sessão, a lista de suítes, os métodos de compressão e as extensões previstos na estrutura da [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) (seções 4.2.2 e 4.2.3). Portanto, as mensagens do laboratório não seguem o formato real do protocolo.
- O certificado é um registro didático (nome, chave e assinatura de uma autoridade fictícia), e não um certificado X.509 com cadeia, validade e revogação.
- Um único registro carrega todo o voo do servidor, sem fragmentação nem preenchimento.
- O laboratório não implementa o KeyUpdate, os alertas além do encerramento, nem a autenticação do cliente.
- Não foram consultados a [RFC 8448](https://www.rfc-editor.org/rfc/rfc8448) (os traços de exemplo com que o laboratório diz conferir o cronograma de chaves), a [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116) e a existência de uma revisão posterior da norma do NIST sobre TLS posterior à Rev. 2.
- A implementação é didática, sem proteção contra canal lateral, e não deve proteger dados reais.

> **Aviso:** a partir deste ponto são apresentados os cenários para simulação em laboratório, com Alice, Bob e Eva como participantes.

## 3. Participantes

Alice e Bob são os participantes legítimos; Eva é a atacante (observadora passiva ou, quando há adulteração, ativa). As tabelas abaixo listam o que cada um mantém em cada cenário.

| Participante | Papel | Dados que pode guardar (tipo) |
| --- | --- | --- |
| Alice | Cliente | Chave efêmera privada (segredo); Segredo ECDHE (segredo); Segredo do handshake (segredo); Chaves de tráfego do handshake (segredo); Chaves da aplicação (segredo); Mensagem de aplicação (texto claro) |
| Bob | Servidor | Chave de identidade (ECDSA) (segredo); Chave efêmera privada (segredo); Segredo ECDHE (segredo); Segredo do handshake (segredo); Chaves da aplicação (segredo); Mensagem recebida (texto claro) |
| Eva | Atacante (observa e, se puder, intercepta o canal) | Observado no canal (texto cifrado); Chave efêmera de Eva (segredo); Segredo ECDHE com Alice (segredo); Voo falsificado (texto cifrado); Texto lido por Eva (texto claro) |

## 4. Como ler os diagramas

Cada figura é um diagrama de sequência gerado a partir da mesma definição de protocolo que anima o laboratório: as colunas são os participantes, o tempo corre de cima para baixo e cada faixa horizontal é o início de uma etapa. Os valores numéricos e as chaves não aparecem aqui (são aleatórios ou dependem das entradas); eles são mostrados nas fórmulas do próprio laboratório.

- Seta cheia: mensagem enviada pelo canal, com o rótulo do que trafega.
- Número no início do rótulo: ordem da interação no diagrama, de cima para baixo.
- Botão Ampliar diagrama (no site): abre o diagrama em tela cheia, com zoom.
- `[adulterada]` no início do rótulo: a mensagem foi alterada em trânsito por Eva.
- Faixa com texto: título da etapa que começa naquele ponto.

**Lista de figuras**

- [Figura 5.1.1](#511-handshake-normal-com-eva-observando): Handshake normal, com Eva observando
- [Figura 5.1.2](#512-eva-como-homem-do-meio-com-o-cliente-validando): Eva como homem do meio, com o cliente validando

## 5. Cenários

### 5.1 Handshake

#### 5.1.1 Handshake normal, com Eva observando

**Entradas usadas:** servidor banco.exemplo.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Alice envia o ClientHello
  n_alice->>n_bob: ClientHello
  Note over n_alice,n_eva: Bob envia o ServerHello
  n_bob->>n_alice: ServerHello
  Note over n_alice,n_eva: Bob envia o voo cifrado
  n_bob->>n_alice: Registro cifrado (voo do servidor)
  Note over n_alice,n_eva: Alice envia o seu Finished
  n_alice->>n_bob: Finished (cifrado)
  Note over n_alice,n_eva: O registro atravessa o canal
  n_alice->>n_bob: Registro de aplicação
```

*Figura 5.1.1 (sequência).* Handshake normal, com Eva observando: 5 mensagens, entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice gera o par efêmero (ECDHE) | Geração do par de chaves ECDHE P-256. |
| 2 | Alice envia o ClientHello | Envio do ClientHello. |
| 3 | Bob gera o par efêmero (ECDHE) | Geração do par de chaves ECDHE P-256. |
| 4 | Bob envia o ServerHello | Envio do ServerHello. |
| 5 | Alice calcula o segredo ECDHE | Cálculo ECDH: a · (chave pública recebida). |
| 6 | Bob calcula o segredo ECDHE | Cálculo ECDH com a chave pública de Alice. |
| 7 | Eva tenta obter o segredo | Nenhum cálculo viável: faltam as chaves privadas. |
| 8 | Alice deriva o segredo do handshake | HKDF-Extract(derived, segredo ECDHE). |
| 9 | Alice deriva as chaves de tráfego do handshake | Derive-Secret(HS, "c hs traffic" e "s hs traffic", Hash(ClientHello..ServerHello)). |
| 10 | Bob deriva o segredo do handshake | HKDF-Extract(derived, segredo ECDHE). |
| 11 | Bob deriva as chaves de tráfego do handshake | Derive-Secret(HS, "c hs traffic" e "s hs traffic", Hash(ClientHello..ServerHello)). |
| 12 | Bob assina o CertificateVerify | Assinatura ECDSA da transcrição com a chave de identidade de Bob. |
| 13 | Bob calcula o Finished | HMAC-SHA-256(chave do Finished, H(transcrição)). |
| 14 | Bob envia o voo cifrado | Envio do registro cifrado. |
| 15 | Alice verifica o certificado | Verificação da assinatura da autoridade certificadora. |
| 16 | Alice verifica o CertificateVerify | Verificação da assinatura ECDSA da transcrição. |
| 17 | Alice verifica o Finished | Recálculo do HMAC e comparação. |
| 18 | Alice deriva as chaves da aplicação | Derive-Secret(Master, "c ap traffic" e "s ap traffic", H(CH..Finished)). |
| 19 | Alice envia o seu Finished | Envio do Finished cifrado com a chave do handshake do cliente. |
| 20 | Bob deriva as chaves da aplicação | Derive-Secret(Master, "c ap traffic" e "s ap traffic", H(CH..Finished)). |
| 21 | Alice protege a mensagem de aplicação | Cifragem AES-128-GCM do registro. |
| 22 | O registro atravessa o canal | Envio do registro de aplicação. |
| 23 | Bob decifra a mensagem | Decifragem AES-128-GCM. |
| 24 | Eva não lê nada | Avaliação do resultado. |

**Veredito do cenário:** Alice e Bob derivaram as mesmas chaves, e Eva, que viu as duas chaves públicas efêmeras e todos os registros, não consegue obter o segredo ECDHE: isso exigiria uma das chaves privadas (problema do logaritmo discreto em curvas elípticas). Como as chaves efêmeras são descartadas, um vazamento posterior da chave do servidor não decifra este tráfego (sigilo adiante).

#### 5.1.2 Eva como homem do meio, com o cliente validando

**Entradas usadas:** cliente valida o certificado.

```mermaid
sequenceDiagram
  autonumber
  participant n_alice as Alice
  participant n_bob as Bob
  participant n_eva as Eva
  Note over n_alice,n_eva: Eva intercepta o ClientHello
  n_alice->>n_eva: ClientHello
  Note over n_alice,n_eva: Eva responde a Alice com um ServerHello falso
  n_eva->>n_alice: [adulterada] ServerHello
  Note over n_alice,n_eva: Eva envia o voo do "servidor" a Alice
  n_eva->>n_alice: [adulterada] Registro cifrado (voo do servidor)
```

*Figura 5.1.2 (sequência).* Eva como homem do meio, com o cliente validando: 3 mensagens (2 adulteradas), entre Alice, Bob e Eva.

| Etapa | Título | Operação |
| --- | --- | --- |
| 1 | Alice gera o par efêmero (ECDHE) | Geração do par de chaves ECDHE P-256. |
| 2 | Eva intercepta o ClientHello | Envio do ClientHello. |
| 3 | Eva gera o próprio par efêmero | Geração do par ECDHE de Eva. |
| 4 | Eva responde a Alice com um ServerHello falso | Envio do ServerHello. |
| 5 | Alice calcula o segredo ECDHE | Cálculo ECDH: a · (chave pública recebida). |
| 6 | Eva calcula o segredo ECDHE | Cálculo ECDH com a chave pública de Alice. |
| 7 | Alice deriva o segredo do handshake | HKDF-Extract(derived, segredo ECDHE). |
| 8 | Alice deriva as chaves de tráfego do handshake | Derive-Secret(HS, "c hs traffic" e "s hs traffic", Hash(ClientHello..ServerHello)). |
| 9 | Eva deriva o segredo do handshake | HKDF-Extract(derived, segredo ECDHE). |
| 10 | Eva deriva as chaves de tráfego do handshake | Derive-Secret(HS, "c hs traffic" e "s hs traffic", Hash(ClientHello..ServerHello)). |
| 11 | Eva tenta assinar o CertificateVerify | Assinatura ECDSA da transcrição com a chave de Eva. |
| 12 | Eva calcula um Finished válido | HMAC-SHA-256(chave do Finished, H(transcrição)). |
| 13 | Eva envia o voo do "servidor" a Alice | Envio do registro cifrado. |
| 14 | Alice verifica o certificado | Verificação da assinatura da autoridade certificadora. |
| 15 | Alice verifica o CertificateVerify | Verificação da assinatura ECDSA da transcrição. |
| 16 | O handshake é interrompido: Eva não lê nada | Avaliação do resultado. |

**Veredito do cenário:** Eva fez um handshake próprio com Alice, usando uma chave efêmera sua, e repetiu o certificado verdadeiro de Bob (que é público). Mas o CertificateVerify exige uma assinatura com a chave privada do servidor, que Eva não tem, e Alice interrompeu o handshake: CertificateVerify inválido: a assinatura não corresponde à chave pública do certificado (decrypt_error). Observe que o Finished de Eva estava correto: ele prova apenas que ela conhece as chaves da sessão, e não quem ela é. É a autenticação do servidor que impede o ataque, e não a troca de chaves.

## 6. Perguntas de fixação

1. Por que o handshake do TLS 1.3 precisa de apenas uma ida e volta (1-RTT)?

   **Resposta.** Porque o cliente já envia a sua chave pública efêmera (key_share) no ClientHello, apostando em um grupo que o servidor aceite. O servidor responde com a sua no ServerHello e já envia o certificado e o Finished cifrados no mesmo voo. No TLS 1.2 eram duas idas e voltas, pois a troca de chaves só começava depois da negociação dos parâmetros.

2. Eva vê as chaves públicas A e B do ECDHE. Por que não consegue calcular o segredo?

   **Resposta.** O segredo é x(a · B) = x(b · A). Obtê-lo a partir de A = a · G e B = b · G é o problema Diffie-Hellman em curvas elípticas, e a única via conhecida é resolver o logaritmo discreto (descobrir a ou b), inviável na curva P-256 com a computação clássica. Computadores quânticos de grande escala quebrariam esse problema, motivo da migração para trocas de chaves pós-quânticas.

3. Qual a diferença entre o certificado, o CertificateVerify e o Finished?

   **Resposta.** O certificado liga um nome (por exemplo banco.exemplo) a uma chave pública, com assinatura de uma autoridade certificadora; é público e qualquer um pode repeti-lo. O CertificateVerify é uma assinatura da transcrição do handshake com a chave privada correspondente: prova posse da chave e amarra a identidade a esta sessão. O Finished é um HMAC da transcrição com uma chave derivada do segredo do handshake: prova que quem o enviou conhece as chaves e que nenhuma mensagem foi alterada, mas não prova identidade.

4. No ataque do homem do meio, por que Eva consegue um Finished válido, mas é descoberta?

   **Resposta.** Eva fez um ECDHE próprio com Alice, então conhece as chaves do handshake e calcula um Finished correto. Ela pode repetir o certificado verdadeiro de Bob, que é público. Mas o CertificateVerify exige uma assinatura com a chave privada de Bob, que ela não tem; uma assinatura feita com outra chave falha na verificação contra a chave do certificado. Alice interrompe o handshake. A defesa é a autenticação do servidor, e não a troca de chaves.

5. O que é sigilo adiante (forward secrecy) e como o TLS 1.3 o garante?

   **Resposta.** É a propriedade de que o vazamento futuro das chaves de longo prazo não permite decifrar tráfego passado. No TLS 1.3 o segredo de sessão vem de chaves ECDHE efêmeras, descartadas ao fim do handshake, e a chave de identidade do servidor só assina: ela não protege a chave de sessão. Quem gravar o tráfego e roubar a chave do servidor depois não consegue decifrá-lo. Na troca RSA do TLS 1.2 isso não valia, e por isso ela foi removida.

6. Como o TLS 1.3 evita reutilizar o mesmo nonce no AES-GCM em cada registro?

   **Resposta.** O nonce de cada registro é o IV de tráfego (12 bytes, derivado por HKDF) combinado por XOR com o número de sequência de 64 bits, que cresce a cada registro e recomeça a cada nova chave. Assim cada registro tem um nonce distinto sem enviá-lo no canal. Reutilizar um nonce no GCM destruiria o sigilo e a autenticidade, como mostram os laboratórios de ChaCha20 e de AES.

## 7. Limitações e cuidados

- Suíte única (TLS_AES_128_GCM_SHA256) e grupo único (P-256); não há negociação, HelloRetryRequest, retomada de sessão (PSK) nem 0-RTT.
- O certificado é gerado no laboratório e não é validado por uma cadeia de uma autoridade certificadora real.
- Uso exclusivamente didático: os laboratórios não devem proteger dados reais.

## 8. Glossário

Significado e finalidade das siglas usadas neste documento.

| Sigla | Significado | Para que serve |
| --- | --- | --- |
| **AEAD** | Authenticated Encryption with Associated Data, cifra autenticada com dados associados | cifra que protege o sigilo e a integridade juntos e também autentica dados que ficam em claro, como cabeçalhos |
| **AES** | Advanced Encryption Standard, padrão de criptografia avançado | cifra de bloco de 128 bits com chaves de 128, 192 ou 256 bits, padronizada no [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| **AES-GCM** | AES no modo Galois/Counter | cifra autenticada de uso corrente no TLS e em armazenamento: cifra e detecta alteração com a mesma chave |
| **ECDH** | Elliptic Curve Diffie-Hellman, Diffie-Hellman em curvas elípticas | acordo de chaves que obtém o mesmo segredo compartilhado com chaves bem menores que as do DH clássico |
| **ECDHE** | Elliptic Curve Diffie-Hellman Ephemeral, Diffie-Hellman efêmero em curvas elípticas | ECDH com chaves novas a cada sessão, o que dá sigilo perfeito para a frente |
| **ECDSA** | Elliptic Curve Digital Signature Algorithm, algoritmo de assinatura digital em curvas elípticas | assinatura digital sobre curvas elípticas ([FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)) |
| **FIPS** | Federal Information Processing Standards, padrões federais de processamento de informação | padrões do NIST de uso obrigatório nos órgãos americanos, como o [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) (AES) e o [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) |
| **GCM** | Galois/Counter Mode, modo de Galois com contador | modo de operação que cifra em modo contador e autentica com um hash universal; é um modo AEAD ([SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)) |
| **HKDF** | HMAC-based Key Derivation Function, função de derivação de chaves baseada em HMAC | extrai e expande um segredo em várias chaves independentes ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)) |
| **HMAC** | Keyed-Hash Message Authentication Code, código de autenticação de mensagem com chave | autentica uma mensagem com uma chave secreta e uma função de hash ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) |
| **HS** | Handshake Secret, segredo do handshake | segredo do cronograma de chaves do TLS 1.3 de que saem as chaves de tráfego do handshake |
| **IETF** | Internet Engineering Task Force | organização aberta que desenvolve e publica os padrões da Internet, as RFCs |
| **IV** | Initialization Vector, vetor de inicialização | valor que torna distintas duas cifragens com a mesma chave; em geral público, mas único ou imprevisível conforme o modo |
| **NIST** | National Institute of Standards and Technology, Instituto Nacional de Padrões e Tecnologia (EUA) | publica os padrões criptográficos federais americanos, como os FIPS e as SP 800 |
| **PSK** | Pre-Shared Key, chave pré-compartilhada | segredo combinado antes da sessão, usado para autenticar ou derivar chaves |
| **RSA** | Rivest, Shamir e Adleman | sistema de chave pública cuja segurança vem da dificuldade de fatorar o produto de dois primos grandes; cifra e assina |
| **SHA-1** | Secure Hash Algorithm 1 | hash de 160 bits com colisões demonstradas; evitado em assinaturas, mas ainda usado no HMAC do HOTP e do TOTP |
| **SHA-256** | Secure Hash Algorithm, saída de 256 bits | hash da família SHA-2 de uso mais comum |
| **SP** | Special Publication, publicação especial | série de recomendações do NIST, como a [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) (modos de operação) e a [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) (modo GCM) |
| **TLS** | Transport Layer Security, segurança da camada de transporte | protocolo que cifra e autentica a comunicação entre cliente e servidor; sucessor do SSL |
| **XOR** | Exclusive OR, ou exclusivo | operação bit a bit que combina o texto claro com o fluxo de chave e é a sua própria inversa |

