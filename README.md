# Dra. Beatriz Mendes — Odontologia Estética

Landing page institucional de alto padrão desenvolvida para a **Dra. Beatriz Mendes (CRO/SE 3730)**, especialista em odontologia estética, clareamento dental e restaurações estéticas em Aracaju/SE.

🔗 **Site no ar:** [beatrizmendes1.vercel.app](https://beatrizmendes1.vercel.app)

**Tecnologias:** HTML5 · CSS3 · JavaScript (sem frameworks e sem etapa de build) · hospedagem na Vercel

---

## 🌟 Funcionalidades e Diferenciais

- **Design Premium & Responsivo:** Tipografia refinada (Cormorant Garamond & Manrope), paleta sóbria e harmoniosa e adaptação fluida para dispositivos móveis, tablets e telas 4K.
- **Antes e Depois Interativo:** Comparador de casos clínicos com controle de arrasto por toque ou mouse (*Pointer Events*).
- **Catálogo de Procedimentos:** Visualização dinâmica dos tratamentos (clareamento dental, facetas em resina, fechamento de diastema, profilaxia, etc.).
- **Carrossel de Depoimentos:** Avaliações de pacientes com temporizador rotativo resiliente e controles manuais.
- **Integração Direta com WhatsApp:** Sanitização de números internacionais e geração automática de mensagens personalizadas baseadas no tratamento e horário de preferência.
- **Conformidade com a LGPD (Lei 13.709/2018):**
  - Banner de consentimento de cookies (*opt-in*).
  - Bloqueio prévio dos rastreadores (Google Analytics e Meta Pixel) antes da aceitação do visitante. O mapa do Google Maps é exibido sempre, e isso está informado na Política de Privacidade.
  - Modal com Política de Privacidade e opção de revogação de preferências a qualquer momento.
- **Resiliência e Acessibilidade:** Bloco estruturado em `<noscript>` com contatos emergenciais caso o visitante navegue sem JavaScript ou haja instabilidade de rede.

---

## 📁 Estrutura de Arquivos

```text
beatrizmendes1/
├── assets/                  # Imagens e fotografias em alta resolução
│   ├── hero.jpg             # Foto de capa principal
│   ├── portrait-sobre.jpg   # Retrato profissional da Dra. Beatriz
│   ├── case1-before.jpg     # Foto do Caso 1 (Antes)
│   ├── case1-after.jpg      # Foto do Caso 1 (Depois)
│   ├── case2-before.jpg     # Foto do Caso 2 (Antes)
│   └── case2-after.jpg      # Foto do Caso 2 (Depois)
├── index.html               # Página principal publicada em produção
├── Beatriz Mendes Odontologia.dc.html # Cópia de trabalho original
├── support.js               # Runtime leve de componentes reativos
├── image-slot.js            # Módulo de suporte a assets
├── .gitignore               # Exclusões de arquivos de sistema e temporários
├── .nojekyll                # Desativação do processador Jekyll no GitHub Pages
└── README.md                # Documentação técnica do projeto
```

---

## 🚀 Como Executar Localmente

Como o projeto é construído sobre tecnologias web estáticas, não há necessidade de compilação complexa:

### Opção 1: Abrir diretamente no Navegador
Basta dar um duplo clique no arquivo [`index.html`](index.html).

### Opção 2: Via VS Code (Live Server)
1. Instale a extensão **Live Server** no VS Code.
2. Clique com o botão direito no arquivo `index.html` e selecione **"Open with Live Server"**.

### Opção 3: Via Node.js (Servidor Local)
No terminal da pasta do projeto, execute:
```bash
npx --yes serve .
```
Ou:
```bash
npx --yes http-server -p 8080
```
Acesse `http://localhost:8080` no navegador.

---

## 🌐 Publicação

O site é hospedado na **Vercel**, conectada a este repositório. Cada `git push` na branch `main` publica automaticamente a nova versão em [beatrizmendes1.vercel.app](https://beatrizmendes1.vercel.app), sem etapa de build.

---

## ⚙️ Configurações e Variáveis

No arquivo [`index.html`](index.html), na tag `<script type="text/x-dc" data-dc-script data-props="...">`, você pode personalizar as informações da clínica:

| Propriedade | Descrição | Valor Atual |
| :--- | :--- | :--- |
| `whatsapp` | Número internacional do WhatsApp (apenas dígitos) | `5579991125858` |
| `address` | Endereço completo para mapas e rotas | `Centro Médico Jardins, Clínica Dandelion, sala 503...` |
| `instagram` | URL do perfil comercial no Instagram | `https://www.instagram.com/beatrizmendessdentista/` |
| `googleReviewsUrl` | Link direto para avaliações no Google Meu Negócio | `""` |
| `googleAnalyticsId` | ID do Google Analytics (ex: `G-XXXXXXXXXX`) | `""` *(Ativado sob consentimento)* |
| `metaPixelId` | ID do Meta Pixel do Facebook/Instagram | `""` *(Ativado sob consentimento)* |

---

### Casos de antes e depois

Os casos 1 e 2 já estão no site. Para exibir os casos 3, 4 e 5, coloque as fotos na pasta `assets/` com estes nomes (JPG, mesma proporção das fotos atuais):

| Caso | Antes | Depois |
| :--- | :--- | :--- |
| Caso 3 | `case3-before.jpg` | `case3-after.jpg` |
| Caso 4 | `case4-before.jpg` | `case4-after.jpg` |
| Caso 5 | `case5-before.jpg` | `case5-after.jpg` |

O botão de cada caso só aparece quando as duas fotos existem. A descrição de cada caso fica na lista `cases` do script em `index.html`.

---

## 🔒 Segurança e Privacidade

- **Zero Secrets Expostos:** O código não armazena credenciais, senhas ou tokens administrativos.
- **Subresource Integrity (SRI):** Dependências externas contam com hashes criptográficos para validação de integridade.
- **Links Externos Seguros:** Atributos `rel="noopener"` aplicados em todas as saídas de links externos para evitar ataques de redirecionamento malicioso.

---

## 👩‍⚕️ Responsável Técnica

**Dra. Beatriz Mendes**  
Cirurgiã-Dentista · CRO/SE 3730  
Especialista em Dentística e Estética do Sorriso  
Aracaju / SE

---

## 💻 Desenvolvimento

Projeto desenvolvido por **Leandro Santos** · [@leandrooo_santtos](https://www.instagram.com/leandrooo_santtos/) · [GitHub](https://github.com/leandrosanttosdev-tech)

© Dra. Beatriz Mendes. Todos os direitos reservados. O conteúdo, as fotografias e a marca pertencem à profissional e não podem ser reutilizados sem autorização.
