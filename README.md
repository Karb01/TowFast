# 🚗 TowFast - Aplicativo de Assistência Veicular

Aplicativo móvel feito com **React Native + Expo** que conecta motoristas a serviços de guincho em tempo real.

---

## ⚙️ Requisitos do Sistema

- Node.js 18+
- npm 9+
- Expo CLI
- Android Studio (para Android)
- Xcode (para iOS - macOS)

---

## 🧪 Ambiente Testado

- Expo SDK: `52.0.0`
- React Native: `0.76.2`
- React: `18.3.1`

---

## 🛠️ Instalação

1. Clone o repositório:

   ```
   git clone [URL_DO_REPOSITÓRIO]
   cd TowFast
   ```

2. Instale as dependências:

   ```
   npm install
   ```

3. Instale pacotes específicos (caso necessário):

   ```
   npm install @babel/core@7.26.0
   npm install @expo/vector-icons@14.0.4
   npm install @react-native-community/geolocation@3.4.0
   npm install @react-native-picker/picker@2.9.0
   npm install @react-navigation/native@6.1.18
   npm install axios@1.7.7
   npm install cors@2.8.5
   npm install express@4.21.1
   npm install expo@52.0.7
   npm install expo-constants@17.0.3
   npm install expo-font@13.0.1
   npm install expo-linear-gradient@14.0.1
   npm install expo-linking@7.0.2
   npm install expo-location@18.0.3
   npm install expo-router@4.0.6
   npm install expo-splash-screen@0.29.11
   npm install expo-status-bar@2.0.0
   npm install expo-system-ui@4.0.3
   npm install expo-web-browser@14.0.1
   npm install hammerjs@2.0.8
   npm install jest@29.7.0
   npm install jest-expo@52.0.2
   npm install lottie-react-native@7.1.0
   npm install mssql@11.0.1
   npm install node-fetch@2.7.0
   npm install react@18.3.1
   npm install react-dom@18.3.1
   npm install react-native@0.76.2
   npm install react-native-geolocation-service@5.3.1
   npm install react-native-gesture-handler@2.20.2
   npm install react-native-google-places-autocomplete@2.5.7
   npm install react-native-maps@1.18.0
   npm install react-native-reanimated@3.16.1
   npm install react-native-safe-area-context@4.12.0
   npm install react-native-screens@4.1.0
   npm install react-native-sqlite-storage@6.0.5
   npm install react-native-vector-icons@10.2.0
   npm install react-native-web@0.19.13
   npm install react-test-renderer@18.3.0
   npm install redis@4.7.0
   npm install typescript@5.6.3
   ```

---

## ▶️ Executando o Projeto

1. Inicie o servidor de desenvolvimento:

   ```
   npx expo start
   ```

2. Escolha uma opção:  
   - Pressione **`a`** para Android  
   - Pressione **`i`** para iOS (macOS)  
   - Escaneie o **QR Code** com o app **Expo Go**

---

## 📂 Estrutura do Projeto

```
TowFast/
├── app/                 # Telas e lógica principal do app
├── assets/              # Imagens, fontes, ícones
├── components/          # Componentes reutilizáveis
├── constants/           # Arquivos de configuração
├── hooks/               # Hooks customizados
└── my-backend/          # Backend Node.js (Express)
```

---

## 🔧 Backend

Tecnologias usadas:  
- Express.js  
- SQL Server  
- Redis (cache)  

Para executar:

```
cd my-backend
npm install
node server.js
```

---

## 🚀 Funcionalidades

- Autenticação de usuários  
- Geolocalização em tempo real  
- Solicitação e rastreio de guinchos  
- Pagamentos integrados  
- Chat entre motorista e prestador  

---

## 🧪 Testes

Execute:

```
npm test
```

---

## 📄 Licença

Licença ISC.
