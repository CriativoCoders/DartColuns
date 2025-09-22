# Flutter Layout - Tela Home

Este projeto é um exemplo simples de layout utilizando o framework Flutter. Ele demonstra o uso de containers, colunas, linhas e widgets com alinhamento e espaçamento personalizados para criar uma tela inicial com diversos elementos visuais.

## Descrição

A aplicação exibe uma tela com:
- Um `AppBar` com o título "Tela Home".
- Um `Column` que organiza widgets verticalmente com espaçamento controlado.
- Diversos `Container`s com cores diferentes e tamanhos fixos.
- Um `Row` para exibir dois `Container`s lado a lado.

O layout foi desenvolvido com o intuito de demonstrar como usar `Column`, `Row`, `SizedBox`, e `Container` para compor uma tela simples no Flutter.

## Estrutura do código

### 1. **MyApp**:
- Classe principal que contém a aplicação.
- Um `MaterialApp` é utilizado para criar a interface da aplicação com o tema padrão do Flutter.

### 2. **Scaffold**:
- Contém a estrutura básica da tela, como `AppBar` e o corpo (`body`).
  
### 3. **Column**:
- O layout usa `Column` para exibir widgets empilhados verticalmente.
- A propriedade `mainAxisAlignment` é usada para definir o espaçamento entre os widgets.
- A propriedade `crossAxisAlignment` é usada para alinhar os widgets à direita (`CrossAxisAlignment.end`).

### 4. **Container**:
- Vários `Container`s são usados para criar caixas coloridas de tamanhos fixos.
- Cada `Container` recebe uma cor diferente para torná-los visualmente distintos.

### 5. **Row**:
- A `Row` é usada para alinhar dois containers horizontalmente, com espaçamento igual entre eles (`MainAxisAlignment.spaceEvenly`).

### 6. **SizedBox**:
- Usado para criar um espaçamento vertical entre dois grupos de widgets.

## Exemplo Visual

A tela será composta da seguinte maneira:

- **Coluna**:
  - Um `Container` preto.
  - Um `Container` azul.
  - Um `Container` roxo.
  
- **Espaçamento** (`SizedBox`): Um espaço de 10px entre a coluna e a linha.

- **Linha**:
  - Um `Container` amarelo.
  - Um `Container` vermelho.

## Como rodar o projeto

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git


---
## 🚀 Começando

Siga os passos abaixo para rodar este projeto localmente.

### ✅ Pré-requisitos

Antes de começar, você precisa ter instalado em sua máquina:

- [Flutter](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- Android Studio, VS Code ou outro editor com suporte a Flutter

Para verificar se está tudo certo, execute:

```bash
flutter doctor
```
---

### 🧱 Estrutura do Código
- Código principal (lib/main.dart):

```dart
// Cole seu código Flutter aqui
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text("Tela Home")),
        body: Column(
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          crossAxisAlignment: CrossAxisAlignment.end,
          children: [
            Container(
              width: 150,
              height: 150,
              color: Colors.black,
            ),
            Container(
              width: 150,
              height: 150,
              color: Colors.blue,
            ),
            Container(
              width: 150,
              height: 150,
              color: const Color.fromARGB(255, 196, 14, 233),
            ),
            SizedBox(height: 10),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                Container(
                  height: 150,
                  width: 150,
                  color: Colors.amberAccent,
                ),
                Container(
                  height: 150,
                  width: 150,
                  color: const Color.fromARGB(255, 199, 7, 23),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

###  Flutter Containers

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title:Text("Flutter Containers")),
        body:
        Column(
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [ //Widgets filhos
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
            Container(
              height: 150,
              width: 150,
              color: const Color(0xFFBD04AD),
            ),
            Container(
              height: 150,
              width: 150,
              color: const Color(0xFFBD04AD),
            ),
          ],
          ),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceAround,
            children: [
            Container(
              height: 150,
              width: 150,
              color: const Color(0xFFBD04AD),
            ),

            Container(
              height: 150,
              width: 150,
              color: const Color(0xFFBD04AD),
            ),
          ],
          ),
        ],
        )
      )
    );
  }
}
```