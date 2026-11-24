# LLM Wiki / Second Brain (Resumo ARCKHÉ)

## Por que isso Ã© importante?

- Chats de IA sÃ£o efÃªmeros â€” o conhecimento se perde
- Esse mÃ©todo faz o conhecimento acumular como juros
- A IA passa a agir como um â€œcolegaâ€ que lembra de tudo

---

## Simplicidade do Sistema

- Funciona em escala pessoal
- NÃ£o precisa de:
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
â”œâ”€â”€ raw/        â†’ conteÃºdo bruto (somente leitura)
â”œâ”€â”€ wiki/       â†’ conteÃºdo organizado pelo LLM
â”‚   â”œâ”€â”€ index.md
â”‚   â”œâ”€â”€ log.md
â”‚   â”œâ”€â”€ *.md
â””â”€â”€ CLAUDE.md   â†’ regras do sistema
```

---

## BenefÃ­cios

- Economia de tokens (~95% em alguns casos)
- TransformaÃ§Ã£o de dados dispersos em conhecimento estruturado
- Foco em â€œarquivos de ideiaâ€ em vez de cÃ³digo
- IntegraÃ§Ã£o natural com agentes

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

### IngestÃ£o

1. Adicionar conteÃºdo em `raw`
2. Pedir ao LLM: â€œingest this sourceâ€
3. O LLM:
   - lÃª
   - organiza
   - cria pÃ¡ginas
   - conecta
   - atualiza index e log

---

### IteraÃ§Ã£o

- Continuar adicionando conteÃºdo
- Repetir ingestÃ£o
- Sistema melhora continuamente

---

## Web Clipper

### FunÃ§Ã£o

Capturar conteÃºdo direto da internet para `raw`

### BenefÃ­cios

- evita copiar e colar
- acelera o fluxo
- mantÃ©m padrÃ£o limpo

### Fluxo

1. Abrir pÃ¡gina
2. Clicar na extensÃ£o
3. Enviar para `raw`
4. LLM processa

---

## Ideia Central

```
raw â†’ processamento LLM â†’ wiki organizada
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

Agora vocÃª Ã© meu agente de Wiki com LLM. Implemente exatamente este arquivo de ideia como meu segundo cÃ©rebro completo. Me guie passo a passo: crie o arquivo de esquema CLAUDE.md com todas as regras, configure index.md e log.md, defina convenÃ§Ãµes de pastas e me mostre o primeiro exemplo de ingestÃ£o. A partir de agora, toda interaÃ§Ã£o segue esse esquema.
