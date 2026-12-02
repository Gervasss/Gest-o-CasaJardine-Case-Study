# 🌿 Gestão Casa Jardine Case Study

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=111)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=fff)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=fff)
![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=111)
![Redux](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=fff)

Este repositório documenta o desenvolvimento da **Gestão Casa Jardine**, uma plataforma centralizada projetada para otimizar a operação interna da empresa.

> **Nota:** Por razões de confidencialidade e propriedade intelectual vinculadas ao meu trabalho , o código-fonte original deste projeto é privado. Dados sensíveis foram omitidos para preservar a integridade corporativa.

---

Link: https://gestao.casajardineeventos.com.br/

Sistema web administrativo para gestão da Casa Jardine, com autenticação, páginas protegidas, cadastro e consulta de usuários, clientes, parceiros, eventos, calendário, documentos e relatórios.

## ✨ Funcionalidades

- 🔐 Login e rotas protegidas com Firebase Authentication.
- 👥 Gestão de usuários, clientes e parceiros.
- 📅 Gestão de eventos e visualização em calendário.
- 📄 Cadastro e organização de documentos.
- 📊 Geração/consulta de relatórios.
- ☁️ Integração com Firebase Firestore, Storage e Cloud Functions.

## 🧰 Tecnologias

- ⚛️ **React** para construção da interface.
- 🟦 **TypeScript** para tipagem estática.
- ⚡ **Vite** como servidor de desenvolvimento e build.
- 🔥 **Firebase** para autenticação, banco de dados, storage e functions.
- 🧭 **React Router** para navegação entre páginas.
- 🧩 **Redux Toolkit** para estado global.
- 🎨 **Lucide React** para ícones da interface.
- 📑 **jsPDF / jsPDF AutoTable** para geração de documentos e relatórios.

## 📁 Estrutura do projeto

```txt
gestao-casajardine/
├── public/                 # Imagens, logos, favicon e arquivos públicos
├── src/                    # Código-fonte do front-end
│   ├── assets/             # Assets usados pela aplicação
│   ├── components/         # Componentes reutilizáveis
│   ├── firebase/           # Configuração do Firebase
│   ├── Modals/             # Modais/listagens auxiliares
│   ├── Pages/              # Páginas principais do sistema
│   ├── redux/              # Actions e reducers
│   ├── routes/             # Configuração das rotas
│   ├── stores/             # Configuração da store Redux
│   ├── types/              # Tipagens globais
│   ├── utils/              # Funções utilitárias e templates
│   ├── App.tsx             # Composição principal da aplicação
│   └── main.tsx            # Ponto de entrada do React
├── functions/              # Firebase Cloud Functions
├── index.html              # HTML base usado pelo Vite
├── firebase.json           # Configuração do Firebase
├── package.json            # Scripts e dependências do front-end
└── README.md               # Documentação do projeto
```

## 🚀 Como rodar o projeto

### 1. Pré-requisitos

Tenha instalado:

- 🟢 **Node.js** compatível com o projeto.
- 📦 **npm**.
- 🔥 Acesso a um projeto Firebase configurado.

> A pasta `functions` declara Node.js `24` no `package.json`. Para executar Cloud Functions localmente, use uma versão compatível com essa configuração.

### 2. Instale as dependências

Na raiz do projeto:

```bash
npm install
```

Para instalar as dependências das Cloud Functions:

```bash
cd functions
npm install
cd ..
```

### 3. Configure as variáveis de ambiente

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

No Windows PowerShell, você também pode usar:

```powershell
Copy-Item .env.example .env
```

Depois preencha o `.env` com as credenciais do seu Firebase:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=000000000000
VITE_FIREBASE_APP_ID=1:000000000000:web:abcdefghijklmnop
VITE_FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX
```

Essas variáveis são lidas em `src/firebase/firebaseConfig.ts`.

### 4. Inicie o ambiente de desenvolvimento

```bash
npm run dev
```

O Vite exibirá a URL local no terminal, normalmente:

```txt
http://localhost:5173/
```

## 🧪 Scripts disponíveis

Na raiz do projeto:

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento do Vite. |
| `npm run build` | Valida TypeScript e gera a build de produção. |
| `npm run lint` | Executa o ESLint no projeto. |
| `npm run test` | Executa os testes automatizados em modo watch com Vitest. |
| `npm run test:run` | Executa a suíte de testes automatizados uma vez, usado no CI. |
| `npm run typecheck` | Executa a validação TypeScript sem gerar arquivos. |
| `npm run preview` | Serve localmente a build gerada. |

Na pasta `functions/`:

| Comando | Descrição |
| --- | --- |
| `npm run build` | Compila as Cloud Functions TypeScript. |
| `npm run serve` | Compila e inicia os emuladores de functions. |
| `npm run shell` | Abre o shell das Cloud Functions. |
| `npm run deploy` | Faz deploy apenas das Cloud Functions. |
| `npm run logs` | Exibe logs das Cloud Functions. |

## CI/CD e testes automatizados

O projeto conta com pipeline de CI/CD configurado no GitHub Actions em `.github/workflows/ci.yml`.

O fluxo instala as dependências do front-end e das Functions e executa lint, validação de tipos, testes unitários com Vitest e builds de produção. Qualquer falha interrompe a pipeline.

```bash
npm run test:run
```

Em pushes para `main`, uma segunda etapa publica o `dist` no Firebase Hosting somente depois que todas as verificações passam. As Cloud Functions continuam sendo validadas pelo CI, mas seu deploy deve ser feito separadamente. Configure no ambiente `production` do GitHub o secret `FIREBASE_SERVICE_ACCOUNT` com o JSON de uma service account autorizada a realizar o deploy do Hosting.

A senha de aplicativo usada pela função agendada fica no Firebase Secret Manager. Antes do primeiro deploy, cadastre-a uma vez:

```bash
npx -y firebase-tools@latest functions:secrets:set GMAIL_APP_PASSWORD
```

O comando local que reproduz todas as verificações do CI é:

```bash
npm run validate
```

## 🧭 Rotas principais

| Rota | Tela |
| --- | --- |
| `/` | Login |
| `/admin` | Página inicial administrativa |
| `/admin/profile` | Meu perfil |
| `/admin/users` | Usuários |
| `/admin/clients` | Clientes |
| `/admin/partners` | Parceiros |
| `/admin/events` | Eventos |
| `/admin/calendar` | Calendário |
| `/admin/documents` | Documentos |
| `/admin/relatory` | Relatórios |

As rotas administrativas usam `PrivateRoute`, então exigem autenticação.

## 🔥 Firebase

O projeto usa:

- **Authentication** para login e proteção de rotas.
- **Firestore** como banco de dados principal.
- **Storage** para arquivos.
- **Cloud Functions** para lógica de backend localizada em `functions/`.

A instância do Firestore é criada com o banco `bd-1`:

```ts
export const db = getFirestore(app, "bd-1");
```

## 🏗️ Build de produção

Para gerar a versão final:

```bash
npm run build
```

Para visualizar a build localmente:

```bash
npm run preview
```

## 🧹 Boas práticas

- Não versionar o arquivo `.env`.
- Manter `.env.example` atualizado quando novas variáveis forem adicionadas.
- Rodar `npm run lint` antes de abrir PR ou publicar alterações.
- Validar `npm run build` antes de deploy.
- Usar os scripts da pasta `functions/` quando alterar Cloud Functions.
