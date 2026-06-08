# Estrutura de Pastas e Primeiro Componente

## Estrutura do Projeto

Crie a seguinte estrutura dentro do projeto:

```bash
src/
  shared/
    components/
      MyButton.tsx
  App.tsx
  index.ts
```

### Descrição

* `src/`: pasta principal do código
* `shared/`: código reutilizável
* `components/`: componentes reutilizáveis (botões, inputs, etc.)
* `App.tsx`: componente principal da aplicação
* `index.ts`: ponto de entrada

---

## Criando um Componente "MyButton"

Crie o arquivo:

```bash
src/shared/components/MyButton.tsx
```

### Implementação em MyButton.tsx

```tsx
import { Text, TouchableOpacity, View } from "react-native";

interface IButtonProps {
  order?: number;
  onPress: () => void;
  children: React.ReactNode;
}

export const MyButton = (props: IButtonProps) => {
  return (
    <TouchableOpacity onPress={props.onPress}>
      <View>
        {props.children}
      </View>
    </TouchableOpacity>
  );
};
```

---

## Utilizando o componente criado em App.tsx

Exemplo simples utilizando o componente `MyButton`:

```tsx
import { View, Text } from 'react-native'
import { MyButton } from './shared/components/MyButton'
import { SafeAreaView } from 'react-native-safe-area-context'

// Isso é um componente React (função que retorna JSX)
export default function App() {
  return (
    <SafeAreaView>
      {/* Props são parâmetros configuráveis */}
      <MyButton 
        order={1} 
        onPress={() => console.log("pressed")}
      >
        <Text>Click here!</Text>
      </MyButton>
    </SafeAreaView>
  );
}
```

---

## Conceitos Importantes

### Props

Props são parâmetros que um componente pode receber:

* `order`: valor opcional (number)
* `onPress`: função executada ao clicar
* `children`: conteúdo interno do componente

---

## Observações

* `children` permite passar qualquer conteúdo dentro do componente
* `onPress` define o comportamento ao clicar
* `order` pode ser usado para exibir ou controlar lógica

---
