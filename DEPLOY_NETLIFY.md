# Guia de Deploy no Netlify - Sistema de Gestão de Pedidos

## Pré-requisitos

1. **Conta no Netlify**: Criar conta gratuita em [netlify.com](https://netlify.com)
2. **Conta no GitHub**: Para conectar o repositório
3. **Node.js**: Versão 18 ou superior

## Passo a Passo Detalhado

### 1. Preparar o Código

O projeto já está configurado com os arquivos necessários:
- ✅ `netlify.toml` - Configuração do Netlify
- ✅ `netlify/functions/api.ts` - Função serverless para o backend
- ✅ PWA configurado com cache offline

### 2. Fazer Upload para GitHub

1. **Criar repositório no GitHub**:
   - Acesse github.com
   - Clique em "New repository"
   - Nomeie como "sistema-gestao-pedidos"
   - Marque como público ou privado

2. **Fazer upload dos arquivos**:
   ```bash
   # Se estiver usando Git localmente:
   git init
   git add .
   git commit -m "Sistema de gestão de pedidos - versão inicial"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/sistema-gestao-pedidos.git
   git push -u origin main
   ```

   **OU** fazer upload manual:
   - Baixe todos os arquivos do projeto
   - No GitHub, clique em "Upload files"
   - Arraste todos os arquivos para a área de upload

### 3. Deploy no Netlify

1. **Conectar GitHub ao Netlify**:
   - Faça login no [netlify.com](https://netlify.com)
   - Clique em "New site from Git"
   - Escolha "GitHub" como provedor
   - Autorize o Netlify a acessar seus repositórios

2. **Configurar o Deploy**:
   - Selecione o repositório "sistema-gestao-pedidos"
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Functions directory**: `netlify/functions`

3. **Configurações Avançadas** (opcional):
   - Node version: `18`
   - Environment variables: nenhuma necessária inicialmente

4. **Iniciar Deploy**:
   - Clique em "Deploy site"
   - Aguarde 3-5 minutos para o build completar

### 4. Configurar Domínio Personalizado (Opcional)

1. **Domain Settings**:
   - No painel do Netlify, vá em "Domain settings"
   - Clique em "Add custom domain"
   - Digite seu domínio (ex: meusite.com.br)

2. **Configurar DNS**:
   - No seu provedor de domínio, configure os nameservers:
     - dns1.p01.nsone.net
     - dns2.p01.nsone.net
     - dns3.p01.nsone.net
     - dns4.p01.nsone.net

### 5. Funcionalidades no Deploy

**✅ O que funciona automaticamente:**
- Interface completa de gestão de pedidos
- Armazenamento local no navegador (IndexedDB)
- PWA - pode ser instalado como aplicativo
- Auto-refresh a cada 30 segundos
- Status clickáveis dos pedidos
- Relatórios mensais
- Backup e restore de dados

**⚠️ Limitações da versão gratuita:**
- Dados são armazenados apenas na sessão da função serverless
- Dados podem ser perdidos após inatividade
- Para dados persistentes, precisa configurar banco de dados

### 6. Upgrade para Banco de Dados Persistente (Recomendado)

Para dados permanentes, recomendo usar **Neon Database** (PostgreSQL gratuito):

1. **Criar conta no Neon**:
   - Acesse [neon.tech](https://neon.tech)
   - Crie conta gratuita
   - Crie novo projeto/database

2. **Configurar variáveis de ambiente no Netlify**:
   - No painel Netlify: Site settings > Environment variables
   - Adicionar:
     ```
     DATABASE_URL=postgresql://usuario:senha@host/database?sslmode=require
     ```

3. **Atualizar o código** (se necessário):
   - O projeto já está preparado para usar PostgreSQL
   - As funções Netlify podem ser atualizadas para usar o banco real

### 7. URLs Finais

Após o deploy, você terá:
- **Site principal**: `https://seu-site-123456.netlify.app`
- **API endpoints**: 
  - `https://seu-site-123456.netlify.app/api/orders`
  - `https://seu-site-123456.netlify.app/api/stats`

### 8. Atualizações Futuras

Para atualizar o site:
1. Faça alterações no código
2. Faça commit no GitHub
3. O Netlify fará deploy automático das mudanças

### 9. Monitoramento

No painel Netlify você pode:
- Ver logs de build e função
- Monitorar performance
- Configurar notificações
- Ver analytics de uso

### 10. Suporte e Troubleshooting

**Problemas comuns:**

1. **Build falha**: Verificar se todas as dependências estão no package.json
2. **Função não responde**: Verificar logs em "Functions" no painel Netlify
3. **Dados perdidos**: Implementar banco de dados persistente

**Recursos de ajuda:**
- Documentação: [docs.netlify.com](https://docs.netlify.com)
- Comunidade: [answers.netlify.com](https://answers.netlify.com)
- Suporte: Disponível para contas pagas

### 11. Custos

- **Netlify Starter (Gratuito)**:
  - 100GB bandwidth/mês
  - 300 minutos build/mês
  - Domínio .netlify.app incluído

- **Netlify Pro ($19/mês)**:
  - 1TB bandwidth
  - 25.000 minutos build
  - Domínio personalizado
  - Suporte prioritário

---

**🎉 Pronto! Seu sistema de gestão de pedidos estará online e acessível 24/7!**