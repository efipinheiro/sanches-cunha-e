# Guia de Publicação — Sanches Cunha Advocacia

Este guia explica como publicar o site em diferentes plataformas.

---

## 📋 Conteúdo do Projeto

O arquivo `sanches_cunha_website_completo.zip` contém:

- **client/** — Frontend React 19 + Tailwind 4 + shadcn/ui
- **server/** — Placeholder para compatibilidade
- **shared/** — Tipos compartilhados
- **package.json** — Dependências do projeto
- **vite.config.ts** — Configuração Vite
- **tsconfig.json** — Configuração TypeScript

---

## 🚀 Publicação em Diferentes Plataformas

### 1. **Vercel** (Recomendado para React)

**Passos:**

1. Faça login em [vercel.com](https://vercel.com)
2. Clique em "New Project"
3. Selecione "Import Git Repository" ou faça upload do ZIP
4. Escolha a pasta `client/` como raiz do projeto
5. Configure as variáveis de ambiente (se necessário)
6. Clique em "Deploy"

**Vantagens:**
- Deploy automático com Git
- Suporte nativo a React/Vite
- Domínio gratuito ou personalizado
- Performance otimizada

**Custo:** Plano gratuito disponível

---

### 2. **Netlify**

**Passos:**

1. Faça login em [netlify.com](https://netlify.com)
2. Clique em "Add new site" → "Deploy manually"
3. Extraia o ZIP e execute:
   ```bash
   cd sanches_cunha_website
   pnpm install
   pnpm build
   ```
4. Faça upload da pasta `dist/` para Netlify
5. Configure o domínio personalizado

**Vantagens:**
- Fácil de usar
- Suporte a formulários (Netlify Forms)
- CDN global
- HTTPS automático

**Custo:** Plano gratuito disponível

---

### 3. **GitHub Pages** (Gratuito)

**Passos:**

1. Crie um repositório no GitHub
2. Clone o repositório localmente
3. Extraia o conteúdo do ZIP
4. Execute:
   ```bash
   pnpm install
   pnpm build
   ```
5. Copie a pasta `dist/` para a raiz
6. Faça commit e push
7. Vá para Settings → Pages → escolha "Deploy from a branch"
8. Selecione a branch `main` e a pasta `dist/`

**Vantagens:**
- Totalmente gratuito
- Integrado com GitHub
- Sem limites de bandwidth

**Desvantagens:**
- Sem suporte a formulários dinâmicos
- Requer configuração manual

**Custo:** Gratuito

---

### 4. **Railway** (Alternativa moderna)

**Passos:**

1. Faça login em [railway.app](https://railway.app)
2. Clique em "New Project"
3. Selecione "Deploy from GitHub" ou faça upload do ZIP
4. Configure as variáveis de ambiente
5. Railway detectará automaticamente que é um projeto Node.js/Vite
6. Clique em "Deploy"

**Vantagens:**
- Interface moderna
- Deploy rápido
- Suporte a Node.js
- Domínio automático

**Custo:** Plano gratuito com créditos

---

### 5. **Render** (Alternativa confiável)

**Passos:**

1. Faça login em [render.com](https://render.com)
2. Clique em "New +" → "Static Site"
3. Conecte seu repositório GitHub ou faça upload do ZIP
4. Configure:
   - **Build Command:** `pnpm install && pnpm build`
   - **Publish Directory:** `dist`
5. Clique em "Create Static Site"

**Vantagens:**
- Suporte a Node.js
- Deploy automático
- Domínio gratuito
- HTTPS automático

**Custo:** Plano gratuito disponível

---

## 🔧 Preparação Local

Antes de publicar em qualquer plataforma:

```bash
# 1. Extraia o ZIP
unzip sanches_cunha_website_completo.zip
cd sanches_cunha_website

# 2. Instale as dependências
pnpm install

# 3. Teste localmente
pnpm dev

# 4. Crie a build de produção
pnpm build

# 5. Visualize a build
pnpm preview
```

---

## 🌐 Configuração de Domínio Personalizado

Após publicar em qualquer plataforma:

1. **Registre o domínio** em:
   - GoDaddy
   - Namecheap
   - Google Domains
   - Registro.br (para .com.br)

2. **Configure os DNS** apontando para a plataforma:
   - **Vercel:** Adicione os nameservers do Vercel
   - **Netlify:** Configure os registros A e CNAME
   - **GitHub Pages:** Configure CNAME com seu domínio
   - **Railway/Render:** Configure registros A ou CNAME

3. **Ative HTTPS** (automático em todas as plataformas)

---

## 📊 Comparação de Plataformas

| Plataforma | Custo | Facilidade | Performance | Suporte |
|-----------|-------|-----------|-------------|---------|
| **Vercel** | Gratuito/Pago | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Netlify** | Gratuito/Pago | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **GitHub Pages** | Gratuito | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Railway** | Gratuito/Pago | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Render** | Gratuito/Pago | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

---

## ⚠️ Notas Importantes

1. **Variáveis de Ambiente:** Este é um projeto estático (frontend-only). Não há variáveis de ambiente obrigatórias.

2. **Build Command:** Todas as plataformas usam:
   ```bash
   pnpm install && pnpm build
   ```

3. **Publish Directory:** Sempre aponte para a pasta `dist/`

4. **Performance:** O site é otimizado para performance. Todos os assets estão na cloud (manus-storage).

5. **Suporte a Formulários:** Atualmente, o formulário de contato é um placeholder. Para funcionalidade completa, você precisará:
   - Usar Netlify Forms (recomendado)
   - Integrar com um serviço como Formspree, Basin ou EmailJS
   - Implementar um backend próprio

---

## 🔗 Links Úteis

- [Vercel Docs](https://vercel.com/docs)
- [Netlify Docs](https://docs.netlify.com)
- [GitHub Pages Docs](https://pages.github.com)
- [Railway Docs](https://docs.railway.app)
- [Render Docs](https://render.com/docs)

---

## 💡 Recomendação

Para um site de advocacia profissional, recomendamos:

1. **Vercel** — Melhor performance e experiência de desenvolvedor
2. **Netlify** — Alternativa excelente com suporte a formulários
3. **Railway** — Boa opção se preferir interface moderna

---

## 📞 Suporte

Se tiver dúvidas sobre publicação:
- Consulte a documentação oficial da plataforma escolhida
- Visite [help.manus.im](https://help.manus.im) para suporte Manus

---

**Versão:** 1.0  
**Data:** Junho 2026  
**Projeto:** Sanches Cunha Advocacia
