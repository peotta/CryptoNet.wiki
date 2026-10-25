# Contribuindo

## Convenções

- Idioma: português do Brasil, em tom acadêmico, direto e impessoal. Termos técnicos consagrados em inglês podem ser mantidos, com o significado esclarecido na primeira ocorrência.
- Pontuação: não usar travessão longo nem meia-risca (use hífen, dois-pontos, barra ou parênteses).
- Rigor técnico: levantar as RFCs e os padrões vigentes no [rfc-editor.org](https://www.rfc-editor.org), conferir versões substituídas (por exemplo, a RFC 8446 foi substituída pela RFC 9846), citar a RFC e a seção e registrar as simplificações do laboratório.
- Segurança: os modos didáticos são inseguros por construção e assim devem ser identificados na interface; ataques ficam no nível didático e dentro do navegador.
- Atores: Alice e Bob são os legítimos; Eva (atacante) só aparece quando Alice e Bob se comunicam.
- Nada avança sozinho: cada etapa executa uma única operação e só avança com a confirmação do aluno.
- Antes de enviar: `npm run typecheck` e `npm test`.
- Commits em português, com verbo na terceira pessoa do presente e sem prefixo (por exemplo, "Adiciona o laboratório de ChaCha20").

## Como adicionar um laboratório

Veja a seção "Como adicionar um laboratório" da página [Arquitetura](arquitetura). Em resumo: criar `src/labs/<nome>/`, escrever o fluxo como `ProtocolDefinition`, registrar a entrada em `src/labs/registry.ts`, acrescentar a especificação do laboratório em `scripts/gerar-wiki.mjs` e regenerar a documentação.

## Como esta wiki é gerada

As páginas são geradas pelo código, a partir do registro, dos textos e dos fluxos de cada laboratório:

```bash
npm run docs:labs                  # gera docs/laboratorios/ (versionado junto com o código)
npm run wiki -- <pasta-de-saida>   # gera as páginas da wiki
```

Para publicar, clone `CryptoNet.wiki.git`, copie os `.md` gerados, faça o commit e o push. Como a wiki é pública, a publicação só ocorre com autorização expressa do autor. Edições manuais nas páginas geradas são sobrescritas na próxima geração. As páginas `Home`, `arquitetura` (cópia de `docs/arquitetura.md`), `laboratorios`, `contribuindo`, `_Sidebar` e `_Footer` também são geradas.

