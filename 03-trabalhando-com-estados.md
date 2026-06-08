# Trabalhando com Estados (Ligado / Desligado)

## Resumo

Neste exemplo, vamos:

* Criar um estado no `App`
* Passar esse estado para o botão
* Alternar o estado ao clicar
* Alterar o background dinamicamente
* Adaptar o componente `MyButton` para receber estilos

---

# Parte 1 - App.tsx

## 1. Criando o estado

```tsx
const [state, setState] = useState(1);
```

* `state`: valor atual
* `setState`: função que atualiza o estado
* Ao atualizar o estado, a tela é renderizada novamente

---

## 2. Criando variável de controle

```tsx
let isOn = state === -1;
```

* Define se o botão está ligado ou desligado

---

## 3. Alternando o estado

```tsx
onPress={() => setState(-1 * state)}
```

* Multiplica por `-1`
* Alterna entre `1` e `-1`

---

## 4. Passando o background dinamicamente

```tsx
backgroundColor={isOn ? "#4CAF50" : "#fd3636"}
```

* Verde → ligado
* Vermelho → desligado

---

## 5. Exibindo o estado

```tsx
<Text>Estado: {isOn ? "Ligado" : "Desligado"}</Text>
```

---

## Código completo (App.tsx)

```tsx
import { View, Text } from 'react-native'
import { MyButton } from './shared/components/MyBotton'
import { SafeAreaView } from 'react-native-safe-area-context'
import { useState } from 'react';

export default function App() {

  const [state, setState] = useState(1);

  let isOn = state === -1;

  return (
    <SafeAreaView>
      <MyButton
        order={1}
        onPress={() => setState(-1 * state)}
        backgroundColor={isOn ? "#4CAF50" : "#fd3636"}
      >
        <Text>Estado: {isOn ? "Ligado" : "Desligado"}</Text>
      </MyButton>
    </SafeAreaView>
  );
}
```

---

# Parte 2 - MyButton

## 1. Criando o parâmetro backgroundColor

```tsx
backgroundColor?: string;
```

* Permite receber cor dinamicamente

---

## 2. Criando o StyleSheet

```tsx
const style = StyleSheet.create({
  container: {
    justifyContent: "center",
    alignItems: "center",
    height: 825,
  }
});
```

---

## 3. Aplicando background dinâmico

```tsx
<View style={[style.container, { backgroundColor: props.backgroundColor }]}>
```

* Combina estilo fixo + dinâmico

---

## Código completo (MyButton.tsx)

```tsx
import { Text, TouchableOpacity, View, StyleSheet } from "react-native";

interface IButtonProps {
  order?: number;
  onPress: () => void;
  backgroundColor?: string;
  children: React.ReactNode;
}

const style = StyleSheet.create({
  container: {
    justifyContent: "center",
    alignItems: "center",
    height: 825,
  }
});

export const MyButton = (props: IButtonProps) => {
  return (
    <TouchableOpacity onPress={props.onPress}>
      <View style={[style.container, { backgroundColor: props.backgroundColor }]}>
        {props.children}
      </View>
    </TouchableOpacity>
  );
};
```

---

# Conclusão

* `useState` controla o estado da interface
* `onPress` altera o estado
* o React renderiza novamente automaticamente
* props permitem passar comportamento e estilo
* o botão muda visualmente com base no estado

---
[CÓDIGO COMPLETO]([https://github.com/usuario/repositorio](https://github.com/vilarinhojoaope/Controle-de-Estado-com-React-Native.git))
