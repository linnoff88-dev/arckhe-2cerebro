# LLM Wiki / Second Brain (Resumo ARCKHê)

## Por que isso êÂ© importante?

- Chats de IA sêÂ£o efêÂªmeros ê¢â¬â o conhecimento se perde
- Esse mêÂ©todo faz o conhecimento acumular como juros
- A IA passa a agir como um ê¢â¬Åcolegaê¢â¬Â que lembra de tudo

---

## Simplicidade do Sistema

- Funciona em escala pessoal
- NêÂ£o precisa de:
  - banco vetorial
  - embeddings
  - RAG complexo
- Stack:
  - pastas
  - Markdown
  - Obsidian
- O LLM usa `index.md` para navegar

---

## Estrutura de Arquivos

```
my-wiki/
ê¢âÅê¢ââ¬ê¢ââ¬ raw/        ê¢â â conteêÂºdo bruto (somente leitura)
ê¢âÅê¢ââ¬ê¢ââ¬ wiki/       ê¢â â conteêÂºdo organizado pelo LLM
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ index.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ log.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ *.md
ê¢ââê¢ââ¬ê¢ââ¬ CLAUDE.md   ê¢â â regras do sistema
```

---

## BenefêÂ­cios

- Economia de tokens (~95% em alguns casos)
- TransformaêÂ§êÂ£o de dados dispersos em conhecimento estruturado
- Foco em ê¢â¬Åarquivos de ideiaê¢â¬Â em vez de cêÂ³digo
- IntegraêÂ§êÂ£o natural com agentes

---

## Passo a Passo

1. Instalar Obsidian
2. Criar um vault
3. Abrir no VS Code ou ambiente do agente
4. Colar o prompt base
5. Criar estrutura inicial:
   - raw/
   - wiki/
   - index.md
   - log.md
   - CLAUDE.md

---

## Fluxo de Uso

### IngestêÂ£o

1. Adicionar conteêÂºdo em `raw`
2. Pedir ao LLM: ê¢â¬Åingest this sourceê¢â¬Â
3. O LLM:
   - lêÂª
   - organiza
   - cria pêÂ¡ginas
   - conecta
   - atualiza index e log

---

### IteraêÂ§êÂ£o

- Continuar adicionando conteêÂºdo
- Repetir ingestêÂ£o
- Sistema melhora continuamente

---

## Web Clipper

### FunêÂ§êÂ£o

Capturar conteêÂºdo direto da internet para `raw`

### BenefêÂ­cios

- evita copiar e colar
- acelera o fluxo
- mantêÂ©m padrêÂ£o limpo

### Fluxo

1. Abrir pêÂ¡gina
2. Clicar na extensêÂ£o
3. Enviar para `raw`
4. LLM processa

---

## Ideia Central

```
raw ê¢â â processamento LLM ê¢â â wiki organizada
```

---

## Ferramentas

- Obsidian
- Web Clipper
- VS Code (opcional)

---

## Prompt Base (EN)

You are now my LLM Wiki agent. Implement this exact idea file as my complete second brain. Guide me step-by-step: create the CLAUDE.md schema file with full rules, set up index.md and log.md, define folder conventions, and show me the first ingest example. From now on, every interaction follows the schema.

---

## Prompt Base (PT-BR)

Agora vocêÂª êÂ© meu agente de Wiki com LLM. Implemente exatamente este arquivo de ideia como meu segundo cêÂ©rebro completo. Me guie passo a passo: crie o arquivo de esquema CLAUDE.md com todas as regras, configure index.md e log.md, defina convenêÂ§êÂµes de pastas e me mostre o primeiro exemplo de ingestêÂ£o. A partir de agora, toda interaêÂ§êÂ£o segue esse esquema.
