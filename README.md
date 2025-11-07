<div align="center">

# 📱 Agendei Mobile - App do Paciente

[![Expo](https://img.shields.io/badge/Expo-51.0.28-000020?logo=expo&logoColor=white)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-0.74.5-20232A?logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![React Navigation](https://img.shields.io/badge/React_Navigation-6.x-6C3483?logo=react&logoColor=white)](https://reactnavigation.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Aplicativo móvel nativo para pacientes agendarem consultas médicas**

[Sobre](#-sobre) • [Funcionalidades](#-funcionalidades) • [Tecnologias](#️-stack-tecnológico) • [Instalação](#-instalação-e-configuração) • [Build](#-build-para-produção)

</div>

---

## 📋 Sobre

**Agendei Mobile** é o aplicativo nativo para pacientes do sistema de agendamento de consultas médicas. Desenvolvido com React Native e Expo, oferece uma experiência fluida e intuitiva em iOS e Android para que pacientes possam agendar, visualizar e gerenciar suas consultas médicas diretamente do celular.

### ⚡ Destaques

- 📱 Nativo para iOS e Android
- 🎨 UI moderna e intuitiva
- 🔐 Autenticação JWT segura
- 📅 Calendário integrado
- 🏥 Navegação por especialidades
- ⚡ Performance otimizada com Expo

---

## 🚀 Funcionalidades

### 👤 **Para Pacientes**

- ✅ **Autenticação** - Login e cadastro seguros
- ✅ **Navegação por Especialidades** - Busque médicos por área
- ✅ **Agendamento** - Escolha médico, serviço, data e horário
- ✅ **Calendário** - Visualize consultas agendadas
- ✅ **Histórico** - Acompanhe consultas passadas e futuras
- ✅ **Perfil** - Gerencie suas informações pessoais
- ✅ **Notificações** - Lembretes de consultas (futuro)

---

## 🛠️ Stack Tecnológico

| Categoria | Tecnologia | Versão | Descrição |
|-----------|------------|--------|-----------|
| **Core** | React Native | 0.74.5 | Framework mobile |
| **Platform** | Expo | 51.0.28 | Toolchain e runtime |
| **Navegação** | React Navigation | 6.x | Stack + Tab Navigation |
| **HTTP** | Axios | 1.7.7 | Cliente HTTP |
| **Calendário** | React Native Calendars | 1.1307.0 | Componente de calendário |
| **Picker** | @react-native-picker/picker | 2.8.1 | Seletor nativo |
| **Estado** | Context API | - | Gerenciamento de estado |

**Linguagem:** JavaScript (JSX)  
**Plataformas:** iOS 13+ e Android 5.0+  
**Estilização:** StyleSheet (React Native)  
**Autenticação:** Context API + JWT

---

## 💻 Pré-requisitos

- **Node.js** 16.x ou superior
- **npm** ou **yarn**
- **Expo CLI** (instala automaticamente)
- **Expo Go** app (iOS/Android) ou emulador
- **API backend** rodando (ver configuração abaixo)

---

## 🚀 Instalação e Configuração

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/seu-usuario/agendei-mobile.git
cd agendei-mobile
```

### 2️⃣ Instale as dependências

```bash
npm install
```

### 3️⃣ Configure a URL da API

**⚠️ IMPORTANTE:** Configure o endereço da API antes de executar!

Edite `src/constants/api.js`:

```javascript
import axios from "axios";

const api = axios.create({
    // DESENVOLVIMENTO: Use o IP da sua máquina, NÃO use localhost!
    baseURL: "http://192.168.1.100:3001",  // Substitua pelo seu IP
    
    // PRODUÇÃO: Use a URL real da API
    // baseURL: "https://sua-api.com"
});

export default api;
```

**💡 Como descobrir seu IP local:**

```bash
# Windows
ipconfig
# Procure por "Endereço IPv4"

# Mac/Linux
ifconfig | grep "inet "
# ou
ip addr show
```

**❌ Não use `localhost` ou `127.0.0.1`** - o dispositivo/emulador não consegue acessar!

### 4️⃣ Inicie o Expo

```bash
npx expo start
```

### 5️⃣ Abra o app

**Opção 1: Dispositivo Físico (Recomendado)**
1. Instale o **Expo Go** ([iOS](https://apps.apple.com/app/expo-go/id982107779) | [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))
2. Escaneie o QR code exibido no terminal
3. Aguarde o carregamento do app

**Opção 2: Emulador Android**
```bash
# Pressione 'a' no terminal do Expo
```

**Opção 3: Simulador iOS (apenas Mac)**
```bash
# Pressione 'i' no terminal do Expo
```

✅ **App carregado com sucesso!**

### 6️⃣ Credenciais de Teste

Crie um usuário ou use (se configurado):
- **Email:** paciente@email.com
- **Senha:** 123456

## 🎨 Cores do Tema

| Cor               | Código    | Uso Principal               |
|-------------------|-----------|-----------------------------|
| Azul Principal    | `#0D6EFD` | Botões principais, destaques|
| Vermelho          | `#DF5951` | Ações importantes, alertas  |
| Branco            | `#FFFFFF` | Fundos, textos escuros      |
| Cinza Escuro      | `#323434` | Textos principais           |
| Cinza Claro       | `#E4E4E4` | Bordas, elementos inativos  |

## 📂 Estrutura do Projeto

```
src/
├── components/    # Componentes reutilizáveis
├── constants/     # Constantes e temas
│   └── theme.js   # Cores e estilos globais
├── contexts/      # Contextos do React
│   └── auth.js    # Autenticação do usuário
├── routes/        # Configurações de navegação
│   ├── routes.js  # Rotas principais
│   ├── routesOpen.js  # Rotas públicas
│   └── routesPrivate.js  # Rotas autenticadas
└── screens/       # Telas do aplicativo
    ├── abacalendar/  # Tela de calendário
    ├── abahome/      # Tela inicial
    ├── abaprofile/   # Perfil do usuário
    ├── account/      # Cadastro de usuário
    ├── login/        # Autenticação
    ├── main/         # Navegação principal
    ├── schedule/     # Agendamento
    └── services/     # Lista de serviços
```

## 📱 Telas

### Autenticação
- **Login**: Acesso à conta existente
- **Cadastro**: Criação de nova conta

### Pós-Login
- **Início**: Visão geral e navegação por especialidades
- **Serviços**: Lista de médicos disponíveis
- **Agendamento**: Criação de novos agendamentos
- **Calendário**: Consultas agendadas em formato de calendário
- **Perfil**: Informações do usuário

---

## 🐛 Troubleshooting

### ❌ Erro: "Network request failed" ou "Connection refused"

**Causa:** API não está acessível ou URL incorreta.

**Solução:**
1. Verifique se a API está rodando: `http://SEU_IP:3001`
2. Teste no navegador: `http://SEU_IP:3001/doctors`
3. Confirme o IP em `src/constants/api.js`
4. **Não use** `localhost` ou `127.0.0.1`
5. Certifique-se de estar na mesma rede Wi-Fi

### ❌ Erro: "Unable to resolve module"

**Solução:**
```bash
# Limpe o cache
npx expo start -c

# Ou reinstale dependências
rm -rf node_modules
npm install
```

### ❌ App não carrega no Expo Go

**Solução:**
1. Verifique se está na mesma rede Wi-Fi
2. Desative VPN se estiver usando
3. Tente usar o modo Tunnel: `npx expo start --tunnel`
4. Atualize o Expo Go para a versão mais recente

### ❌ Erro: "Token inválido" após login

**Solução:**
1. Verifique se o JWT_SECRET da API está correto
2. Faça logout e login novamente
3. Limpe o contexto de autenticação

### ❌ Teclado cobre inputs no Android

**Solução:**
No `app.json`, adicione:
```json
"android": {
  "softwareKeyboardLayoutMode": "pan"
}
```

---

## 📦 Build para Produção

### Configuração Inicial

1. **Crie uma conta Expo:**
```bash
npx expo login
```

2. **Configure o app.json:**
```json
{
  "expo": {
    "name": "Agendei",
    "slug": "agendei-mobile",
    "version": "1.0.0",
    "ios": {
      "bundleIdentifier": "com.agendei.app",
      "buildNumber": "1"
    },
    "android": {
      "package": "com.agendei.app",
      "versionCode": 1
    }
  }
}
```

### Build Android (APK/AAB)

```bash
# Instale EAS CLI
npm install -g eas-cli

# Configure EAS
eas build:configure

# Build APK (para testes)
eas build -p android --profile preview

# Build AAB (para Google Play)
eas build -p android --profile production
```

### Build iOS (IPA)

```bash
# Build para TestFlight/App Store
eas build -p ios --profile production
```

### Variáveis de Ambiente em Produção

Crie `app.config.js`:

```javascript
export default {
  expo: {
    name: "Agendei",
    extra: {
      apiUrl: process.env.API_URL || "https://sua-api.com",
    },
  },
};
```

E use em `api.js`:

```javascript
import Constants from 'expo-constants';

const api = axios.create({
    baseURL: Constants.expoConfig.extra.apiUrl
});
```

---

## 📝 Scripts Disponíveis

```bash
# Desenvolvimento
npm start              # Inicia Expo
npm run android        # Abre no Android
npm run ios            # Abre no iOS
npm run web            # Abre no navegador

# Build (requer EAS)
eas build --platform android
eas build --platform ios

# Submissão para lojas
eas submit -p android
eas submit -p ios
```

---

## 🤝 Como Contribuir

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

### Convenções

- Use componentes funcionais com Hooks
- Siga o guia de estilo do React Native
- Teste em iOS **e** Android
- Documente componentes complexos
- Use TypeScript para novos recursos (futuro)

---

## 🗘️ Roadmap

### ✅ Implementado
- [x] Autenticação JWT
- [x] Navegação com tabs
- [x] Listagem de médicos e serviços
- [x] Sistema de agendamentos
- [x] Calendário integrado
- [x] Perfil do usuário

### 🚧 Em Desenvolvimento
- [ ] Push notifications
- [ ] Lembretes de consultas
- [ ] Avaliação de médicos

### 📅 Planejado
- [ ] Migrar para TypeScript
- [ ] Modo offline
- [ ] Chat com médicos
- [ ] Pagamento in-app
- [ ] Biometria para login
- [ ] Modo escuro
- [ ] Compartilhar agendamento
- [ ] Integração com Google Calendar

---

## 📝 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👥 Autores

- **Desenvolvedor Principal** - [Seu Nome](https://github.com/seu-usuario)

---

## 📞 Contato

- 📧 Email: contato@agendei.com
- 🐛 Issues: [GitHub Issues](https://github.com/seu-usuario/agendei-mobile/issues)
- 💬 Discussões: [GitHub Discussions](https://github.com/seu-usuario/agendei-mobile/discussions)

---

<div align="center">

**Desenvolvido com ❤️ pela Equipe Agendei**

[⬆ Voltar ao topo](#-agendei-mobile---app-do-paciente)

</div>
