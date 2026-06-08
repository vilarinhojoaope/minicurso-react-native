# React Native Navigation App

Aplicativo React Native com navegacao em abas e tela de objetivos inicial.

---

## Dependencias

### Instalacao

```bash
npm install @react-navigation/native
npm install @react-navigation/bottom-tabs
npm install @react-navigation/native-stack
npm install react-native-screens react-native-safe-area-context
```

### Dependencias utilizadas

| Pacote | Funcao |
|---|---|
| `@react-navigation/native` | Nucleo da navegacao |
| `@react-navigation/bottom-tabs` | Navegacao em abas inferiores |
| `@react-navigation/native-stack` | Navegacao em pilha (Stack) |
| `react-native-screens` | Otimizacao de telas nativas |
| `react-native-safe-area-context` | Respeito as areas seguras do dispositivo |

---

## Estrutura de arquivos

```
src/
├── screens/
│   ├── Goals.tsx       # Tela inicial de selecao de objetivos (sem tab bar)
│   ├── Home.tsx        # Tela principal
│   └── Detail.tsx      # Tela de detalhes
├── Routes.tsx          # Configuracao de rotas (Stack + Tabs)
└── App.tsx             # Ponto de entrada
```

---

## Arquitetura de navegacao

```
Stack Navigator
├── Goals (tela inicial, sem barra de navegacao)
└── Main
    └── Tab Navigator
        ├── home
        └── detail
```

O Stack Navigator envolve o Tab Navigator para que a tela `Goals` seja exibida sem a barra de abas. Apos o usuario avancar, `navigation.replace("Main")` substitui a tela na pilha, impedindo o retorno para `Goals` ao pressionar voltar.

---

## Criacao dos arquivos

### Routes.tsx

```tsx
import { createBottomTabNavigator } from "@react-navigation/bottom-tabs";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import { NavigationContainer } from "@react-navigation/native";
import { HomePage } from "./screens/Home";
import { DetailPage } from "./screens/Detail";
import { GoalsScreen } from "./screens/Goals";

const Tab = createBottomTabNavigator();
const Stack = createNativeStackNavigator();

const MainTabs = () => {
    return (
        <Tab.Navigator>
            <Tab.Screen name="home" component={HomePage} />
            <Tab.Screen name="detail" component={DetailPage} />
        </Tab.Navigator>
    );
};

export const AppRoutes = () => {
    return (
        <NavigationContainer>
            <Stack.Navigator screenOptions={{ headerShown: false }}>
                <Stack.Screen name="Goals" component={GoalsScreen} />
                <Stack.Screen name="Main" component={MainTabs} />
            </Stack.Navigator>
        </NavigationContainer>
    );
};
```

### screens/Goals.tsx

```tsx
import { View, Text, StyleSheet, Button } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useNavigation } from "@react-navigation/native";

export const GoalsScreen = () => {
    const navigation = useNavigation<any>();

    return (
        <SafeAreaView>
            <Text>Goals Screen</Text>
            <Button
                title="Avancar"
                onPress={() => navigation.replace("Main")}
            />
        </SafeAreaView>
    );
};
```

### screens/Home.tsx

```tsx
import { Text, View, StyleSheet } from "react-native";

export const HomePage = () => {
    return (
        <View style={styles.container}>
            <Text>Home</Text>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        alignItems: "center",
        justifyContent: "center",
    },
});
```

### screens/Detail.tsx

```tsx
import { Text, StyleSheet, View } from "react-native";

export const DetailPage = () => {
    return (
        <View style={styles.container}>
            <Text>Details</Text>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        alignItems: "center",
        justifyContent: "center",
    },
});
```

### App.tsx

```tsx
import { AppRoutes } from "./Routes";

export default function App() {
    return <AppRoutes />;
}
```

---

## Fluxo de navegacao

1. O app inicia na tela `Goals`
2. O usuario pressiona "Avancar"
3. `navigation.replace("Main")` navega para o Tab Navigator
4. A tela `Goals` e removida da pilha — o usuario nao consegue retornar a ela

## Dica

Sempre reinicie o projeto após instalar dependências:

```bash
npx expo start -c
```

---

[CÓDIGO COMPLETO] (https://github.com/vilarinhojoaope/configuracao-base-de-navega-o-react-native.git)
