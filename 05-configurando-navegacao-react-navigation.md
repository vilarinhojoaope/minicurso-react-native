# Configuração do React Navigation (Expo)

Este guia mostra como instalar e configurar o React Navigation com Bottom Tabs em um projeto React Native usando Expo.

---

## Referências

* Documentação oficial: https://reactnavigation.org
* Aula de apoio: https://www.youtube.com/watch?v=537gG65zVus&list=PL29TaWXah3ibI0ewWkI7xMI952wHEaFTK&index=16

---

## Instalação das Dependências

### 1. Instalar o núcleo do React Navigation

```bash
npm install @react-navigation/native
```

### 2. Instalar dependências obrigatórias do Expo

```bash
npx expo install react-native-screens react-native-safe-area-context
```

---

## Bottom Tab Navigation

### 3. Instalar navegação por abas

```bash
npm install @react-navigation/bottom-tabs
npm install @react-navigation/elements
```

---

## Estrutura do Projeto

Após a instalação, organize o projeto da seguinte forma:

```
src/
 ├── screens/
 │    ├── Home.tsx
 │    ├── Profile.tsx
 │    └── Settings.tsx
 │
 └── Routes.tsx
```

---

## Passos de Configuração

### 1. Criar a pasta `screens`

Crie a pasta onde ficarão as telas da aplicação:

```
src/screens
```

---

### 2. Criar arquivos de telas

Exemplo simples:

```tsx
// Home.tsx
import { View, Text } from 'react-native';

export default function Home() {
  return (
    <View>
      <Text>Home Screen</Text>
    </View>
  );
}
```

---

### 3. Criar arquivo de rotas

Crie o arquivo:

```
src/Routes.tsx
```

Exemplo básico com Bottom Tabs:

```tsx
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import Home from './screens/Home';
import Profile from './screens/Profile';

const Tab = createBottomTabNavigator();

export default function Routes() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Home" component={Home} />
      <Tab.Screen name="Profile" component={Profile} />
    </Tab.Navigator>
  );
}
```

---

### 4. Integrar no App.tsx

No arquivo principal:

```tsx
import { NavigationContainer } from '@react-navigation/native';
import Routes from './src/Routes';

export default function App() {
  return (
    <NavigationContainer>
      <Routes />
    </NavigationContainer>
  );
}
```

---

## Conclusão

* React Navigation instalado corretamente
* Navegação por abas funcionando
* Estrutura de projeto organizada
* App pronto para escalar com múltiplas telas

---

## Dica

Sempre reinicie o projeto após instalar dependências:

```bash
npx expo start -c
```

---

## Próximos passos

* Adicionar ícones nas tabs
* Criar navegação stack (pilha)
* Integrar navegação com estado global

---
[CÓDIGO COMPLETO] (https://github.com/vilarinhojoaope/configuracao-base-de-navega-o-react-native.git)
