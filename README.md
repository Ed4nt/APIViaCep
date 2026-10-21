# Consulta de Endereço com ViaCEP

App em Flutter que busca um endereço a partir do CEP usando a API pública do [ViaCEP](https://viacep.com.br). Foi o meu primeiro projeto consumindo uma API de verdade, e usei ele para praticar o que estudei de Dart no repositório [aprendendodart](https://github.com/Ed4nt/aprendendodart).

<!-- Coloque aqui um print ou GIF do app rodando:
![App rodando](docs/app.gif)
-->

## O que o app faz

- Recebe o CEP em um campo que aceita só números
- Valida antes de buscar: o campo não pode ficar vazio e o CEP precisa ter 8 dígitos
- Consulta `https://viacep.com.br/ws/{cep}/json/` e mostra logradouro, complemento, bairro, cidade e UF
- Avisa quando o CEP não é encontrado

A interface usa os widgets Cupertino do Flutter, para ficar com o visual do iOS.

## Como o código está organizado

O projeto Flutter fica na pasta `apiviacep_frontend/`. Dentro de `lib/`, separei o código por responsabilidade:

| Pasta | O que faz |
| --- | --- |
| `apiviacep_models/` | `CepModel`: transforma o JSON da API em um objeto Dart |
| `apiviacep_repositories/` | `pegaEndereco()`: faz a requisição HTTP para o ViaCEP |
| `apiviacep_views/` | A tela, o formulário com validação e os diálogos de resultado |
| `main.dart` | Ponto de entrada do app |

O código está comentado parte por parte, explicando o que cada elemento faz.

## O que pratiquei aqui

- Requisição HTTP e conversão de JSON com o pacote `http`
- Separação entre model, repositório e view
- Validação de formulário com `GlobalKey<FormState>`
- Liberar o `TextEditingController` no `dispose()` para evitar vazamento de memória
- Checar `context.mounted` antes de usar o `context` depois de um `await`

## Como rodar

Você precisa do [Flutter](https://docs.flutter.dev/get-started/install) instalado (Dart 3.11 ou mais recente).

```bash
git clone https://github.com/Ed4nt/APIViaCEP.git
cd APIViaCEP/apiviacep_frontend
flutter pub get
flutter run
```

## Tecnologias

Flutter, Dart, widgets Cupertino, pacote [`http`](https://pub.dev/packages/http) e a API [ViaCEP](https://viacep.com.br).
