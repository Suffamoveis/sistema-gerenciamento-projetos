# 📤 Instruções para GitHub - SUFFA Móveis

Guia completo para configurar e manter o repositório atualizado.

---

## 🎯 Próximos Passos

### 1. Clonar o Repositório Localmente (Opcional)

Se deseja trabalhar localmente com Git:

```bash
git clone https://github.com/Suffamoveis/sistema-gerenciamento-projetos.git
cd sistema-gerenciamento-projetos
```

### 2. Upload dos Arquivos

#### Opção A: Via GitHub Web (Recomendado para iniciantes)

1. Acesse: https://github.com/Suffamoveis/sistema-gerenciamento-projetos
2. Clique em **"Add file"** → **"Upload files"**
3. Arraste os arquivos:
   - `SUFFA_Moveis_v3.html`
   - `README.md`
   - `CHANGELOG.md`
   - `.claude.md`
   - `.gitignore`
   - `GUIA_USO.md`
4. Digite a mensagem: `🚀 Initial commit - Versão 3.0`
5. Clique em **"Commit changes"**

#### Opção B: Via Git CLI (Para usuários avançados)

```bash
# Adicionar todos os arquivos
git add .

# Criar commit
git commit -m "🚀 Initial commit - Versão 3.0 com logo SUFFA"

# Fazer push
git push origin main
```

---

## 🔄 Atualizar o Repositório (Sempre que houver alteração)

### Via GitHub Web

1. Acesse o repositório
2. Clique no arquivo a atualizar
3. Clique em **"Edit this file"** (ícone de lápis)
4. Faça as alterações
5. Clique em **"Commit changes"**
6. Adicione mensagem descritiva (ver modelos abaixo)
7. Clique em **"Commit"**

### Via Git CLI

```bash
# Editar arquivo localmente

# Adicionar ao staging
git add SUFFA_Moveis_v3.html

# Commit com mensagem descritiva
git commit -m "✨ [Feature] Descrição da alteração"

# Push para GitHub
git push origin main
```

---

## 📝 Modelos de Mensagem de Commit

### Novas Funcionalidades
```
✨ [Feature] Nome da funcionalidade

Descrição:
- O que foi adicionado
- Por que foi adicionado
- Como usar
```

**Exemplo:**
```
✨ [Feature] Adicionar modo escuro

Descrição:
- Novo tema escuro para olhos cansados
- Toggle no header para alternar temas
- Preferência salva no localStorage
```

### Correção de Bugs
```
🔧 [Fix] Descrição do bug corrigido

Descrição:
- Qual era o problema
- Qual era a causa
- Como foi resolvido
```

**Exemplo:**
```
🔧 [Fix] Corrigir salvatempo de tags ao editar

Descrição:
- Tags desapareciam após refresh
- Problema estava em validação do localStorage
- Agora valida corretamente antes de salvar
```

### Atualização de Design
```
🎨 [Design] Descrição da mudança visual

Descrição:
- Qual elemento foi alterado
- Como ficou diferente
- Benefício da mudança
```

**Exemplo:**
```
🎨 [Design] Melhorar contraste do editor de fases

Descrição:
- Fundo mais claro para melhor legibilidade
- Fonte maior no texto das fases
- Melhor espaçamento entre elementos
```

### Documentação
```
📝 [Docs] Atualizar documentação

Descrição:
- Qual seção foi atualizada
- O que foi adicionado
- Por que era necessário
```

### Atualização Geral
```
🔄 [Update] Descrição da atualização
```

### Lançamento de Versão
```
🚀 [Release] v3.1 - Descrição

Descrição:
- Principais mudanças
- Novas funcionalidades
- Bugs corrigidos
```

---

## 📋 Checklist Antes de Fazer Commit

Antes de cada alteração:

- [ ] Arquivo testado no navegador
- [ ] Sem erros no console (F12)
- [ ] Funciona no mobile
- [ ] Dados salvam corretamente
- [ ] Não quebrou nenhuma funcionalidade existente
- [ ] Mensagem de commit é clara e descritiva
- [ ] CHANGELOG.md será atualizado (se necessário)
- [ ] README.md será atualizado (se necessário)

---

## 🏷️ Criar Releases (Versões Estáveis)

Quando atingir uma versão estável (v3.1, v4.0, etc):

### Via GitHub Web

1. Acesse: https://github.com/Suffamoveis/sistema-gerenciamento-projetos/releases
2. Clique em **"Draft a new release"**
3. Preencha:
   - **Tag version**: `v3.1` (conforme versão semântica)
   - **Release title**: `v3.1 - Novas funcionalidades`
   - **Description**: Detalhes das mudanças (use o CHANGELOG)
4. Clique em **"Publish release"**

### Formato da Descrição

```markdown
## ✨ Novas Funcionalidades
- Feature 1 adicionada
- Feature 2 adicionada

## 🔧 Correções
- Bug 1 corrigido
- Bug 2 corrigido

## 🎨 Melhorias
- UI melhorada
- Performance otimizada

## 📝 Documentação
- README atualizado
- Guia de uso adicionado
```

---

## 📊 Estrutura do Repositório (Como Ficar)

```
sistema-gerenciamento-projetos/
├── SUFFA_Moveis_v3.html         (Arquivo principal)
├── README.md                     (Documentação principal)
├── CHANGELOG.md                  (Histórico de versões)
├── .claude.md                    (Instruções para Claude)
├── .gitignore                    (Arquivos a ignorar)
└── docs/
    ├── GUIA_USO.md              (Guia completo)
    └── INSTRUÇÕES_GITHUB.md     (Este arquivo)
```

---

## 🔐 Segurança e Boas Práticas

### ✅ Fazer

- ✅ Fazer commits pequenos e focados
- ✅ Usar mensagens descritivas
- ✅ Manter README.md atualizado
- ✅ Usar versionamento semântico
- ✅ Fazer backup regular dos dados

### ❌ Não Fazer

- ❌ Não commitar arquivos sensíveis
- ❌ Não fazer commits gigantes
- ❌ Não usar mensagens vagas ("Fix bug", "Update file")
- ❌ Não esquecer de atualizar documentação
- ❌ Não compartilhar tokens em commits

---

## 🌟 Recursos Úteis

### GitHub Docs Oficiais
- Primeiros passos: https://docs.github.com/pt/get-started
- Commits: https://docs.github.com/pt/github/committing-changes-to-your-project
- Releases: https://docs.github.com/pt/repositories/releasing-projects-on-github/about-releases

### Guias Rápidos
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Conventional Commits](https://www.conventionalcommits.org/pt-br/)
- [Semantic Versioning](https://semver.org/lang/pt-BR/)

---

## 🎓 Exemplo Completo: Uma Alteração Do Início ao Fim

### Cenário
O usuário pede: "Adicione um botão para limpar todos os dados"

### 1. Fazer a Alteração
- Edite `SUFFA_Moveis_v3.html`
- Adicione função JavaScript
- Adicione botão HTML
- Teste no navegador

### 2. Atualizar Documentação
- Update `README.md` mencionando a funcionalidade
- Update `CHANGELOG.md` com a mudança

### 3. Fazer Commit (Via GitHub Web)

**Commit 1 - Código**
```
✨ [Feature] Adicionar botão para limpar todos os dados

- Novo botão "🗑️ Limpar Tudo" no header
- Modal de confirmação para segurança
- Remove todos os projetos, designers e coleções
- Recarrega página com dados padrão
```

**Commit 2 - Documentação**
```
📝 [Docs] Atualizar documentação da função de limpeza

- Adicionar ao README.md
- Atualizar CHANGELOG.md
- Adicionar ao GUIA_USO.md
```

### 4. Atualizar Versão (Se necessário)
- Se for funcionalidade: v3.1
- Se for bug fix: v3.0.1
- Criar release no GitHub

---

## 🚀 Automação Futura

### Próximas Melhorias
- [ ] GitHub Actions para testes automáticos
- [ ] Deploy automático (GitHub Pages)
- [ ] Backup automático em nuvem
- [ ] Notificações de atualização
- [ ] Integração com ferramentas de CI/CD

---

## 📞 Suporte

Dúvidas sobre GitHub?

- 📚 [GitHub Docs em Português](https://docs.github.com/pt)
- 🎓 [GitHub Skills - Cursos Gratuitos](https://skills.github.com)
- 💬 [Comunidade GitHub](https://github.community)

---

## ✅ Conclusão

Seu repositório está pronto! Agora:

1. ✅ Faça upload dos arquivos via GitHub Web
2. ✅ Atualize a cada alteração com commits descritivos
3. ✅ Mantenha documentação atualizada
4. ✅ Use versionamento semântico
5. ✅ Crie releases para versões estáveis

**Seu projeto está no GitHub e pronto para colaboração!** 🎉

---

**Desenvolvido para SUFFA Móveis - 2024**
