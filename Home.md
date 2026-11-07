# CryptoNet Lab

Laboratório Virtual de Criptografia e Protocolos Seguros, da Universidade de Brasília (UnB). Cada laboratório anima, passo a passo, uma operação criptográfica ou um protocolo, com fórmulas com os valores substituídos e a visão de quem observa a rede. Tudo roda no navegador, sem servidor.

- **Aplicação:** <https://peotta.github.io/CryptoNet/>
- **Código-fonte:** <https://github.com/peotta/CryptoNet>

Em todos os laboratórios, **Alice** e **Bob** são os participantes legítimos e **Eva** é a atacante (observadora passiva ou, quando há adulteração, ativa).

## Páginas

- [Laboratórios](laboratorios): índice dos laboratórios por categoria, com o motor e os padrões de cada um.
- [Arquitetura](arquitetura): camadas, contratos dos motores, motor de simulação, testes e como adicionar um laboratório.
- [Contribuindo](contribuindo): convenções do projeto e como esta wiki é gerada.

## Laboratórios por categoria

### Criptografia Clássica

- [Cifras de César e afim](laboratorio-cesar-afim): Disco de cifra, aritmética modular e a criptoanálise de Eva por força bruta e frequência das letras.
- [Substituição simples e análise de frequência](laboratorio-substituicao-frequencia): Chave de 26 letras (26! chaves) e a quebra por frequência, índice de coincidência e bigramas, com Eva como criptoanalista.
- [Vigenère, Kasiski e índice de coincidência](laboratorio-vigenere): Cifra polialfabética, tabela de Vigenère e como Eva descobre o tamanho e as letras da chave por Kasiski, IC e frequência por coluna.
- [Playfair e Hill](laboratorio-playfair-hill): Cifras poligráficas: digrafos em uma grade 5 × 5 e multiplicação por matriz módulo 26, com o ataque de texto claro conhecido contra o Hill.
- [Transposição e cifra produto](laboratorio-transposicao): Cerca de trilhos, transposição colunar e a combinação com substituição (confusão e difusão), com a anagramação de Eva.
- [Máquina Enigma](laboratorio-enigma): Enigma I: rotores, refletor, anéis e plugues, o caminho do sinal tecla a tecla e a criptoanálise de Eva por texto provável.
- [Enigma, fase 2: a Bombe](laboratorio-enigma-bombe): O ataque de Turing e Welchman: menu do texto provável, hipótese de plugue, propagação, contradição e paradas falsas, com Alice, Bob e Eva.
- [One-time pad](laboratorio-otp): Sigilo perfeito de Shannon, a maleabilidade e a destruição do sigilo quando a chave é reutilizada, com o arrasto de texto provável de Eva.

### Criptografia Simétrica

- [DES e Triple DES](laboratorio-des): A rede de Feistel de 16 rodadas operação por operação, a busca exaustiva de Eva contra a chave de 56 bits e o Triple DES, com Alice e Bob.
- [AES e modos de operação](laboratorio-aes): As rodadas do AES operação por operação e a comparação de ECB, CBC, CTR e GCM diante de Eva, que observa e altera a cifra.
- [ChaCha20](laboratorio-chacha20): Cifra de fluxo ARX ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)): quarter round e bloco operação por operação, nonce reutilizado e maleabilidade diante de Eva.
- [RC4 e o ataque ao WEP](laboratorio-rc4): Cifra de fluxo clássica: KSA e PRGA troca por troca, a maleabilidade e o ataque FMS, com que Eva recupera a chave do WEP por votação.
- [Primitivas: funções hash e HMAC](laboratorio-hash-hmac): SHA-2 reais, efeito avalanche visualizado bit a bit e HMAC calculado passo a passo ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)).

### Criptografia Assimétrica e Acordo de Chaves

- [RSA](laboratorio-rsa): Geração de chaves, cifragem, decifragem e assinatura digital, em versão didática (BigInt) e real (RSA-OAEP e RSA-PSS).
- [Diffie-Hellman](laboratorio-diffie-hellman): Acordo de chaves por um canal público, visão de Eva, derivação de chave com HKDF e o ataque do homem do meio.
- [ECDH, ECDSA e Ed25519](laboratorio-ecdh-assinaturas): Aritmética de curvas elípticas passo a passo, ECDH e ECDSA em uma curva didática (com o ataque ao nonce reutilizado) e assinaturas reais ECDSA P-256 e Ed25519.
- [Handshake do TLS 1.3](laboratorio-tls13): ECDHE, cronograma de chaves com HKDF, certificado, CertificateVerify e Finished, com Eva observando e como homem do meio.

### Criptografia Pós-Quântica

- [ML-KEM e reticulados (pós-quântica)](laboratorio-ml-kem): O problema LWE em escala didática e o ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)) passo a passo, com Eva observando e adulterando o texto cifrado, e a comparação de tamanhos com os algoritmos atuais.

### Autenticação e Protocolos Seguros

- [Needham-Schroeder e o ataque de Lowe](laboratorio-needham-schroeder): Autenticação mútua com chave pública em três mensagens, o ataque de Lowe com que Eva se passa por Alice diante de Bob e a correção que coloca a identidade de Bob na mensagem 2.
- [HOTP e TOTP: senhas de uso único](laboratorio-totp-hotp): Segundo fator dos aplicativos autenticadores ([RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) e [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)): contador, HMAC e truncamento dinâmico passo a passo, conferidos com os vetores das RFCs, e o que Eva consegue com um código capturado.
- [Kerberos: tíquetes e login único](laboratorio-kerberos): Autenticação por terceiro de confiança ([RFC 4120](https://www.rfc-editor.org/rfc/rfc4120)): as trocas AS, TGS e AP com tíquetes e autenticadores, a repetição do autenticador por Eva e a adivinhação da senha contra o KDC.

### DAP: Autorização de Transações

- [DAP: autorização visual de transações](laboratorio-dap): Segundo fator fora de banda por QR code: chave em duas metades, desafio com AES-256-CBC e HMAC-SHA-256, tela confiável do celular (WYSIWYS) e os ataques de Eva ao computador não confiável.

> Os modos didáticos usam parâmetros pequenos e não oferecem segurança real. Não utilize o projeto para proteger dados.

