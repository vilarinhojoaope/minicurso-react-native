# Trabalhando com Estilos no React Native

## Resumo

Neste exemplo, vamos:

* Criar estilos utilizando `StyleSheet`
* Aplicar estilos em componentes
* Criar um botão estilizado
* Alterar o estilo dinamicamente ao pressionar
* Utilizar o `Pressable` para interação

---

# Parte 1 - Estrutura Base

## 1. Importações

```tsx
import { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, Pressable } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
```

* `StyleSheet` → organiza os estilos
* `Pressable` → detecta interação (toque)
* `SafeAreaView` → evita áreas inseguras da tela

---

## 2. Componente principal

```tsx
export default function App() {

  const [hide, setHide] = useState(false);

  return (
    <SafeAreaView>
      <View style={styles.container}>
        <Pressable
          style={({ pressed }) =>
            pressed ? styles.buttonClicked : styles.buttonFree
          }
        >
          <Text style={styles.buttonText}>PressMe</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}
```

---

# Parte 2 - Entendendo o Pressable

## 1. Estilo dinâmico

```tsx
style={({ pressed }) =>
  pressed ? styles.buttonClicked : styles.buttonFree
}
```

* `pressed` → boolean automático do React Native
* Quando pressionado → aplica `buttonClicked`
* Quando solto → aplica `buttonFree`

---

# Parte 3 - Criando os Estilos

## 1. Container

```tsx
container: {
  alignItems: "center",
  justifyContent: "center",
  marginTop: 100,
}
```

* Centraliza o conteúdo
* Adiciona espaçamento no topo

---

## 2. Botão (estado normal)

```tsx
buttonFree: {
  backgroundColor: '#283692',
  width: 200,
  padding: 15,
  alignItems: 'center',
  borderRadius: 30,
}
```

---

## 3. Botão (pressionado)

```tsx
buttonClicked: {
  backgroundColor: '#171f56',
  width: 200,
  padding: 15,
  alignItems: 'center',
  borderRadius: 30,
}
```

* Apenas a cor muda → efeito visual de clique

---

## 4. Texto do botão

```tsx
buttonText: {
  color: 'white',
}
```

---

# Código completo

```tsx
import { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, Pressable } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';

export default function App() {

  const [hide, setHide] = useState(false);

  return (
    <SafeAreaView>
      <View style={styles.container}>
        <Pressable
          style={({ pressed }) =>
            pressed ? styles.buttonClicked : styles.buttonFree
          }
        >
          <Text style={styles.buttonText}>PressMe</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    alignItems: "center",
    justifyContent: "center",
    marginTop: 100,
  },
  buttonFree: {
    backgroundColor: '#283692',
    width: 200,
    padding: 15,
    alignItems: 'center',
    borderRadius: 30,
  },
  buttonClicked: {
    backgroundColor: '#171f56',
    width: 200,
    padding: 15,
    alignItems: 'center',
    borderRadius: 30,
  },
  buttonText: {
    color: 'white',
  }
});
```

---

# Conclusão

* `StyleSheet` organiza e melhora a performance dos estilos
* `Pressable` permite criar interações modernas
* estilos podem ser dinâmicos com base no estado (`pressed`)
* pequenas mudanças (cor) já criam feedback visual importante

---
