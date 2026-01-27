<div align="center">
  <img src="./assets/logo.png" alt="Logo Sonho Felpudo" width="200" />
  <h1>Sonho Felpudo</h1>
  <p><strong>Plataforma de Aluguel de Veículos Antigos & Storytelling</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.9.2-blue.svg" alt="Version 1.9.2" />
    <img src="https://img.shields.io/badge/Next.js-14-black" alt="Next.js" />
    <img src="https://img.shields.io/badge/Coverage-Jest-green" alt="Tests" />
    <img src="https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF" alt="CI/CD" />
    <img src="https://img.shields.io/badge/License-Private-red" alt="License" />
  </p>
</div>

<br />

## 📖 Sobre o Projeto

**Sonho Felpudo** é uma aplicação web Fullstack desenvolvida para conectar donos de carros antigos a entusiastas que desejam um veículo de época para compor seu dia especial. O projeto vai além de uma simples vitrine de locação; ele foca na experiência do usuário (UX), acessibilidade robusta e na narrativa (_storytelling_) de cada automóvel. Cada novo evento passa a fazer parte permanente da linha do tempo do veículo contratado, gerando não apenas um portifólio vivo, mas criando um ponto de reencontro para memórias únicas.

> 🚧 **Status do Projeto:** Em desenvolvimento ativo.
> Atualmente na versão **1.9.2**. Novas funcionalidades, incluindo o sistema de contas de usuários e painel para parceiros, estão sendo implementadas para a versão 2.0.

> ⚠️ **Nota:** Este é um repositório "Vitrine" (Showcase). O código-fonte original é privado pois trata-se de um produto comercial em operação. Aqui demonstro a arquitetura, funcionalidades de interface e práticas de engenharia de software aplicadas.

---

## 📱 Tour pelas Funcionalidades

### 1. Navegação & Roteamento Fluido

O projeto utiliza o roteamento do Next.js para criar uma experiência de Single Page Application (SPA). A transição entre a Home, a página de História (storytelling da marca) e a Vitrine de Carros é instantânea e intuitiva.

<div align="center">
  <img src="./assets/menu.gif" alt="Navegação pelo Menu Principal" width="100%" />
</div>
<br />

### 2. Acessibilidade & Inclusão (a11y)

Um dos pilares do projeto. O menu flutuante de acessibilidade permite que o usuário controle o tamanho da fonte, alterne para o modo de **Alto Contraste (Dark Mode)**, e escolha a tradução da página entre PT-BR e EN-US. As preferências de idioma e do modo contraste são persistidas, respeitando a escolha do usuário em visitas futuras.

<div align="center">
  <img src="./assets/acessibilidade.gif" alt="Menu de Acessibilidade" width="100%" />
</div>
<br />

### 3. Navegação via Teclado (Keyboard First)

Todo o site foi desenhado para ser **100% navegável por teclado**.
Utilizando gerenciamento de foco e atributos ARIA corretos, garantimos que usuários que dependem de tecnologias assistivas ou navegação por tabulação tenham acesso a todas as funcionalidades, links e botões interativos.

Os botões de navegação são os padrões: **Tab** para avançar, **Shift + Tab** para voltar, **Enter** para confirmar, **Esc** para sair, e as **Setas** podem ser usadas quando selecionado o player de imagens para alternar entre elas.

<div align="center">
  <img src="./assets/navTab.gif" alt="Demonstração de Navegação por Tab" width="100%" />
</div>
<br />

### 4. Storytelling da Marca

A página de História conecta o usuário emocionalmente à marca, apresentando a trajetória do projeto com layout focado em leitura e imersão.

**Curiosidade:**
Em alguns eventos na **linha do tempo** pode haver um botão que redirecione para alguma parte especifica dessa página, para complementar a narrativa.

<div align="center">
  <img src="./assets/history.gif" alt="Página de História" width="100%" />
</div>
<br />

### 5. Vitrine de Carros & Conversão

A listagem de veículos apresenta cards informativos com especificações técnicas e tradução (i18n). O fluxo de conversão é direto: um clique leva o usuário diretamente para o WhatsApp comercial com uma mensagem pré-definida sobre o carro escolhido.

<div align="center">
  <img src="./assets/cars.gif" alt="Vitrine de Carros" width="100%" />
</div>
<br />

### 6. Detalhes do Veículo & Timeline Interativa

Ao selecionar um veículo, a interface apresenta uma fusão entre **Especificações Técnicas** e **Storytelling**.
Logo abaixo da ficha técnica, a **Linha do Tempo** assume o protagonismo. Este componente não apenas ordena datas complexas cronologicamente, mas oferece interatividade total:

- **Busca em Tempo Real:** Conforme demonstrado, o usuário pode filtrar os eventos digitando o ano (ex: "20") ou palavras-chave, atualizando a visualização instantaneamente.
- **Navegação Imersiva:** Cada marco na linha do tempo é expansível. Ao clicar no evento, o usuário é levado à narrativa completa daquele momento histórico.

<div align="center">
  <img src="./assets/timeline.gif" alt="Demonstração da Timeline e Busca" width="100%" />
</div>
<br />

### 7. Experiência Mobile (Responsividade)

Layout totalmente responsivo, garantindo performance e usabilidade em dispositivos móveis. O menu se adapta e a disposição dos elementos é reorganizada para toque.

<div align="center">
  <img src="./assets/cllView.gif" alt="Visualização Mobile" width="100%" />
</div>

---

## ⚙️ Engenharia & Qualidade de Código

O diferencial deste projeto reside na robustez da infraestrutura e nas práticas de **QA (Quality Assurance)** implementadas desde o início.

### 🚀 Deploy & Ambientes (Serverless Architecture)

A infraestrutura utiliza uma stack moderna e totalmente _serverless_, garantindo escalabilidade automática e separação rigorosa de ambientes:

- **Frontend & API:** Deploy automatizado via **Vercel**, com ambientes distintos para Produção (Live) e Homologação (Preview).
- **Database (Neon):** Utilizo **Neon (Serverless Postgres)** para o banco de dados em nuvem.
  - **Branching de Banco de Dados:** Assim como no código, o banco possui "branches" isoladas para produção e homologação. Isso permite testar migrações e novas features em um ambiente idêntico ao real, sem risco de corromper dados de usuários.

### 🧪 Estratégia de Testes e CI/CD

Para garantir a estabilidade antes de cada deploy, utilizo um pipeline rigoroso de testes de integração.

- **Orchestrator:** Um script customizado gerencia o ambiente de testes. Ele sobe containers Docker limpos, aguarda a disponibilidade do banco (`wait-for-postgres`), roda as migrações e executa os testes.
- **GitHub Actions:** O CI bloqueia automaticamente Pull Requests que não passem nos testes ou no linting.

```json
// Exemplo de script no package.json
"test": "npm run services:up && concurrently ... \"next dev\" \"jest --runInBand\""
```

### 🧱 Arquitetura Backend & Tratamento de Erros (MVC)

O backend da aplicação segue o padrão **MVC (Model-View-Controller)**, garantindo que a lógica de negócios, o controle de fluxo e a persistência de dados estejam desacoplados.

Um dos maiores focos desta versão foi a **Resiliência e Tratamento de Exceções**.

- **Erros Semânticos:** A API não falha silenciosamente nem retorna _stack traces_ genéricos. Foi implementada uma camada de erros customizados que captura falhas de infraestrutura.
- **Feedback Acionável:** Como visto abaixo, em caso de falha (ex: banco indisponível), a API retorna um status HTTP adequado (`503 Service Unavailable`) e um JSON estruturado sugerindo uma **ação** clara para o cliente ou desenvolvedor.

<div align="center">
  <table>
    <tr>
      <td align="center"><strong>✅ API Saudável (200 OK)</strong></td>
      <td align="center"><strong>❌ Tratamento de Erro (503 Service Unavailable)</strong></td>
    </tr>
    <tr>
      <td width="50%"><img src="./assets/api-success.png" alt="API Status Success" /></td>
      <td width="50%"><img src="./assets/api-error.png" alt="API Custom Error" /></td>
    </tr>
  </table>
</div>

### 📡 Observabilidade & Real-time UI (SWR)

Para garantir transparência sobre a saúde do sistema, foi implementada uma página de **Status** pública e amigável. Diferente de endpoints que retornam JSON cru, esta interface consome a API interna e apresenta os dados de forma visual.

- **Polling Automático:** Utilizando a biblioteca **SWR**, a página realiza requisições em background a cada **2000ms**. Isso garante que os dados (conexões ativas, versão do banco) estejam sempre frescos sem necessidade de recarregar a página.
- **Gestão de Estados:** A interface trata graciosamente os estados de `Loading` (enquanto o primeiro _fetch_ ocorre) e `Success`, garantindo feedback visual imediato ao usuário.

<div align="center">
  <table>
    <tr>
      <td align="center"><strong>⏳ Estado de Carregamento</strong></td>
      <td align="center"><strong>🟢 Estado Atualizado (Real-time)</strong></td>
    </tr>
    <tr>
      <td width="50%"><img src="./assets/status-loading.png" alt="Status Page Loading" /></td>
      <td width="50%"><img src="./assets/status-success.png" alt="Status Page Success" /></td>
    </tr>
  </table>
</div>

```javascript
// Exemplo de implementação do Polling com SWR
function UpdatedAt() {
  const { isLoading, data } = useSWR("/api/v1/status", fetchAPI, {
    refreshInterval: 2000, // Atualiza a cada 2 segundos
  });

  if (isLoading || !data) return <div>Carregando...</div>;

  return (
    <div>
      Última atualização: {new Date(data.updated_at).toLocaleString("pt-BR")}
    </div>
  );
}
```

### 🐳 Infraestrutura como Código

Todo o ambiente de desenvolvimento é containerizado com **Docker**, eliminando o problema de "funciona na minha máquina".

- **Database:** PostgreSQL gerenciado via Docker Compose.
- **Migrations:** Versionamento de banco de dados com `node-pg-migrate`, permitindo evolução segura do schema.

### 🛡️ Padronização e Linting

- **ESLint & Prettier:** Análise estática e formatação automática.
- **Padronização de commits:** Foi ultilizado o Conventional Commits para manter o histórico semântico e organizado, além é claro do versionamento semântico e mensagens de corpo de commit.

---

## 📂 Estrutura do Projeto

Uma visão geral e resumida da organização dos diretórios, focada em separação de responsabilidades e escalabilidade:

```text
.
├── components/          # UI Components (Header,CarCard ...)
├── infra/
│   ├── errors.js        # Erros personalizados
│   ├── controller.js    # Infraestrutura e Scripts
│   ├── migrations/      # Versionamento do Banco de Dados
│   ├── scripts/         # Scripts de automação (wait-for-postgres)
│   ├── database.js      # Client do Postgres (Pool connection)
│   └── compose.yaml     # Definição dos serviços Docker
├── pages/               # Roteamento (Next.js Pages Router)
│   ├── api/             # API RESTful (v1/status, v1/migrations)
│   ├── cars.jsx         # Página de Vitrine
│   ├── history.jsx      # Página de Storytelling
│   └── index.jsx        # Home
├── public/
│   └── locales/         # Arquivos de Internacionalização (PT/EN)
├── tests/               # Testes Automatizados
│   ├── integration/     # Testes de Integração de API e Páginas
│   └── orchestrator.js  # Gerenciador de ambiente de testes
└── styles/              # Configurações globais de estilo
```

## 🛠️ Tech Stack

### Frontend

- **Core:** Next.js 14 (React)
- **Estilos:** Styled Components + Tailwind CSS
- **Data Fetching:** SWR
- **i18n:** next-i18next

### Backend & Infra

- **Banco de Dados:** PostgreSQL (Serverless via **Neon**)
- **Ambiente Local:** Docker & Docker Compose
- **Deploy:** Vercel
- **Migrations:** node-pg-migrate

### Qualidade

- **Testes:** Jest
- **CI:** GitHub Actions
- **Linting:** ESLint + Prettier

---

<div align="center">
  Desenvolvido por <strong>Felipe Brandim ❤️</strong>
</div>
